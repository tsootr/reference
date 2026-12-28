# Capabilities

The rules for declaring, requiring and providing capabilities. The book explains them in [12](https://github.com/tsootr/book/blob/main/12-capabilities.md). The standard capabilities and their test implementations are listed there and in [std/prelude](https://github.com/tsootr/std-docs/blob/main/prelude.md#capabilities-and-their-module-aliases).

## Declaring a capability

1. A capability is a trait declared with `capability trait Name { … }`. Its methods follow the rules of trait methods ([types](types.md#traits)).
2. Inside code that holds capability `C`, the name `C` denotes the implementation currently provided, and `C.method(…)` calls it. Only a capability can be named by `with` and `using` (`E0124`).
3. `Std` stands for every standard capability: `Clock`, `Net`, `Fs`, `Env`, `Rand`, `Log`, `Stdio`, `Process`, `Metrics` and `Gpu`. *Planned*: `Gpu` has no name yet, and `Log` and `Metrics` have no methods.

## Requiring capabilities

1. A function or method that calls code requiring capability `C` declares `with C` in its signature, or calls that code inside a `using C = … { }` block. Otherwise the call is an error that shows the chain of calls (`E1001`).
2. The check is transitive: a function requires every capability required by the functions it calls, except those provided by a `using` block around the call.
3. A function without a `with` clause requires no capability. It can't perform input or output, read the clock or use randomness, except through values passed to it.
4. The lowercase module aliases `fs`, `net`, `env`, `rand` and `log` are part of the prelude: every file sees them without an import ([std/prelude](https://github.com/tsootr/std-docs/blob/main/prelude.md#capabilities-and-their-module-aliases)). Their free functions call the current implementation of their capability and require it: `log.info(…)` is `Log.info(…)`. The name `log` exists everywhere; a call through it needs `with Log` like any other.

## Providing capabilities

1. `using C = expr { block }` runs `block` with `expr` as the implementation of `C`. The type of `expr` implements `C`. Several capabilities can be provided at once, separated by commas. `Std`, which stands for all the standard ones, can't be provided: each is named (`E0124`).
2. Inside the block, every call made, directly or indirectly, sees the new implementation, unless a nested `using` replaces it.
3. `expr` may use the implementation that was current before the block, which lets a `using` wrap it (`using Log = Log.with_fields(…)`).
4. When `expr` names a variable, the block uses the variable itself, which stays usable after the block. A value or a closure that keeps the implementation keeps the variable's value alive. Moving the value out of the variable while something keeps it is a panic, and the variable still has its value then. A value that has nothing to clean up, such as a struct of numbers, is copied for the block instead, so it can be moved.
5. When `expr` names a value that the function only borrows, such as a parameter that isn't `own`, or a part of a value, nothing may keep the implementation after the block. If something does, the end of the block panics. While other tasks run, this panic ends the program at once, also inside `isolate`: cleaning up would destroy a value that one of them may be using. A copy, an `own` parameter or a value that has nothing to clean up can be kept.

## Implementations that need capabilities

A type may implement a trait whose methods don't mention a capability, and need one all the same: a `drop` that prints, or a log sink that writes a file. The `impl` block declares it.

1. `impl Trait for T with C, D { … }` lets the methods of the block that take `self` use `C` and `D`. The callers of these methods need neither. A function of the block without `self` has no value to take them from, so it can't use them.
2. Creating a value of `T` requires every capability named by the `impl` blocks of `T` (`E1001`). A value is created by a struct literal, by a tuple struct or a variant with its fields, by the name of a struct or variant without fields, and by a constructor used as a function.
3. The value keeps the implementations that are current where it is created. Its methods use those, whatever is current where they are called. The implementations exist as long as a value keeps them, also after their `using` block has ended. A method that runs keeps them too, also when it destroys its `self`.
4. `.copy()` gives the copy the same implementations. Moving the value, converting it to a trait type or sending it to another task changes nothing.
5. The clause is allowed only on an `impl` of a trait, for a struct or an enum declared in the same module (`E1002`). A function of an `impl` block without a trait has its own `with` clause.
6. A method in a trait's `impl` can't have a capability in its own `with` clause that the trait's method doesn't declare (`E0605`). When the trait's method declares `C`, and the `impl` names `C` too, the method uses the implementation of its caller.
7. A value that keeps an implementation can be taken apart: `val Job { n, items } = job;` moves the fields out. The implementation is let go when the variable `job` ends. As for any type, this isn't possible when the type has a `drop` method (`E0303`).
8. A type whose values keep an implementation isn't `Plain` (`E0609`).

```tsootr
struct TempFile { path: Str }

impl TempFile {
    fn create(path: Str) -> TempFile with Stdio => TempFile { path };
}

impl Drop for TempFile with Stdio {
    fn drop(mut self) -> () { println("delete {self.path}"); }
}

fn use_file(own f: TempFile) -> () {}      // destroys `f`, and needs no capability

fn main() -> () { use_file(TempFile.create("a.tmp")); }
// Output: delete a.tmp
```

## Where capabilities come from

1. `main` holds capabilities with the system implementations: those that its `with` clause names, or every standard one without a clause ([the rights of a program](#the-rights-of-a-program)).
2. A `test` holds no capability. A test with a `with C` clause, allowed only on `@integration` tests, holds the real implementation of `C`.
3. A doc test holds the capabilities listed in [doc tests](https://github.com/tsootr/bootstrap/blob/main/docs/internals/specs/doc-tests.md#the-environment-of-a-run).
4. A closure or a task can use the capabilities available where it is created. It keeps the implementations of those that its code requires, and no others. A closure has no `with` clause. A function used as a value does the same: `xs.map(log_it)` requires the capabilities of `log_it` (`E1001`).
5. `spawn` passes the current capabilities to the new task.

## The rights of a program

The capabilities of `main` are the most that a program can use. Whoever runs it can read them in one line.

1. `fn main() -> () with Stdio, Fs` holds `Stdio` and `Fs`, and no others. Code in `main` that requires another one is an error (`E1001`), unless a `using` provides it. `with Std` names every standard capability, like leaving out the clause.
2. The clause names standard capabilities only (`E0125`). One that the program declares itself has no system implementation, so `main` provides it with `using`.
3. A call of `main` requires the capabilities that `main` holds (`E1001`), and so does using it as a function value.
4. The system implementations are `SystemClock`, `SystemNet`, `SystemFs`, `SystemEnv`, `SystemRand`, `SystemStdio` and `SystemProcess`. Outside the standard library, only code that holds the real capability can name them: the body of `main`, and that of an `@integration` test, for the capabilities they hold. Elsewhere it is an error (`E1001`), also in a function with a `with` clause, because its caller may have provided another implementation. Such a function calls the capability, `Fs.read(…)`, or takes the implementation as a parameter.
5. Every test can name `SystemClock`, and so can every function in a file named `*_test.tsr` or in `tests/`: the clock of a test is virtual ([testing](testing.md#running-tests)).
6. A target can lack a capability. A `main` without a clause holds those that the target has. Naming one that the target lacks in the clause, or requiring it, is an error (`E1001`). `linux-x64` has all of them. `none-x64` has none ([system layer](system-layer.md#what-the-target-has)).
7. The arguments of `main`, the report of a panic and the error of a `main` that fails need no capability.
8. System code and functions of C can reach the system without a capability. The compiler can't check them, so [`tsootr audit --caps`](cli.md#tsootr-audit---caps) lists the packages that contain any.
9. The capabilities are checked during compilation only. The operating system doesn't learn of them, and doesn't enforce them.

```tsootr
fn main() -> () with Stdio {
    println("this program can print, and nothing else");
}
// Output: this program can print, and nothing else
```

```tsootr compile_fail E1001
fn main() -> () with Stdio {
    // error[E1001]: `main` requires capability `Env`
    println(env.args().len());
}
```

## Performance

1. A capability is passed implicitly, without a visible parameter. A function without a `with` clause receives none.
2. *Planned*: when a single implementation is known for a call tree, release builds call it directly.
