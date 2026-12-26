# Glossary

**Attribute.** A note on the line above a declaration that gives the compiler or a derive extra information: `@repr(Int)`, or several at once in a block, `@{ status: 404, msg: "…" }`. See [05](https://github.com/tsootr/book/blob/main/05-structs-and-enums.md#attributes-and-derive) and [15](https://github.com/tsootr/book/blob/main/15-metaprogramming.md#attributes).

**Behavioural equivalence.** Two pieces of code are equivalent if nobody using them can tell them apart: the same inputs give the same results, errors and side effects. `tsootr equiv` and `expect_equivalent` search for inputs that show a difference. See [11](https://github.com/tsootr/book/blob/main/11-testing.md#checking-that-behaviour-did-not-change).

**Borrow.** Temporary access to a value without owning it: read-only (the default convention) or exclusive (`mut`). Borrows are second-class and last at most for a call or block.

**Bounds check.** The test, before reading `xs[i]`, that `i` is inside the list; a failed check panics. The compiler removes it in documented cases where it can prove the index is valid. See [18](https://github.com/tsootr/book/blob/main/18-writing-libraries.md#bounds-checks).

**Cancellation.** Cooperative stopping of a task. The task unwinds from its next suspension point; no `catch` stops it.

**Capability.** A trait marked `capability` that represents access to a side effect (clock, network, database…). Required with `with` and provided with `using`. See [12](https://github.com/tsootr/book/blob/main/12-capabilities.md).

**Colorless.** Describes a concurrency model in which functions that wait (for the network, a file, a timer) are declared and called exactly like any other function. No special keyword marks them, and any function can call any other.

**Constant time.** Code whose running time doesn't depend on secret values, so that measuring it reveals nothing. Required in cryptography. See [crypto](https://github.com/tsootr/std-docs/blob/main/crypto.md#constant-time-operations).

**Contract.** A named, pure, reusable predicate declared with `contract`, used in `requires`, `ensures` and `invariant` clauses, and callable as a `Bool` function. See [16](https://github.com/tsootr/book/blob/main/16-contracts.md).

**Convention.** How a parameter is passed: the default (read-only borrow), `mut` (exclusive mutable borrow) or `own` (ownership transfer).

**Copy-on-write (COW).** An implementation technique for `Str`, `List`, `Map`, `Set` and `Bytes`: copies share a buffer until one of them is mutated. It is invisible semantically.

**Decimal.** An exact base-10 number with no size limit, for money and SQL `numeric` values: `0.1 + 0.2` is exactly `0.3`. See [std/math](https://github.com/tsootr/std-docs/blob/main/math.md#decimal).

**Derive.** A compile-time function that generates a trait implementation for a type, requested with `@derive(...)`.

**Error set.** The error types listed in a function's `fails` clause. A failing call must be marked with `try` or `catch`. See [08](https://github.com/tsootr/book/blob/main/08-errors.md#failing-functions-fails).

**Escaping closure.** A closure that is stored or outlives the call it was passed to. It captures by copy or move, never by borrow.

**Exclusivity (law of).** While a value is borrowed `mut`, nothing else may access it. While it is borrowed read-only, nothing may mutate it. This law guarantees the absence of aliasing bugs and data races.

**Formatter (logging).** The part of a log sink that turns a log record into bytes: a line of readable text, a JSON object. Formatting is pure: it does no I/O. See [std/log](https://github.com/tsootr/std-docs/blob/main/log.md#formatters).

**GPU** (graphics processor). A processor with thousands of small cores that runs the same code on many pieces of data at once. See [19](https://github.com/tsootr/book/blob/main/19-gpu-programming.md).

**Kernel (GPU).** A function marked `@kernel` that runs on the GPU, once per thread. Not to be confused with an operating-system kernel. See [19](https://github.com/tsootr/book/blob/main/19-gpu-programming.md#kernels).

**Last use.** The final use of a variable on a control-flow path. A last use in an owning position moves the value instead of copying it.

**Matrix unit.** Hardware in a GPU that multiplies small blocks of matrices in one instruction (tensor cores, matrix cores, XMX, simdgroup matrices). Used through portable 16×16 tiles. See [19](https://github.com/tsootr/book/blob/main/19-gpu-programming.md#matrix-tiles).

**Monomorphisation.** Compiling a generic function once for each set of type arguments it is used with, so the generated code is as fast as hand-written code for that type. See [09](https://github.com/tsootr/book/blob/main/09-traits-and-generics.md#monomorphisation).

**Move.** A transfer of ownership. It is free at runtime, and the source becomes unusable.

**Mutable value semantics (MVS).** A memory model in which every variable holds an independent value, mutation is allowed, and aliasing of mutable state is impossible.

**NPU** (neural processing unit). A processor built for neural networks, such as Huawei's Ascend: its cores drive matrix and vector units on whole blocks of data instead of running thousands of threads. Programmed with tile kernels. See [19](https://github.com/tsootr/book/blob/main/19-gpu-programming.md#tile-kernels).

**Plain type.** A type copied implicitly by a bit copy, such as numbers, `Bool` and small `@derive(Plain)` structs. `Str`, `Bytes`, `Rc` and `Arc` are copied implicitly too, but they own memory, so they aren't plain.

**Preemption.** The runtime pausing a long-running task so that other tasks get a turn, without the task asking for it. See [13](https://github.com/tsootr/book/blob/main/13-concurrency.md).

**Processor (logging).** A step that every log record goes through before the sinks: it can add fields (such as the host name), change them, or drop the record. See [std/log](https://github.com/tsootr/std-docs/blob/main/log.md#processors).

**Projection.** An in-place borrow of part of a value: a field, an element or a `subscript` result.

**Quantization.** Storing numbers, usually model weights, in fewer bits (2 to 8) as small integers plus a scale per block, to save memory and speed up inference. See [gpu/ops](https://github.com/tsootr/std-docs/blob/main/gpu-ops.md#compressed-weights-qtensor).

**RAII** (Resource Acquisition Is Initialisation). Tying a resource (memory, file, socket, lock, transaction) to a value, so that the resource is released automatically when the value's owner goes away. See [06](https://github.com/tsootr/book/blob/main/06-memory.md#raii-and-drop).

**Record (logging).** One log entry as it travels through the logging pipeline: time, level, message, fields, current span and the place in the code that logged it. See [std/log](https://github.com/tsootr/std-docs/blob/main/log.md#record).

**Rounding mode.** The rule that decides which way a number goes when digits are dropped, especially for a tie such as 2.5: `HalfEven`, `HalfUp`, `Down`… See [std/math](https://github.com/tsootr/std-docs/blob/main/math.md#rounding-modes).

**Scope (concurrency).** A `scope { }` block that owns the tasks spawned in it. It waits for them, cancels them on failure and propagates their errors.

**Second-class.** A value that can be used but not stored, returned or captured by an escaping closure: borrows, iterators over borrowed data, `Task` and `Spawner` handles.

**Send.** An auto-trait for types whose values may move into another task. Everything is `Send` except single-task sharing types (`Rc`, `Weak`, `Cell`), what contains them, and traits used as types that don't require it.

**Shared memory (GPU).** A small, fast memory shared by the threads of one GPU group, used to exchange data between them. Not related to sharing values between tasks. See [19](https://github.com/tsootr/book/blob/main/19-gpu-programming.md#inside-a-kernel).

**SIMD** (single instruction, multiple data). Processor instructions that work on several numbers at once, used through the `Simd` type. See [std/simd](https://github.com/tsootr/std-docs/blob/main/simd.md).

**Sink (logging).** A destination for log records: a file, standard error, a remote service. Each sink has its own minimum level, an optional filter, and usually a formatter. See [std/log](https://github.com/tsootr/std-docs/blob/main/log.md#sinks).

**Subgroup (GPU).** The threads of a GPU group that execute each instruction together (32 on most GPUs). They can exchange values in one instruction. See [19](https://github.com/tsootr/book/blob/main/19-gpu-programming.md#how-a-gpu-runs-code).

**Suspension point.** An operation that may park the current task: waiting for a GPU, I/O, channel operations, `join`, `sleep`, lock acquisition, `check_cancel()`.

**System code.** Code that uses memory addresses or instructions of the processor directly, which the compiler can't check completely. It is marked with `@system`. See [the system layer](system-layer.md).

**Task.** A lightweight unit of concurrent execution, scheduled M:N onto OS threads.

**Thread (GPU).** One execution of a kernel. A launch runs thousands of them, organised in subgroups, groups and a grid. Not an operating-system thread. See [19](https://github.com/tsootr/book/blob/main/19-gpu-programming.md#how-a-gpu-runs-code).

**Tile kernel.** A kernel (`@tile_kernel`) written for one *program* that loads, computes and stores whole blocks (tiles) of tensors. It runs on GPUs and NPUs. See [19](https://github.com/tsootr/book/blob/main/19-gpu-programming.md#tile-kernels).

**Unwinding.** What a panic does: it leaves each active function in turn, running `defer` blocks and `Drop` along the way, up to the boundary of the task. See [08](https://github.com/tsootr/book/blob/main/08-errors.md#panics).

**Vtable.** A table of functions stored alongside a value whose type is a trait, such as `s: Shape`, used to pick the right method implementation at run time. See [09](https://github.com/tsootr/book/blob/main/09-traits-and-generics.md#traits-as-types).
