# Diagnostics

Every error code the compiler reports, with the rule it enforces and where it is explained. `tsootr explain E0302` prints the same entry in the terminal ([cli](cli.md)).

A diagnostic has a code, a message, the source position, and usually a `help:` line with a fix. Fixes that can be applied without a decision are applied by `tsootr fix`.

## Code ranges

| Range | Area | Rules |
|---|---|---|
| `E00xx` | general and syntax | [grammar](grammar.md), [keywords](keywords.md) |
| `E01xx` | names and bindings | [names and bindings](names-and-bindings.md) |
| `E02xx` | types and control flow | [types](types.md), [expressions](expressions.md) |
| `E03xx` | memory | [memory](memory.md) |
| `E04xx` | functions | [functions](functions.md) |
| `E05xx` | structs and enums | [types](types.md) |
| `E06xx` | traits and generics | [types](types.md#traits) |
| `E07xx` | errors | [errors](errors.md) |
| `E09xx` | concurrency | [concurrency](concurrency.md) |
| `E10xx` | capabilities | [capabilities](capabilities.md) |
| `E12xx` | modules | [modules](modules.md) |
| `E13xx` | compile-time code and attributes | [attributes](attributes.md) |
| `E14xx` | HTML templates | [std/html](https://github.com/tsootr/std-docs/blob/main/html.md#errors) |
| `E15xx` | wire formats | [std/wire](https://github.com/tsootr/std-docs/blob/main/wire.md#the-compatibility-check) |
| `E16xx` | regular expressions | [std/regex](https://github.com/tsootr/std-docs/blob/main/regex.md) |
| `E17xx` | contracts | [contracts](contracts.md) |
| `E18xx` | GPU kernels | [kernels](kernels.md) |
| `E19xx` | system layer | [system layer](system-layer.md) |

Codes are never reused: a code that is retired stays listed with a note.

## General

### E0001

A construct from another language that Tsootr doesn't have, such as `class`, `let` or `async fn`. The message says what to write instead.

```text
error[E0001]: Tsootr has no `let`
  = help: write `val x = …`, or `mut x = …` for a variable that changes
```

Rule: [keywords](keywords.md#words-of-other-languages).

### E0002

The code doesn't follow the [grammar](grammar.md): a token is missing or out of place, or the text isn't a valid token, such as a string with no closing quote or a number with an unknown suffix. The message says what was expected at that position. Parsing goes on after the mistake, so one mistake gives one error. A default for a type parameter of something other than a trait or a function has this code too.

### E0003

The reference describes this part of the language, and the compiler can't do it yet. It says so, because ignoring it would give a program that does something else.

```text
error[E0003]: `@kernel` isn't built yet
```

## Names and bindings

### E0120

A `val` binding is reassigned or mutated, a `mut self` method is called on it, or it is passed to a `mut` parameter with `&`. The same holds for a parameter without `mut` or `own`, for a loop variable, for the value inside an `Rc` or `Arc`, and for a constant such as `Account.LIMIT`. `for mut x in xs`, `match &x` and `&x is …` need an `xs` or `x` that can change. A name for a whole `map[key]` can't change, because the entry may be missing. A name in a pattern changes only with `mut`, and it changes the matched value only with `&` before that value. Something that isn't a variable or a part of one, such as the result of a call or the part `xs[1..3]` of a list, can't be assigned at all.

```text
error[E0120]: `xs` is a `val`
error[E0120]: `Account.LIMIT` is a constant, so it can't be changed
```

Declare the variable with `mut`. Rule: [names and bindings](names-and-bindings.md#bindings). Example: [02](https://github.com/tsootr/book/blob/main/02-basics.md#bindings).

### E0121

A variable is used outside the block that declares it, or before the end of its declaration, as in `val b = b + 1;`.

```text
error[E0121]: `msg` is not in scope here
```

Declare it in the enclosing block, before its first use. Rule: [names and bindings](names-and-bindings.md#scopes). Example: [02](https://github.com/tsootr/book/blob/main/02-basics.md#scoping-rules).

### E0122

An assignment `x = e` to a name that was never declared. Declarations always use `val` or `mut`.

```text
error[E0122]: `total` is not declared
```

Rule: [names and bindings](names-and-bindings.md#bindings). Example: [02](https://github.com/tsootr/book/blob/main/02-basics.md#bindings).

### E0123

A name visible from an enclosing block of the same function is declared again, a capture list has the same name twice, or a loop has the label of a loop around it.

```text
error[E0123]: `total` is already declared on line 2, in an enclosing block
  help: choose another name, or assign to it without `val`
```

Names from the prelude are not affected: a declaration may hide them ([modules](modules.md#imports) rule 13). Rule: [names and bindings](names-and-bindings.md#scopes). Example: [02](https://github.com/tsootr/book/blob/main/02-basics.md#scoping-rules).

### E0124

A name that isn't declared in an enclosing block, in the module, by an import or in the prelude; `self` outside a method, or as a parameter that isn't the first one of a method; or a name that refers to the wrong kind of thing, such as a function or a module where a type is expected, a name in `@derive(…)` that isn't a derive, a trait as the type of an `impl`, an associated type in it, a trait that isn't a capability after `with` or `using`, a variable of the function around a nested function, or an associated type such as `A.Item` that the type doesn't have. The message suggests a similar name in scope.

```text
error[E0124]: no type `Usr` in scope
  help: did you mean `User`?
```

Rule: [names and bindings](names-and-bindings.md#scopes).

### E0125

`main` has a form that a program can't start with: it returns a value (`()` and `Never` have none), it has type parameters, it is a `comptime fn`, it takes something else than the arguments of the command line, or its `with` clause names a capability that the program declares itself, which no system provides.

```text
error[E0125]: `main` can't return a value
  help: write `fn main() -> ()`, `fn main(args: List<Str>) -> ()`, or one of them with `fails`
```

To end a program with an exit code, call `os.exit(code)`. Rule: [names and bindings](names-and-bindings.md#the-entry-point).

### E0126

A name isn't in the style of what it names: `UpperCamel` for types, traits, variants and type parameters, `snake_case` for functions, variables, parameters, fields and modules, and `SCREAMING_SNAKE` for constants.

```text
error[E0126]: `maxSize` isn't in the style of a variable, which is `snake_case`
  help: call it `max_size`
```

A `_` at the start doesn't count. A `val` inside a function is a variable, and only one outside functions is a constant. Rule: [names and bindings](names-and-bindings.md#identifiers).

## Types and control flow

### E0201

A value of one type where another is expected, with no implicit conversion between them: an integer literal where a `Float` is expected, an `Int` where a newtype such as `UserId` is expected, or arguments that don't match explicit type arguments. Also a type argument of the wrong kind: a type where a [length](types.md#length-parameters) is expected, or a length where a type is.

```text
error[E0201]: expected `Float`, found an integer literal
```

Write the value in the expected type (`3.0`) or convert it (`Float(n)`, `Path.from(name)`). Only a literal takes its type from context. Rules: [names and bindings](names-and-bindings.md#literals-and-numbers), [types](types.md#structs). Examples: [02](https://github.com/tsootr/book/blob/main/02-basics.md#bindings), [05](https://github.com/tsootr/book/blob/main/05-structs-and-enums.md#newtypes).

### E0202

A `match` doesn't cover every value of the scrutinee's type. The message shows a value that no arm matches.

```text
error[E0202]: this `match` doesn't cover `.Square(_)`
  help: add an arm for it, or `_ => …` for every remaining case
```

Rule: [expressions](expressions.md#match).

### E0203

The arguments of a call don't fit the parameters: one is missing, there is one too many, a name isn't a parameter, a parameter is given twice, or an argument that is neither named nor the name of a variable comes after one with a name.

```text
error[E0203]: missing argument `name` in the call of `User.new`
```

Rule: [functions](functions.md#arguments).

### E0204

A field, a variant or a method that the type doesn't have: `user.nmae`, `User { nmae: … }`, `Shape.Triangle`, `xs.lenght()`. A method without its `(…)`, `xs.len`, is no field either. A method of a trait counts when the trait is in scope. Also a method with `self` that is called on the name of a type, `User.rename()`, and a function without `self` that is called through its trait, `Default.default()`, where nothing says for which type.

```text
error[E0204]: no field `nmae` on `User`
  help: did you mean `name`?
```

Rules: [types](types.md#structs), [types](types.md#enums), [types](types.md#method-resolution).

### E0205

Something that isn't a function is called: a number, a struct with named fields, a variant without fields, an enum, a trait or a module.

```text
error[E0205]: `count` is an `Int`, not a function
```

Rule: [functions](functions.md#arguments).

### E0206

The `else` block of a `guard` can reach its end. It must leave the enclosing block, with `return`, `fail`, `break`, `continue` or an expression of type `Never`.

```text
error[E0206]: the `else` block of `guard` must leave the enclosing block
  help: end it with `return`, `fail`, `break` or `continue`
```

Rule: [expressions](expressions.md#guard).

### E0207

`break` or `continue` outside a loop, or in a `defer` that it would leave, or `break` with a value in a `for` or `while` loop, whose value is always `()`. Or `return` in an expression that isn't in the body of a function, such as a `comptime` expression or a clause. Or a `return` or an error that would leave a `defer`.

```text
error[E0207]: `break` outside a loop
error[E0207]: `return` can't leave a `comptime` expression
error[E0207]: an error can't leave a `defer`
```

Rules: [`break`](expressions.md#break-continue-and-labels), [`return`](expressions.md#return), [`defer`](memory.md#defer-and-errdefer).

### E0208

A refutable pattern, one that some values don't match, in `val`, in `for` or as a parameter of a closure. Or a pattern in a declaration without a value, which can only declare a name: `mut x: Int;`.

```text
error[E0208]: `val` needs a pattern that matches every value; `some(x)` doesn't match `none`
  help: use `guard … is some(x) else { … }` or `match`
```

Rule: [expressions](expressions.md#patterns).

### E0209

The alternatives of a pattern `p1 | p2` don't bind the same names with the same types.

```text
error[E0209]: `r` is bound in one alternative of the pattern but not in the other
```

Rule: [expressions](expressions.md#patterns).

### E0210

A struct literal leaves out a field that has no default, or gives a field twice. Or a struct or variant pattern without `..` leaves out a field, or has a different number of positional fields than the variant. Or a value of a struct whose fields [share their place](system-layer.md#memory-layout) isn't written with exactly one field.

```text
error[E0210]: missing field `email` in the literal of `User`
error[E0210]: missing field `y` in the pattern of `Point`
  help: add `..` to skip the other fields
```

Rules: [types](types.md#structs), [patterns](expressions.md#patterns).

### E0211

An argument and its parameter disagree about `&`. An argument for a `mut` parameter is written `&place`, where the place is a variable, a field or an element; an argument for any other parameter has no `&`.

```text
error[E0211]: parameter `n` is `mut`: its argument is written with `&`
  help: write `&count`
```

A `&` anywhere else, except in `match &place` and `&place is pattern`, has the same code: a borrow can't be kept in a variable or returned. In these two, the place is a variable or a part of one.

Rules: [functions](functions.md#arguments), [memory](memory.md#parameter-conventions).

### E0212

`yield` is outside the body of a `subscript`, or what it yields isn't a part of `self` or of another parameter. The names of a pattern that looks into such a part can be yielded too. A `subscript` without a parameter besides `self` has the same code. A `subscript` that can end without a `yield`, or run two of them, has the same code.

```text
error[E0212]: `yield` needs a part of a value, such as `self.items[i]`
  help: a computed value has no place to lend: use a method instead
```

Rules: [memory](memory.md#projections).

### E0215

`break` or `continue` with a label, inside a closure or nested function, refers to a loop outside it.

```text
error[E0215]: `break search` is inside a closure; it can't leave the loop `search`
```

Use a `for` loop instead of the closure. Rule: [expressions](expressions.md#break-continue-and-labels). Example: [03](https://github.com/tsootr/book/blob/main/03-control-flow.md#rules).

### E0216

A type alias refers to itself, directly or through other aliases, so it names no type. Or a struct or an enum contains itself, directly or through other types, so its size has no end. Or the size of a struct is needed to find it, as the length of an array in it. Or an associated type is written with itself.

```text
error[E0216]: type alias `Tree` refers to itself
error[E0216]: the associated type `Out` needs itself
```

Use a struct or an enum for a recursive type: `enum Tree { Leaf, Node(Box<Tree>, Box<Tree>) }`. In a recursive type, `Box` or a collection holds the inner values. Rules: [type aliases](types.md#type-aliases), [enums](types.md#enums).

### E0217

A value in a string has a format specifier that doesn't exist, or that its type can't be shown with.

```text
error[E0217]: `zz` isn't a format specifier
error[E0217]: the format specifier `.2` doesn't work on `Int`
  note: decimals are for floats; of a `Str`, they are the number of characters
```

The specifiers and their types: [str](https://github.com/tsootr/std-docs/blob/main/str.md#interpolation-and-formatting).

### E0218

Nothing in the function says what a type is: that of a variable or a value, or a type argument of a call. In `Page.count()`, it can be the one of `Page`: `Page<Int>.count()` says it. The type of a value before `.name`, `?.name`, `+` or `[…]`, of one that is called, that a `for` goes through or that a pattern takes apart, must be known at that place: in `val f = fn(x) => x.name;` the closure has to say it, `fn(x: User) => …`. A declaration without a value needs a type: `val x: Int;`. Or `.Red` stands where no type is expected, so nothing says which enum it belongs to.

```text
error[E0218]: nothing says what the type of `xs` is: only `List<_>` is known
  help: write its type: `xs: List<Int>`, for example
error[E0218]: nothing says which enum `.Red` belongs to
```

Each `_` is a part that isn't known. Later uses count too: after `mut xs = [];`, the call `xs.push(1)` says that `xs` is a `List<Int>`. Rule: [names and bindings](names-and-bindings.md#bindings).

### E0219

A whole number literal is too large or too small for its type, which it takes from its context, or which is `Int` when the context gives none.

```text
error[E0219]: 300 doesn't fit `Int8`
  help: `Int8` holds -128 to 127
```

Choose a type that holds the number. The argument of a conversion has no context, so a number above the largest `Int` needs `val n: UInt = 18446744073709551615;` instead of `UInt(18446744073709551615)`. Rule: [names and bindings](names-and-bindings.md#literals-and-numbers).

### E0220

An arm of a `match` or a `catch` can never run, because the arms before it match all of its values. For a literal or a range, those are the ranges of the earlier arms.

```text
error[E0220]: this arm can never run
  help: the arms before it match all of its values: remove it or move it up
```

Rule: [expressions](expressions.md#match).

### E0221

A pattern that tests a value has the name of a constant. A name in a pattern is a new variable and matches every value, so the pattern wouldn't compare with the constant.

```text
error[E0221]: `LOW` is a constant, and a name in a pattern is a new variable
  help: write `n if n == LOW` to compare with it, or choose another name
```

Rule: [expressions](expressions.md#patterns).

### E0222

The result of a function with `@must_use` is ignored: the call is a statement, also with `try` or `catch` around it.

```text
error[E0222]: the result of `begin` must be used
  = help: write `_ = …;` if you really don't need it
```

Rule: [attributes](attributes.md#attributes-read-by-the-compiler).

## Memory

### E0301

A variable is used after its value was moved, and its type doesn't implement `Copy`. For a type that does, the error is `E0302`, at the earlier use.

```text
error[E0301]: `file` was moved on line 3
```

Move the value at its last use, or let both uses borrow it. Rule: [memory](memory.md#moves). Example: [06](https://github.com/tsootr/book/blob/main/06-memory.md#moves-implicit-on-last-use).

### E0302

A use that needs ownership isn't the last use of the variable, so the value can't be moved there.

```text
error[E0302]: `names` is used later (line 4)
  help: write `names.copy()` to keep an independent copy
```

The other use can be in the same call: a call borrows its arguments until it returns, so it can't also take one of them. The message is then `` `names` is also lent to this call ``.

Rule: [memory](memory.md#moves). Example: [06](https://github.com/tsootr/book/blob/main/06-memory.md#moves-implicit-on-last-use).

### E0303

A value is moved out of something that is only borrowed, or a field is moved out of a type that implements `Drop`.

```text
error[E0303]: cannot move out of `user`: it is borrowed
  help: write `user.copy()`, or declare the parameter as `own user`
```

Rule: [memory](memory.md#moves). Example: [06](https://github.com/tsootr/book/blob/main/06-memory.md#only-an-owner-can-give-a-value-away).

### E0304

A variable is used on a path that hasn't assigned it, or a `val` is assigned a second time.

```text
error[E0304]: `status` isn't assigned on every path to here
```

Rule: [memory](memory.md#initialisation). Example: [06](https://github.com/tsootr/book/blob/main/06-memory.md#zero-initialisation-no-definite-initialisation).

### E0305

A closure that escapes, or one in a chain of iterators, changes a variable of the enclosing function, or a task changes its own copy of a variable.

```text
error[E0305]: this closure outlives the call, so it can't change `total`
```

Return the value from the closure, or share it with `Rc<Cell<T>>`. In a chain of iterators, write a `for` loop or use `fold`. A task returns the value to its `join()`. Rules: [functions](functions.md#captures), [chains](functions.md#closures-in-a-chain), [concurrency](concurrency.md#captures). Example: [04](https://github.com/tsootr/book/blob/main/04-functions.md#capture).

### E0310

A value is mutated while it is borrowed, for example a list changed inside a `for` loop over it.

```text
error[E0310]: cannot mutate `xs` while it is borrowed by the `for` loop (line 2)
```

Rule: [memory](memory.md#exclusivity). Example: [06](https://github.com/tsootr/book/blob/main/06-memory.md#the-law-of-exclusivity).

### E0311

The same variable is passed to two `mut` parameters of one call.

```text
error[E0311]: `xs` passed as `mut` twice in the same call
```

Rule: [memory](memory.md#exclusivity). Example: [06](https://github.com/tsootr/book/blob/main/06-memory.md#the-law-of-exclusivity).

### E0312

A function with [`@no_alloc`](memory.md#functions-that-dont-allocate) can reach an allocation, or a call that the compiler can't follow: of a C function, or of a method without the mark on a value of a trait type or a capability. The error shows the calls that lead there. Also the attribute on a C function, a `comptime fn` or `main`.

```text
error[E0312]: `next_slot` can't allocate, and this does
  --> src/ring.tsr:31:14
   = note: the calls: `next_slot`, `describe`
```

## Functions

### E0410

The argument of a `comptime` parameter isn't known during compilation. Or the name of the field in `sys.offset_of` isn't written as a text. Or the length of an array is negative.

```text
error[E0410]: `n` is not known at compile time
```

Pass a literal, a module-level `val`, a constant such as `Account.LIMIT` or another `comptime` parameter. A larger expression of those needs `comptime`: `f(comptime LIMIT + 1)`. Rule: [functions](functions.md#comptime-parameters). Example: [04](https://github.com/tsootr/book/blob/main/04-functions.md#compile-time-parameters).

### E0411

A `comptime` parameter has a type other than `Int`, `Bool`, an enum without data or a fixed-size array of those. Or a `comptime` parameter in a list of type parameters, a length, has another type than `Int`.

```text
error[E0411]: a `comptime` parameter can't have type `Str`
  help: use `Int`, `Bool`, an enum without data, or a fixed-size array of those
```

Rule: [functions](functions.md#comptime-parameters).

### E0412

A function with `@tailrec` calls itself in a way that can't be a jump. Something is left to do after the call, or the call borrows a value that the function still holds. A function with `@tailrec` that never calls itself has this error too.

```text
error[E0412]: this call isn't the last thing that `sum` does
  = note: `+` needs its result
```

Rule: [functions](functions.md#declarations).

## Traits and generics

### E0601

A method call matches methods of two or more traits in scope, and no method of the type itself. Or a type implements one trait with several type arguments, and nothing says which method, function or constant is meant, or which `From` a literal goes through.

```text
error[E0601]: `name` is ambiguous: `Named.name` and `Shape.name` both apply
error[E0601]: `convert` is ambiguous: `Convert<Int>.convert` and `Convert<Str>.convert` both apply
error[E0601]: `Id` implements `From` for several types of this literal
error[E0601]: `T.Out` is ambiguous: the bounds `Join<T>` and `Join<Int>` both declare it
error[E0601]: `Money.Out` is ambiguous: the traits `Join` and `Split` both declare it
```

Call it through the trait: `Named.name(c)`, `Convert<Int>.convert(c)`. A constant, or a function without `self`, is used in a generic function whose type parameter has only the trait that is meant. A literal is stored in a `val` with its type first. Rules: [types](types.md#method-resolution), [literals](names-and-bindings.md#literals-and-numbers). Example: [09](https://github.com/tsootr/book/blob/main/09-traits-and-generics.md#method-resolution).

### E0602

A method named `copy` or `drop` outside `impl Copy` or `impl Drop`, or a call of `drop`.

```text
error[E0602]: `copy` is reserved for the `Copy` trait
```

Choose another name (`copy_to`). In place of `x.drop()`, write `discard(x)`. Rule: [types](types.md#reserved-method-names). Example: [09](https://github.com/tsootr/book/blob/main/09-traits-and-generics.md#reserved-method-names).

### E0603

`@derive(Show)` on a struct, or on an enum with a variant that carries data.

```text
error[E0603]: `Show` can only be derived for an enum whose variants have no data
  help: write `impl Show for Money { fn show(self) -> Str => … }`, or derive `Debug` for developer output
```

Text for users needs choices a derive can't make. Rule: [built-in types](builtin-types.md#how-values-are-shown), rule 4. Example: [examples/traits/ord.tsr](https://github.com/tsootr/examples/blob/main/traits/ord.tsr).

### E0604

A type doesn't implement a trait that is required of it: by a bound of a generic function or type, by an operator, by `for`, or by string interpolation. Or an associated type isn't the one that a bound gives, such as `Item = Int` in `I: Iterator<Item = Int>`. A trait used as a type, such as `a: Ord`, doesn't satisfy a bound whose methods can't be called on its values, such as `Ord` itself; a note names the method, and the help suggests a type parameter ([types](types.md#dynamic-dispatch)). `@derive` requires traits too: of each field, `Eq` of a type that derives `Ord` or `Hash`, and `Debug` of a type that derives `Error` ([built-in types](builtin-types.md#how-values-are-shown)). So does an `impl`: of the type, the traits that its trait requires, and of each associated type, the bounds that the trait declares ([types](types.md#traits)). A `fails` clause requires `Error` of the types that it names ([errors](errors.md#error-types)).

```text
error[E0604]: `Money` doesn't implement `Ord`
  --> src/main.tsr:12:9
  note: `max` requires `T: Ord`
error[E0604]: `Money` doesn't implement `Eq`
  --> src/main.tsr:7:22
  note: `@derive(Eq)` on `Order` requires it of every field
error[E0604]: `Ticket` doesn't implement `Eq`
  --> src/main.tsr:15:1
  note: `Ord` requires `Eq`
error[E0604]: `I.Item` doesn't implement `Debug`
  --> src/main.tsr:21:9
  note: `{x:?}` requires `Debug`
  help: add `where I.Item: Debug`
```

Implement the trait (`impl Ord for Money { … }`), or derive it when a derive exists. Rules: [types](types.md#generics), [types](types.md#operators).

### E0605

An `impl Trait for Type` block doesn't match the trait: it leaves out a method that has no default body, an associated type that has no default or a constant that has no value, it defines a method, an associated type or a constant that the trait doesn't declare, a constant has another type than the trait declares, or one of its methods has another signature than the trait declares: a different receiver, parameter, convention (`own`, `mut`), return type, `fails` clause or number of type parameters, a bound that the trait's method doesn't have, a default for a parameter or a type parameter, or a capability in its `with` clause that the trait's method doesn't declare. Or an `impl` of `Iterator` defines a method other than `next`. A call uses the default values that the trait declares. Such a capability belongs on the block: `impl Drop for TempFile with Stdio`.

```text
error[E0605]: `impl Show for Money` doesn't define `show`
  help: add `fn show(self) -> Str { … }`
error[E0605]: `next` of `impl Iterator for Countdown` doesn't match the trait: `fn next(mut self) -> Option<Self.Item>`
  note: it returns `Option<Str>`, and the trait's method returns `Option<Int>`
error[E0605]: `impl Iterator for Countdown` can't replace `count`
  note: an `impl` of `Iterator` defines only `Item` and `next`
error[E0605]: the parameter `times` can't have a default value in the `impl` of a trait
  help: a call uses the default value that the trait declares: write it there
```

Rule: [types](types.md#traits).

### E0606

Two implementations of the same trait apply to one type, including one written by hand and one produced by `@derive`.

```text
error[E0606]: `Eq` is implemented twice for `Money`
  note: the other implementation is at src/money.tsr:20:1
```

Rule: [types](types.md#coherence).

### E0607

An `impl Trait for Type` block is in a module that declares neither the trait nor the type. Or an `impl Type` block is in another module than the type.

```text
error[E0607]: `impl Show for List<Point>` must be in the module of `Show` or of `List`
  help: wrap the type in a struct of this module: `struct Points(List<Point>)`
```

Rules: [coherence](types.md#coherence), [methods](types.md#methods).

### E0608

A method is called on a value of a trait type, such as `s: Shape`, that can't be called on one: it has type parameters, no `self` parameter, `Self` in a parameter type or in the `fails` clause, a return type with `Self` inside another type than `Option`, or an associated type that the type doesn't give. A `for` loop over such a value is the same error.

```text
error[E0608]: `merge` can't be called on `Shape`: it takes `Self` as a parameter
error[E0608]: `next` can't be called on `Iterator`: the type doesn't say what `Item` is
  help: give it in the type: `Iterator<Item = …>`
```

Rule: [types](types.md#dynamic-dispatch).

### E0609

`@derive(Plain)` on a type with a field that isn't plain, such as a `Str` or a `List`; or on a type whose values keep an implementation of a capability ([capabilities](capabilities.md#implementations-that-need-capabilities)); or `Plain` implemented by hand. A plain value is copied bit by bit, so it can't own memory. Also `Send` implemented by hand: the compiler finds out from the fields which types are `Send`. Only [system code](system-layer.md#addresses-and-tasks) can write `@system impl Send`, for every type with that name, and when everything but its addresses is `Send`.

```text
error[E0609]: `@derive(Plain)` requires every field to be plain; `name: Str` is not
  help: use `@derive(Copy)` and call `.copy()` where you need a duplicate
```

Rules: [memory](memory.md#plain-types-and-copies), [concurrency](concurrency.md#send). Example: [examples/traits/plain.tsr](https://github.com/tsootr/examples/blob/main/traits/plain.tsr).

## Errors

### E0701

A call to a failing function is neither marked with `try` nor handled with `catch`.

```text
error[E0701]: unhandled failure: `parse_port` fails with `ParseError`
```

Rule: [errors](errors.md#calling-a-failing-function). Example: [08](https://github.com/tsootr/book/blob/main/08-errors.md#propagating-with-try).

### E0702

An error can't leave the function: `fail e`, `try` or a `catch` arm produces an error whose type isn't in the function's error set and converts through `From` to none of its types, or to more than one. A function without a `fails` clause has an empty error set. It is also the error for `context` in a function that fails with something else than `Error`.

```text
error[E0702]: `ParseError` isn't in the error set of `load_config`
  note: `load_config` fails with `IoError`
  help: add it to the `fails` clause, or implement `From<ParseError>` for `IoError`
```

Rule: [errors](errors.md#failing-functions).

### E0703

`fail .Variant` names a variant that no type of the error set has, or that two of them have.

```text
error[E0703]: `.NotFound` is a variant of both `DbError` and `HttpError`
  help: write `DbError.NotFound` or `HttpError.NotFound`
```

Rule: [errors](errors.md#failing-functions).

## Concurrency

### E0901

A variable is mutated by one task and used by another task of the same scope. A `spawn` in a loop starts several tasks.

```text
error[E0901]: `total` is mutated by two tasks in the same scope
  help: use `Atomic<Int>`, a channel, or return values with `join()`
```

Rule: [concurrency](concurrency.md#captures). Example: [13](https://github.com/tsootr/book/blob/main/13-concurrency.md#captures-what-tasks-can-see).

### E0902

A value whose type isn't `Send` would cross into another task, or a closure that captured one is stored, returned or given away as a function value, which any task may use.

```text
error[E0902]: `Rc<Cache>` can't be sent to another task
  help: use `Arc<Cache>` to share it between tasks
```

Rule: [concurrency](concurrency.md#send). Example: [13](https://github.com/tsootr/book/blob/main/13-concurrency.md#send).

### E0903

`spawn` outside a `scope` block and without a `Spawner`, or directly in the body of a task or a closure; or a `Task` or a `Spawner` that is stored, returned, or captured by a closure that outlives the call it is given to, or by a task of another scope.

```text
error[E0903]: `spawn` outside a `scope`
```

Rule: [concurrency](concurrency.md#tasks-and-scopes). Example: [13](https://github.com/tsootr/book/blob/main/13-concurrency.md#rules).

### E0904

An arm of a `select` that doesn't wait for a channel, or a statement in a `race` that isn't a `spawn`.

```text
error[E0904]: a `select` arm waits for `recv` or `send` of a channel
  help: do this work in a task that sends its result through a channel
```

Rule: [concurrency](concurrency.md#channels).

## Capabilities

### E1001

A function calls code that requires a capability, without declaring it in `with` or providing it with `using`. The message shows the chain of calls.

```text
error[E1001]: `fetch_rates` requires capability `Net`
  help: add `with Net` to the signature of `fetch_rates`
```

A `subscript` can't have a `with` clause. Do the work that needs the capability in a method, or provide the capability with `using`.

Creating a value can require a capability too, when an `impl` block of its type has a `with` clause ([capabilities](capabilities.md#implementations-that-need-capabilities)):

```text
error[E1001]: creating `TempFile` requires capability `Stdio`
  help: add `with Stdio` to the signature of `create`
```

The implementations of the system, such as `SystemFs`, can be named only where the real capability is held: in `main` and in an `@integration` test ([capabilities](capabilities.md#the-rights-of-a-program)):

```text
error[E1001]: `load` can't use `SystemFs`: only `main` and `@integration` tests hold the real `Fs`
  help: call `Fs`, which is what the caller provides
```

Rule: [capabilities](capabilities.md#requiring-capabilities). Example: [12](https://github.com/tsootr/book/blob/main/12-capabilities.md#rules).

### E1002

An `impl` block has a `with` clause but implements no trait, or its type isn't a struct or an enum of the same module.

```text
error[E1002]: `with` is written on an `impl` of a trait only
  help: write it on the functions that need it
```

Rule: [capabilities](capabilities.md#implementations-that-need-capabilities). Example: [12](https://github.com/tsootr/book/blob/main/12-capabilities.md#rules).

### E1003

A `test` has a `with` clause, but not the attribute `@integration`. Other tests run without real files, network or clock, so that they give the same result on every machine.

```text
error[E1003]: only an `@integration` test can hold a capability
  help: provide a fake with `using`, or mark the test with `@integration`
```

Rule: [testing](testing.md#test-declarations). Example: [11](https://github.com/tsootr/book/blob/main/11-testing.md#http-and-integration-tests).

## Modules

### E1201

A package imports one of its own modules through its package name instead of `~`.

```text
error[E1201]: a package imports its own modules with `~`
```

`tsootr fix` rewrites the import. Rule: [modules](modules.md#imports). Example: [10](https://github.com/tsootr/book/blob/main/10-modules-and-packages.md#importing-your-own-modules-).

### E1202

An item or a struct field is used outside the places that can see it: a private field is read, set or given in a struct literal in another module, or an item without `pub` is named from another module.

```text
error[E1202]: field `email` of `User` is private to module `~/users`
  help: add `pub` to the field `email`, or `@open` to the struct `User`
```

For a tuple struct, built as `T(…)` or read as `.0`, the help suggests only `@open`, because a positional field can't be marked `pub`:

```text
error[E1202]: the field of `Email` is private to module `~/users`
  help: add `@open` to the struct `Email`, or use a function of `~/users` such as `Email.parse`
```

A signature that more places can see than a type in it is the same error, because its users couldn't name that type:

```text
error[E1202]: `make` is `pub`, but it uses `Hidden`, which is private to module `~/users`
  help: add `pub` to `Hidden`, or let fewer places see `make`
```

The `@open` suggestion appears only when the struct has no `invariant`. If the field is private on purpose, use a function of its module instead, such as a constructor. Rules: [modules](modules.md#visibility), [types](types.md#structs). Example: [10](https://github.com/tsootr/book/blob/main/10-modules-and-packages.md#visibility).

### E1203

`@open` used where it can't apply: on a struct without `pub` or `pub(pkg)`, on a struct with a field that has its own visibility modifier, or on a struct that declares an `invariant`.

```text
error[E1203]: `@open` struct `Range` declares an invariant
  help: an open field can be set from any module, so the invariant can't be kept; remove `@open` and make the fields private
```

Rule: [types](types.md#structs). Example: [05](https://github.com/tsootr/book/blob/main/05-structs-and-enums.md#field-visibility).

### E1204

`tsootr.toml` isn't valid: it isn't valid TOML, a required field is missing, a value has the wrong type or form, a section, a field or a [lint](cli.md#lints) is unknown, a `[[bin]]` names a `main` file that doesn't exist or doesn't declare `main`, or two of them have the same name.

```text
error[E1204]: unknown field `editon` in `[package]`
  help: did you mean `edition`?
```

Rule: [cli](cli.md#tsootrtoml).

### E1205

An import path starts with a name that is neither `std`, `~` nor a package listed in `[dependencies]` or `[dev-dependencies]`. The same code is reported when a file that isn't a test imports a package of `[dev-dependencies]`, and for a package without a `path`, whose code can't be downloaded yet.

```text
error[E1205]: no package `stripe` in the dependencies of this package
  help: add it to `[dependencies]` in `tsootr.toml`
```

Rule: [modules](modules.md#imports).

### E1206

An import path names a module that doesn't exist: no directory at that path contains `.tsr` files.

```text
error[E1206]: no module `~/user` in this package
  help: did you mean `~/users`?
```

The lowercase names of the prelude, such as `log`, stand for modules of the standard library, so using one whose module doesn't exist gives the same error.

Rule: [modules](modules.md#modules).

### E1207

A name listed in an import, `import path.{Name}`, isn't an item of that module.

```text
error[E1207]: no item `Usr` in module `~/users`
  help: did you mean `User`?
```

Rule: [modules](modules.md#imports).

### E1208

An import that nothing in the file uses. The import of a trait, or of a module that declares one, is used when the file calls a method with the name of one of its methods. `tsootr fmt` removes an unused import.

```text
error[E1208]: unused import `json`
```

Importing a module that the prelude already provides, such as `import std/log;`, is never reported. Rule: [modules](modules.md#imports).

### E1209

The modules of a package import each other in a cycle. The message lists the cycle, with the import that closes it.

```text
error[E1209]: import cycle: ~/billing -> ~/users -> ~/billing
  help: move what both modules need into a third module that both import
```

A module that imports itself is the shortest cycle; its items can be used in all its files without an import. Imports in `*_test.tsr` files don't count. Rule: [modules](modules.md#imports).

### E1210

A name is declared twice: two items of one module have the same name, two fields, variants, methods, constants or associated types of one type or trait do, two type parameters of one item do, a method has a type parameter with the name of one of its trait or `impl` block, an import binds a name that another import or an item of the module already binds in the file, two `subscript`s of one type have the same number of parameters, or two tests of one module have the same full name. A derive and an item that isn't a derive may share a name ([attributes](attributes.md#derives)).

```text
error[E1210]: `area` is declared twice in this `impl` block
error[E1210]: `User` is declared twice in module `~/users`
  --> src/users/admin.tsr:3:12
  note: the other declaration is at src/users/user.tsr:5:12
```

Rules: [modules](modules.md#imports), [types](types.md#methods), [type parameters](types.md#generics), [tests](testing.md#test-declarations).

### E1211

The last segment of an import path isn't an identifier, so the module needs a name given with `as`.

```text
error[E1211]: `zstd-sys` isn't a name a module can be bound to
  help: write `import github.com/acme/zstd-sys as zstd;`
```

Rule: [modules](modules.md#imports).

## Compile-time code and attributes

### E1301

An attribute that nothing reads, an attribute written twice on one declaration, a missing required attribute, or an attribute value of the wrong type. A name in `msg` or `source` that isn't a field of the struct or variant. In a derive, a call of `attr` or `has_attr` with a name that the `attrs` clause doesn't declare. Such a call outside the body of a derive is an error too. Also a struct with [`@repr(C)` or `@repr(packed)`](types.md#layout) that has a field whose layout isn't fixed.

```text
error[E1301]: unknown attribute `staus` on variant `NotFound`
```

Rule: [attributes](attributes.md#attributes). Example: [15](https://github.com/tsootr/book/blob/main/15-metaprogramming.md#attributes-read-by-derives).

### E1302

Code that runs during compilation panicked or failed. A failed `comptime assert` is reported at the call that gave the wrong value. Or a constant needs the size of a type whose layout the compiler chooses. It is also the error for an order that an [atomic operation](system-layer.md#memory-access) can't have.

```text
error[E1302]: SIZE must be positive
  --> src/main.tsr:12:13
  note: checked in `fold_blocks` with SIZE = 0
```

Rule: [compile-time code](attributes.md#comptime).

### E1303

Code that runs during compilation took more steps than the budget allows. It may never end, or it needs too much memory, because a large text or list counts as many steps. If it only needs more time, raise `comptime_steps` in `tsootr.toml`.

```text
error[E1303]: the value of `TABLE` took more than 10000000 steps
```

Rule: [compile-time code](attributes.md#comptime).

### E1304

A constant has a type whose values can change, are destroyed, or keep a capability. Or its value is a chain of more than 1000 values inside each other.

```text
error[E1304]: a constant can't hold a `Cell<Int>`
```

Create the value while the program runs, and pass it to the functions that need it. Rule: [compile-time code](attributes.md#comptime).

### E1305

The value of a module-level `val` needs the value itself. Or a `comptime` expression does, or it needs more than 100 others inside each other, as in a function that calls itself with another `comptime` argument without end.

```text
error[E1305]: the value of `A` depends on itself
```

Rule: [compile-time code](attributes.md#comptime).

### E1306

A derive returned code that doesn't parse, or code other than `impl` blocks. Or a derive isn't declared as `derive Name(ty: Type) -> Impl`.

```text
error[E1306]: the derive `Columns` returned code that isn't an `impl` block
```

`tsootr expand` prints the code. Rule: [derives](attributes.md#derives).

### E1307

Code that runs in the program uses a type as a value, contains a `quote`, or uses a `comptime fn` or a function that takes types. All of these exist only during compilation.

```text
error[E1307]: `field_names` runs only during compilation
```

Write `comptime` before the call, or give the result a name with a module-level `val`. Rule: [compile-time code](attributes.md#comptime).

### E1308

The text of a template literal is wrong for its format. The message comes from the format, and the position is the place in the literal that it names.

```text
error[E1308]: `<b>` is never closed
```

Rule: [template literals](attributes.md#template-literals).

### E1309

`comptime.embed_file` or `comptime.embed_bytes` can't put a file into the program: the path isn't a string literal without values, the package has no such file, or `embed_file` names a file that isn't UTF-8 text.

```text
error[E1309]: the package has no file `sql/shema.sql`
  help: the path starts at the directory of `tsootr.toml`
```

Rule: [`comptime`](attributes.md#comptime).

## Contracts

### E1701

A contract or a clause has an effect: it calls a function that requires a capability or can fail, uses `try` or `fail`, or changes a parameter or `result`.

```text
error[E1701]: the contract `known_user` calls `load_user`, which requires capability `Db`
```

Rule: [contracts](contracts.md#restrictions-on-contract-bodies).

### E1702

A parameter of a contract has the convention `mut` or `own`.

```text
error[E1702]: a contract's parameters can't be `mut` or `own`
```

Rule: [contracts](contracts.md#restrictions-on-contract-bodies).

### E1703

A contract calls itself, directly or through other contracts. This includes contracts declared in an `impl` block or a trait.

```text
error[E1703]: the contract `balanced` calls itself through `even`
```

Rule: [contracts](contracts.md#restrictions-on-contract-bodies).

### E1704

An implementation of a trait method adds `requires` clauses.

```text
error[E1704]: `impl Store for Disk` adds `requires` to `put`
  help: put the requirement on the trait's method, or check it in the body
```

Rule: [contracts](contracts.md#contracts-on-trait-methods).

## HTML templates

| Code | Error |
|---|---|
| `E1401` | malformed markup: an unclosed, misnested or unknown element, or a duplicate attribute |
| `E1402` | a value that isn't `ToHtml` inserted in text |
| `E1403` | a value inserted inside `<script>`, `<style>` or an event attribute |
| `E1404` | a URL attribute given a `Str` instead of a `Url` |
| `E1405` | a component call with a missing, unknown or mistyped attribute or slot |

See [std/html](https://github.com/tsootr/std-docs/blob/main/html.md#errors).

## Wire formats

### E1501

A change to a `Wire` type that `wire.lock` records, which old readers or writers can't handle: a field number reused, a field's type changed, a required field added.

Rule and examples: [std/wire](https://github.com/tsootr/std-docs/blob/main/wire.md#the-compatibility-check).

## Regular expressions

### E1601

A `re"…"` literal that isn't a valid pattern, uses an unknown group name, or uses an unsupported feature. See [std/regex](https://github.com/tsootr/std-docs/blob/main/regex.md#the-re-literal).

## System layer

### E1901

`@system` or an import of `std/sys` in a package without `[system] code = true`, or in a single file. A dependency that contains system code and isn't named in `allow`. `@builtin`, or an import of `std/runtime`, outside the standard library. Inside the standard library, `@builtin` on a name the compiler doesn't know, or on a method of a type that isn't built in. Also a `@system` function that is used outside a `@system` block, and the same for reading a field that [shares its place](system-layer.md#memory-layout) with others.

```text
error[E1901]: only a package with `[system] code = true` can contain system code
  help: add it to `tsootr.toml`, or use a package that hides the system code
error[E1901]: `acme/virtio` contains system code, and `kernel` doesn't allow it
  help: after a review, write `allow = ["acme/virtio"]` in the section `[system]`
```

See [system layer](system-layer.md#permission).

### E1902

A type of the system layer (`sys.Ptr<T>`, `sys.Library`, …) in the signature of a public function that isn't `@system`.

```text
error[E1902]: the signature of the public function `page` has an address
  help: hide the address in a type with private fields, or mark the function with `@system`
```

See [system layer](system-layer.md#marks).

### E1905

A `@system` block, function or `impl` without a text that begins with `Safety:`. Before a block or an `impl`, a comment says why it is right. In the documentation of a function, it says what the caller has to make sure of.

```text
error[E1905]: this `@system` block has no `Safety:` comment
  help: write `// Safety: …` before it, and say why nothing can go wrong here
```

See [system layer](system-layer.md#marks).

### E1906

A program for a [target without an operating system](system-layer.md#what-the-target-has) uses something that the target doesn't have: tasks, functions that wait, a system call or a C function, or memory when no function supplies it. The error shows the calls that lead there. Also a call of `sys.start_value()`, of an [instruction](system-layer.md#instructions-of-the-processor) or of `sys.interrupt_entry` in a program for another target.

```text
error[E1906]: `none-x64` has no tasks
  --> src/main.tsr:12:5
  note: `main` calls `work`, which starts a task
```

See [system layer](system-layer.md#what-the-target-has).

### E1907

A function with `@supplies` that has another form than the runtime needs, or that allocates memory. A program for a target without an operating system that has no function for its panics, or two functions that supply the same.

```text
error[E1907]: the program has no function that reports a panic
  help: write `@supplies(panic) fn show_panic(report: sys.PanicReport) -> Never`
```

See [system layer](system-layer.md#functions-that-the-program-supplies).

### E1908

A function with `@interrupt` that has another form than an interrupt needs, or that allocates memory. Also `sys.interrupt_entry` with something else than the name of such a function.

```text
error[E1908]: `on_timer` can't allocate, because an interrupt enters it
  --> src/timer.tsr:12:5
   = note: the calls: `on_timer`, `note_time`
```

See [system layer](system-layer.md#interrupts).

## Calling C

### E1903

`@extern` or `@blocking` where it isn't allowed: in a package without `[interop] c = true`, in the standard library, or on something other than a function of a module without a body, type parameters and `fails`. Also a function without a body and without `@extern`, and a wrong name of a C function.

```text
error[E1903]: only a package with `[interop] c = true` can call C
```

See [calling C](interop.md#declarations).

### E1904

A parameter or a result of a C function has a type that C can't take.

```text
error[E1904]: a C function can't take a `List<Int>`
```

See [calling C](interop.md#types).
