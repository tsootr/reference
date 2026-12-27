# Compile-time code, attributes and derives

The rules for `comptime`, reflection, derives, attributes and template literals. The book explains them in [15](https://github.com/tsootr/book/blob/main/15-metaprogramming.md).

## `comptime`

1. `comptime expr` evaluates `expr` during compilation. The initialiser of a module-level `val` is evaluated the same way. The expression uses only names of the module, `comptime` and length parameters, and names declared inside it (`E0410`).
2. Any function can run during compilation if it requires no capability. Compile-time code has no input or output, except two functions that read a file of the package and make it an input of the build. `comptime.embed_file("sql/schema.sql")` gives the text of the file as a `Str`, and `comptime.embed_bytes("logo.png")` gives any file as `Bytes`. The path is a string literal without values, and starts at the directory of `tsootr.toml`. A file that is missing, outside the package or, for `embed_file`, not UTF-8 text is an error (`E1309`).
3. Compile-time evaluation has a step budget, set in `tsootr.toml` ([cli](cli.md)). Each evaluation starts with the full budget, and exceeding it is an error (`E1303`). A large text, list or array counts as many steps, so that an evaluation can't use up the memory: with the default budget, there is room for about 80 MB.
4. `comptime assert(cond, msg)` is checked during compilation. In a function with `comptime` parameters, it is checked for each copy, and a failure is reported at the call ([functions](functions.md#comptime-parameters)).
5. `if comptime cond { … } else { … }` compiles only the branch selected by `cond`. Both branches are type-checked, so whether a program has a type error never depends on the target.
6. A panic during compilation is a compile error that shows the functions that were running (`E1302`). So is an error that a `try` sends out of a constant or a `comptime` expression: `val PORT = try "8o80".parse<Int>();` doesn't compile, and with `"8080"` it does.
7. A constant is read-only, and it is never destroyed. The type of a module-level `val` and of a `comptime` expression therefore holds no `Cell`, `Rc`, `Arc`, `Weak`, closure, value of a trait type or `Type`, nothing that implements `Drop`, and no value that keeps a capability (`E1304`). A constant has at most 1000 values inside each other (`E1304`).
8. A function declared with `comptime fn` can be called only by code that runs during compilation: a `comptime` expression, the initialiser of a constant, a derive, or another `comptime fn` (`E1307`). Any other function can be called by both.
9. A module-level `val` whose value needs itself, directly or through other constants, is an error (`E1305`). So is a `comptime` expression that needs itself, or more than 100 others inside each other.

## Reflection

1. In compile-time code, where a value of type `Type` is expected, the name of a type is one: `User`, `Int`, `List<Str>`. So is the name of a trait. In a function with type parameters, `T` is the type that the copy of the function was made for. A program that runs has no such values, so it can't use a function or a closure that takes one either (`E1307`).
2. A type offers:

   | Member | Value |
   |---|---|
   | `fn name(self) -> Str` | the name, without type arguments |
   | `fn kind(self) -> TypeKind` | `.Struct`, `.Enum`, `.Trait`, `.Primitive`, `.Tuple`, `.Array` or `.Function`. The primitive types are the numbers, `Bool`, `Char`, `Duration`, `()` and `Never` |
   | `fn fields(self) -> List<Field>` | the fields of a struct, in order; empty for other types |
   | `fn variants(self) -> List<Variant>` | the variants of an enum, in order; empty for other types |
   | `fn args(self) -> List<Type>` | the type arguments: `[Int]` for `List<Int>` |
   | `fn package(self) -> Str` | the name of the package that declares the type |
   | `fn implements(self, Trait) -> Bool` | whether the type implements the trait named by the argument |
   | `fn attributes(self) -> List<Str>` | the names of the attributes on the declaration, in order |

   `Type` implements `Eq`, `Copy`, `Show` and `Debug`. Two types are equal when they are the same type with the same arguments. `Show` writes the type with its arguments: `List<Int>`.

3. A `Field` has `name: Str`, `ty: Type`, `is_pub: Bool` and `has_default: Bool`. `fn default(self) -> Code` gives an expression that computes the default value of the field, and panics when the field has none; `tsootr expand` prints it as `__field_default<Struct, Type>(number)`. A positional field is named `0`, `1`, and so on. A `Variant` has `name: Str` and `fields: List<Field>`, and `fn pattern(self) -> Code` gives the pattern that matches it and binds each field to its name (`_0`, `_1` for positional fields).
4. A type, a field and a variant offer `fn doc(self) -> Str`: the text of the `///` lines above the declaration, without the `///` and one space after it, and `""` when there are none. They also offer `has_attr(name)` and `attr(name)` ([attributes read by derives](#attributes-read-by-derives)).
5. Reflection is available only during compilation. A program keeps no type information while it runs, apart from what derives generate.

## Derives

1. `derive Name(ty: Type) -> Impl { … }` declares a derive. Its body is compile-time code that returns `impl` blocks built with `quote { … }`. Derives have their own namespace: a derive may have the same name as another item of its module, usually the trait it implements, as the derive `Eq` implements the trait `Eq`. A name in `@derive(…)` refers only to derives (`E0124`), and a name anywhere else never refers to a derive. The derives of the standard library need no import, unless the module has a name that hides them.
2. `quote { … }` is a value of type `Code`. The result of a derive is code that holds only `impl` blocks. Code that doesn't parse, or holds anything else, is an error (`E1306`). `Impl` is another name for `Code`, for the result of a derive.
3. `@derive(Name, …)` on a struct, enum or trait runs each listed derive. A derive written on a trait, such as `Fake` for capability traits ([testing](https://github.com/tsootr/std-docs/blob/main/testing.md)), receives the trait.
4. The code a derive generates is type-checked like written code. Its errors point at both the derive and the type. Names in it are looked up in the module of the derive, then in the module of the type.
5. A derive can add `impl` blocks and associated items only. It can't change or remove the declaration it is attached to.
6. Code that a derive runs doesn't see the `impl` blocks that other derives written in Tsootr generate, so no derive can wait for the result of another. It sees the written ones, and those of the derives built into the compiler: `Eq`, `Ord`, `Hash`, `Show`, `Debug`, `Copy`, `Plain`, `Default` and `Error`.
7. When the type has type parameters, the compiler adds them, with their bounds, to each `impl` block that the derive returns without parameters of its own. In a block that implements a trait without type arguments, each type parameter must also implement that trait: `@derive(Columns)` on `Page<T>` gives `impl<T: Columns> Columns for Page<T>`. A derive that needs other bounds writes the parameters of the block itself.
8. `tsootr expand file` prints the code generated by each derive ([cli](cli.md)).

### Code in a `quote`

1. The tokens between the braces of a `quote` are kept as they are written, and aren't checked until the derive returns them. The brackets `(`, `[` and `{` must be balanced.
2. A `{` with no space after it starts an insertion: `{ty}`, `{f.name}`. The value of the expression takes its place. A `{` followed by a space, a line break or `}` is a brace of the code. `tsootr fmt` keeps the text of a `quote`, so it never changes one into the other.
3. What is inserted depends on the type of the value:

   | Value | Code |
   |---|---|
   | `Code` | the code |
   | `List<Code>` | the items, one after the other |
   | `Type` | the type, whatever its name means in the place where it is inserted |
   | number, `Bool`, `Char`, `Str`, `Duration`, `()` | a literal; a negative number is in parentheses |
   | tuple, array, `List`, `Option`, struct, enum | an expression that builds the value |

   A value of another type, such as a closure or a `Map`, makes the derive panic (`E1302`).
4. A `Str` is inserted as a string literal. `ident(text)` gives the code of a name instead: `self.{ident(f.name)}`. It panics when the text isn't an identifier.
5. `quote` runs only during compilation (`E1307`). A `comptime fn` can return `Code` too, so a derive can be split into functions.

## Attributes

1. An attribute annotates the declaration on the next line: an item, an enum variant, or a field of a struct or a variant. No attribute applies to a parameter of a function (`E1301`).
2. An attribute is written `@name`, `@name(value)` or `@name(a, b: c)`. An attribute block `@{ name, name: value, name: (a, b: c) }` holds several, and means the same as writing them one by one.
3. One declaration has at most one attribute of each name (`E1301`).
4. An attribute value is a constant.
5. An attribute that neither the compiler nor a derive listed on the type reads is an error that lists the valid names (`E1301`). So is a missing required attribute, or a value of the wrong type.
6. A function with `@must_use` returns something that a caller must not overlook, such as whether a transfer was accepted. A call as a statement is an error, also with `try` or `catch` around it (`E0222`). `_ = f();` says that the result isn't needed.
7. A use of something with `@deprecated("text")` gives the warning `deprecated` with the text. A pattern and a struct literal give none, because they have to name every variant or field. Neither does code that is deprecated itself.
8. `@internal` stands on a `pub` item: it is public for technical reasons only, and `tsootr doc` leaves it out.
9. An attribute of the compiler that isn't built yet is an error (`E0003`), so that a program never does something else than it says. `@inline` and `@cold` are advice: they never change what a program does.

### Attributes read by the compiler

| Attribute | Applies to | Rules |
|---|---|---|
| `@derive(A, B)` | struct, enum, trait | [derives](#derives) |
| `@repr(Int)`; `@repr(C)`, `@repr(packed)`, `@repr(C, overlay)` | enum; struct | [enums](types.md#enums), [layout](types.md#layout), [system layer](system-layer.md#memory-layout). |
| `@inline`, `@inline(never)`, `@cold` | function | hints; they don't change behaviour |
| `@tailrec` | function | [functions](functions.md#declarations) |
| `@must_use` | function | ignoring the result is an error (`E0222`) |
| `@no_alloc` | function, method of a trait | it can't reach an allocation (`E0312`); [memory](memory.md#functions-that-dont-allocate) |
| `@deprecated("text")` | item | a use gives a warning with the text |
| `@internal` | `pub` item | [modules](modules.md#visibility) |
| `@open` | `pub` or `pub(pkg)` struct | every field has the struct's visibility; [types](types.md#structs) |
| `@kernel`, `@tile_kernel` | function | [kernels](kernels.md) (*planned*) |
| `@tune(name: [values], …)` | kernel | [std/gpu-ops](https://github.com/tsootr/std-docs/blob/main/gpu-ops.md#speed) (*planned*) |
| `@multiversion(levels: […])` | function | [std/simd](https://github.com/tsootr/std-docs/blob/main/simd.md#processor-levels-and-multiversion) (*planned*) |
| `@secret` | type | [std/crypto](https://github.com/tsootr/std-docs/blob/main/crypto.md#constant-time-operations) (*planned*) |
| `@skip`, `@only`, `@slow`, `@integration`, `@timeout`, `@flaky`, `@cases`, `@deterministic` | test | [tests](testing.md#attributes-of-tests) |
| `@extern(c, "name")`, `@blocking` | function without a body | [calling C](interop.md) |
| `@system` | function, block or `impl` | system code, in the standard library and in packages that ask for it ([marks](system-layer.md#marks)) |
| `@supplies(pages)`, `@supplies(panic)` | function | what a [program without an operating system](system-layer.md#functions-that-the-program-supplies) does itself |
| `@interrupt` | function | [an interrupt enters it](system-layer.md#interrupts), in a program without an operating system |
| `@extern_callback(c)` | item of the standard library | [system layer](system-layer.md) |
| `@builtin` | struct, enum, trait, function or method of the standard library | the compiler implements the type or the function; a `@builtin` function has no body ([built-in types](builtin-types.md#types-the-compiler-implements)) |

### Attributes read by derives

1. A derive declares the attributes it reads in an `attrs { name: Type = default, … }` clause. An attribute without a default is required on each variant, or on the struct.
2. An attribute declared by a derive is valid only on a type that lists the derive, and on that type's variants and fields.
3. The declared type says how the value is written. Any other type than these takes a constant of that type.

   | Type | Value |
   |---|---|
   | `Bool` | a `Bool`; `@skip` without a value means `true` |
   | `Option<T>` | a value of type `T`: `@column("x")` for `Option<Str>` |
   | `Field`, `Option<Field>` | the name of a field of the same variant or struct |
   | `List<Field>` | a list of such names: `@private([id, email])` |
   | a struct with named fields | values for its fields, by name: `@cli(short: 'p', env: "PORT")`. This table says how each one is written, and `positional` alone means `positional: true`. A field that is left out has its default; one without a default is required |
4. `ty.attr(name)`, `v.attr(name)` and `f.attr(name)` read the value of an attribute on a type, a variant or a field, and `has_attr(name)` tells whether it is written there. They can be called only in the body of the derive, and not in a function that it calls. The name is a string literal that the `attrs` clause of the derive declares, and the value has the type declared there: the default when the attribute isn't written.

The attributes of the standard derives (`Data`, `Xml`, `Wire`, `Row`, `Validate`, `Error`, `Problem`, …) are listed in [15](https://github.com/tsootr/book/blob/main/15-metaprogramming.md#attributes-read-by-derives) and on the page of each module.

## Template literals

1. A template literal is a string literal preceded by a tag: `sql"…"`, `html"…"`. The tag is a name in scope. It denotes a type implementing `TemplateFormat` ([std/template](https://github.com/tsootr/std-docs/blob/main/template.md)), or a module that declares such a type under its own name: after `import std/term;`, the tag of `term"…"` is the type `term` of the module `term`. Such a type may have a lowercase name.
2. The format's `parse` runs during compilation, with the text, and the place, the static type and the format specifier of each `{value}`. An error it returns is a compile error inside the literal (`E1308`). What it returns, the plan, is a constant.
3. Each `{value}` becomes a value of the format's type `Value`. A value of that type stays as it is, and a value of a type `T` with `Value: From<T>` is converted. Any other value becomes text, as in an ordinary string, when `Value` implements `From<Str>`; otherwise it is an error (`E0604`). A value with a format specifier, such as `{x:.1}`, always becomes text.
4. The format's `build` runs when the program runs, with the plan and the values, which are computed from left to right. Its result is the value of the literal.
5. A template literal is never a `Str`, and a `Str` is never accepted where the format's output type is expected. Only a plain string literal is, when that type implements `From<Str>` ([literals](names-and-bindings.md#literals-and-numbers)).
