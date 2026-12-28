# Names and bindings

The rules for source files, statements, identifiers, variables and scopes. The book explains them with examples in [02](https://github.com/tsootr/book/blob/main/02-basics.md). Error codes are listed in [diagnostics](diagnostics.md).

## Source files

1. A source file is UTF-8 text with the extension `.tsr`. One directory is one module ([modules](modules.md)).
2. The layout produced by `tsootr fmt` is the only accepted layout: 4-space indentation, a soft limit of 100 columns, trailing commas in multi-line lists. `tsootr fmt --check` fails on any other layout.

## Statements

1. Every statement ends with `;`. This covers `val` and `mut` declarations, assignments, expression statements, `return`, `fail`, `break`, `continue`, `defer expr;`, `import …;`, and items without a body (`val X = …;`, `type T = …;`, `fn f(x: Int) -> Int => x * 2;`, `contract c(n: Int) = n > 0;`, trait method signatures).
2. A block-like expression used as a statement needs no `;`: `if`, `match`, `for`, `while`, `loop`, `scope`, `using`, `guard … else { }`, `defer { }`, and items ending with `}`. A declaration whose initialiser is a block-like expression still ends with `;`.
3. The value of a block is its last expression written without `;`. A block that ends with `;` has the value `()`. Where the expected type of a block is `()`, its last expression is treated as a statement and the final `;` may be left out.
4. Commas separate struct fields, enum variants, arms of `match`, `select` and `catch`, arguments, list items and the fields of a struct literal. A trailing comma is allowed in every such list. The comma after an arm whose body is a `{ … }` block is optional.

## Identifiers

1. An identifier matches `[A-Za-z_][A-Za-z0-9_]*`.
2. Naming conventions are part of the language, and the compiler rejects a name in the wrong style (`E0126`):

   | Kind | Style |
   |---|---|
   | types, traits, enum variants | `UpperCamel` |
   | functions, variables, parameters, fields, modules | `snake_case` |
   | constants (module-level `val`) | `SCREAMING_SNAKE` |
   | generic parameters | a single capital letter or `UpperCamel` |

   A `val` inside a function is a variable, also when its value is known at compile time. So is a parameter that is `comptime` or has the type `Type`: `comptime size: Int`, `ty: Type`. A type that implements `TemplateFormat` is the tag of a [template literal](https://github.com/tsootr/std-docs/blob/main/template.md), in `snake_case`. The variants `some`, `none`, `ok` and `err` of the standard library are in lower case ([built-in types](builtin-types.md)).
3. A name starting with `_` marks a binding that is intentionally unused. `_` alone discards a value and can't be read.
4. The reserved words of [keywords](keywords.md) can't be used as identifiers, except as the name of a function, method or field, which is then always written after `.`, or with a `:` after it in a struct literal, a pattern or an argument: `Token { type: 1 }`.

## Bindings

1. A variable is declared with `val` (immutable) or `mut` (mutable). A declaration must have an initialiser, or a type annotation (`E0218`) and an assignment on every path before the first use. Without an initialiser it declares one name, not a pattern (`E0208`) ([06](https://github.com/tsootr/book/blob/main/06-memory.md#zero-initialisation-no-definite-initialisation)).
2. A `val` binding can't be reassigned, and nothing reachable from it can be changed (`E0120`). The exceptions are the types made for synchronised mutation (`Mutex`, `RwLock`, `Atomic`, `Cell`), whose mutating methods take `self` read-only.
3. `x = e` reassigns an existing variable. It is an error when `x` is not declared (`E0122`).
4. These can't be reassigned: `val` bindings, imported names, constants, function names, `for` loop variables and parameters with the default convention. `mut` and `own` parameters can be ([functions](memory.md#parameter-conventions)). Nothing reachable from a constant can be changed either, and only a variable, or a part of one, can stand on the left of `=`: `f() = 3` is an error (`E0120`).
5. The type of a variable is inferred from its initialiser when it isn't written. Where the initialiser leaves a part of it open, as in `mut xs = [];`, later uses in the same function decide: `xs.push(1)` makes `xs` a `List<Int>`. It is an error when nothing does, also for the type of any other value and for a type argument (`E0218`). Function signatures and struct fields always carry explicit types.

## Scopes

1. A variable exists from the end of its declaration to the end of the enclosing block. Using it outside that range is an error (`E0121`).
2. A name visible from an enclosing block of the same function can't be declared again (`E0123`). Sibling blocks may each declare the same name.
3. A declaration may reuse the name of a prelude item. It hides that item in its scope ([modules](modules.md#imports) rule 13). When a name that hides a prelude item is used in a way that fails to type-check, the error says what it hides.
4. In a closure that doesn't escape, assigning to a `mut` variable of the enclosing function mutates that variable, as an exclusive borrow for the duration of the call. An escaping closure can't mutate variables of the enclosing function ([functions](functions.md#closures)).
5. At the top level of a file, only `val` is allowed, and its initialiser is evaluated at compile time. `mut` at the top level is an error: there are no mutable globals.
6. A name is looked up in the enclosing blocks, from the innermost outwards, then among the items of the module and the imports of the file, then in the prelude. A name found nowhere is an error (`E0124`), and so is a name that refers to the wrong kind of thing, such as a function where a type is expected.

## Literals and numbers

1. An integer literal takes any integer type from context, and `Int` when the context gives none. A float literal takes any float type from context, and `Float` when the context gives none. *Planned*: literals of `Decimal` and `BigInt`. They come with [`std/math`](https://github.com/tsootr/std-docs/blob/main/math.md), and the core of the language has none. An integer literal never becomes a float type (`E0201`).
2. A literal that doesn't fit its type is a compile error (`E0219`). A minus sign in front of a literal belongs to it: `-128` is an `Int8`.
3. No numeric conversion is implicit. Between number types, `T(x)` converts and panics if the value doesn't fit, and `T.try_from(x)` gives an `Option<T>`, which is `none` in that case. Both drop the fraction of a float. `x.truncate<T>()` always gives a number: from an integer to a smaller integer type, the lowest bits stay, so `300.truncate<UInt8>()` is `44`; from a float, a value outside the type gives the smallest or the largest one, and `NaN` gives `0`. Every number fits a float type, after rounding. No other type converts this way (`E0604`).
4. Integer overflow panics in every build mode. `+%`, `-%` and `*%` wrap. Integer division by zero panics; `/` on integers rounds toward zero and the sign of `%` follows the dividend.
5. `Int` and `Duration` don't combine with `+` or `-`. An integer times a `Duration` scales it.
6. A literal also takes a type `T` from context when `T` implements `From` for the type of the literal: `val p: Path = "a.txt";` means `Path.from("a.txt")`. This holds for number (also after `-`), string (also with interpolation), byte string, character, byte, `Bool`, `Duration`, list and map literals, and where `Option<T>` is expected.
   - The items of a list or map literal take the types that the `From` implementation expects, by this same rule: `["id": 7]` can be a `Json` when `Json` implements `From<Map<Str, Json>>` and `From<Int>`.
   - For a number, `From<Int>` or `From<Float>` is used if there is one, and otherwise the only `From` of another integer or float type. When several types remain possible, for a number, a list or a map, it is an error (`E0601`).
   - Nothing else converts this way: a variable or a call of type `Str` needs `Path.from(name)` (`E0201`). A literal in a pattern never converts.

The built-in types and their sizes are listed in [built-in types](builtin-types.md).

## The entry point

1. A program's entry point is the function `main`. It returns `()`, or `Never` when it never ends by itself, and may have a `fails` clause: when it fails, the error is printed and the process exits with status 1. It takes nothing, or the arguments of the command line: `fn main(args: List<Str>)`. Any other form is an error (`E0125`), and so is a `comptime fn main`.
2. `main` holds the capabilities that its `with` clause names, or every standard one without a clause ([capabilities](capabilities.md#the-rights-of-a-program)).
