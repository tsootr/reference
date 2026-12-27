# Functions

The rules for declarations, signatures, arguments, `comptime` parameters, closures and function types. The book explains them in [04](https://github.com/tsootr/book/blob/main/04-functions.md). Parameter conventions are defined with the memory model in [memory](memory.md#parameter-conventions).

## Declarations

1. A function declaration writes the type of every parameter and the return type, `-> ()` included (`E0002`). Types are never inferred across a function boundary.
2. The clauses after the return type come in this order, each at most once: `fails E1, E2`, `with C1, C2`, `where …`, then any number of `requires …` and `ensures …` clauses.

   | Clause | Rules |
   |---|---|
   | `fails` | [errors](errors.md) |
   | `with` | [capabilities](capabilities.md) |
   | `where` | [types](types.md#generics) |
   | `requires`, `ensures` | [contracts](contracts.md) |

3. A body is a block `{ … }`, or `=> expr;` for a single expression. A declaration without a body ends with `;` and is allowed only in a trait, for a C function declared with `@extern` ([calling C](interop.md)), or for a `@builtin` function of the standard library ([built-in types](builtin-types.md#types-the-compiler-implements)).
4. One name in a scope denotes one function: there is no overloading.
5. Functions may be declared inside other functions.
6. Recursion is allowed. With `@tailrec`, each call of the function to itself is compiled as a jump to its start, so that any number of calls needs the memory of one. Such a call gives the parameters new values:
   - It is the last thing the function does. Only a `return`, a `try` or the end of a block may follow it, but no `defer`, `scope` or `using` that is still open (`E0412`).
   - The variables of the function are destroyed before the jump, and not after the call as elsewhere.
   - The argument for a parameter that borrows is the parameter itself, or a value that is copied implicitly ([memory](memory.md#plain-types-and-copies)). Any other parameter is `own` (`E0412`).
   - The function has no contract, isn't a method in a `trait` or its default, and calls itself at least once (`E0412`).

## Arguments

1. Positional arguments come first, then named arguments (`name: value`) in any order. A parameter is given at most once. After a named argument, the name of a variable stands for the parameter with the same name: `f(size: 2, most)` means `f(size: 2, most: most)`. Any other positional argument there is an error (`E0203`).
2. A parameter with a default value may be left out. The default is evaluated at each call, in the caller's context. The default values of a trait's method are declared in the [trait](types.md#traits), not in an `impl` of it.
3. An argument for a `mut` parameter is written `&place`, and an argument for any other parameter has no `&` (`E0211`). The place must be one that can change (`E0120`; [memory](memory.md#parameter-conventions)).
4. The lint `unnamed-literal-arg` (on by default) warns about `true`, `false` or a number as a positional argument of a function with more than two parameters, not counting `self`. It leaves out a number that is the first argument, and a parameter whose name has one letter, because such a name explains nothing. It also leaves out a call whose last argument is a closure without a name, such as `counts.upsert(word, 1, fn(mut n) => n += 1)`. The help names that argument and those after it.
5. A missing argument, an argument too many, a name that isn't a parameter, and a parameter given twice are errors (`E0203`).
6. Only a function, a value of a function type, a tuple struct or a variant with fields can be called (`E0205`).

## `comptime` parameters

1. A parameter marked `comptime` takes a value known during compilation: a literal, a module-level `val` or a field of one, a constant of a type such as `Int.MAX`, `Account.LIMIT` or `T.LIMIT`, another `comptime` parameter, an array of those, or a `comptime` expression ([metaprogramming](attributes.md#comptime)). Any other argument is an error (`E0410`). The same holds for its default value.
2. The type of a `comptime` parameter is `Int`, `Bool`, an enum without data, or a fixed-size array of those (`E0411`).
3. `comptime` takes the place of a convention: a parameter can't be both `comptime` and `mut` or `own`, and the grammar has no way to write it.
4. Inside the function, a `comptime` parameter is a constant and may be used where a constant is required, such as an array length or a type argument.
5. The compiler produces one copy of the function for each distinct combination of `comptime` arguments.
6. `comptime assert(cond, msg)` in the body is checked for each copy; a failure is a compile error reported at the call.

Generic length parameters, `<comptime N: Int>`, follow the same rules and are inferred from the argument types ([types](types.md#length-parameters)).

## Closures

1. A closure is written `fn(params) -> R fails E { … }` (full form), or `fn(params) => expr` or `fn(params) { … }` (short form).
2. In the full form, every type is written as in a declaration; the `fails` clause is optional. In the short form, parameter types may be left out and the return type and error set are inferred.
3. Parameters of a closure use the conventions of declarations: `fn(mut v) => …`, `fn(own job) => …`. Where a function type is expected, the conventions must match those of the type ([function types](#function-types)). `own` may then be left out: `fn(job) => …` takes it from the type. Without `mut`, where the type says `mut`, the closure only reads its argument: changing it is an error (`E0120`).
4. A parameter may be a pattern that matches every value (`E0208`): `fn((key, value)) => …`. Its names are parts of the argument: they borrow from a borrowed argument, and after `mut` they change it in place.
5. A closure has no `with` clause. It uses the capabilities available where it is created ([capabilities](capabilities.md)).
6. In expression position, `fn(` and `fn[` start a closure; `fn name` starts a nested declaration. A nested function sees the names of the file, but not the variables of the function around it (`E0124`): pass them as arguments, or use a closure.

### Captures

1. A closure is *non-escaping* when it is passed directly as an argument to a parameter that the callee doesn't store, return or send to a task. Every other closure is *escaping*, except in [a chain of iterators](#closures-in-a-chain).
2. A non-escaping closure borrows the variables it uses: read-only, or exclusively when it assigns to them or passes them as `mut`. Assigning to a variable of the enclosing function requires that variable to be `mut`. The borrows last for the duration of the call.
3. An escaping closure copies the values it uses whose types are [copied implicitly](memory.md#plain-types-and-copies) and moves the other values on their last use; any other use needs an explicit `.copy()`. It can't change variables of the enclosing function (`E0305`).
4. A capture list `fn[name = expr, other](…)` replaces the inferred captures: each entry captures `expr` (or the variable of that name) by value. Two entries can't have the same name (`E0123`).
5. A closure is `Send` when all its captures are `Send`. One that isn't `Send` can't be stored, returned or given to an `own` parameter ([concurrency](concurrency.md#send)). A closure is never `Copy`, because its type doesn't say what it captured: `f.copy()` is an error (`E0204`). Several owners can share a struct that holds one, in an `Rc`.

### Closures in a chain

A closure given to `filter`, `map` or another [adapter](https://github.com/tsootr/std-docs/blob/main/iter.md#adapters-lazy-return-a-new-iterator) is kept by the adapter. In a chain that is used up where it is written, nothing keeps it longer than the expression, so it can borrow:

```tsootr
fn rising(xs: List<Int>) -> Int => (1..xs.len()).filter(fn(i) => xs[i] > xs[i - 1]).count();
println(rising([1, 3, 2, 5]));
// Output: 2
```

1. A *chain* is an iterator with adapters of `Iterator` called directly on it, one after another. It is *used up in place* when a method of `Iterator` that returns no iterator, such as `count` or `collect`, is called directly on it, or when it stands after the `in` of a `for` loop.
2. A closure written as the argument of an adapter in such a chain borrows the variables it uses. The borrows are read-only, and last until the chain is used up; in a `for` loop, until the loop ends. Nothing may change these variables before that (`E0310`): neither the last closure of the chain nor the body of the loop.
3. Such a closure can't change variables of the enclosing function (`E0305`), because an adapter runs its closure later than it is written.
4. A chain written as the argument of `zip` or `chain` is a part of the chain around it.
5. A chain that is stored in a variable, returned or given to another function isn't used up in place. Its closures are escaping.
6. The closures of a chain may use values that aren't `Send`, because no function value is kept. After `par()`, they are used by several tasks, so what they use must be `Send` (`E0902`; *planned*, with `par()`).
7. An implementation of `Iterator` gives only `Item` and `next`. It can't replace the adapters and the other methods of the trait (`E0605`), so each call is known to follow these rules.

## Function types

1. A function type is written `fn(T1, T2) -> R`, with the return type always present. It may carry parameter conventions and a `fails` clause: `fn(mut List<Int>) -> ()`, `fn(Str) -> Int fails ParseError`.
2. A function or closure converts to a function type when its parameter conventions and types match, its return type matches, and its error set is included in the type's `fails` clause. Conventions match when they are the same, or when the function has a default parameter: where the type says `own`, the function borrows the value, which is destroyed after the call, and where the type says `mut`, the function only reads it. A function with a `mut` or `own` parameter isn't a `fn(T) -> R` (`E0201`). A declared function has the conventions of its declaration. A tuple struct or a variant used as a function takes its fields `own`. The argument of a `mut` parameter isn't converted ([memory](memory.md#parameter-conventions)).
3. A parameter of function type may be generic over the error set, `fn(T) -> U fails E`; the caller's argument fixes `E`, and `E = Never` when the closure can't fail ([errors](errors.md#error-polymorphism)).
