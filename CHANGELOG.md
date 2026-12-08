# Changelog

## v7.0.9

### Bug Fixes

- Released retained `Execution` timers and libuv event-loop refs immediately on `isolate.dispose()` (`IsolateEnvironment::~IsolateEnvironment()`) and atomically in `DeadlineWake::Run()` when the owning isolate is already terminated or disposed, preventing permanent `uv_ref` leaks when a pending host `TransferablePromise` outlives the child isolate.
- Rebuilt Node 24 (`abi137`) and Node 26 (`abi147`) Linux musl (`linux-x64`, `linux-arm64`) and macOS ARM64 (`darwin-arm64`) prebuilds.

## v7.0.8

### Bug Fixes

- Synced upstream `laverdet/isolated-vm` through `552b6b3e`, including allocator write-after-free protection (`#580`), serialization bounds checks, `applySyncPromise` stack-corruption fix (`#588`), Node 26 `CallbackScope` / `process.nextTick` draining (`#592`), upstream `PromiseWasHandled` rejection tracking (`df7954f9`), worker persistent teardown hardening (`#464`), and Linux `USE_CLOCK_THREAD_CPUTIME_ID` fix (`#596`).
- Replaced untimed V8 foreground task waking with an `Execution` / `ExecutionScope` deadline model so async WebAssembly compilation/instantiation and async result deliveries share one immutable steady-clock deadline, finish native cleanup under termination on expiry, keep `IsolateTaskRunner` strictly weak-referenced (with background keepalive gated by `v8::Isolate::HasPendingBackgroundTasks()` so GC-cached runners and untimed idle promises never pin the event loop), and null-guard `default_holder` UV ref ownership.
- Rebuilt Node 24 (`abi137`) and Node 26 (`abi147`) Linux musl (`linux-x64`, `linux-arm64`) and macOS ARM64 (`darwin-arm64`) prebuilds.

## v7.0.7

### Features

- Added Node 26 Linux musl prebuilds for `linux-x64` and `linux-arm64`, plus a Node 26 macOS ARM64 prebuild.

### Bug Fixes

- Updated `scripts/run-prebuild.js` to build patched Node 24 and Node 26 targets without deleting prebuilds for other platforms.
- Added `scripts/verify-prebuilds.js` as a packaging gate for both Linux architectures and Node ABIs.
- Improved `test.js` with sequential per-test deadlines and explicit test selection.
- Updated Docker and CI builds to use pinned Yarn without depending on Corepack being bundled in Node 26.

## v7.0.6

### Bug Fixes

- Fixed `WebAssembly.compile()` and `WebAssembly.instantiate()` promises failing to settle when an isolate is idle, including compilation started with `evalSync()` and execution inside Node Worker threads.
- Updated Node 24 Linux musl prebuilds for `linux-x64` and `linux-arm64` so installations without a compiler include the WebAssembly fix.

## v7.0.4
- Timer queue: a timer callback that calls `timer_t::chain()` no longer re-enters the drain while it is running, so draining a backlog can no longer recurse and exhaust the timer thread's native stack. Fixes `SIGSEGV` under a large set of concurrently expiring or cancelled timers.
- Linux musl prebuilds for Node 24 (ABI 137) rebuilt for both `linux-x64` and `linux-arm64`.

## v7.0.3
- Timer queue: discarded and paused due timers are now drained iteratively instead of by mutual recursion between `run_next()` and `maybe_run_next()`.
- First release to ship musl prebuilds for both `linux-x64` and `linux-arm64`.

## v4.3.0
- v8 inspector API fixed in nodejs v16.x
- `release` method added to `Module`

## v4.2.0
- `accessors` option added to `reference.get()`

## v4.1.0
- Support for nodejs v16.x
- `onCatastrophicError` added
- Fix for `null` error thrown from callback

## v4.0.0
- `Callback` class addeed.
- When possible, `reference.get()` will return a function delegate instead of a `Reference`.
- `reference.get()` will no longer return inherited properties by default.
- `result` property on `eval` and `evalClosure` has been removed. The result is now just the return
value.
- All `isolated-vm` class prototypes, and most instances are frozen.
- `isolate.cpuTime` and `isolate.wallTime` now return bigints.
- Proxies and accessors are no longer tolerated via `reference.get`, and related functions.
