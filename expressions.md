# Expressions and control flow

The rules for conditions, pattern tests, `match`, loops, labels and indexing. The book explains them in [03](https://github.com/tsootr/book/blob/main/03-control-flow.md) and [18](https://github.com/tsootr/book/blob/main/18-writing-libraries.md#bounds-checks). Operators and their precedence are in [operators](operators.md); the grammar is in [grammar](grammar.md).

## Blocks and values

1. `if`, `match`, `loop`, `scope` and blocks are expressions. Their value is described in [names and bindings](names-and-bindings.md#statements).
2. `return`, `fail`, `break`, `continue` and `panic(…)` have the type `Never`, which converts to every type.

## Order of evaluation

1. The parts of an expression are evaluated from left to right, each one completely before the next: operands, items, fields, and the receiver and arguments of a call.
2. Arguments and fields are evaluated in the order in which they are written, also when they are named. The default values of the parameters and fields left out come after them, in the order of the declaration.
3. `&&`, `||`, `??` and `?.` evaluate their right side only when it is needed ([operators](operators.md)).
4. An assignment evaluates the parts of the place on its left first, such as the `i` of `xs[i]`, then the value, and writes last. `x += e` evaluates `e` before it reads `x`.

## `if`

1. The condition has type `Bool`. No other type is accepted in its place.
2. The braces around each branch are required.
3. When `if` is used as a value, `else` is required and both branches have the same type.

## Pattern tests: `is`

1. `expr is pattern` has type `Bool`.
2. The variables bound by the pattern are in scope where the test is known to be true: the `then` branch of an `if`, the rest of an `&&` chain, and the code after a `guard`.
3. They are not in scope in an `else` branch, after `||`, or after `!`.
4. The value is borrowed read-only. `&place is pattern` borrows it exclusively, as `match &place` does: a name written `mut x` in the pattern is a part of the place, and changing it changes the place. The place stays borrowed until the last use of the names.

## `guard`

1. `guard condition else { … }` runs the `else` block when the condition is false.
2. The `else` block leaves the enclosing block on every path, by `return`, `fail`, `break`, `continue` or an expression of type `Never`. A block that can reach its end is an error (`E0206`).
3. Variables bound by an `is` test in the condition are in scope after the `guard`, to the end of the enclosing block.

## `match`

1. The arms of a `match` are exhaustive: every value of the scrutinee's type matches at least one arm. A missing case is an error that names it (`E0202`). An arm that can never run, because the arms before it match all of its values, is an error too (`E0220`). An arm with a guard doesn't count as one that matches. A literal or a range whose values all lie in the ranges of earlier arms is such an arm.
2. Arms are tried in order, and the first matching arm runs. There is no fallthrough.
3. Variant names in patterns resolve against the type of the scrutinee, so they are written without the enum name.
4. An arm body is an expression or a `{ … }` block. Arms are separated by commas, and the comma is optional after a block.
5. When `match` is used as a value, every arm has the same type.
6. `match` borrows its value read-only. `match &place { … }` borrows it exclusively: a name written `mut x` in a pattern is then a part of the place, and changing it changes the place. The place must be able to change (`E0120`), and it must be a variable or a part of one (`E0211`).

### Patterns

| Pattern | Matches |
|---|---|
| literal: `0`, `"GET"`, `'a'`, `true` | an equal value |
| range: `1..=9`, `'a'..='z'` | a value in the range |
| binding: `x` | any value, bound to `x`. See rule 2 below for constants |
| wildcard: `_` | any value, not bound |
| variant: `Card(last4, _)`, `Card(brand: .Visa, ..)` | that variant, with sub-patterns for its fields; `..` skips the others, and without it every field has a sub-pattern (`E0210`) |
| struct with positional fields: `Rgb(r, _, b)`, `Rgb(0, ..)` | a struct whose fields match, in their order; without `..`, every field has a sub-pattern (`E0210`). The fields must be visible (`E1202`) |
| struct without fields, through its module: `stats.EmptyInput` | every value of the struct. A name alone, such as `EmptyInput`, declares a variable instead |
| struct: `User { name, age: 18..=25, .. }` | a struct whose fields match; a field name alone binds it; without `..`, every field is named (`E0210`). The type arguments of a generic struct can be left out |
| tuple: `(0, y)` | a tuple of the same length |
| list: `[]`, `[first, ..]`, `[.., last]`, `[a, b]` | a list or an array of matching length and items. The length of an array is known: `[a, b]` matches every `[Int; 2]`, and a pattern for another length is an error (`E0201`) |
| `none`, `some(p)` | an `Option` value |
| `ok(p)`, `err(p)` | a `Result` value |
| alternatives: `p1 \| p2` | either pattern; each alternative binds the same names with the same types (`E0209`) |
| guard: `p if cond` | `p`, when `cond` is true |
| binding with a sub-pattern: `name @ p` | `p`, and binds the whole value to `name` |

1. A pattern is *refutable* when some value of the type doesn't match it. `val` and `for` accept only irrefutable patterns (`E0208`); `is`, `match`, `catch` arms and `if … is` accept both.
2. A name in a pattern is always a new variable, and matches every value. In the patterns of `match`, `catch`, `is` and the [assertions](testing.md#assertions), it can't be the name of a constant that the file declares or imports (`E0221`). To compare with a constant, use a guard:

   ```tsootr compile_fail E0221
   val LOW: Int = 1;

   fn name(level: Int) -> Str => match level {
       LOW => "low",
       _ => "high",
   };

   fn main() -> () { println(name(LOW)); }
   ```

   Here `n if n == LOW => "low"` is right.
3. A name may stand for a different part of the value in each alternative, as `s` does in `Name(s) | Entry(_, s)`. In an arm of a `match` or a `catch`, it is used like every other name. After `is`, it is a copy of the part, so its type is [copied implicitly](memory.md#plain-types-and-copies) (`E0604`), and it can't be `mut` (`E0209`).

## Loops

1. `for pattern in expr` iterates over a value whose type implements `Iterable` ([std/iter](https://github.com/tsootr/std-docs/blob/main/iter.md)).
2. `for x in coll` borrows `coll` read-only for the whole loop, and mutating `coll` in the body is an error (`E0310`). `for mut x in coll` borrows it exclusively, so a list, a map or an array must be a variable that can change (`E0120`), and gives each element as a mutable projection ([memory](memory.md#exclusivity)). `for x in own coll` moves each element out of a list or an array, and the elements that the loop doesn't reach are destroyed when it ends. After `for mut` over any other value, each element is a variable of the loop.
3. A loop over a map gives each key with its value: `for (key, value) in map`. Both are borrowed where they are, and nothing is copied. With `for mut (key, value) in map`, the value can change and the key can't (`E0120`). One name for the pair, `for entry in map`, is a copy of the key and the value, so both types implement `Copy`; `for mut entry in map` is an error (`E0120`).
4. A loop variable can't be reassigned.
5. `while condition { … }` tests a `Bool` before each pass. `loop { … }` repeats until `break`, `return` or `fail`.
6. `for` and `while` have the value `()`. A `loop` has the type of its `break value` expressions, or `Never` when it has no `break`.

## `break`, `continue` and labels

1. `break` leaves the innermost loop; `continue` starts its next pass. Either one outside a loop is an error (`E0207`), and so is one in a `defer` that would leave the `defer`.
2. A label is written as `name:` immediately before `for`, `while` or `loop`. Label names follow the rules for variable names.
3. `break name` and `continue name` refer to the loop with that label, which encloses them in the same function. A name that no such loop has is an error (`E0124`). A nested loop can't reuse the label of an enclosing loop (`E0123`).
4. A label isn't visible inside a closure or a nested function: `break name` in a closure is an error (`E0215`).
5. `break value` and `break name value` give a value to a `loop`. They are errors in `for` and `while` (`E0207`).
6. In `break name value`, the value starts with a name, a literal, a keyword or `!`. A value that starts with a sign, such as `(`, `[`, `.` or `-`, goes on with the name instead: `break outer - 1` computes `outer - 1`. Give such a value a name first.
7. A label that no `break` or `continue` uses triggers the warning `unused-label`.

## `return`

1. `return` without a value returns `()`. `return e` returns `e`, which has the declared return type. It can't leave an expression that isn't in the body of a function: a `comptime` expression, a contract or a clause, or the value of a constant, a field or a parameter (`E0207`). It can't leave a [`defer`](memory.md#defer-and-errdefer) either.
2. In a function that `fails`, `fail e` ends the function with the error `e` ([errors](errors.md)).

## Arrays of one value

1. `[value; count]` is an array with `count` items. `value` is evaluated once, and each item is a copy of it, so its type implements `Copy` (`E0604`). `count` is a [length](types.md#length-parameters).
2. In `[none; count]`, where `none` itself is written, every item is `none`, and the type doesn't need `Copy`. This holds for no other value, also not for a variable that contains `none`.

   ```tsootr
   struct Task { name: Str }

   mut tasks: [Option<Task>; 8] = [none; 8];
   tasks[2] = some(Task { name: "shell" });
   ```

## Indexing and bounds checks

1. `xs[i]` on a list, an array or `Bytes` panics when `i` is outside `0..len`. Map lookups return an `Option` instead ([std/map](https://github.com/tsootr/std-docs/blob/main/map.md)).
2. Every check is performed unless the compiler proves it unnecessary. *Planned*: the compiler removes the check in these cases, and is required to:
   1. iteration with `for` or an iterator over a collection, including `chunks_exact(n)`;
   2. a range loop `for i in 0..xs.len()` that indexes `xs` with `i`, when `xs` isn't changed in the loop;
   3. a constant index into a fixed-size array;
   4. an index whose range is known from its type or a mask: a `Byte` into a `[T; 256]`, `x & 255`, `x >> 24` on a `UInt32`;
   5. accesses covered by an earlier `guard` or `assert` on the same index and length;
   6. reads at constant positions below `n` inside a chunk of `chunks_exact(n)`.
3. There is no unchecked index. *Planned*: `tsootr build --report=bounds` lists the checks that remain inside loops ([cli](cli.md)).
4. `xs[a..b]` on a list or an array is a new `List` with copies of the elements in the range, whose type implements `Copy` (`E0604`). On a `Str` it is the text between two byte positions. A range outside the length panics. Between the brackets, the start or the end may be left out: `xs[1..]`, `xs[..n]`, `xs[..]`. Everywhere else a range has both (`E0201`). Because the part is a new value, nothing can be changed through it: `xs[1..3].sort()` and `xs[1..3] = ys` are errors (`E0120`).
