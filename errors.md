# Errors

The rules for optional values, failing functions, `try`, `catch`, error types and panics. The book explains them in [08](https://github.com/tsootr/book/blob/main/08-errors.md). The types `Option` and `Result` are documented in [std/option-result](https://github.com/tsootr/std-docs/blob/main/option-result.md).

## Optional values

1. `Option<T>` is an enum with the variants `some(T)` and `none`.
2. A value of type `T` converts to `Option<T>` where an `Option<T>` is expected, except as the argument of a `mut` parameter ([memory](memory.md#parameter-conventions)).
3. `a ?? b` has the value of `a` when `a` is `some`, and evaluates `b` otherwise. `b` has type `T` or `Never`.
4. `a?.f` and `a?.m()` are `none` when `a` is `none`, and `some` of the field or result otherwise. When the field or the result is itself an `Option<U>`, the value is that `Option<U>`, not an `Option<Option<U>>`, so a chain `a?.b?.c` stays one level deep.
5. In a function returning `Option<U>`, `try a` on an `Option<T>` yields the value, or returns `none` from the function.

## Failing functions

1. A function that can fail lists its error types in a `fails` clause. Its *error set* is the union of those types; their order doesn't matter.
2. The return type describes success only. Reaching the end of a function `-> () fails E` is success.
3. `fail e` ends the function with the error `e`. The type of `e` is in the error set, or converts through `From` to exactly one type of it (`E0702`). Type arguments that `e` leaves open come from the one type of the set that fits: with `fails Bad<Int>`, `fail Bad { value: 3 }` is a `Bad<Int>`. `fail` has the type `Never`.
4. `fail .Variant(…)` resolves the variant against the error set. It is an error when no type of the set, or two of them, have a variant of that name (`E0703`).
5. A function without a `fails` clause can't fail. Its error set is `Never`.
6. Adding a type to the `fails` clause of a `pub` function is a breaking change (*planned*: [`tsootr semver`](cli.md) reports it).

## Calling a failing function

1. A call whose error set isn't `Never` is marked with `try` or handled with `catch`. An unmarked call is an error (`E0701`).
2. `try expr` yields the value of `expr` on success. On failure it ends the enclosing function with the error, converted to the caller's error set.
3. Every error type of `expr` is in the caller's error set, or converts to exactly one of its types through `From` (`E0702`).
4. A failing call passed directly as an argument to `expect_ok`, `expect_err`, `expect_eq`, `expect_ne` or `expect_match` is captured as a `Result` and needs no marking ([tests](testing.md#assertions)).

### `catch`

1. `expr catch default` yields `default` when `expr` fails.
2. `expr catch e { block }` binds the error to `e`. The block produces a value of the type of `expr`, or diverges.
3. `expr catch { arms }` matches the error against arms, like `match`. An arm's pattern is a type (`InsufficientFunds { missing }`), a variant (`.NotFound`), or a binding (`e`) that matches every remaining error. A variant name is qualified only when it would be ambiguous. The name of a type alone matches every error of that type, and `e @ InsufficientFunds` also binds it to `e`. When the error set has `Bad<Int>` and `Bad<Str>`, a pattern gives the type arguments: `Bad<Int> { value }`. A name is a binding only when it isn't one of these types or their variants. An arm that names anything outside the error set is an error (`E0201`). `Error` is one type, so its arms can't tell which error it holds. A guard on a name that stands for errors of several types isn't built yet (`E0003`).
4. The arms are exhaustive over the error set, and an arm that can never run is an error (`E0220`), as in [`match`](expressions.md#match).
5. An arm may `fail` again, with an error of the enclosing function's error set.
6. `expr catch {}` ignores every error. The type of `expr` is `()`.
7. A `catch` after an expression that can't fail never runs. The lint `needless-catch` (on by default) warns about it.

### Error polymorphism

1. A function type may carry a generic error set: `f: fn(T) -> U fails E`. The function itself then declares `fails E`.
2. `E` is fixed by the argument at each call. When the argument can't fail, `E` is `Never` and the call needs no `try`.
3. A closure doesn't capture errors: its failures go to the code that calls it.

## `Result`

1. `Result<T, E>` is an enum with the variants `ok(T)` and `err(E)`, for storing an outcome as a value.
2. `Result.of(fn() => f())` turns a failing call into a `Result`. `r.get()` turns it back into a failing call with the error set `E`.
3. When `f` can fail with several types of errors, `E` is their error set: `Result<Int, ParseError, FsError>`. The types after the first one are errors (`E0604`), and an error of one of them converts to `E`.
4. An error set implements a trait when each of its types does, and when every method of the trait, and of the traits it requires, can be called on a value and doesn't return `Self`. A trait with associated types or constants isn't among them (`E0604`). A call uses the implementation of the error that the value holds.
5. An error set also implements `Eq` when each of its types does. Two errors of different types aren't equal.

## Error types

1. A type can be used in a `fails` clause when it implements `Error` (`E0604`). A type parameter can be used too. Where the clause names `Error` itself, `fail` and `try` accept only errors (`E0604`), and so does `fail` in a closure or an example, where the error set isn't written. `Error` requires `Show` (the message) and `Debug` (the text for programmers, `{e:?}`), and has optional `source()` (the cause) and `code()` (a stable machine-readable code).
2. `@derive(Error)` implements `Error`, and `Show` with the message, from the attributes below. It doesn't implement `Debug`: derive that too, `@derive(Error, Debug)`, or write it by hand, for example to leave out a secret (`E0604`).

   | Attribute | Required | Meaning |
   |---|---|---|
   | `msg` | yes | the message; `{field}` inserts the value of a field, which is given by its name, or by its number if it has no name |
   | `code` | no | the value of `code()`; the variant or type name in `snake_case` by default |
   | `source` | no | the field holding the underlying error; also generates `From` for that field's type |

   On an enum, each variant has its own attributes. On a struct, the attributes go above the struct. None of them is written on a field (`E1301`).

   `msg` and `code` are written as texts in quotes. Only fields of the same struct or variant can stand between the braces of `msg`, not other expressions, and `code` has no values in it (`E1301`).

   A field shown in `msg` must implement `Show`, or `Debug` for `{field:?}` and `{field:#?}`, and the field named by `source` must implement `Error` (`E0604`).
3. An unknown attribute, a missing required attribute or a value of the wrong type is an error (`E1301`). Attribute values are constants.
4. `Error` is also a type: `fails Error` accepts every error type, with a context chain and a backtrace. `try expr context "text"` adds a line to the chain. That needs a function, or a block with a `catch`, whose only error is `Error` (`E0702`). On an `Option`, which has no error, it is an error too (`E0201`).
5. The lint `pub-error-type` (on by default) warns about a `pub` function or method of a library that `fails Error`. A library is a package without a `main` function. A method that implements a trait fails as the trait says, so the warning is at the trait.

### HTTP responses

1. `@derive(Problem)` implements `IntoResponse` for an error type, as an `application/problem+json` response ([RFC 9457](https://www.rfc-editor.org/rfc/rfc9457)). It reads two more attributes: `status` (default `500`) and `private` (default `[]`).
2. The response's `title` is the message, `code` is `code()`, and `type` is the code appended to the router's `problem_base`, or `about:blank` without one ([http](https://github.com/tsootr/std-docs/blob/main/http.md#problems)).
3. The other fields of the error become members of the JSON object, encoded as with `@derive(Data)`. Fields listed in `private` and the `source` field are never included.
4. For a status of `500` or above, the response holds only the `type`, the title `"internal error"`, the status, the code and the request id, as `request_id`. The full error is logged with the same request id.

## Panics

1. A panic ends the current task by unwinding: each active function is left in turn, running its `defer` actions and destroying its values ([memory](memory.md#destruction)).
2. These panic: an index out of bounds, integer overflow, integer division by zero, `panic(…)`, `unreachable()`, `todo()`, a failed `assert`, and a contract violation in a build that checks it ([contracts](contracts.md#checking)).
3. A panic propagates to the enclosing `scope`, which cancels the other tasks and re-raises it ([concurrency](concurrency.md#failure-and-cancellation)). `isolate(f)` stops a panic and returns it as a value.
4. A panic in `main`'s task ends the process with exit status 101 ([runtime](runtime.md#panics)).
