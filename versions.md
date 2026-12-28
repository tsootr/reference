# Versions and stability

This page says what a version of Tsootr promises. The language is *frozen* since version 0.0.1: its core stands still, except for the changes that the [last section](#changes-of-the-core) allows. The first number is 0, because few people have used the language yet. So the promise is smaller than that of a version 1.0.0.

## Versions

1. The reference, the standard library and the compiler have one version together. The first one is `0.0.1`. `tsootr --version` prints it.
2. Before `1.0.0`, only the last number grows. Every published version raises it, whatever it changes.
3. The [change log](CHANGELOG.md) lists each version with its date, and each change under one of four headings: *Added*, *Corrected*, *Broken* and *Standard library*. A change under *Broken* says why it was made, and how a program is changed.
4. From `1.0.0` on, all later versions with the same first number accept each program of the core that a version accepts, and it does the same. Before that, only the rules about [changes of the core](#changes-of-the-core) hold.

## The core

1. The core is what these pages say: [names and bindings](names-and-bindings.md), [expressions](expressions.md), [functions](functions.md), [types](types.md), [memory](memory.md), [errors](errors.md), [modules](modules.md), [capabilities](capabilities.md), [concurrency](concurrency.md), [attributes](attributes.md), [contracts](contracts.md), [tests](testing.md), [grammar](grammar.md), [keywords](keywords.md), [operators](operators.md) and [built-in types](builtin-types.md).
2. These belong to the core as well: the prelude, the names of its capabilities, `std/sync`, the format of `tsootr.toml`, the codes of errors, and the marks of [system code](system-layer.md): `[system]`, `@system`, `Safety:`, `@repr`, `@no_alloc` and `@interrupt`.
3. These don't belong to the core, also where a page of the core mentions them:
   - all other modules of the standard library, with [`std/gpu`](https://github.com/tsootr/std-docs/blob/main/gpu.md) and [`std/simd`](https://github.com/tsootr/std-docs/blob/main/simd.md);
   - the methods of the standard capabilities, except those of `Clock`. A new one can force a program to add it to its own implementation;
   - the functions of `std/sys`, and the target `none-x64`;
   - [kernels](kernels.md);
   - [calling C](interop.md);
   - the commands of [`tsootr`](cli.md) and what they print;
   - the texts of errors and warnings;
   - what the [runtime](runtime.md) does inside, such as the order in which tasks run;
   - everything that is marked *planned*.

## Changes of the core

1. The core changes in three ways only:
   - *added*: every program that was accepted still is, and does the same;
   - *corrected*: the compiler did something else than this reference says, and now follows it. A program that relied on the mistake can stop working;
   - *broken*: the reference itself changes, and a program that was accepted is refused, or does something else.
2. The core is broken only to remove a mistake of the language that can't be corrected in another way, such as a hole in the safety of memory. A review decides about it first.
3. A new keyword, or a new name in the prelude, isn't an addition. It comes with a new [edition](modules.md#editions).
4. A new method of a type or a trait in the prelude is an addition, although a program can notice it. When a trait of the program has a method with the same name, a call runs the new method of the type instead, or is an error because two traits have it ([method resolution](types.md#method-resolution)). The change log names each new method.
5. A new [lint](cli.md#lints) that gives a warning is an addition. One that is an error by default comes with a new edition.
