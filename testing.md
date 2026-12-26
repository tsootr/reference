# Tests

The rules for `test` declarations, their assertions and attributes, and for how `tsootr test` runs them. The book explains testing in [11](https://github.com/tsootr/book/blob/main/11-testing.md). The functions are listed in [std/testing](https://github.com/tsootr/std-docs/blob/main/testing.md), and the flags of the command in [the `tsootr` tool](cli.md#tsootr-test-flags).

## Test declarations

1. `test "name" { … }` declares a test. It may appear in any file of a package, next to other items, and sees the private items of its module. A program doesn't contain its tests.
2. `test group "name" { … }` holds tests, functions and other groups. The functions are visible in the tests of the group and of the groups inside it, and nowhere else.
3. The *full name* of a test is its name after the names of the groups around it, joined with ` / `: `cart / total sums item prices`. Two tests of one module can't have the same full name (`E1210`).
4. The body of a test is that of a function `-> () fails Error`: `try` and `fail` accept every error type.
5. A test holds no capability. It provides the ones it needs with `using`. A test with the attribute `@integration` may have a `with` clause, `test "name" with Net { … }`, and holds the real capabilities that it names (`E1003`).

## When a test fails

A test passes when its body reaches the end and every assertion held. It fails when:

1. an assertion doesn't hold;
2. the body returns an error; the report shows it with its causes;
3. the body panics; the report shows the message and the functions that were active.

A failure of one test has no effect on the others.

## Assertions

The assertions are functions such as `expect` and `expect_eq`. [std/testing](https://github.com/tsootr/std-docs/blob/main/testing.md#assertions) lists them all.

1. Assertions are visible in the body of a test and in the functions of a test group, and nowhere else (`E0124`). A declaration with the same name hides the assertion.
2. When an assertion doesn't hold, the test fails and goes on, so that one run reports every failure. `require`, `expect_ok` and `expect_some` stop the test instead, because the code after them needs what they check.
3. A failure is reported with the source of the assertion, its line, and the values that explain it. Only values whose type implements `Debug` are shown.
4. `expect(cond)` and `require(cond)` show the values inside the condition: the operands of comparisons, `in` and `is`, and the receiver and the arguments of a call, also under `!`, `&&` and `||`. Each part is evaluated once, in the order of the source. A part that the condition didn't reach isn't evaluated and isn't shown.
5. A call that can fail, written directly as an argument of `expect_ok`, `expect_err`, `expect_eq`, `expect_ne` or `expect_match`, needs no `try`. Its outcome becomes a [`Result`](errors.md#result).
6. The second argument of `expect_err` and `expect_match` is a [pattern](grammar.md#patterns), not an expression. The names in it are not visible after the call.
7. The pattern of `expect_err` is for the error: `.Empty`, `.BadDigit(at: 1, ..)`, `_`. When the call can fail with several types of errors, it follows the rules of an arm of [`catch`](errors.md#catch). The first argument must be a call that can fail, or a `Result` (`E0201`).

## Table tests

1. `test "name" for pattern in table { … }` runs the body once for each item of `table`, with the variables of the pattern bound to it. `table` is any expression that a [`for` loop](expressions.md#loops) can go through, and is evaluated once.
2. Each row is a test of its own: it passes or fails without effect on the other rows.
3. The full name of a row is the name of the test, and in brackets the values of the variables that implement `Debug`: `parse_port [input="8x"]`.
4. `where condition` after the table leaves out the rows for which the condition is false.
5. The body borrows its row, as the body of a `for` loop does.

## Property tests

A *property test* runs its body for many generated inputs and looks for one that makes it fail.

```tsootr
test "reversing twice changes nothing" for (xs: List<Int>) in any {
    expect_eq(xs.reversed().reversed(), xs);
}
```

1. `test "name" for pattern in any { … }` generates the variables of the pattern. Each variable needs a type (`E0201`), written `(x: Int)` or `(a: Int, b: Str)`, and the type implements [`Arbitrary`](https://github.com/tsootr/std-docs/blob/main/testing.md#property-test-generators) (`E0604`).
2. `test "name" for pattern in g { … }`, where `g` is a [`Gen<T>`](https://github.com/tsootr/std-docs/blob/main/testing.md#property-test-generators), takes the inputs from `g`. With a value of any other type, the test is a [table test](#table-tests).
3. The body runs for 100 inputs. `@cases(n)` before the test changes the number, and the flag `--cases <n>` changes it for the whole run. The first input is made of the simplest values, such as `0`, `""` and `[]`. In the others, the ends of a range and small numbers come up more often than the rest.
4. `where condition` leaves out the inputs for which the condition is false. An input is also left out when a call *written in the test* breaks a `requires` clause of the function it calls ([contracts](contracts.md#checking)). A clause broken by a call anywhere else fails the test. Other inputs take the place of those left out. When more than ten inputs were left out for each one needed, the test fails, because it tests too little.
5. A property test is one test, and stops at the first input that fails. It then looks for a smaller input that fails in the same way: at the same assertion, with an error, or with a panic at the same place. Only the smallest one found is reported, with the values of the variables that implement `Debug`.
6. The inputs depend only on the full name of the test and on the *seed*, which is 0 unless the flag `--seed <n>` gives another one. So a test gets the same inputs on every run. `--seed random` chooses a seed, to look for failures that the usual inputs don't show. The report of a failure gives the flags that repeat it.
7. The body borrows its input, as in a table test. `@timeout` counts for all the inputs together. `expect_snapshot` fails in a property test, because its text would differ for each input.

```text
── reversing twice changes nothing ── src/main.tsr:12
  fails for:
    xs: [0, 1]
  expect_eq(xs.reversed().reversed(), xs)  (line 13)
    actual:   [1, 0]
    expected: [0, 1]
  input 4 of 100, made smaller in 31 steps
```

## Attributes of tests

| Attribute | Effect |
|---|---|
| `@skip("reason")` | the test isn't run; the report lists it with the reason, which is required |
| `@only` | only the tests of the package with this attribute run |
| `@slow` | the test takes long: it runs after the tests without this attribute, so that their failures show first |
| `@integration` | the test runs only with the flag `--integration` |
| `@timeout(5s)` | the test fails when it is still running after this time |
| `@flaky(retries: 2)` | when the test fails, it runs again, up to this many times |
| `@cases(1000)` | a [property test](#property-tests) runs for this many inputs |
| `@deterministic` | the tasks of the test take turns in an order that is the same on every run |

1. The value of an attribute is a literal of the type shown (`E1301`). `@cases` is only for property tests (`E1301`).
2. When the environment variable `CI` is set, a run in which a test has `@only` fails, so that the attribute isn't left in by mistake. The lint [`committed-only`](cli.md#lints) does this.
3. `@timeout` counts real time, not the time of the virtual clock. In a table test, it counts for each row. When a row takes too long, the rows after it don't run.
4. A test that failed and then passed because of `@flaky` is reported as *flaky*, with its first failure. It doesn't make the run fail. In a table test, only the rows that failed run again.
5. An `@integration` test that holds the capability `Clock` uses the real clock.

## Snapshots

1. `expect_snapshot(value)` compares the text of `value` with the one stored in a file. The text of a `Str` is its content. The text of any other value is its `Debug` form, with each part on a line of its own.
2. The file is `__snapshots__/<name>.snap`, in the directory of the source file. `<name>` is the full name of the test or the row, in which each group of characters other than letters, digits, `-` and `.` is one `_`: `invoice_renders.snap`. The second snapshot of a test ends in `_2`, and so on.
3. When the file doesn't exist, it is written, and the assertion holds. When the environment variable `CI` is set, the assertion doesn't hold instead, and nothing is written.
4. When the text differs, the assertion doesn't hold. With the flag `--update-snapshots`, the new text is stored instead.
5. Two tests whose snapshots would have the same file fail.

## Running tests

1. `tsootr test` checks the package of the current directory. When there is no error, it runs the tests of every module and those in [`tests/`](modules.md#visibility), in the directory of the package.
2. `tsootr test filter` runs the tests whose full name contains `filter`. The filter can choose rows of a table: `tsootr test 'parse_port [input="8x"]'`.
3. The clock of a test is virtual: `sleep` takes no real time ([with one exception](#attributes-of-tests)).
4. The exit code is 0 when every test passed, also when there was none to run. Skipped and flaky tests don't change it. It is 1 when a test failed or the check found an error, and 2 when the tests couldn't run.
