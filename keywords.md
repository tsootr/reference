# Keywords

## Reserved keywords

These words can't be used as names of variables, parameters, types, modules or labels.

One exception keeps APIs readable: a reserved keyword may name a function, a method or a field, which is then always written after `.`: `cmd.spawn()`, `tile.where(mask, a, b)`, `ct.select(c, a, b)`, `FakeNet.new().fail(host, e)`. Such a function can't be called by its bare name.

| Keyword | Meaning | Chapter |
|---|---|---|
| `as` | import alias, named scope (`scope as s`) | [10](https://github.com/tsootr/book/blob/main/10-modules-and-packages.md), [13](https://github.com/tsootr/book/blob/main/13-concurrency.md) |
| `bench` | benchmark declaration (*planned*) | [11](https://github.com/tsootr/book/blob/main/11-testing.md) |
| `break` `continue` | loop control | [03](https://github.com/tsootr/book/blob/main/03-control-flow.md) |
| `capability` | marks a trait as a capability | [12](https://github.com/tsootr/book/blob/main/12-capabilities.md) |
| `catch` | handle an error | [08](https://github.com/tsootr/book/blob/main/08-errors.md) |
| `comptime` | compile-time evaluation, compile-time parameters, length parameters | [15](https://github.com/tsootr/book/blob/main/15-metaprogramming.md), [04](https://github.com/tsootr/book/blob/main/04-functions.md#compile-time-parameters), [09](https://github.com/tsootr/book/blob/main/09-traits-and-generics.md#length-parameters) |
| `contract` | reusable predicate declaration | [16](https://github.com/tsootr/book/blob/main/16-contracts.md) |
| `defer` `errdefer` | scope-exit actions | [06](https://github.com/tsootr/book/blob/main/06-memory.md) |
| `derive` | declare a derive | [15](https://github.com/tsootr/book/blob/main/15-metaprogramming.md) |
| `else` | branch alternative; message of a contract clause | [03](https://github.com/tsootr/book/blob/main/03-control-flow.md), [16](https://github.com/tsootr/book/blob/main/16-contracts.md) |
| `enum` | sum type | [05](https://github.com/tsootr/book/blob/main/05-structs-and-enums.md) |
| `fail` | return an error | [08](https://github.com/tsootr/book/blob/main/08-errors.md) |
| `fails` | declare a function's error set | [08](https://github.com/tsootr/book/blob/main/08-errors.md) |
| `false` `true` | `Bool` literals | [02](https://github.com/tsootr/book/blob/main/02-basics.md) |
| `fn` | function declaration, function type `fn(T) -> U`, closure `fn(x) => …` | [04](https://github.com/tsootr/book/blob/main/04-functions.md) |
| `for` `in` `while` `loop` | loops | [03](https://github.com/tsootr/book/blob/main/03-control-flow.md) |
| `fuzz` | fuzz target (*planned*) | [11](https://github.com/tsootr/book/blob/main/11-testing.md) |
| `guard` | early exit | [03](https://github.com/tsootr/book/blob/main/03-control-flow.md) |
| `if` | conditional | [03](https://github.com/tsootr/book/blob/main/03-control-flow.md) |
| `impl` | implementation block | [05](https://github.com/tsootr/book/blob/main/05-structs-and-enums.md), [09](https://github.com/tsootr/book/blob/main/09-traits-and-generics.md) |
| `import` | import a module | [10](https://github.com/tsootr/book/blob/main/10-modules-and-packages.md) |
| `is` | pattern test (`x is some(v)`) | [03](https://github.com/tsootr/book/blob/main/03-control-flow.md) |
| `match` | pattern matching | [03](https://github.com/tsootr/book/blob/main/03-control-flow.md) |
| `mut` | mutable variable declaration; exclusive mutable borrow convention (`mut x: T`, `mut self`, `for mut x in`) | [02](https://github.com/tsootr/book/blob/main/02-basics.md), [06](https://github.com/tsootr/book/blob/main/06-memory.md) |
| `none` | empty optional | [08](https://github.com/tsootr/book/blob/main/08-errors.md) |
| `parallel` | data-parallel `for` | [13](https://github.com/tsootr/book/blob/main/13-concurrency.md) |
| `pub` | visibility | [10](https://github.com/tsootr/book/blob/main/10-modules-and-packages.md) |
| `quote` | syntax quotation in derives | [15](https://github.com/tsootr/book/blob/main/15-metaprogramming.md) |
| `return` | return from function | [04](https://github.com/tsootr/book/blob/main/04-functions.md) |
| `scope` | structured concurrency scope | [13](https://github.com/tsootr/book/blob/main/13-concurrency.md) |
| `select` | wait on multiple channel operations | [13](https://github.com/tsootr/book/blob/main/13-concurrency.md) |
| `self` `Self` | receiver / implementing type | [05](https://github.com/tsootr/book/blob/main/05-structs-and-enums.md) |
| `own` | ownership-taking convention (`own x: T`, `own self`, `for x in own xs`) | [06](https://github.com/tsootr/book/blob/main/06-memory.md) |
| `spawn` | start a task | [13](https://github.com/tsootr/book/blob/main/13-concurrency.md) |
| `struct` | product type | [05](https://github.com/tsootr/book/blob/main/05-structs-and-enums.md) |
| `subscript` | user-defined projection | [06](https://github.com/tsootr/book/blob/main/06-memory.md) |
| `test` | test declaration | [11](https://github.com/tsootr/book/blob/main/11-testing.md) |
| `trait` | interface | [09](https://github.com/tsootr/book/blob/main/09-traits-and-generics.md) |
| `try` | propagate an error | [08](https://github.com/tsootr/book/blob/main/08-errors.md) |
| `type` | type alias / associated type | [05](https://github.com/tsootr/book/blob/main/05-structs-and-enums.md) |
| `using` | provide capabilities | [12](https://github.com/tsootr/book/blob/main/12-capabilities.md) |
| `val` | immutable binding (compile-time evaluated at module level) | [02](https://github.com/tsootr/book/blob/main/02-basics.md) |
| `where` | generic constraints; property-test filters | [09](https://github.com/tsootr/book/blob/main/09-traits-and-generics.md), [11](https://github.com/tsootr/book/blob/main/11-testing.md) |
| `with` | declare required capabilities | [12](https://github.com/tsootr/book/blob/main/12-capabilities.md) |
| `yield` | yield a projection from a `subscript` | [06](https://github.com/tsootr/book/blob/main/06-memory.md) |

## Contextual keywords

These words are keywords only in specific positions and can otherwise be used as identifiers.

| Word | Context |
|---|---|
| `requires` `ensures` | after a function signature (clause lists, see [16](https://github.com/tsootr/book/blob/main/16-contracts.md)) |
| `invariant` | inside a struct body |
| `group` | after `test` |
| `measure` | inside a `bench` block: `measure { … }` (*planned*) |
| `timeout` | `timeout(d) { … }`, a scope with a deadline ([13](https://github.com/tsootr/book/blob/main/13-concurrency.md)) |
| `race` | `race { … }`, a scope that keeps the first result ([13](https://github.com/tsootr/book/blob/main/13-concurrency.md)) |
| `any` | `for (x: T) in any [where …]` in property tests |
| `after` `default` | `select` arms |
| `pkg` | `pub(pkg)` |
| `old` `result` | inside `ensures` |
| `context` | after a `try` expression: `try f() context "msg"` |
| `some` `ok` `err` | patterns and constructors of `Option`/`Result` (they are ordinary prelude functions/variants) |

## Reserved method names

These are ordinary identifiers everywhere except as **method names**. Only their trait may define a method with that name ([09](https://github.com/tsootr/book/blob/main/09-traits-and-generics.md#reserved-method-names)).

| Name | Only in | Reason |
|---|---|---|
| `copy` | `impl Copy for T` | `x.copy()` always means "duplicate this value" (visible cost) |
| `drop` | `impl Drop for T` | called only by the compiler, at end of scope |

## Words of other languages

These words mean something in other languages and nothing in Tsootr: `async`, `await`, `class`, `extends`, `macro`, `unsafe`, `gen`, `actor`, `effect`, `static`, `const`, `let`, `var`, `inout`, `sink`, `dyn`, `and`, `or`, `not`. They are ordinary names: a variable may be called `class`, and a module `gen`.

A construct of another language with one of these words is an error (`E0001`) that says what to write instead. The compiler recognises it by what follows the word, as in `class Account` or `let x`:

```
error[E0001]: Tsootr has no classes
  --> src/main.tsr:3:1
   |
 3 | class Account {
   | ^^^^^
   = help: use `struct Account { … }` with `impl Account { … }`; for types that share functions, use a `trait`
```

| Written | In Tsootr |
|---|---|
| `let x = 1`, `var x = 1` | `val x = 1`, or `mut x = 1` for a variable that changes ([02](https://github.com/tsootr/book/blob/main/02-basics.md)) |
| `if let some(x) = value` | `if value is some(x)` ([03](https://github.com/tsootr/book/blob/main/03-control-flow.md)) |
| `static X = 1`, `const X = 1` | `val X = 1` outside functions |
| `static fn` | a function without `self` in an `impl` block ([05](https://github.com/tsootr/book/blob/main/05-structs-and-enums.md)) |
| `class A` | `struct A`, `impl A` and `trait` ([05](https://github.com/tsootr/book/blob/main/05-structs-and-enums.md), [09](https://github.com/tsootr/book/blob/main/09-traits-and-generics.md)) |
| `struct A extends B` | a field of type `B`, or a `trait` for the functions they share |
| `trait A extends B` | `trait A: B` |
| `async fn`, `await f()`, `f().await` | `fn` and `f()`: any function can wait ([13](https://github.com/tsootr/book/blob/main/13-concurrency.md)) |
| `async { … }` | `spawn { … }` inside a `scope` |
| `actor A` | a task that owns the data and receives from a channel ([13](https://github.com/tsootr/book/blob/main/13-concurrency.md)) |
| `effect A` | `capability trait A` ([12](https://github.com/tsootr/book/blob/main/12-capabilities.md)) |
| `macro a` | a function, a `comptime` function, or a `derive` ([15](https://github.com/tsootr/book/blob/main/15-metaprogramming.md)) |
| `gen fn` | a type that implements `Iterator` |
| `unsafe { … }`, `unsafe fn` | nothing: only the [system layer](system-layer.md) has such code |
| `inout x: T`, `sink x: T` | `mut x: T`, `own x: T` ([06](https://github.com/tsootr/book/blob/main/06-memory.md)) |
| `dyn Shape` | `Shape`: the name of a trait is a type ([09](https://github.com/tsootr/book/blob/main/09-traits-and-generics.md)) |
| `a and b`, `a or b`, `not a` | `a && b`, `a \|\| b`, `!a` ([operators](operators.md#logical-operators)) |
