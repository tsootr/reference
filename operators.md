# Operators

The operators of the language, their precedence and their rules. The book explains arithmetic in [02](https://github.com/tsootr/book/blob/main/02-basics.md#arithmetic-and-overflow) and the traits behind operators in [09](https://github.com/tsootr/book/blob/main/09-traits-and-generics.md#operator-traits).

## Precedence

From the operators that bind most tightly to those that bind least:

| Level | Operators | Associativity | Notes |
|---|---|---|---|
| 1 | `.` `?.` `()` `[]` | left | member access, optional chaining, call, index |
| 2 | prefix `-` `!` `~` `&` | right | negation, logical NOT, bitwise NOT, [mutation marker](#the-two-meanings-of-) |
| 3 | `*` `/` `%` `*%` | left | `*%` wraps around |
| 4 | `+` `-` `+%` `-%` | left | `+%` and `-%` wrap around |
| 5 | `<<` `>>` | left | shifts |
| 6 | `&` | left | bitwise AND |
| 7 | `^` | left | bitwise XOR |
| 8 | `\|` | left | bitwise OR |
| 9 | `..` `..=` | none | ranges |
| 10 | `==` `!=` `<` `<=` `>` `>=` `is` `in` | none | comparisons and tests |
| 11 | `&&` | left | logical AND |
| 12 | `\|\|` | left | logical OR |
| 13 | `??` | right | value for a missing `Option` |
| 14 | `catch` | left | error handling ([08](https://github.com/tsootr/book/blob/main/08-errors.md)) |
| 15 | `try` `fail` `return` `spawn` (prefix) | right | apply to the whole expression to their right |

`=` and the compound assignments `+=` `-=` `*=` `/=` `%=` `+%=` `-%=` `*%=` `&=` `|=` `^=` `<<=` `>>=` have no level, because they form statements.

1. An operator without associativity doesn't chain: `a < b < c` and `a == b == c` are errors (`E0002`). Write `lo <= x && x <= hi`, or `x in lo..=hi`.
2. The bitwise operators bind more tightly than comparisons: `flags & MASK != 0` means `(flags & MASK) != 0`.
3. Arithmetic binds more tightly than shifts: `1 << n + 1` means `1 << (n + 1)`.
4. A prefix operator binds more tightly than every operator between two operands: `!a == b` means `(!a) == b`. The opposite of a test needs parentheses: `!(x is none)`, `!(x in xs)`.

## Logical operators

| Operator | Result |
|---|---|
| `!a` | `true` when `a` is `false` |
| `a && b` | `true` when both are `true` |
| `a \|\| b` | `true` when at least one is `true` |

```tsootr
val (signed_in, hidden, is_admin) = (true, true, false);
val visible = !hidden || is_admin;
println("{signed_in && visible} {visible}");
// Output: false false
```

1. The operands and the result have type `Bool`. No other type is accepted in its place (`E0201`).
2. `a && b` evaluates `b` only when `a` is `true`, and `a || b` evaluates `b` only when `a` is `false`.
3. There is no `&&=` and no `||=`.
4. `and`, `or` and `not` aren't operators. Written as one, they are an error that gives the symbol to use (`E0001`). They stay ordinary names elsewhere, such as in `opt.or(other)` ([keywords](keywords.md#words-of-other-languages)).

## Bitwise operators

| Operator | Result |
|---|---|
| `~a` | every bit of `a` changed |
| `a & b` | the bits set in both |
| `a \| b` | the bits set in one or both |
| `a ^ b` | the bits set in exactly one |
| `a << n` | the bits of `a` moved up by `n` |
| `a >> n` | the bits of `a` moved down by `n` |

```tsootr
val READ = 1 << 0;
val WRITE = 1 << 1;

val flags = READ | WRITE;
println(flags & WRITE != 0);
println(flags & ~WRITE);
println(0x5432 >> 12);
// Output:
// true
// 1
// 5
```

1. The operands are integers. `Bool` isn't accepted (`E0201`): use `&&`, `||` and `!`, or `!=` for "exactly one".
2. Both operands of `&`, `|` and `^` have the same type, which is the type of the result. Nothing is converted (`E0201`).
3. The right operand of a shift is an `Int`, whatever the type of the left one. The result has the type of the left one.
4. A shift by a negative number, or by at least as many bits as the type has, panics.
5. The bits that a shift moves out are lost, and this isn't an overflow: for a `UInt8`, `0b1100_0001 << 1` is `0b1000_0010`.
6. `<<` fills with zeros. `>>` fills with zeros for an unsigned type and with copies of the sign bit for a signed type, so that `-8 >> 1` is `-4`.
7. Operations without a symbol, such as `rotate_left` and `count_ones`, are methods ([std/math](https://github.com/tsootr/std-docs/blob/main/math.md#bits-and-bytes)).

## Symbols with two meanings

The place of a symbol decides its meaning. Types and spaces play no part in it.

### The two meanings of `&`

1. Between two operands, `&` is bitwise AND. Before an operand, it is the mutation marker: `f(&x)` lends `x` to a `mut` parameter, and `match &x` and `&x is p` match a place that can change.
2. The marker is allowed only before the argument of a `mut` parameter and before a value that is matched (`E0211`).

### `|` in patterns

1. In a pattern, `|` separates alternatives. After `is`, it therefore belongs to the pattern: `x is 1 | 2` tests for both values. A pattern contains no operators, so a bitwise OR can't be meant there.
2. `||` always ends a pattern: `x is 1 | 2 || done` means `(x is 1 | 2) || done`.

### `>>` and type arguments

1. Inside type arguments, `>>` closes two lists, as in `List<List<Int>>`. The [grammar](grammar.md#ambiguity-notes) says when a `<` in an expression starts type arguments. Everywhere else, `>>` is a shift.

### `~` in imports

1. At the start of an import path, `~` names the current package: `import ~/users;`. In an expression it is bitwise NOT.

## Arithmetic

1. Integer arithmetic that overflows panics. `+%`, `-%` and `*%` wrap around instead.
2. *Planned*: [`Decimal`](https://github.com/tsootr/std-docs/blob/main/math.md#decimal) has `+`, `-` and `*` but no `/`. A division states its scale and rounding: `a.div(b, scale: 2)`.
3. `Float` follows IEEE 754, so `NaN` isn't equal to itself. The operators `<`, `<=`, `>` and `>=` are false when one side is `NaN`. In generic code, where they use `Ord`, `NaN` comes after every number and equals itself, so that sorting works. A total order that also tells `-0.0` from `0.0` is available through `.total_cmp()`, and `Float` doesn't implement `Hash`, so it can't be the key of a map (`E0604`).

## Assignment

1. An assignment is a statement and has no value: `if x = 5 { … }` is an error (`E0002`).
2. `x op= e` means `x = x op e`, except that the place `x` is evaluated once ([order of evaluation](expressions.md#order-of-evaluation)).
3. There is no `++` and no `--`. Write `i += 1`.

## Operators for your own types

1. A type gets `+ - * / %`, unary `-`, `==` and `!=`, the comparisons, `[]` and `in` by implementing their [traits](builtin-types.md#core-traits). `!=` comes with `Eq`, and the comparisons with `Ord`.
2. No other operator can be implemented, the logical and bitwise ones included.

## Special tokens

| Token | Use |
|---|---|
| `->` | return type |
| `=>` | match, select or catch arm; body of a short closure (`fn(u) => u.active`) |
| `@` | attribute; binding in a pattern (`p @ Point { .. }`) |
| `..` | range; rest in patterns and struct update |
| `< >` | generic parameters and type arguments (`List<Int>`, `fn max<T: Ord>`, `json.decode<User>(s)`) |
| `[ ]` | list and map literals, indexing, capture lists, `[T; N]` arrays (never generics) |
| `{ }` | blocks, struct literals, interpolation in strings |
| `_` | wildcard, discard |
| `;` | end of a statement ([02](https://github.com/tsootr/book/blob/main/02-basics.md#statements-and-semicolons)) |
| `,` | separator in fields, variants, arms, arguments and literals (a trailing comma is allowed) |

## Design rationale

- **Symbols instead of words and methods.** System code works with flags, masks and registers all the time, and `(a >> 8) ^ (b & 0xFF)` is easier to check than a chain of method calls. The symbols are those of C, so most people who write system code know them. With `|` and `&` for bits, `||` and `&&` for logic follow the same pattern.
- **Precedence.** In C, `flags & MASK != 0` means `flags & (MASK != 0)`, a well-known source of bugs. Tsootr uses the order of Rust, where the bitwise operators come before the comparisons.
- **No logic on integers and no bits on `Bool`.** Writing `&` for `&&` is then always a type error, never a different program.
- **Shifts panic.** Processors disagree about a shift by too many bits, and C leaves it undefined. Tsootr treats it as a mistake, like an overflow.
