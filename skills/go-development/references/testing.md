<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# Go Testing Patterns

## Build Tags for Test Isolation

Three-tier convention: unit tests are untagged and run by default; integration
and e2e tests opt in via `//go:build`. The tag must be the first line of the
file, followed by a blank line before the package clause.

```go
// File: job_test.go — unit tests, no tag, run by default
package core
```

```go
// File: docker_integration_test.go — require real external deps (Docker, see references/docker.md)
//go:build integration

package core
```

```go
// File: workflow_e2e_test.go — complete system
//go:build e2e

package e2e
```

```bash
go test ./...                          # unit only (CI default)
go test -tags=integration ./...        # + integration
go test -tags="integration e2e" ./...  # full suite
```

### An untagged file is in *every* build, not just the unit one

"unit = untagged" describes which tier a file belongs to, not which builds
compile it. A file with no constraint is compiled into the untagged build **and**
every tagged one, so a test in it runs in both.

That is harmless until a helper has a tagged/untagged pair — the usual shape for
container setup:

```go
// File: test_setup.go — the tagged build gets a real container
//go:build integration

package core

func SetupTestContainer(t *testing.T) *TestContainer {
	return startContainer(t)
}
```

```go
// File: test_setup_stub.go — the untagged build gets a skip
//go:build !integration

package core

func SetupTestContainer(t *testing.T) *TestContainer {
	t.Skip("requires the integration build tag")
	return nil
}
```

A test in an **untagged** file that calls that helper skips in the unit tier and
executes for real in the tagged one. A defect in such a test is therefore
invisible to `go test ./...` — it can only fail where CI runs the tagged build.
Symptom: every local run green, the integration job red, and the diff looks
unrelated to the failure.

So: before reporting a change as verified, run the tier CI runs, not only the
default one. When a test that constructs something is edited, check which file
it lives in and which helper it calls.

### A `-run` filter can only subtract from what the tag selected

Pairing a build tag with a name pattern is a common way to write an
"integration only" target:

```make
test-integration:
	go test -tags=integration -run="Test.*Integration" ./...   # drops tests
```

The tag already chose the files. The pattern then removes every test in them
whose *name* does not match, which is silent and easy to get wrong: names like
`TestBulkOperations` or `TestCacheInvalidation` live in tagged files and contain
no "Integration". Select by tag and let the tagged build carry the untagged
tests too; that overlap is the cost of selecting by tag.

Count what a selector would run without starting anything — `-test.list` takes
the same patterns as `-run`:

```bash
go test -c -tags=integration -o /tmp/x.test .
/tmp/x.test -test.list '.*'                  # everything in the tagged build
/tmp/x.test -test.list 'Test.*Integration'   # what the -run filter would keep
```

Compare the two counts against the number of `func Test` in the tagged files. A
gap is tests compiled and never run.

### Addresses for tests that must fail to connect

A test that asserts a dial fails needs an address that fails *fast* and
*always*:

| address | behaviour | use |
|---|---|---|
| `example.com`, `test.com`, `server.com` | resolve to live hosts that drop packets on most ports | never — each attempt runs to the client's connect timeout (60s measured with go-ldap's default) |
| `something.invalid` | NXDOMAIN (RFC 6761), but still asks a resolver | fine for a handful of calls |
| `127.0.0.1:1` | refused immediately, no name resolution at all | anything that dials repeatedly |

Two traps beyond the timeout:

- **Never a port something might serve.** `localhost:389` makes "the dial must
  fail" pass for the wrong reason on a developer running that service, and fail
  outright once it succeeds.
- **Some hostnames are data, not addresses.** A string fed to an error formatter
  or a masking function may have an expected output computed from its length.
  Rewriting the address there breaks the expectation; check what the test does
  with the string before sweeping it.

## Time Control

Testing time-dependent code (schedulers, caches, rate limiters) with real
timers is slow and flaky. Don't hand-roll a `Clock`/`FakeClock` abstraction:

- Jobs scheduled through go-cron: use its `FakeClock`; see
  `references/cron-scheduling.md` § Testing with FakeClock.
- Code that calls `time.Now`, `time.Sleep` or a timer directly: run the test
  inside `synctest.Test` from `testing/synctest` (Go 1.25 and later). Inside
  the bubble the clock is fake: it advances only when every goroutine in the
  bubble is durably blocked, and then `time.Sleep` returns at once with
  `time.Now` moved forward by exactly the slept duration. A goroutine waiting
  on network I/O is not durably blocked, so it stops the clock; use an
  in-memory fake connection there. The production code needs no clock
  parameter, and the test does not write unexported fields.
- When the code under test starts goroutines, call `synctest.Wait()` before
  the test reads state they write. `time.Sleep` moves the clock but does not
  order memory, so `-race` reports the read otherwise.

```go
func TestRateLimiter_RefillCap(t *testing.T) {
    synctest.Test(t, func(t *testing.T) {
        rl := NewRateLimiter(0.01, 5) // 0.01 tokens/s, burst 5
        rl.Allow()
        time.Sleep(1000 * time.Second) // fake: 10 tokens' worth, capped at 5
        for i := range 5 {
            if !rl.Allow() {
                t.Fatalf("Allow %d refused", i)
            }
        }
        if rl.Allow() {
            t.Fatal("6th Allow passed: refill is not capped")
        }
    })
}
```

## Resource Isolation: One Instance Per Test

Give each test its own instance of any **stateful** fixture (scheduler, server,
store, temp dir). Sharing a mutable instance across tests causes order-dependent
pollution and flaky failures that often only reproduce under `-shuffle=on` or in CI.

```go
// Bad — shared, stateful scheduler: one test's jobs leak into the next
var sharedScheduler *Scheduler // package-level

// Good — each test gets a fresh instance and cleans it up
func TestScheduler_AddJob(t *testing.T) {
    s := NewScheduler(context.Background())
    t.Cleanup(s.Stop)
    // ... assert against this isolated scheduler
}
```

Exception: a **read-only** fixture that no test mutates may be shared for
speed. The rule targets *mutable* state — if a test can change it, give each
test its own.

## Race Detection

```bash
# Run tests with race detector
go test -race ./...

# Build binary with race detection
go build -race ./cmd/app

# Run specific package
go test -race -v ./core/...
```

### Common Race Patterns and Fixes

**1. Unsynchronized map access:**

```go
// BAD: Race condition
type Cache struct {
    data map[string]string
}

func (c *Cache) Set(k, v string) { c.data[k] = v } // Race!
func (c *Cache) Get(k string) string { return c.data[k] } // Race!

// GOOD: Protected with mutex
type Cache struct {
    mu   sync.RWMutex
    data map[string]string
}

func (c *Cache) Set(k, v string) {
    c.mu.Lock()
    defer c.mu.Unlock()
    c.data[k] = v
}

func (c *Cache) Get(k string) string {
    c.mu.RLock()
    defer c.mu.RUnlock()
    return c.data[k]
}
```

**2. Goroutine capturing loop variable:**

> **Note:** Go 1.22+ fixed loop variable capture. The `i := i` shadow is no longer needed.
> The examples below show the modern style.

```go
// Modern Go (1.22+): safe without shadow
for i := range 10 {
    go func() {
        fmt.Println(i) // Safe: each iteration gets its own copy
    }()
}
}
```

**3. Check-then-act pattern:**

```go
// BAD: Race between check and update
if cache.Get(key) == nil {
    cache.Set(key, compute()) // Another goroutine might have set it!
}

// GOOD: Atomic operation
value := cache.GetOrSet(key, func() string {
    return compute()
})
```

**4. RLock vs Lock - Know When to Upgrade:**

```go
// BAD: RLock used when writing to a field
func (c *Cache) Get(key string) ([]byte, bool) {
    c.mu.RLock()
    defer c.mu.RUnlock()

    entry, ok := c.entries[key]
    if ok {
        entry.accessedAt = time.Now()  // RACE! Writing under RLock
    }
    return entry.data, ok
}

// GOOD: Use Lock when any write occurs
func (c *Cache) Get(key string) ([]byte, bool) {
    c.mu.Lock()  // Full lock needed for accessedAt update
    defer c.mu.Unlock()

    entry, ok := c.entries[key]
    if ok {
        entry.accessedAt = time.Now()  // Safe
    }
    return entry.data, ok
}
```

**Rule**: RLock is ONLY safe when the entire operation is read-only. Any write (including updating timestamps, counters, or "metadata") requires a full Lock.

### Testing an Interleaving: Hold the Lock, Don't Stress It

A test that repeats a scenario many times and hopes one round lands in the critical window is a weak guard. The window is often microseconds wide, so the test stays green when the fix is removed. In [ofelia#900](https://github.com/lufox-digital/ofelia/pull/900), a 30-round test caught its target mutation in 3 of 3 runs under `-race` but in only 1 of 3 runs without the race detector.

Two approaches are reliable:

1. **Remove the window.** If two operations race because one of them runs outside the lock that orders the other, take that lock. In [ofelia#900](https://github.com/lufox-digital/ofelia/pull/900), the end of a run takes the registration mutex around the step that races a job update, so the update can no longer fall in between.
2. **Hold the window open from the test.** When production code performs step A, then takes a mutex, then performs step B, a test that holds that mutex stops the code exactly between A and B. Let the competing goroutine run into the window, then release the mutex and assert. [ofelia#901](https://github.com/lufox-digital/ofelia/pull/901) holds the scheduler's mutex while `RemoveJob` runs, so `RemoveJob` stops after deleting the cron entry and before updating the job maps. The test passes 10 of 10 runs on the current code and fails 10 of 10 with the mutation.

```go
s.mu.Lock()
var unlock sync.Once
done := make(chan struct{})
t.Cleanup(func() { // a failed assertion must not leave the lock held or the goroutine running
	unlock.Do(s.mu.Unlock)
	<-done
})

go func() { defer close(done); _ = s.RemoveJob(j) }() // stops at s.mu.Lock(), after step A
// stepADone is a func() bool that reports step A's observable effect,
// for example that the cron entry is gone. Step B cannot run while the
// test holds s.mu, so RemoveJob need not have blocked yet.
require.Eventually(t, stepADone, 5*time.Second, time.Millisecond)
// ... let the competing operation run in the window ...
unlock.Do(s.mu.Unlock)
<-done
// assert on the state the window must not corrupt
```

- **Prove the window is reached.** Instrument it once in a scratch copy, or show that a mutation of the guarded code fails the test every time. A test that never enters the window passes for the wrong reason.
- **`sync.RWMutex` ordering:** when a writer unlocks, readers that were already blocked get the lock before a writer that is also waiting. A goroutine that blocks on `RLock` while the test holds `Lock` therefore runs before the production writer waiting behind it. That is what lets the test observe the old state in the window. This is how the standard library implements `Unlock` (`src/sync/rwmutex.go`), not a documented guarantee; the documentation promises only that a blocked `Lock` keeps new readers out.
- **Assert on the attempt, not only on the outcome.** If the competing operation can be skipped silently (a full concurrency limit, a paused entry), assert that it did not run *and* that the state it would have consumed is still there.

## Common Gotchas

### Integer to String Conversion

A common trap in Go: `string(rune(i))` does NOT convert an integer to its string representation:

```go
// BAD - Produces unicode codepoint, not numeric string!
for i := range 10 {
    key := "key" + string(rune(i))  // key + "\x00", "\x01", etc.
}

// GOOD - Correct integer to string conversion
for i := range 10 {
    key := "key" + strconv.Itoa(i)  // "key0", "key1", etc.
}

// Also acceptable
key := fmt.Sprintf("key%d", i)
```

**Why this happens**: `string(rune(i))` interprets `i` as a Unicode code point. `string(rune(65))` produces `"A"`, not `"65"`.

### Test Assertion Precision

Choose the right assertion for nil checks:

```go
// BAD - assert.Empty works but is less precise
assert.Empty(t, err)  // Passes for nil, "", 0, empty slices...

// GOOD - assert.Nil is explicit about intent
assert.Nil(t, err)    // Only passes for nil

// For error checking, even better:
assert.NoError(t, err)
require.NoError(t, err)  // Fails test immediately
```

### Unused Test Parameters

Always name `*testing.T` parameters to enable helper functions:

```go
// BAD - Cannot use require.NotPanics or t.Helper()
func TestSomething(_ *testing.T) {
    // ...
}

// GOOD - Full access to testing helpers
func TestSomething(t *testing.T) {
    require.NotPanics(t, func() {
        // test code
    })
}
```

### Fuzz Target Naming

Fuzz targets must match the `Fuzz*` pattern exactly:

```go
// BAD - Target name doesn't match function
//go:build ignore

func FuzzParser(f *testing.F) {
    f.Fuzz(func(t *testing.T, data []byte) {
        // ...
    })
}

// GOOD - Target exists and matches name in fuzz command
// go test -fuzz=FuzzParser
func FuzzParser(f *testing.F) {
    f.Fuzz(func(t *testing.T, data []byte) {
        // ...
    })
}
```

### Always Check app.Test() Errors

When testing Fiber/Echo handlers, always check the error:

```go
// BAD - Ignores potential test setup errors
resp, _ := app.Test(req)

// GOOD - Fails test if request setup fails
resp, err := app.Test(req)
require.NoError(t, err)
defer resp.Body.Close()
```

### Fiber v2 Testing Patterns

#### Full App Setup with Cleanup

Use `t.Cleanup()` to ensure goroutine teardown and prevent leaks:

```go
func setupFullTestApp(t *testing.T) *App {
    t.Helper()

    app := NewApp(testConfig)
    app.Setup()

    t.Cleanup(func() {
        _ = app.fiber.Shutdown()
    })

    return app
}
```

#### Auth Session Cookie Generation

For handlers requiring authentication, create session cookies with a separate mini Fiber app:

```go
func createAuthCookie(t *testing.T, sessionStore *session.Store) *http.Cookie {
    t.Helper()

    miniApp := fiber.New()
    var cookie *http.Cookie

    miniApp.Get("/set-session", func(c *fiber.Ctx) error {
        sess, err := sessionStore.Get(c)
        if err != nil {
            return err
        }
        sess.Set("username", "testuser")
        sess.Set("dn", "cn=testuser,dc=example,dc=com")

        return sess.Save()
    })

    req := httptest.NewRequest(http.MethodGet, "/set-session", nil)
    resp, err := miniApp.Test(req)
    require.NoError(t, err)
    defer resp.Body.Close()

    for _, c := range resp.Cookies() {
        if c.Name == "session_id" {
            cookie = c
            break
        }
    }
    require.NotNil(t, cookie)

    return cookie
}
```

#### Using Auth Cookies in Tests

```go
func TestProtectedHandler(t *testing.T) {
    app := setupFullTestApp(t)
    cookie := createAuthCookie(t, app.sessionStore)

    req := httptest.NewRequest(http.MethodGet, "/api/users", nil)
    req.AddCookie(cookie)

    resp, err := app.fiber.Test(req)
    require.NoError(t, err)
    defer resp.Body.Close()

    assert.Equal(t, http.StatusOK, resp.StatusCode)
}
```

### Prefer assert.ErrorAs Over errors.As in Tests

Use `assert.ErrorAs` from testify for better failure messages:

```go
// BAD - Manual errors.As with less informative failures
var target *MyError
if !errors.As(err, &target) {
    t.Errorf("expected *MyError, got %T", err)
}

// GOOD - testify provides clear diff output on failure
var target *MyError
assert.ErrorAs(t, err, &target)
```

### Always Use t.Helper() in Test Helpers

Mark all test helper functions with `t.Helper()` so failure messages
point to the calling test, not the helper:

```go
func assertUserExists(t *testing.T, store UserStore, username string) {
    t.Helper() // Failure will report caller's line, not this function

    user, err := store.Get(username)
    require.NoError(t, err)
    assert.NotNil(t, user)
}
```

### Reap a Daemonized Helper by Process Group

A test that starts a helper server with `exec.Command` and kills it in cleanup
looks correct and is not. `cmd.Process.Kill()` kills only the process it
started — typically `sh -c "..."` — and the real server survives as an orphan,
still holding the stdout it inherited from the test binary. `go test` then
reports, *after every test has already passed*:

```text
PASS
*** Test I/O incomplete 1m0s after exiting.
exec: WaitDelay expired before I/O complete
FAIL    example.com/pkg/test
```

`PASS` followed by `FAIL` is the signature. It is timing-dependent, so it
reproduces on some runs and not others, and the orphan also holds the port —
which makes the *next* run connect to a stale server from the previous one and
produce a wrong diagnosis.

Start the helper in its own process group and kill the group:

```go
cmd := exec.Command(shPath, "-c", command)
cmd.Stdout = os.Stdout
cmd.Stderr = os.Stderr
cmd.SysProcAttr = &syscall.SysProcAttr{Setpgid: true}

if err := cmd.Start(); err != nil {
    t.Fatalf("can't start helper: %v", err)
}

t.Cleanup(func() {
    // Negative PID = the whole group, so children die with the shell.
    if err := syscall.Kill(-cmd.Process.Pid, syscall.SIGKILL); err != nil {
        t.Logf("can't kill process group of %d: %v", cmd.Process.Pid, err)
    }
})
```

`syscall.SysProcAttr.Setpgid` is Unix-only — guard the file with
`//go:build !windows`, or use `os/exec`'s `Cancel` plus `WaitDelay` when the
suite must also run on Windows.

Verify the fix by what it leaves behind, not by the exit code alone: after a
green run the port must be free (`ss -ltnp | grep :<port>`). A run that passes
while leaking the daemon has not been fixed, it has been raced.

### Git Fixtures Need Their Own Identity and Config

A test that builds a git repository in `t.TempDir()` passes on a developer's
machine through the global git config and fails on a CI runner, which has no
identity: an annotated tag (`git tag -m`) needs a tagger and stops with
`Committer identity unknown`. A developer's `tag.gpgSign` or
`commit.gpgsign` breaks it the other way. Give every git call of the fixture
an isolated environment:

```go
var gitEnv = append(os.Environ(),
    "GIT_CONFIG_GLOBAL="+os.DevNull, "GIT_CONFIG_NOSYSTEM=1",
    "GIT_CONFIG_COUNT=0", // drops inherited GIT_CONFIG_KEY_n/VALUE_n overrides
    "GIT_AUTHOR_NAME=t", "GIT_AUTHOR_EMAIL=t@example.org",
    "GIT_COMMITTER_NAME=t", "GIT_COMMITTER_EMAIL=t@example.org",
)

cmd := exec.Command("git", "-C", dir, "tag", "-m", "t", "v1.0.0")
cmd.Env = gitEnv
```

`exec.Cmd` keeps the last value of a duplicated variable, so these entries
win over inherited ones. `GIT_CONFIG_GLOBAL` needs Git 2.32 or later; older
Git reads `$HOME/.gitconfig`, so point `HOME` and `XDG_CONFIG_HOME` at
`t.TempDir()` there. Run the test once locally with
`GIT_CONFIG_GLOBAL=/dev/null` to see the runner's view.

### Allocation Assertions Under -race

A test that asserts "this copy allocates no new buffer" has two traps:

- `runtime.MemStats.TotalAlloc` is process-wide, so goroutines of other
  tests add noise. An average over a few runs crossed its limit in CI
  (8486 bytes against 8192) and never locally.
- Under `-race`, `sync.Pool.Put` drops a quarter of the values it is given
  (`sync/pool.go`, Go 1.27). Most CI setups run `go test -race`, so a
  pooled buffer is missing in about one run out of four, and a median over
  21 runs can still land on a fresh allocation.

Skipping the test under `-race` would remove it from CI. Count instead: measure
single operations, count those below half the buffer size, and require a
share that holds under the drop rate (7 of 21, where about 16 are expected
under `-race` and 0 without the pool). Interleave a control without the pool
that must show the allocation, so the test proves it can see what it checks.
Before relying on it, revert the optimisation once and watch the test fail,
with and without `-race`.

## Related

- `references/fuzz-testing.md` — fuzz testing patterns, security-focused seeds
- `references/mutation-testing.md` — mutation testing, test-quality measurement
- `references/makefile.md` — standard Makefile test targets
- `references/cron-scheduling.md` — go-cron FakeClock testing patterns
