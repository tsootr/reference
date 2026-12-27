# Concurrency

The rules for tasks, scopes, captures, `Send`, cancellation, channels and parallel loops. The book explains them in [13](https://github.com/tsootr/book/blob/main/13-concurrency.md). The scheduler is described in [runtime](runtime.md#scheduler), and the functions and types in [std/task](https://github.com/tsootr/std-docs/blob/main/task.md) and [std/sync](https://github.com/tsootr/std-docs/blob/main/sync.md).

## Tasks and scopes

1. `spawn expr` and `spawn { block }` start a task and have the type `Task<T, E>`, where `T` is the type of the expression and `E` its error set (`Never` when it can't fail). The whole expression runs in the task, the arguments of a call included.
2. `spawn` is written inside a `scope { … }` block, or as `s.spawn …` where `s` is a `Spawner` received as a parameter. Anywhere else it is an error (`E0903`); `main` has no implicit scope.
3. `scope as s { … }` names the scope's `Spawner`. A `Spawner` is second-class, like a borrow: it can be passed as an argument but not stored or returned.
4. A scope is an expression; its value is the value of its block. When the block ends with a `spawn` or another `Task`, the value is `()`, because a `Task` can't leave its scope. The scope ends only when every task started in it has ended.
5. `task.join()` waits for the task and returns its result, failing with its error set `E`.
6. A `Task` handle is second-class: it can't leave the scope it was started in. A handle that is never joined is allowed; the scope still waits for its task.
7. The body of a task is a body of its own, like that of a closure: `try` and `return` in it end the task, and `break` can't leave it. The block of a `scope` is part of the function around it, so `try`, `return` and `break` in it leave the scope and go on in the function. The body of a task or of a closure has no scope of its own: a `spawn` directly in it is an error (`E0903`). It names a scope with `scope as s` and `s.spawn`, or opens a new one.
8. A scope that is left by an error or a panic of its own block cancels its tasks and waits for them. One that is left by `return`, `break` or `continue` waits for them without cancelling them.
9. When every task waits for another one, and none of them waits for a time or for input or output, the program can't go on. It ends with an error that shows where each task waits.

## Captures

1. A task body captures the variables declared outside its scope that it uses: by shared borrow when it only reads them, by exclusive borrow when it mutates them, and by move when it needs ownership (on the variable's last use).
2. A variable declared inside the scope may end before the task does, so a task never borrows it. A value whose type is [copied implicitly](memory.md#plain-types-and-copies) is copied, and any other value is moved into the task, on its last use. A name that a `for` loop or a pattern gives to a part of a variable declared outside the scope is an exception: the task borrows that part. A list that the scope makes itself, such as the result of `xs.enumerate()`, is declared inside it, so its items have to be moved, with `for … in own …`.
3. A task started with `s.spawn` outlives the function that starts it, so rule 2 holds for every variable it uses, parameters included.
4. A task can't change its copy of a value that is copied implicitly, because nobody would see the change (`E0305`).
5. A `Task` or a `Spawner` is captured only by a task of the same scope, or of a scope inside it. A task of any other scope could use it after its scope has ended (`E0903`).
6. While a scope runs, a variable borrowed exclusively by a task isn't used by any other task of the scope or by the code of the scope itself. A variable mutated by one task and used by another task of the same scope is an error (`E0901`). A `spawn` in a loop starts several tasks. Tasks that each change another item of a `for mut` loop don't conflict.
7. While a scope runs, a variable borrowed by a task isn't mutated by anyone.

## `Send`

1. A value that crosses into another task (captured by a task, passed to a function started with `spawn`, sent through a channel, or returned through `join()`) has a type that is `Send`. Otherwise it is an error that names the type and, for a struct, the field responsible (`E0902`).
2. Every type is `Send` except `Rc<T>`, `Weak<T>`, `Cell<T>`, the [addresses](system-layer.md#addresses-and-tasks) of system code, and the types that contain one of them.
3. `Send` is determined by the compiler from the fields; it can't be implemented by hand (`E0609`). Only [system code](system-layer.md#addresses-and-tasks) can, for a type that contains addresses.
4. A type parameter is `Send` only with the bound `T: Send`.
5. A function type is `Send`. A closure that captured a value whose type isn't can therefore not be kept as a function value (`E0902`): it can't be stored in a field or a collection, returned, sent, or given to an `own` parameter or to a parameter whose type is a type parameter. It can be called, held by a local variable, and given to a default or `mut` parameter of a function type.
6. A default or `mut` parameter of a function type may have been given such a closure, so it can't be used in a task (`E0902`). With `own`, it can.
7. The type of a trait such as `Shape` used as a type doesn't say what is inside, so such a value isn't `Send`, unless the trait requires `Send`. `Error` is `Send`: only an error whose type is `Send` converts to it (`E0902`).

## Failure and cancellation

1. A task is *surely joined* when the block of its scope calls `join()` on it in a statement that isn't inside an `if`, a `match` arm, a loop or a closure, with no `return`, `break` or `continue` before it that leaves the scope. The errors of such a task go to that `join()` only.
2. The errors of any other task belong to its scope: a scope can fail with them, as if `try` were written before it. When such a task fails, or any task panics, the scope cancels its other tasks and its own block. The values that the failed task kept are destroyed before that, and nothing stops this.
3. A task started with a `Spawner` that the function received as a parameter handles its errors itself: the scope it belongs to is in another function, whose types don't show them. When it can fail, it is an error (`E0701`), unless the block of the function surely joins it.
4. When every task has ended, the scope re-raises the first failure: a panic continues unwinding, and an error propagates as with `try`, or goes to the `catch` written directly after the scope.
5. A cancelled task stops at its next *suspension point*: an input or output operation, `sleep`, a channel operation, `join`, acquiring a lock, or `check_cancel()`. It unwinds as after a panic: `defer` actions and `drop` run. Nothing cuts off a `defer` action or a `drop`, not even one that runs at the normal end of a block: a suspension point in it waits as usual, and the task stops at the first one after it. This also holds for the block of a scope that stops because a task failed. A scope opened inside such an action can still stop its own block. Giving a lock back is not a suspension point, so a cancelled task never keeps a lock. No `catch` and no `isolate` stops a cancellation, and it isn't a failure of the scope.
6. When a task is cancelled during an input or output operation, a read that waits for data ends at once, and the data that comes later isn't lost. Every other operation is finished first, because its effect can't be taken back. So a cancellation never cuts the data of one `write` in half. The task then stops at its next suspension point.
7. `task.cancel()` cancels one task. It uses up the handle, so a cancelled task can't be joined.
8. `catch` doesn't stop a panic. `isolate(f)` runs `f` and returns `err(TaskPanicked)` when it panics.

### Timeouts and races

1. `timeout(d) { block }` is a scope with a deadline. Its block is a body of its own, like that of a task, so `try` in it makes the expression fail. When `d` has elapsed, its tasks and its block are cancelled, and the expression fails with `TimedOut`. Its error set is `TimedOut` and the errors of the block. It needs the capability `Clock`, like `sleep` (`E1001`). The code of the block isn't in another task, so what it uses doesn't have to be `Send`.
2. A deadline nested in another can't end later than the outer one.
3. `race { spawn a; spawn b }` returns the first successful result and cancels the other tasks. Its block holds only `spawn` statements, all with the same result type. It fails only when every task fails, with the error of the first one that failed.

## Channels

1. `channel<T>(capacity: n)` returns a `(Sender<T>, Receiver<T>)` pair. With `capacity: 0`, a send waits for a receive.
2. `tx.send(x)` waits while the channel is full and fails with `Closed` when the receiver is gone.
3. `rx.recv()` returns `Option<T>`; it is `none` once the channel is closed and empty. `for x in rx` ends at the same point.
4. `Sender` implements `Copy`; `Receiver` doesn't. The channel closes when `tx.close()` is called or the last `Sender` is destroyed.
5. `select { pattern = op => expr, … }` waits for the first ready operation among its arms and runs only that one. An operation is `rx.recv()` or `tx.send(x)` (`E0904`). A send can fail, so it is marked like any failing call: `_ = try tx.send(x) => …` or `_ = tx.send(x) catch {} => …`. `after(d) => expr` is ready when `d` has elapsed, and needs the capability `Clock`, and `default => expr` when no other arm is. When several operations are ready, one of them is chosen at random. A `recv` is also ready when a task waits to hand over a value.
6. The channels, the values to send and the durations of a `select` are evaluated once, in order, before it waits. A value that isn't sent is destroyed.

## Parallel loops

1. `parallel for pattern in expr { body }` runs the iterations as concurrent tasks and ends when all have ended. It is a scope, and each iteration follows the rules of a task: `return` ends the iteration, `break` and `continue` can't leave it (`E0207`), an error cancels the others and leaves the loop, and what the body uses is `Send`.
2. In the body, values from outside the loop are read through shared borrows. The only writes allowed are to the element of the current iteration: `out[i]` where `i` is the loop index, or the variable of `for mut`. Any other mutation is an error (`E0901`). The loop index is the variable of a loop over a range of integers, or the first one of a loop over `xs.enumerate()`. A body that changes `out[i]` uses `out` in no other way.
3. `parallel(chunk: n, workers: n) for …` sets how many iterations a worker takes at a time, and how many workers there are. Neither changes the result.

## Shared state

1. A value is shared between tasks through `Arc<T>`. Mutation of shared values goes through `Mutex`, `RwLock`, `Atomic` or another type of [std/sync](https://github.com/tsootr/std-docs/blob/main/sync.md).
2. The locking types take a closure: the lock is held for the call only.
