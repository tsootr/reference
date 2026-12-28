# Tsootr language reference

> **Moved.** The reference is in [lang](https://github.com/tsootr/lang/blob/main/docs/reference/README.md) now, with the [rules](https://github.com/tsootr/lang/blob/main/docs/rules/README.md) and the [errors](https://github.com/tsootr/lang/blob/main/docs/errors/README.md). These pages are those of version 0.0.1. They stay for the compiler in [bootstrap](https://github.com/tsootr/bootstrap), and for what is planned and not described in `lang` yet, such as [kernels](kernels.md).

> **Status:** version 0.0.1, whose core is [frozen](versions.md). The compiler is being built: it checks, runs and formats programs, and builds them for Linux on x86-64. A large part of the standard library is still missing, so many examples don't run yet ([development plan](https://github.com/tsootr/bootstrap/blob/main/docs/internals/specs/development-plan.md)). The outputs of the examples that run are checked by tests; the others were written by hand to show the intended behaviour.
> **Name:** "Tsootr" (`.tsr` files, the `tsootr` tool) is a provisional working name.

Tsootr is a compiled, statically typed language for building **web services, APIs and networked backends**. This reference states its rules precisely, for looking things up. To learn the language, read [the book](https://github.com/tsootr/book/blob/main/README.md); for the API of a module, see the [standard library](https://github.com/tsootr/std-docs/blob/main/README.md).

## Pages

### The language

| Page | Contents |
|---|---|
| [Names and bindings](names-and-bindings.md) | source files, statements, identifiers, `val` and `mut`, scopes, literals, the entry point |
| [Expressions and control flow](expressions.md) | `if`, `is`, `guard`, `match` and patterns, loops, labels, indexing and bounds checks |
| [Functions](functions.md) | signatures, arguments, `comptime` parameters, closures and captures, function types |
| [Types](types.md) | structs, enums, methods, layout, traits, method resolution, traits as types, generics |
| [Memory](memory.md) | ownership, copies, moves, parameter conventions, borrows, exclusivity, destruction |
| [Errors](errors.md) | `Option`, `fails`, `try`, `catch`, error types, panics |
| [Modules and packages](modules.md) | modules, imports, visibility, packages, editions |
| [Capabilities](capabilities.md) | declaring, requiring and providing capabilities |
| [Concurrency](concurrency.md) | tasks, scopes, captures, `Send`, cancellation, channels, parallel loops |
| [Compile-time code and attributes](attributes.md) | `comptime`, reflection, derives, attributes, template literals |
| [Calling C](interop.md) | declaring C functions, the type of each argument, libraries, what C may do |
| [Contracts](contracts.md) | contract declarations, clause lists, invariants, checking modes |
| [Tests](testing.md) | `test` declarations, tables, assertions, attributes, how tests are run |
| [Kernels](kernels.md) | thread and tile kernels, the kernel subset, uniform operations, races |
| [Diagnostics](diagnostics.md) | every error code, with its rule and an example |

### Syntax, types and tools

| Page | Contents |
|---|---|
| [Versions and stability](versions.md) | what a version promises, what belongs to the core, how it can change |
| [Change log](CHANGELOG.md) | what each version changed |
| [Grammar](grammar.md) | the syntax, in EBNF (frozen) |
| [Keywords](keywords.md) | reserved words and what each one does |
| [Operators](operators.md) | operators and their precedence |
| [Built-in types](builtin-types.md) | the types and traits of the prelude, and the types the compiler implements |
| [Runtime](runtime.md) | compilation pipeline, scheduler, I/O, allocator, drop order, panics, exit codes, interop |
| [The `tsootr` tool](cli.md) | every command and flag |
| [The system layer](system-layer.md) | how the standard library and the runtime reach the kernel and GPU drivers, in Tsootr |
| [Glossary](glossary.md) | the terms used in these docs |
| [Design notes and research](https://github.com/tsootr/bootstrap/blob/main/docs/internals/research/design-and-research.md) | comparison with other languages, prior art, research notes, known risks |
| [Research: formal verification](https://github.com/tsootr/bootstrap/blob/main/docs/internals/research/formal-verification-research.md) | a sketch of how contracts could be proven before the program runs (research only) |

Where a book chapter and a page here disagree, this reference is the authority, and the difference is a bug in the docs.

## Design goals

1. **Developer experience first.** Fast compiles, one tool, one formatter, readable errors, and as few concepts as possible.
2. **Performance without a GC.** Ahead-of-time native code, deterministic destruction, no stop-the-world pauses, and predictable p99 latency.
3. **Safe by construction.** No raw pointers, no null, no data races, no use-after-free. You get these without writing lifetime annotations.
4. **Concurrency is easy.** Code that does I/O looks sequential. Parallelism is one keyword away. Every task has an owner (structured concurrency).
5. **Testability is a language feature.** Tests live next to the code. Side effects are declared in signatures as *capabilities*, so you can swap in fakes without a mocking framework.
6. **Made for humans *and* AI assistants.** There is one obvious way to write things. Signatures are explicit. Nothing is converted implicitly or overloaded. Diagnostics are machine-readable and carry suggested fixes.
7. **Libraries are written in Tsootr.** Everything a web service needs, down to checksums, codecs and cryptography, can be written in the language itself, safely and fast, without C ([18](https://github.com/tsootr/book/blob/main/18-writing-libraries.md)).

## Non-goals

- Systems programming in ordinary code. Kernels and drivers need addresses and a fixed memory layout, which only a package with [system code](system-layer.md#system-code-in-packages) has.
- Training machine-learning models in the standard library. GPU support targets running models (inference); training is left to packages ([19](https://github.com/tsootr/book/blob/main/19-gpu-programming.md)).
- Maximum expressiveness: no higher-kinded types, no inheritance, no operator overloading on arbitrary symbols, no text macros.
- Source compatibility with C or C++.

## Conventions

- **Self-contained.** These docs assume no knowledge of any other programming language. Every concept is explained where it is introduced, and technical terms are defined in place or in the [glossary](glossary.md). Comparisons with other languages appear only in *Design rationale* sections and in [design notes](https://github.com/tsootr/bootstrap/blob/main/docs/internals/research/design-and-research.md), and the rest of the text never depends on them.
- **Examples.** Code in the book is kept short. Longer, complete examples live in [`examples/`](https://github.com/tsootr/examples/blob/main/README.md), one standalone file each. How code blocks are written is described in the [style guide](https://github.com/tsootr/bootstrap/blob/main/docs/STYLE.md#code-blocks).
- Code blocks tagged `tsootr` are Tsootr source code, run as tests ([doc tests](https://github.com/tsootr/bootstrap/blob/main/docs/internals/specs/doc-tests.md)). `// Output:` lines show the intended output.
- **Normative text.** The numbered rules of these pages are normative: "is", "has" and "can't" state requirements on programs and compilers. *Design rationale* sections are not normative.
- "Open question" boxes mark decisions that are still unresolved.

## Tests

The compiler in [bootstrap](https://github.com/tsootr/bootstrap/blob/main/README.md) tests the examples, the rules and the links of the reference, and has this repository as a submodule. There are no checks here.

## Licence

[MIT](LICENSE-MIT) or [Apache 2.0](LICENSE-APACHE), as you choose.
