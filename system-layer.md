# The system layer

> **Not frozen.** The functions of `std/sys` and the target `none-x64` don't belong to [the core](versions.md#the-core), and can change with every version. The marks of system code belong to it.

The standard library promises that everything a web service needs is written in Tsootr, with no C ([18](https://github.com/tsootr/book/blob/main/18-writing-libraries.md)). Most of the standard library is ordinary Tsootr: TLS, cryptography, compression, image codecs, JSON and the GPU operations are computation on bytes and numbers, and the tools of [chapter 18](https://github.com/tsootr/book/blob/main/18-writing-libraries.md) are enough for them.

A small part of the standard library and the runtime has to do something else. It has to talk to the operating system and to device drivers. Those interfaces are defined in terms of memory addresses, fixed memory layouts and the calling convention of C:

- the allocator asks the kernel for memory pages;
- the scheduler switches between task stacks by saving and restoring processor registers ([runtime](runtime.md#scheduler));
- the I/O reactor submits requests to the kernel and reads completions from memory the kernel writes ([runtime](runtime.md#io));
- `std/gpu` loads the GPU driver of the machine (CUDA, HIP, Metal, Vulkan, the Ascend runtime) and calls its functions ([std/gpu](https://github.com/tsootr/std-docs/blob/main/gpu.md#implementations));
- `std/tls` reads the operating system's root certificates, and `@multiversion` asks the processor which instructions it has.

Ordinary Tsootr deliberately can't express any of this: it has no addresses, no system calls and no way to call a function of a shared library. The **system layer** is a restricted part of the language that can. It is available only inside the standard library, the runtime and [packages that ask for it](#system-code-in-packages), and it is written in Tsootr syntax and compiled by the Tsootr compiler. **No C or assembly source is involved anywhere.** Application code sees nothing of it. A package that asks for it [can use it as well](#system-code-in-packages).

## Where system code is allowed

The standard library, the runtime and packages with a [permission](#permission) may use the features of this chapter, in code with the right [marks](#marks). Everywhere else, the compiler refuses `@system`:

```
error[E1901]: only a package with `[system] code = true` can contain system code
```

`std/sys` is refused in the same way, and only the standard library can import `std/runtime`.

Two rules keep the system layer from leaking into ordinary code:

- **System types never cross the boundary.** `sys.Ptr<T>`, `sys.Library` and every other type of this chapter can appear in a public signature only if the function is `@system` (`E1902`). Ordinary code can't call such a function, so it never holds an address.
- **Every system function states its contract.** A `Safety:` paragraph in its documentation says what the caller has to make sure of ("`file` is open, and nobody uses it afterwards"). A missing one is an error (`E1905`).

`tsootr audit --system --std` lists the system code of the standard library with its `Safety:` texts, for review.

## System code in packages

A package can contain system code when it asks for it, for programs such as drivers and kernels. Some of the functions of `sys` below don't exist yet.

Such a package will be able to do what C can: read and write any address, calculate addresses, take and return memory by hand, see bytes as another type, choose exact layouts, and use the instructions of the processor. The dangerous lines are marked, and everything around them stays ordinary Tsootr.

### Permission

1. A package may contain system code, and import `std/sys`, when its `tsootr.toml` says so. Otherwise it is an error whose help shows the lines to add (`E1901`).

   ```toml
   [system]
   code = true                              # this package contains system code
   allow = ["github.com/acme/virtio"]       # and these dependencies may, too
   ```

2. The package that is built names in `allow` every package with system code that it depends on, also through other packages. One that isn't named is an error (`E1901`), and so is a name that none of them has (`E1204`). What a dependency needs only for its own tests doesn't count.
3. There is no argument of `tsootr build` for this. The same code gives the same result for everyone who builds it.
4. A single `.tsr` file has no `tsootr.toml`, so it can't contain system code.

### Marks

1. `@system { … }` is a block in which system code is allowed. It has a value, like every block. Closures written in it belong to it, and functions declared in it don't. Whoever writes the block has checked that nothing the program does can make it go wrong.
2. `@system` on a function says that the *caller* has to make sure of something. Such a function can be called, or used as a value, only in a `@system` block (`E1901`). A method of an `impl` can have the mark only if the trait declares it (`E0605`), and `main` can't have it.
3. The body of a `@system` function is ordinary code. It uses `@system` blocks as well, so the dangerous lines stay visible.
4. The functions of `sys` that need something from their caller are `@system` functions, and so are the methods that read or write at an address. The others, such as `size_of`, are ordinary functions of a module that only system code can import.
5. A comment that begins with `Safety:` stands before each block and in the documentation of each function. Before a block it says why the block is right. For a function it says what the caller has to make sure of. A missing one is an error (`E1905`).
6. An address can appear in the signature of a `pub` function only if the function is `@system` (`E1902`).

```tsootr fragment
/// Writes a byte to the serial port. Every byte is allowed, so every caller is.
fn send(b: Byte) -> () {
    // Safety: 0x3F8 is the first serial port of this machine.
    @system { sys.port_write<UInt8>(0x3F8, b) }
}

/// Safety: `page` came from `take_page`, and nothing uses it any more.
@system
fn give_back(page: sys.PtrMut<Page>) -> () {
    // Safety: the caller answers for `page`, so it can join the free ones.
    @system { page.cast<FreePage>().write(FreePage { next: first_free() }); }
}
```

### Addresses and tasks

An address doesn't say who may use the memory behind it. So a value that contains one stays in its task, until somebody who has checked the type says otherwise.

1. `sys.Ptr<T>` and `sys.PtrMut<T>` aren't [`Send`](concurrency.md#send), and neither is a type that contains one. Such a value can't cross into another task (`E0902`).
2. `@system impl Send for Type {}` says that a type is `Send` although it contains addresses. It is allowed in a package with system code, in the module that declares the type. Without `@system`, it stays an error (`E0609`).
3. Whoever writes it promises two things: a value can be used and destroyed by another task than the one that made it, and several tasks can read it at the same time. A comment that begins with `Safety:` stands before it and says why both are true. A missing one is an error (`E1905`).
4. The promise is only about the addresses. Every other field still has to be `Send`, and so does the type that an address points to. For a type parameter this needs a bound, as in `@system impl<T: Send> Send for Shared<T> {}`. A missing one is an error (`E0609`). The `impl` is for every type with that name, so it has no other bound than `Send` and those of the type itself.
5. An address that was turned into a number with `addr()` is a number, and numbers are `Send`. A type that keeps an address keeps it as a `Ptr` or `PtrMut`, so that these rules see it.

```tsootr fragment
/// Pages of memory that one task fills and another one reads.
pub struct Pages { first: sys.PtrMut<Byte>, count: Int }

// Safety: a `Pages` is the only owner of its memory, which any thread can
// give back. Only methods with `mut self` write to it.
@system
impl Send for Pages {}
```

### Running it

The interpreter has no addresses. `tsootr run` and `tsootr test` compile a program or a test that uses `std/sys`, as they do for one that [calls C](interop.md).

### What stays checked

System code adds abilities and switches no check off. Types, the ownership of ordinary values, bounds of lists and arrays, and overflow are checked in a `@system` block as everywhere else.

### What system code has to leave true

Ordinary code relies on these rules, and the compiler can't check them for system code. When a `@system` block ends, also by a panic, all of them hold:

1. Every value is valid for its type: a `Bool` is 0 or 1, a `Str` is UTF-8, an enum has one of its variants.
2. Every value has one owner, and is destroyed at most once.
3. While a value is being changed, nothing else reads or changes it.
4. Memory is returned once, with the size it was taken with, and isn't used afterwards.
5. An address from `with_ptr` isn't kept after the call.
6. Several threads or processors use the same memory only through atomics, or while one of them holds a lock.
7. A task or thread continues only after its registers are saved completely. A lock that protects it is held until then.
8. Code that an interrupt enters doesn't allocate, and doesn't wait for a lock that the interrupted code may hold.

When a block relies on a field, such as a length that belongs to an address, that field is private: its module is then all that has to be reviewed.

### Tools

- `tsootr audit --system` lists every mark with its `Safety:` text, for the package and its dependencies, and the share of system code in each ([its rules](cli.md#tsootr-audit---system)).
- `tsootr test` turns `--sys-check` on for a package with system code ([below](#testing-system-code)).
- The errors for a missing mark or permission offer the correction.

## What system code adds

All of it lives in the compiler-provided module `sys`, which only system code can import.

### Addresses

| Item | Description |
|---|---|
| `sys.Ptr<T>`, `sys.PtrMut<T>` | the address of a `T`, for reading, or for reading and writing. A plain value. `Ptr.null()`, `fn is_null(self) -> Bool`, `fn addr(self) -> UInt` |
| `fn read(self) -> T`, `fn write(self, x: T) -> ()` | reads or writes the value at the address. Not bounds-checked: correctness rests on the `Safety:` contract |
| `fn offset(self, n: Int) -> Ptr<T>` | the address `n` elements further. The only arithmetic on addresses |
| `fn cast<U>(self) -> Ptr<U>` | the same address seen as another type |
| `sys.with_ptr(mut x: T, f: fn(PtrMut<T>) -> R) -> R` | the address of a local value, valid only during `f`, like a borrow ([06](https://github.com/tsootr/book/blob/main/06-memory.md#parameter-conventions)) |
| `sys.lend_at(at: PtrMut<T>, f: fn(mut T) -> R) -> R` | the other way round: lends the value at an address to `f`, where it is ([memory access](#memory-access)) |
| `sys.with_bytes_ptr(b: Bytes, f: fn(Ptr<Byte>, Int) -> R) -> R` | the address and length of a byte buffer, valid only during `f`; also for `mut BytesBuilder` with `PtrMut` |
| `sys.view_bytes(p: Ptr<Byte>, len: Int, f: fn(Bytes) -> R) -> R` | memory owned by something else (a kernel ring, a mapped file) seen as `Bytes` during `f`, without copying |

An address obtained from `with_ptr` is valid only while `f` runs, so the borrow rules of [chapter 6](https://github.com/tsootr/book/blob/main/06-memory.md) still decide how long memory lives. Addresses that come from outside (memory pages, a driver's mapped buffer) are owned by a `@system` struct whose `drop` releases them ([06](https://github.com/tsootr/book/blob/main/06-memory.md#raii-and-drop)).

### Values as bytes

The types that the compiler implements, such as `Str`, have no fields that code can name. The runtime reads and builds them as structs of the same size:

| Item | Description |
|---|---|
| `fn bits_of<T, U>(x: T) -> U` | the bytes of `x`, seen as a `U` of the same size. `x` stays what it is |
| `fn set_bits<T, U>(mut x: T, own bits: U) -> ()` | puts bytes into `x`, whose old value isn't destroyed |
| `fn forget<T>(own x: T) -> ()` | ends the life of `x` without destroying it, because what it owns has another owner now |
| `fn destroys<T>() -> Bool` | whether anything happens when a `T` is destroyed |
| `fn scalar_less<T>(a: T, b: T) -> Bool`, `fn scalar_next<T>(x: T, up: Bool) -> T` | compare and count for any integer type and `Char`, for ranges |
| `fn copy_bytes(to: UInt, from: UInt, n: Int) -> ()` | copies `n` bytes |
| `fn static_of<T>() -> UInt` | the address of memory that exists once in the process, with room for one `T`. It starts with zeros |

A function that is both `@builtin` and `@system` has a body for compiled programs. The interpreter, which has no addresses, runs its own code for it. A test runs the same programs in both ways, so the two agree.

### Memory layout

System code exchanges structs with the kernel and with devices, so their layout must be exact. [`@repr(C)` and `@repr(packed)`](types.md#layout) fix it. System code can do more:

1. `@repr(C, overlay)` places every field at the start, like a `union` in C, for memory that is seen in several ways. The size is that of the largest field, rounded up to a multiple of the largest alignment. The fields have names, and types that `@repr(C)` allows and that have no `drop` (`E1301`), because nothing says which field was written. For the same reason, the struct has no `invariant` (`E1301`). The attribute is allowed only in a package with system code (`E1901`).
2. A value of such a struct is written with exactly one field (`E0210`): `Word { whole: 5 }`. The bytes that this field doesn't have are 0. Assigning to a field, or to a part of it, changes only its own bytes. The fields count as one place, so a call can't get two of them to change (`E0311`).
3. Reading a field of it is allowed only in a `@system` block (`E1901`), also by a pattern, because the bytes may be no value of the field's type. `Plain` and `Copy` are the only traits that it can derive (`E1301`), because the others would read every field.
4. `sys.size_of<T>()` and `sys.align_of<T>()` give the size and the alignment of a type, in bytes. For a type with a fixed layout they are constants: they can be a length, as in `[Byte; sys.size_of<Header>()]`, and stand in a `comptime assert`. The layout of every other type is known only when the program is compiled, so a constant that needs it is an error (`E1302`).
5. `sys.offset_of<T>("field")` gives the byte at which a field starts. It is a constant too. `T` is a struct with one of these attributes (`E0201`). The name is written in the call as a text without `{…}` (`E0410`), and the struct has a field with it (`E0204`).
6. `read` and `write` of an address work at every byte, so they can be used for a field of a packed struct. Atomic operations need an address that is a multiple of the size.
7. There are no fields of single bits. Their order depends on the compiler of C, so a number and `<<`, `&` and `|` say more clearly which bits are meant.
8. `sys.static_of<T>(align: 4096)` gives memory whose address is a multiple of `align`, a power of two up to 4096 (`E1302`), for a table that the processor reads. Without `align`, it is that of `T`. When several calls for the same `T` ask for different ones, the largest counts.

```tsootr fragment
/// A register of a device: one number, or its four bytes.
@repr(C, overlay)
@derive(Plain)
struct Register { whole: UInt32, bytes: [Byte; 4] }

/// The byte `i` of a register.
fn byte_of(r: Register, i: Int) -> Byte {
    // Safety: any bytes are right for an array of bytes.
    val all = @system { r.bytes };
    all[i]
}
```

### Memory access

A processor and a compiler may change the order of reads and writes, as long as one thread doesn't notice. Devices and other threads do notice, so system code can say which order it needs.

1. `sys.allocate(size)` gives the address of new memory with `size` bytes, aligned to 16, and `sys.free(p, size)` gives it back. The bytes have no known value at the start. `size` is greater than 0; otherwise `allocate` panics. `sys.with_ptr(x, f)` calls `f` with the address of `x`, which is valid until `f` ends.
2. `p.volatile_read()` and `p.volatile_write(x)` are for the registers of a device. Each call is exactly one access of the size of `T`: the compiler never removes it, repeats it, splits it, or joins it with another one, and all volatile accesses of a thread happen in the order in which they are written. `T` is `Plain` (`E0604`), has a [fixed layout](#memory-layout), and has 1, 2, 4 or 8 bytes (`E1302`). The address is a multiple of the size.
3. A volatile access says nothing to other threads. Threads use atomics.
4. An atomic operation takes a `sys.Order` as its last argument, which is known during compilation. Without it, the order is `.Sequential`.

   | Order | Meaning |
   |---|---|
   | `.Relaxed` | the operation is one step, and says nothing about other memory. For counters |
   | `.Acquire` | what comes later in this thread stays after this read. For taking a lock |
   | `.Release` | what comes earlier in this thread stays before this write. For giving a lock back |
   | `.AcquireRelease` | both, for an operation that reads and writes |
   | `.Sequential` | both, and all threads see all `.Sequential` operations in the same order |

   A thread that reads with `.Acquire` what another one wrote with `.Release` also sees everything that the other one wrote before.
5. `atomic_load` can't have `.Release` or `.AcquireRelease`, and `atomic_store` can't have `.Acquire` or `.AcquireRelease` (`E1302`). When `atomic_compare_swap` finds another value, it only reads, and the writing part of its order has no effect.
6. `sys.fence(order)` orders the reads and writes around it, volatile ones too, without an access of its own. It can't have `.Relaxed` (`E1302`). `sys.compiler_fence(order)` does the same only for the compiler. It is enough between a thread and an interrupt or a signal on the same processor.
7. `Atomic<T>` of [std/sync](https://github.com/tsootr/std-docs/blob/main/sync.md) has no orders. It is always `.Sequential`.
8. `sys.lend_at(at, f)` lends the value at the address `at` to `f`, and gives the result or the error of `f`. The value isn't moved or copied: `f` works on the memory itself, and can't keep or destroy the value, like that of every `mut` parameter. It stays there with its changes, also when `f` fails or panics. It is a `@system` function. Its caller promises that a valid `T` is at `at`, and that nothing else uses this memory until `f` ends.

```tsootr fragment
/// Adds a task to the queue that every part of the kernel uses.
fn add(task: Int) -> () {
    val at = sys.PtrMut<Queue>.at(queue_place());
    // Safety: `start` put a queue there, and the lock is held until the end.
    @system {
        take_lock();
        defer give_lock_back();
        sys.lend_at(at, fn(mut queue) { queue.tasks.push(task); });
    }
}
```

```tsootr fragment
/// The registers of a network card.
@repr(C)
struct Registers { status: UInt32, tail: UInt32 }

/// Tells the card that there are packets up to `tail`.
///
/// Safety: `card` is the address of its registers.
@system
fn announce(card: sys.PtrMut<Registers>, tail: UInt32) -> () {
    val at = card.addr() + UInt(sys.offset_of<Registers>("tail"));
    // Safety: the caller answers for `card`. The packets were written before
    // the fence, so the card finds them.
    @system {
        sys.fence(.Release);
        sys.PtrMut<UInt32>.at(at).volatile_write(tail);
    }
}
```

### Calling functions of the operating system and of drivers

`@extern(c, "name")` declares a function of a shared library, as a package that [calls C](interop.md) does, but in system code the signature may use `sys.Ptr`, `@repr(C)` structs by value or by address, and callbacks.

Libraries are loaded **when the program starts or on first use**, never at build time, so building needs no vendor toolkit and a program starts on a machine without the library:

```tsootr fragment
@system
struct CudaDriver {
    lib: sys.Library,
    init: extern fn(UInt32) -> Int32,
    mem_alloc: extern fn(sys.PtrMut<UInt64>, UInt) -> Int32,
    // …
}

/// Safety: the function types match the CUDA driver API, version 12.
@system
fn load_cuda() -> Option<CudaDriver> {
    val lib = sys.Library.open(["libcuda.so.1", "nvcuda.dll"]) ?? return none;
    some(CudaDriver {
        init: lib.symbol<extern fn(UInt32) -> Int32>("cuInit") ?? return none,
        mem_alloc: lib.symbol<extern fn(sys.PtrMut<UInt64>, UInt) -> Int32>("cuMemAlloc_v2") ?? return none,
        lib,
    })
}
```

| Item | Description |
|---|---|
| `sys.Library.open(names: List<Str>) -> Option<Library>` | the first of `names` that the system can load; `none` if none can. Closed when dropped |
| `fn symbol<F>(self, name: Str) -> Option<F>` | a function of the library, as an `extern fn` value of type `F`; `none` if the library lacks it, so optional driver features are tested, not assumed |
| `extern fn(…) -> R` | the type of a function with the C calling convention. Callable only in system code |
| `@extern_callback(c)` | on a `@system` function: it can be passed to C as an `extern fn` value. It runs on the thread that calls it, must not park the task, and a panic inside it aborts the process |
| `@blocking` | as in [calling C](interop.md#calls): calls run on the blocking pool so they never stall a worker ([runtime](runtime.md#scheduler)) |

Calls into a library always run on a full-size thread stack, never on a small task stack: the compiler switches to the worker's own stack around each call, so a driver that uses a lot of stack can't overflow a task.

### Processor and kernel built-ins

These are compiled straight to the instructions they name. They are the only places where the compiler, rather than Tsootr code, provides the behaviour:

| Built-in | Description |
|---|---|
| `sys.syscall(n: Int, args: [UInt; K]) -> Int` | a system call, on the targets where the kernel's system call numbers are stable (Linux) |
| `sys.Context`, `sys.context_switch(mut from: Context, to: Context) -> ()` | saves the callee-saved registers and the stack pointer of the current task, and resumes another. The scheduler's task switch ([runtime](runtime.md#scheduler)) |
| `sys.new_context(stack: sys.PtrMut<Byte>, size: Int, entry: extern fn(UInt) -> Never, arg: UInt) -> Context` | a context that starts `entry` on a fresh stack |
| `sys.atomic_load`, `atomic_store`, `atomic_swap`, `atomic_compare_swap`, `atomic_add` | on an address. All threads see these steps in the same order, unless the call asks for a [weaker one](#memory-access). `std/sync` ([sync](https://github.com/tsootr/std-docs/blob/main/sync.md)) is built on them |
| `volatile_read`, `volatile_write` of an address, `sys.fence`, `sys.compiler_fence` | [memory that a device uses](#memory-access), and the order of accesses |
| `sys.cpu_features() -> CpuFeatures` | the instruction sets of the running processor; used to bind `@multiversion` functions at startup ([simd](https://github.com/tsootr/std-docs/blob/main/simd.md#processor-levels-and-multiversion)) |
| `sys.local_of<T>() -> UInt` | the address of the one `T` of the running thread, such as its part of the scheduler. All bytes are 0 at the start |
| `sys.entry_args() -> (Int, sys.Ptr<sys.Ptr<Byte>>, sys.Ptr<sys.Ptr<Byte>>)` | the argument and environment vectors the operating system gave the process |
| `sys.signal_return` | the return path a signal handler needs on Linux, so the runtime's handlers are ordinary `@extern_callback` functions |
| `sys.port_read`, `sys.read_control`, `sys.interrupts_off` and others | [instructions for programs without an operating system](#instructions-of-the-processor) |
| `sys.square_root(x: Float) -> Float` | the instruction for the square root |
| `sys.stack_limit() -> UInt` | the address of the number that every function compares the stack pointer with, and of [two others](#the-image) on `none-x64` ([LIR](https://github.com/tsootr/bootstrap/blob/main/docs/internals/specs/lir.md#the-stack-check)) |
| `sys.start_thread(flags: UInt, stack: UInt, locals: UInt) -> Int` | starts a thread with the system call `clone`, on the stack that ends with the frame at `stack`. `locals` is the address of the memory for `local_of` |
| `sys.switch_stack(from: UInt, to: UInt) -> ()` | writes the state of the current stack to `from`, and goes on with the one at `to` ([LIR](https://github.com/tsootr/bootstrap/blob/main/docs/internals/specs/lir.md#tasks)) |
| `sys.this_frame() -> UInt`, `sys.call_table() -> UInt` | the address of the frame of the running function, and of the table of calls that the compiler writes ([LIR](https://github.com/tsootr/bootstrap/blob/main/docs/internals/specs/lir.md#panics)), for panics ([runtime](runtime.md#panics)) |
| `sys.land_at(frame: UInt, to: UInt) -> Never` | leaves the function, and goes on in a cleanup block of another active function |
| `sys.catching<T, E>(f: fn() -> T fails E) -> Option<Result<T, E>>` | calls `f`; `none` when it panicked. `isolate` is built on it |

The compiler emits the process entry point itself and calls the runtime's start function, which is system Tsootr.

## Per platform

| Platform | How the standard library reaches the kernel |
|---|---|
| Linux | system calls directly with `sys.syscall`: no C library is linked, and binaries are static |
| macOS | through `libSystem`, the operating system's own library, with `@extern(c)`: on macOS that library is the only stable interface to the kernel |
| Windows | through `kernel32`, `ntdll`, `ws2_32` and `crypt32`, with `@extern(c)` |
| `wasm32-wasi` | through the WASI functions the host provides, declared with `@extern(wasm, "module", "name")` |
| `none-x64` | there is none: [the program does it itself](#programs-without-an-operating-system) |
| `wasm32-web` (open) | through functions provided by a small JavaScript file that the compiler generates with the program; needed by the `webgpu` backend ([19](https://github.com/tsootr/book/blob/main/19-gpu-programming.md#targets)) |

On macOS and Windows the standard library calls libraries written in C, but those libraries are part of the operating system: nothing written in C ships with the program.

GPU drivers are reached the same way:

| Backend | Library loaded at run time |
|---|---|
| CUDA | the NVIDIA driver (`libcuda`, `nvcuda.dll`): PTX is loaded with its module functions |
| HIP | the AMD runtime (`libamdhip64`) |
| Metal | the Objective-C runtime (`libobjc`) and the Metal framework. Metal's API is called through the Objective-C runtime's C functions, and completion handlers are built as `@repr(C)` structs with an `@extern_callback` function |
| Vulkan | the Vulkan loader (`libvulkan`, `vulkan-1.dll`) |
| Ascend | the runtime of the CANN software (`libascendcl`) |
| WebGPU | the browser, through `wasm32-web` |
| `CpuGpu` | none: ordinary Tsootr |

GPU completion is wired into the I/O reactor ([runtime](runtime.md#scheduler)) with each driver's event or fence objects, so waiting for the GPU parks a task like waiting for a socket.

## Programs without an operating system

A kernel, a boot loader or the program of a small device runs where no operating system is. The target `none-x64` builds such a program: `tsootr build --target none-x64`. It is ordinary Tsootr, checked in the same way, but nothing answers a system call, gives memory or shows a panic. The program does that itself.

```tsootr fragment
import std/sys;

/// Starts here. `sys.start_value()` is what the loader left for the program.
fn main() -> Never {
    val memory = Memory.found_by(sys.start_value());
    …
}

/// Safety: only the runtime calls it.
@system
@supplies(pages)
fn more_pages(size: Int) -> Option<sys.PtrMut<Byte>> { … }

@supplies(panic)
fn show_panic(report: sys.PanicReport) -> Never {
    report.lines(fn(line) { serial_line(line); });
    halt()
}
```

### The image

1. A binary for `none-x64` is an ELF file without a table of libraries: `target/none-x64/debug/<name>`. The package needs `code = true` ([permission](#permission)). A package that names only this target in `[build] targets` is built for it without `--target`.
2. `[image]` in `tsootr.toml` says where the program is in memory. A wrong value is an error (`E1204`).

   | Field | Value | Default |
   |---|---|---|
   | `address` | the address at which the program runs, as a text: `"0x100000"`. A multiple of 4096. The whole program is below 2 GiB, or in the highest 2 GiB | `"0x100000"` |
   | `load_address` | where the loader puts it, when that is another address: a kernel often runs at the top of the address space and is loaded at the bottom | `address` |
   | `stack` | the size of the first stack in bytes, a multiple of 4096 and at least 16384 | `65536` |

3. The program starts with `main`, which takes nothing, returns `Never` and has no `fails` clause (`E0125`). `sys.start_value()` gives the number that the loader passed, as the first argument of a C function is passed. On other targets, calling it is an error (`E1906`).
4. Before `main`, the program goes to its own stack. It expects from the loader: the processor is in 64-bit mode, the image is at its address, the memory that the file doesn't fill is 0, interrupts are off, and the instructions of SSE2 work.
5. The program never uses memory below the stack pointer, so an interrupt can use the same stack. A stack that is used up is noticed as on other targets. The runtime needs 8192 bytes below the limit.
6. Three `UInt` that begin at `sys.stack_limit()` belong to the running stack: the limit, how far above it the runtime destroys nested values in another way that needs less stack (half of the room is right), and how many `drop`s and `defer` actions run on the stack. A program with several stacks saves all three when it leaves one, and writes them when it comes back. A new stack starts with 0 as the third. Interrupts are off meanwhile.
7. One processor runs the program. `sys.local_of` gives memory that exists once, like `sys.static_of`.

### What the target has

1. Everything that is only computation works: numbers, texts, collections, closures, traits, contracts, `defer` and `isolate`. Some of it needs [memory](#memory).
2. These need a system, and using them is an error that names the place (`E1906`): tasks (`scope`, `spawn`, `select`, `parallel for`), what waits (channels, `Mutex`, `sleep`, `timeout`), `sys.syscall`, and C functions.
3. `main` holds no capability, because no system provides one, and can't name one in a `with` clause (`E1001`). A function that needs one is called inside a `using` with an implementation of the program, such as a `Stdio` that writes to the serial port. Without it, the call is an error (`E1001`).
4. Only code that the program can reach counts. A package can contain functions for both kinds of targets, and `std` is the same for all.
5. `tsootr test` builds the tests of the package for this computer, where they can use everything. `tsootr run` refuses a package whose only target is `none-x64`, and shows how to build it.

### Memory

1. The runtime asks a function of the program for memory: the one with `@supplies(pages)`. It takes a size in bytes, a multiple of 4096, and returns the address of so much memory, or `none`. The address is a multiple of 4096, the memory is used by nobody else, and the program doesn't take it back. The function is a `@system` function, because it promises this.
2. A program without such a function can't allocate. Code that would allocate is an error (`E1906`), which shows the calls that lead there. What doesn't allocate can be used: numbers, structs, arrays, `Option`, iteration, closures that are only lent, and constant texts. A contract is checked as well, but its report shows no values, because their text needs memory. `isolate` and `using` allocate.
3. The supplying function can't allocate itself, also not through other functions (`E1907`).
4. The runtime divides the memory into blocks and uses them again. When the function returns `none`, the program ends as with any fatal error ([below](#the-end-of-a-program)): running out of memory is no panic.

### The end of a program

1. The program has one function with `@supplies(panic)`. It takes a `sys.PanicReport` and returns `Never`. A missing one is an error (`E1907`).
2. The runtime calls it when a panic reaches the end of `main`, after every `defer` and `drop` has run. It also calls it at once for a fatal error: a second panic, a stack that is used up, or no memory.
3. `report.lines(f)` calls `f` with each line of the text that other programs write to standard error: the message, then the calls. `report.is_fatal()` says whether the program ended at once.
4. A report never allocates, and neither can the function that shows it (`E1907`). The numbers in the message of a panic of the language, such as `index 5 is out of bounds for length 3`, are written into memory that is kept for them, and so are the messages of `assert`, `todo` and `unreachable`, up to 1024 bytes each. A line longer than 256 bytes is cut.
5. After a fatal error, the function runs on a small stack of its own, 16 KB, because the first one may be used up. When it panics itself, the processor stops: interrupts are turned off, and it halts for ever.
6. At most eight panics can wait for each other, each caught by an `isolate` in a `drop` that runs because of the one before. One more is a fatal error.

### Instructions of the processor

Some things only an instruction can do, such as talking to a port or changing the table of pages. `std/sys` has a function for each. Each call becomes the instructions in the table, with the moves of their operands.

| Function | Instruction |
|---|---|
| `@system fn port_read<T>(port: UInt16) -> T`, `@system fn port_write<T>(port: UInt16, x: T) -> ()` | `in` and `out`. `T` is `UInt8`, `UInt16` or `UInt32` |
| `@system fn read_control(comptime n: Int) -> UInt`, `@system fn write_control(comptime n: Int, x: UInt) -> ()` | `mov` from and to a control register. `n` is 0, 2, 3, 4 or 8 for reading, and 0, 3, 4 or 8 for writing |
| `@system fn read_msr(n: UInt32) -> UInt`, `@system fn write_msr(n: UInt32, x: UInt) -> ()` | `rdmsr` and `wrmsr`: the registers that belong to a model of the processor |
| `fn cpuid(leaf: UInt32, part: UInt32 = 0) -> CpuId` | `cpuid`. The result has the fields `a`, `b`, `c` and `d` |
| `@system fn load_gdt(table: Ptr<UInt>, size: Int) -> ()`, `@system fn load_idt(table: Ptr<UInt>, size: Int) -> ()` | `lgdt` and `lidt`: the tables of segments and of interrupts, with their size in bytes |
| `@system fn load_segments(code: UInt16, data: UInt16) -> ()` | puts `code` into `cs`, and `data` into `ds`, `es` and `ss`. After `load_gdt`, they keep their old values until this call |
| `@system fn load_task(segment: UInt16) -> ()` | `ltr`: the segment that names the stacks for interrupts |
| `fn forget_page(at: UInt) -> ()` | `invlpg`: the processor looks up the page at this address again |
| `fn interrupts_off() -> Bool` | `cli`. The result says whether interrupts were on before |
| `@system fn interrupts_on() -> ()` | `sti` |
| `@system fn wait_for_interrupt() -> ()` | `sti` and `hlt`: turns interrupts on, and stops the processor until one came |
| `fn halt() -> Never` | `cli` and `hlt`, for ever |

1. These functions exist for `none-x64`. In a program for another target, only `cpuid` can be used, because the system forbids the others (`E1906`). Only code that the program reaches counts, so a package can test the rest of its code on this computer.
2. The number of a control register is known during compilation. One that the table doesn't name is an error (`E1302`). So is another type for a port (`E0604`).
3. The compiler never removes such a call, repeats it, or moves it past another one or past a volatile access. `cpuid` is the only exception: a call whose result isn't used can be removed.
4. `interrupts_off`, `interrupts_on`, `wait_for_interrupt`, `load_segments` and `write_control` are also a `sys.compiler_fence(.Sequential)`: what is written before them is in memory when they happen.
5. No interrupt can come between the two instructions of `wait_for_interrupt`. A program that looks for work with interrupts off, finds none and then waits, therefore misses no interrupt. Interrupts stay on afterwards.
6. `interrupts_on` is a `@system` function and `interrupts_off` isn't: turning them on lets other code run, which may use what the caller is changing.

```tsootr fragment
/// Calls `f` while no interrupt can come.
fn without_interrupts<R>(f: fn() -> R) -> R {
    val were_on = sys.interrupts_off();
    defer {
        // Safety: they were on before, so whoever called this expects them.
        if were_on { @system { sys.interrupts_on(); } }
    }
    f()
}
```

### Interrupts

An interrupt makes the processor leave the running code at any instruction and enter a function of the program. `@interrupt` marks such a function. The program writes the address of its entry into the table of interrupts.

```tsootr fragment
@interrupt
fn on_timer(at: sys.Interrupted) -> () {
    // Safety: the memory exists once, and every access to it is atomic.
    @system { _ = sys.atomic_add<UInt>(sys.static_of<Ticks>(), 1); }
    end_of_interrupt();
}

@interrupt
fn on_page_fault(at: sys.Interrupted, code: UInt) -> () {
    // Safety: register 2 has the address of the last page fault.
    val address = @system { sys.read_control(2) };
    serial_number(address);
    panic("page fault")
}

fn fill(mut table: InterruptTable) -> () {
    table.set(14, sys.interrupt_entry(on_page_fault));
    table.set(32, sys.interrupt_entry(on_timer));
}
```

1. A function with `@interrupt` takes a `sys.Interrupted`, and a `UInt` as well when the processor gives an error code for this interrupt. It returns `()` or `Never`. It is a function of a module without type parameters, `with` and `fails` (`E1908`), in a package with system code (`E1901`).
2. `sys.interrupt_entry(f)` gives the address of the entry of `f`, the name of such a function (`E1908`). On other targets it is an error (`E1906`). Whether an interrupt has an error code is up to the processor, so a function in the wrong place of the table is a mistake that the compiler can't find. The system code that loads the table answers for it.
3. The entry saves every register that compiled code uses, those for floats included, and gives them back at the end. The interrupted code doesn't notice anything. Larger registers, such as those of AVX, aren't used by compiled code and aren't saved.
4. `sys.Interrupted` is a `@repr(C)` struct with what the processor saved: `address`, `code_segment`, `flags`, `stack` and `stack_segment`, each a `UInt`. The function can read the fields. The interrupted code goes on with these values, so only a `@system` method, `at.go_on_with(next)`, changes them.
5. The function runs on the stack that the processor chose: the interrupted one, or one that the table names. While it runs, the [limit of the stack](#the-image) is 0, so a stack that is used up isn't noticed. The entry restores the limit afterwards. A stack for interrupts needs a page below it that can't be used.
6. The function can't allocate, by the rules of [`@no_alloc`](memory.md#functions-that-dont-allocate) but with the error `E1908`, because the interrupted code may be doing the same. A text with `{…}` allocates, also in a call of `panic`. The report of a contract shows no values here, so that it needs no memory. Nobody gives such a function a value, so a call of a function value that was stored elsewhere is an error too. The compiler doesn't see that the function waits for a lock which the interrupted code holds: [this stays with the author](#what-system-code-has-to-leave-true).
7. A panic in it never reaches the interrupted code. It is a [fatal error](#the-end-of-a-program): no `defer` and no `drop` runs, and the function for panics gets the report at once. The report shows the calls up to the interrupt, then the address that was interrupted, then the calls that led to the interrupted function. This last part is left out when the interrupted code ran with fewer rights.
8. Other code can call such a function like any other, with `sys.Interrupted.example()`, whose fields are 0. So it can be tested on this computer, as long as it reaches no instruction of the processor. Then it is an ordinary call, and a panic in it an ordinary panic.

### Functions that the program supplies

1. `@supplies(pages)` and `@supplies(panic)` stand on a function without type parameters, `with` and `fails`, in a package with system code (`E1901`). Another form of the function is an error (`E1907`).
2. A program has at most one function for each. Two of them are an error that shows both (`E1907`). They can be in any package of the program, so a package for a board can bring them.
3. On a target with a system they have no effect.

## Testing system code

System code is tested like any other code. In addition, `--sys-check` looks at each access to an address before it happens. A mistake then ends the test with the line of the access, instead of changing memory that belongs to something else.

1. `tsootr test` has `--sys-check` on when the package has `code = true`, and `--no-sys-check` turns it off. In every other package it is off, and `--sys-check` turns it on. `tsootr run --sys-check` does the same for a program. `tsootr build` doesn't have it, so a finished program has no such checks.
2. It checks all system code of the program, also that of dependencies and of the standard library: `read`, `write`, `lend_at`, the volatile and atomic operations, and `copy_bytes`. For `lend_at`, it looks at the whole value once, before `f` runs. Ordinary code can't make these mistakes.
3. It finds an access to memory that is not, or no longer, in use: before or behind a block, after `free`, after the end of `with_ptr`, or at an address below 4096. It also finds a second `free`, a `free` with another size, and an atomic or volatile access at an address that isn't a multiple of the size.
4. It knows the blocks of `sys.allocate`, `sys.with_ptr` and `sys.static_of`, and those of ordinary values such as lists. Memory from elsewhere, such as pages from a system call, a device or C, is allowed as a whole.
5. A package that divides such memory itself says so with `sys.mark_free(p, size)` and `sys.mark_used(p, size)`. An access to memory that is marked as free is a mistake. Only whole groups of 8 bytes are marked, at addresses that are multiples of 8. Without `--sys-check`, both do nothing.
6. A mistake isn't a panic: no `drop` and no `defer` runs, because memory may already be wrong. The test counts as failed, and the other tests still run. The report says what was accessed, how far it is from the nearest block, and the calls that led there.
7. A test that passes isn't a proof. The check doesn't find two threads that use the same memory at the same time, a read of bytes that were never written, or an address that is wrong but lies in another block. A block that was given back is used again only after 16 MB more were given back, so an older address may be missed.

```
error: system code read 8 bytes directly behind a block of 64 bytes
  at src/ring.tsr:41:20 in `next_slot`
  at src/ring.tsr:58:13 in `take`
```

## What stays out of the system layer

The system layer is for talking to the kernel and to drivers, not for speed. Code that is computation (parsers, codecs, cryptography, SIMD, GPU operations) is ordinary Tsootr, with every check of the language, even inside the standard library. A review of the standard library rejects `@system` code whose only purpose is to skip a bounds check.

## Design rationale

- **One language down to the kernel.** The promise of [chapter 18](https://github.com/tsootr/book/blob/main/18-writing-libraries.md) is that no part of a Tsootr program needs another language. The runtime and the driver bindings are the hardest test of it; writing them in a restricted form of Tsootr keeps one compiler, one build and one set of tools for everything, and lets the compiler see across the boundary (inlining a system call wrapper into the reactor).
- **Restricted to the standard library.** Addresses and unchecked memory access are exactly the features that let memory-corruption bugs in. Confining them to a few audited modules of the standard library, behind ordinary signatures, keeps the guarantee for every program and every package: memory safety rests on review only inside the system layer, and that layer is listed by `tsootr audit --system`.
- **A permission in the project file, not an argument of the compiler.** An argument would let the same source compile for one person and fail for another, and it would cover every dependency at once. In `tsootr.toml` the permission is reviewed like code, and editors and tools see it too. Calling C works the same way ([calling C](interop.md)). C# also asks for both a setting of the project (`AllowUnsafeBlocks`) and a mark in the source.
- **Marks on blocks.** A mark on a whole function says two things at once: that it is dangerous inside, and that it is dangerous to call. In the runtime, about two thirds of the code were in marked functions, while less than a tenth of the lines did something dangerous. With marks on blocks, half of the runtime is system code, and a fifth of the whole standard library. It can be less: a trial on paper, where timers and locks name tasks by checked numbers instead of addresses, had about 14 %. Rust separated the two meanings after its first version (RFC 2585).
- **No mode without checks.** A kernel needs addresses in a few places, not everywhere. The kernel Asterinas, in Rust, keeps the code that can break memory safety in 14 % of its lines, and its authors measured a speed on par with Linux. In three other kernels in Rust, that part was 44 to 66 %.
- **Libraries loaded at run time.** Linking against a driver at build time would require each vendor's toolkit to build a program and would stop it from starting where the driver is missing. Loading at run time, with optional symbols, gives one binary that works on every machine and uses what it finds.
- **Built-ins for the few things only instructions can do.** Switching stacks, atomics, system calls and reading the processor's features are single instructions. Making them compiler built-ins removes the need for assembly source, and keeps them visible as named operations.
- **A program without a system uses the same language.** There is no second, smaller standard library to learn, as `core` and `alloc` are in Rust. What a program can use follows from what it supplies, and the compiler checks only code that the program reaches.
- **Functions with a mark, not a call at the start.** If the program registered its functions while it runs, a panic before that would find none, and the compiler couldn't know whether allocation is possible.
- **Prior art:** see [design and research](https://github.com/tsootr/bootstrap/blob/main/docs/internals/research/design-and-research.md#prior-art-behind-each-decision).
