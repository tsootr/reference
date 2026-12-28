# Kernels

> **Not frozen.** Kernels don't belong to [the core](versions.md#the-core), and can change with every version.

The rules for GPU kernels: thread kernels (`@kernel`) and tile kernels (`@tile_kernel`). The book explains them in [19](https://github.com/tsootr/book/blob/main/19-gpu-programming.md). Devices, buffers and launches are documented in [std/gpu](https://github.com/tsootr/std-docs/blob/main/gpu.md), tensors and model operations in [std/gpu-ops](https://github.com/tsootr/std-docs/blob/main/gpu-ops.md).

## Thread kernels

1. A thread kernel is a function marked `@kernel`. It runs once per thread of the launch grid.
2. Its parameters are `Buffer<T>` or `ReadBuffer<T>` (read), `mut Buffer<T>` (read and write), values of `Plain` types (numbers, `Bool`, fixed-size arrays, `@derive(Plain)` structs), and `comptime` parameters.
3. It returns nothing; its results are written to `mut Buffer` parameters.
4. Its body, and every function it calls, follows the [kernel subset](#the-kernel-subset).
5. Calling a kernel from code outside kernels checks the arguments and returns a launch description; it doesn't run the kernel. `queue.launch(description, grid: …)` runs it.
6. Thread kernels run only on devices with `Feature.Threads`. Launching one elsewhere fails with `GpuError.Unsupported`.

## Tile kernels

1. A tile kernel is a function marked `@tile_kernel`. It runs once per program of the launch grid, on whole tiles.
2. Its parameters are `Tensor<T>` (read), `mut Tensor<T>` (written), values of `Plain` types, and `comptime` parameters.
3. Positions and shapes are fixed-size arrays of `Int`. A tensor has a fixed rank inside a kernel; the kernel is compiled for the ranks it is launched with.
4. The shape of a tile is known during compilation. An operation on tiles of incompatible shapes is an error that shows both shapes. A dimension of size 1 is repeated to match the other operand.
5. Its body follows the [kernel subset](#the-kernel-subset), and may use the `tile.*` operations and `Tile<T>` values ([19](https://github.com/tsootr/book/blob/main/19-gpu-programming.md#rules-and-operations)).
6. Tile kernels run on GPUs and on NPUs.

## The kernel subset

1. Allowed: local variables, `if`, `match`, loops, arithmetic, the methods of the number types, and calls to functions that follow these rules.
2. Not allowed: heap allocation (`List`, `Str`, `Map`, `Box`, …), capabilities, values of trait types (such as `s: Shape`), recursion, closures that escape the call, `fails`, `try` and `fail`. A call that breaks a rule is an error that names the rule.
3. `if comptime gpu.target().has(feature)` selects code for the target being compiled. There is no inline assembly.

## Uniform operations

1. `gpu.barrier()`, the `gpu.subgroup.*` and `gpu.group.*` operations and `Tile16` operations are reached by every thread of the group or subgroup together.
2. They are allowed only where every enclosing condition has the same value for every thread of the group: a condition that depends only on parameters, constants and `gpu.group_id()`. Otherwise it is an error that names the condition.

## Memory safety and failures

1. Indexing a buffer or a tensor element is bounds-checked, and integer overflow is detected, as on the CPU.
2. A thread that fails stops and records the failure; the other threads finish. The next operation that waits on the queue fails with `GpuError.KernelPanicked`, which names the kernel, the thread and the reason.
3. `tile.load` and `tile.store` are clipped to the tensor: elements outside it read as the `pad` value and are not written. They never fail.
4. The runtime orders the operations of a queue that use the same buffer: a download waits for the kernels that write the buffer, and a kernel waits for the uploads it reads. A buffer still used by queued work is freed after that work.

## Races

1. Two threads of one launch writing the same element, or one writing while another reads it, is a data race.
2. The compiler proves the absence of races for these writes:
   1. each thread writes only elements whose index is derived from its own `gpu.thread_id()` so that it differs between threads (`out[i]`, `out[i * stride + j]` with `j < stride`);
   2. writes through atomic operations and `tile.atomic_add`;
   3. shared memory written and read in phases separated by `gpu.barrier()`, each thread writing the slot of its own `gpu.local_id()`;
   4. in a tile kernel, stores whose position is computed from `tile.program_id` and the tile shape.
3. Any other write compiles with the warning `gpu-unproven-write`. `CpuGpu` checks such writes while the program runs and fails on a race or a missing barrier.
4. Unlike code on the CPU, where data races are impossible, races in GPU code the compiler can't analyse are found by tests rather than ruled out.
