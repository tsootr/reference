# Runtime

> **Not frozen.** What the runtime does inside doesn't belong to [the core](versions.md#the-core), and can change with every version.

Every Tsootr binary embeds a small runtime (around 300 KB) that provides the scheduler, the I/O reactor, the allocator and panic handling. There is no VM and no GC. The runtime is written in Tsootr, in the restricted form that only the standard library and the runtime may use to reach the kernel ([system layer](system-layer.md)); no C or assembly source is involved.

## Compilation pipeline

```
source → parse → resolve → type check → ownership & exclusivity check
       → Tsootr IR (SIR, SSA with explicit moves/drops) → optimisations
       → LLVM (release) | fast backend (debug, single-pass) → native object → link (static)
```

- The ownership pass inserts `drop` calls, turns last uses into moves, and checks exclusivity and captures. It works on SIR, function by function, which is possible because borrows never escape.
- Debug builds use a fast non-LLVM backend: the target is under 1 s incremental rebuild for a 100k-line service. The stages and back ends are described in the [compiler architecture](https://github.com/tsootr/bootstrap/blob/main/docs/internals/specs/compiler-architecture.md).
- Supported targets: `linux-x64`, `linux-arm64`, `macos-arm64`, `macos-x64`, `windows-x64`, and `wasm32-wasi` (single-threaded scheduler). A browser target, `wasm32-web`, is planned for the `webgpu` GPU backend; it is an open question ([system layer](system-layer.md#per-platform), [design and research](https://github.com/tsootr/bootstrap/blob/main/docs/internals/research/design-and-research.md#known-risks-and-open-questions)).

## Scheduler

- **M:N work-stealing**: N worker threads (default: the number of cores, `TSOOTR_WORKERS`), each with a local run queue, plus a global queue and stealing.
- **Stackful tasks**: each task gets a stack in reserved virtual memory (default reservation 1 MiB, committed lazily from 8 KiB). Task switches save a few registers, take about 20–50 ns and don't allocate.
- **Preemption**: there are cooperative yield points at every suspension (I/O, channels, locks, `sleep`), and the compiler inserts cheap preemption checks at loop back-edges and function prologues, so a CPU-bound task gets preempted after about 10 ms.
- **Blocking pool**: `@blocking` foreign calls and synchronous file I/O on platforms without async file APIs run on a separate, growable pool.
- **GPU waits**: waiting for a GPU queue (`finish`, `download`) parks the task like I/O; the runtime polls GPU completion from the reactor ([19](https://github.com/tsootr/book/blob/main/19-gpu-programming.md)).
- **Deterministic mode** (tests): one worker, seeded choice of the next task, virtual time ([11](https://github.com/tsootr/book/blob/main/11-testing.md#testing-concurrent-code)).

## I/O

- epoll (Linux), kqueue (macOS/BSD) and IOCP (Windows). Calls for files run on the blocking pool. On Linux, io_uring does them instead in a program with two or more workers, where the kernel allows it. `TSOOTR_IO` chooses one of the two.
- All of `std/net`, `std/fs`, `std/http` and `std/sql` drivers sit on the reactor. From the programmer's point of view every call is synchronous, and the task is parked while the call is in flight.
- Timers use a hierarchical timing wheel per worker.

## Allocator

- The default is a thread-caching size-class allocator (mimalloc-style), with per-worker heaps and free lists that tasks can migrate between.
- **Request arenas** (an optimisation, not a semantic feature): the HTTP server can serve each request with a bump arena for allocations that the compiler proves don't escape the handler. Freeing is then just a pointer reset.
- `tsootr build --alloc=system` falls back to the system allocator, and `TSOOTR_ALLOC_STATS=1` prints statistics.
- An allocation that fails (out of memory) aborts the process. Treating OOM as an error everywhere would burden all code for a case services can't really handle.

## Drop order (normative)

1. On scope exit, undo the scope in reverse order of the source: run each `defer`/`errdefer` action and drop each live local, whichever came last first. The value of a destructuring `val`, such as `val (a, b) = pair()`, and of `val _` is one local: the parts that weren't moved are dropped in the order of rules 3 to 5.
2. Moved-out locals are skipped (tracked statically, and with a drop flag only where control flow makes it ambiguous).
3. When a struct is dropped, its `Drop.drop` runs first (if implemented), then its fields **in declaration order**.
4. Enums drop the active variant's fields in declaration order.
5. `List` drops its elements front to back, and `Set` in iteration order. A `Map` drops its keys and then its values, both in iteration order.
6. A temporary is dropped after the call or operator that uses it, or a part of it: in `load_user().name.len()`, the user is dropped when `len` returns. What a `match`, an `is` test or a `for` loop looks at is kept longer ([memory](memory.md#destruction)).

## Panics

- A panic unwinds the current task: it runs `defer` and `Drop` for every frame up to the task boundary.
- At a `scope` boundary the siblings are cancelled, and the panic continues unwinding in the parent once they have stopped ([13](https://github.com/tsootr/book/blob/main/13-concurrency.md#errors-and-cancellation)).
- `isolate(fn() => …)` stops a panic: it returns `err(TaskPanicked { message, backtrace })` instead of unwinding further.
- The HTTP server converts a request-task panic into a `500` response.
- A second panic while values are destroyed because of the first one aborts the process at once ([memory](memory.md#destruction)).
- The backtrace of a panic shows the 100 innermost calls, and says when there are more.
- A panic in `main`'s task prints a message and backtrace on standard error and exits with code 101. When `main` returns an error, its message and those of its sources are printed there ([08](https://github.com/tsootr/book/blob/main/08-errors.md#the-catch-all-error)), and the exit code is 1.
- A task that uses up its stack, usually because a recursion doesn't end, ends the process: it prints `error: stack overflow` and a backtrace, without unwinding.
- `tsootr build --panic=abort` skips unwinding, for smaller binaries.

The message of a panic is followed by one line for each active function, the innermost first. Functions of the standard library are left out, so the first line is the place in your code:

```text
panic: index 5 is out of bounds for length 3
  at src/main.tsr:2:5 in `third`
  at src/main.tsr:6:13 in `main`
```

### Exit codes

| Code | Meaning |
|---|---|
| 0 | success |
| 1 | `main` returned an error |
| 2 | invalid command-line arguments (`cli.parse_or_exit`, [std/cli](https://github.com/tsootr/std-docs/blob/main/cli.md#exit-codes)) |
| 101 | panic |
| 134 | aborted: a stack overflow, or a panic in a `drop` that ran because of a panic |
| 130 / 143 | interrupted / terminated after graceful shutdown timed out |

## Signals and shutdown

- SIGINT/SIGTERM cancel the root scope. A second signal, or the end of the grace period (`TSOOTR_SHUTDOWN_GRACE`, default 10 s), aborts.
- `os.signals([.Hangup])` returns a channel for custom handling ([std/os](https://github.com/tsootr/std-docs/blob/main/os.md#signals)).

## Interop

Services sometimes need a C library that exists only as a binary, such as the SDK of a vendor. A package that declares `[interop] c = true` in its `tsootr.toml` can call it; [calling C](interop.md) has the rules. The preferred path is to write the library in Tsootr, with the tools of [18](https://github.com/tsootr/book/blob/main/18-writing-libraries.md).

- Every C function runs on a full-size stack of its thread. One marked `@blocking` runs on the blocking pool, so it never stalls a worker.
- A program that can call C functions is loaded together with its C libraries by the system. Its threads are started through the C library, which needs memory of its own for each thread.
- The standard library never uses this interop. It reaches the kernel and GPU drivers through the [system layer](system-layer.md), which also allows addresses, C structs and callbacks, but only inside `std/`.

> **Open question:** support for embedding WebAssembly components as a safer alternative to C interop (sandboxed plugins).

## Observability built into the runtime

- `TSOOTR_TRACE=tasks` prints task spawn, join and cancel events.
- `tsootr debug dump <pid>` dumps a running process's task tree, showing each task with its scope, stack and what it is blocked on. Structured concurrency makes this dump a tree, not a soup.
- Runtime metrics (task count, scheduler latency, allocator usage) can be exported via `std/metrics`.
