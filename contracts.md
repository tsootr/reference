# Contracts

The rules for contract declarations, clause lists, invariants and checking. The book explains them in [16](https://github.com/tsootr/book/blob/main/16-contracts.md).

## Declarations

1. `contract name(params) = expr else "message";` declares a contract whose body is one `Bool` expression. The `else` part is optional.
2. `contract name(params) { clause; clause; … }` declares a contract whose body is a list of clauses, each a `Bool` expression optionally followed by `else "message"`. The contract holds when every clause holds. A block contract contains clauses only, no statements.
3. A contract's result type is `Bool` and is never written.
4. A contract may have type parameters and bounds, and may be `pub`, like a function.
5. A contract declared in an `impl` block or a trait takes `self` and is called like a method: `x.name(…)`.
6. The message of `else` is an interpolated string that may use the parameters. It appears in the violation report.

### Restrictions on contract bodies

1. A contract has no `with` clause, and calls only other contracts and functions without a `with` clause (`E1701`).
2. Its parameters use the default convention: `mut` and `own` are errors (`E1702`).
3. A contract has no `fails` clause and uses neither `try` nor `fail`, and calls no function that can fail (`E1701`). A panic while evaluating a contract counts as a violation.
4. A contract doesn't call itself, directly or through other contracts (`E1703`). This includes contracts declared in an `impl` block or a trait.
5. A contract changes nothing: it doesn't assign to a parameter and doesn't pass one to a `mut` parameter (`E1701`). It borrows its parameters, so it can't give them away (`E0303`).

## Clause lists

1. `requires` and `ensures` each take a clause list: clauses separated by commas. `invariant` takes one clause. A clause is a `Bool` expression or a contract call, optionally followed by `else "message"`.
2. A function may have several `requires` and several `ensures` clauses; they combine as one list each.
3. In `ensures`, `result` denotes the success value of the function, and `old(expr)` denotes the value of `expr` when the function was entered. `expr` may use the parameters, but not `result` or a variable of the clause (`E0124`). `old(…)` can't be in a `comptime` expression or in a closure with a capture list (`E0124`). A value that isn't plain is copied explicitly: `old(self.items.copy())` (`E0303`).
4. In a function with a `fails` clause, `ensures` is checked only when the function succeeds.
5. A clause follows the restrictions on contract bodies: it calls no function that requires a capability or can fail, uses neither `try` nor `fail`, and changes no parameter and no `result` (`E1701`). `return` can't leave it (`E0207`).
6. The function has taken the values of its `own` parameters. An `ensures` clause that names one is an error (`E0301`), unless its type is copied implicitly, as numbers and `Str` are. `old(…)` keeps what the clause needs.
7. The order is: the `requires` clauses in the order of the source, the `old(…)` expressions, the body with its `defer` actions, the invariant of `self` after a `mut self` method, then the `ensures` clauses in the order of the source.

## Type invariants

1. `invariant clause,` in a struct declaration states a clause about its values. A struct may have several. Fields can be named directly or through `self`.
2. An invariant is checked after a value is built (by a literal or a constructor function) and after each `mut self` method of the type returns, also when it returns an error and when another method of the type called it.
3. An invariant isn't checked after `drop`, after a panic, or after a field was changed outside a `mut self` method.
4. An invariant follows the restrictions on contract bodies.

## Contracts on trait methods

1. `requires` and `ensures` on a trait method apply to every implementation.
2. An implementation may add `ensures` clauses but not `requires` clauses (`E1704`).
3. The clauses of the trait apply however the implementation is called: on a value of its own type, through a type parameter, on a value of a trait type, or as a capability. They are checked around those of the implementation.

## Contracts as functions

1. Outside clause positions, a contract is called like a function and returns a `Bool`.
2. Such a call always runs, whatever the checking mode.

## Checking

A contract says what has to be true. Checking it while the program runs is an aid for development, and release builds don't do it. A command that proves contracts without running the program, `tsootr verify`, is *planned*. When it is mature, it replaces the checks of this section, and the declarations stay as they are.

| Clause | Checked | A violation blames |
|---|---|---|
| `requires` | when the function is entered | the caller |
| `ensures` | when the function succeeds | the function |
| `invariant` | after building a value and after each `mut self` method | the type's module |

1. A violation is a panic ([errors](errors.md#panics)) with a [report](#the-report) that names the failing clause, its message, the values of the parameters and the party blamed.
2. A violation can't be caught with `catch` and is never part of a `fails` clause.
3. The checking mode is set with `tsootr build --contracts=all|pub|none`, and with the same flag of `tsootr run`:

   | Mode | Default for | Clauses checked |
   |---|---|---|
   | `all` | debug builds, `tsootr run`, `tsootr test`, `tsootr fuzz` | every clause |
   | `pub` | nothing: on request | the `requires` clauses of `pub` functions |
   | `none` | release builds | none |

   A release build always has the mode `none`: `--release` and `--contracts` can't be used together (*planned*, with release builds).

4. Removing the checks doesn't change the behaviour of a program in which no contract is violated, because contracts have no side effects. `old(expr)` is evaluated only in builds that check the `ensures` clause using it.
5. A method of a trait counts as `pub` when the trait is.
6. Code that runs during compilation checks every clause. A violation there makes the constant an error (`E1302`).

### The report

```text
panic: contract violated: requires `positive(amount)` of `Account.withdraw`
  clause:   n > 0 (contract `positive`, src/contracts.tsr:1)
  values:   amount = -5
  caller:   src/api/payments.tsr:48:17  <- blamed
  callee:   src/bank/account.tsr:22:8
```

1. The first line gives the clause as written in the function, the trait or the type.
2. `clause` is there when that clause is a call of a contract. It gives the clause of the contract that failed. When that one is again a call of a contract, the report goes on into it.
3. `message` gives the text of `else`. When several of these clauses have one, the innermost comes first.
4. `values` gives the parameters that the clause on the first line uses, and `result`, as `Debug` shows them. A value whose type has no `Debug` is left out.
5. When the evaluation of a clause panics, `panic` gives the message of that panic, in place of the three lines above.
6. For `requires`, `caller` is the place of the call. For `ensures`, `function` is the function, and for `invariant`, `type` is the type. A caller in the standard library is replaced by the first one outside it.
