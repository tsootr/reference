# Calling C

> **Not frozen.** Calling C doesn't belong to [the core](versions.md#the-core), and can change with every version.

This page says how a package calls functions of a C library: which packages may do it, how a function is declared, and what each type becomes. [Chapter 18](https://github.com/tsootr/book/blob/main/18-writing-libraries.md#when-c-is-still-needed) explains when that is the right choice, and [std/interop](https://github.com/tsootr/std-docs/blob/main/interop.md) describes the types for text and objects of C.

A package that wraps a compression library declares the library in its `tsootr.toml`:

```toml
[package]
name = "github.com/acme/zlib-sys"
version = "0.1.0"
edition = "2026"

[interop]
c = true
libs = ["libz.so.1"]
```

and then its functions:

```tsootr fragment
@extern(c, "compressBound")
fn compress_bound(size: UInt) -> UInt;

@extern(c, "crc32_z")
fn crc32(start: UInt, data: Bytes) -> UInt;
```

## Declarations

1. `@extern(c, "name")` on a function without a body declares the function `name` of a C library. The name consists of ASCII letters, digits and `_`, and doesn't start with a digit.
2. It is allowed only in a package whose `tsootr.toml` has `[interop] c = true` (`E1903`). A single `.tsr` file has no `tsootr.toml`, so it can't call C. The standard library doesn't use `@extern`: it has the [system layer](system-layer.md).

   ```tsootr compile_fail E1903
   // error[E1903]: only a package with `[interop] c = true` can call C
   @extern(c, "abs")
   fn abs(x: Int32) -> Int32;
   ```

3. The function is declared in a module, not in an `impl` block, a trait or another function. It has no type parameters, no `comptime` parameters and no `fails` clause (`E1903`).
4. A function without a body needs `@extern`, and a function with `@extern` has no body (`E1903`).
5. The function can be `pub`, have a `with` clause, default values and contracts, and be used as a value, like any other function. Write a `with` clause when the C function reads or writes something outside the program, so that its callers declare it too ([capabilities](capabilities.md)).
6. The compiler can't check that a declaration matches the C function. A wrong one can damage any memory of the program. The author of the package is responsible for it, and for the rules under [what C may do](#what-c-may-do).

## Types

1. A parameter has one of these types (`E1904`):

   | Parameter | What C receives |
   |---|---|
   | an integer type of up to 64 bits, `Float`, `Float32`, `Bool` | the number: see the table below |
   | `Str`, `Bytes` | two arguments: the address of the first byte (`const char *`, `const void *`), and the number of bytes (`size_t`) |
   | [`CStr`](https://github.com/tsootr/std-docs/blob/main/interop.md#cstr) | the address of the text, which ends with a zero byte (`const char *`) |
   | [`Handle<T>`](https://github.com/tsootr/std-docs/blob/main/interop.md#handle) | the address that C gave (`T *`) |
   | `Option<CStr>`, `Option<Handle<T>>` | the same, and the null address for `none` |
   | `mut` a number type or `Bool` | the address of the variable (`int *`), which C may read and change |
   | `mut BytesBuilder` | two arguments: the address of the first byte (`void *`), and the number of bytes. C may change these bytes |
   | `mut Option<Handle<T>>` | the address of a variable that holds the address, or null (`T **`). C may change it |

2. The result is a number type, `Bool`, `()`, `Option<CStr>` or `Option<Handle<T>>`. The null address becomes `none`. The text of a `CStr` is copied, so it stays valid whatever C does with its own.
3. The number types are those of C on 64-bit Linux:

   | Tsootr | C |
   |---|---|
   | `Int8`, `Int16`, `Int32` | `signed char`, `short`, `int` |
   | `Int`, `Int64` | `long`, `long long`, `ssize_t` |
   | `Byte`, `UInt16`, `UInt32` | `unsigned char`, `unsigned short`, `unsigned int` |
   | `UInt`, `UInt64` | `unsigned long`, `unsigned long long`, `size_t` |
   | `Float32`, `Float` | `float`, `double` |
   | `Bool` | `bool` |

   A C `enum` is an `Int32` or a `UInt32`. A plain `char` that is used as a number is an `Int8`.
   `Int128`, `Char`, `List<T>`, tuples, closures and all other structs and enums are not allowed.
4. The address of a `Str`, `Bytes` or `BytesBuilder` isn't null, also when it has no bytes.
5. The bytes that a `mut BytesBuilder` shares with other values, such as a `Bytes` that was written to it, are copied before the call, so C changes only those of the builder.
6. No parameter is `own`. C never becomes the owner of a Tsootr value.

## Libraries

1. `libs` lists the libraries of the package by the names that the system knows them by, such as `libz.so.1`. A name has no directory in it. `libs` is allowed only together with `c = true` (`E1204`). The C library of the system itself, `libc.so.6`, needs no entry.
2. Building a program doesn't need the libraries. The system loads them when the program starts, from its own directories and those of the variable `LD_LIBRARY_PATH`. When a library or one of its functions is missing, the program doesn't start, and the system prints which one it is.
3. Only a program that can call a C function depends on the libraries, and on the C library of the system. Every other program is static ([small binaries](https://github.com/tsootr/bootstrap/blob/main/docs/internals/specs/compiler-architecture.md#small-binaries)).
4. When a library has several versions of a function under one name, the program gets the one that a C compiler would take.
5. `tsootr build --emit=obj` leaves the functions open for another linker, which can also take them from a static library (`.a`) or from another object file. `libs` has no effect there.
6. Supported is the C library glibc, version 2.34 or newer, on Linux.

## Calls

1. A call runs on a stack of 8 MiB that belongs to the thread, not on the stack of the task. A C function that uses a lot of stack can't damage a task.
2. While a C function runs, its worker runs no other task. `@blocking` next to `@extern` is for functions that may take longer than about a millisecond, such as those that wait for a device or a network: the call runs on another thread, and only the task that called it waits. At most 64 such calls and calls for files run at once; more of them wait for each other.
3. Two calls of a `@blocking` function in one task can run on different threads. A function that keeps something for each thread, such as an error number to ask for later, must not be `@blocking`, and neither must the function that asks for it.
4. A cancelled task waits until the C function has returned. Then it stops at its next suspension point ([concurrency](concurrency.md)).
5. When the program ends, it ends as a C program does: what the C library still holds for its output files is written first.

## What C may do

A C function that is called from Tsootr follows these rules. The author of the package makes sure of it:

1. It doesn't use an address of a `Str`, `Bytes`, `CStr`, `BytesBuilder` or `mut` variable after it has returned.
2. It changes only what it gets through a `mut` parameter, or what belongs to C.
3. A function with a parameter `Handle<T>` can be called by several tasks at the same time with the same handle. When the library doesn't allow that, the package gives only one task access, for example with a method that takes `mut self`.
4. It returns normally. It doesn't jump out with `longjmp`, and a C++ exception doesn't leave it.
5. It doesn't call back into Tsootr: there is no way to give it a function (*planned*).

## Running and testing

`tsootr build` compiles programs that call C. The interpreter can't call C functions, so other commands compile what can reach one:

1. `tsootr run` builds the program as `tsootr build` does, and starts it.
2. `tsootr test` compiles each test that can reach a C function, and runs it as a process of its own, in the directory of the package. The report is the same as for other tests. When C stops the process, for example because it used a wrong address, only that test fails.
3. A compiled test has one worker, so its tasks don't run at the same time, except for calls with `@blocking`. For a test that holds the capability `Clock`, the variable `TSOOTR_WORKERS` sets another number. The others run with a [virtual clock](testing.md#running-tests), which needs one worker.
4. A call of a C function during compilation is an error (`E1302`).

## Design rationale

- **Only in packages that say so.** A C function can break every guarantee of the language. `c = true` marks the few packages where that is possible, so a review knows where to look, and application code never contains such a declaration.
- **Loaded by the system.** A library that exists only as a binary is nearly always a shared one, and it expects the C library of the system. The system's own loader sets both up as they expect. The program can be built on a machine that has neither, and programs without C keep the advantages of a single static file.
- **Few types.** The table covers what most C interfaces need: numbers, bytes, text, objects known only by their address, and variables to fill in. Structs would need their exact layout on both sides, where a mistake isn't noticed. A small C function can take such a struct apart.
- **Objects are ordinary structs.** A package puts a `Handle` in a struct of its own and releases it in `drop`, like every other resource. That needs no special rule, and the type of the struct is also what users of the package see.
- **Bytes must exist before C fills them.** C gets the length of what the builder holds, never spare room. A wrong result can then give wrong bytes, but never bytes that belonged to something else.
