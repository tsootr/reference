# The `tsootr` tool

> **Not frozen.** The commands and what they print don't belong to [the core](versions.md#the-core), and can change with every version.

One binary does everything: compiler, build system, package manager, formatter, linter, test runner, documentation generator and language server.

A command or a flag marked *planned* doesn't exist yet, and `tsootr` refuses it.

| Command | Description |
|---|---|
| `tsootr new <name> [--lib\|--service]` | create a project with a program that runs, or with `--lib` a library with a test. `--service` adds an HTTP skeleton, Dockerfile and `AGENTS.md` (*planned*) |
| `tsootr run [path] [-- args]` | build (debug) and run the package, or a single file ([below](#tsootr-run)) |
| `tsootr build [flags] [path]` | build binaries, into `target/debug/` or `target/release/` ([below](#tsootr-build)) |
| `tsootr check [path] [--format json]` | type check and lint without generating code (fast; [below](#tsootr-check)) |
| `tsootr test [filter] [flags]` | run tests (see below) |
| `tsootr bench [filter] [--save n] [--compare n]` | run benchmarks (*planned*) |
| `tsootr fuzz <name> [--time 60s]` | coverage-guided fuzzing (*planned*) |
| `tsootr equiv [symbol…] [flags]` | compare the behaviour of changed functions with an earlier git revision (see below) (*planned*) |
| `tsootr fmt [--check]` | format sources |
| `tsootr fix [--edition e] [--rename old=new]` | apply compiler fix-its / edition migrations; update imports after a dependency is renamed (*planned*) |
| `tsootr doc [--open] [--format md\|json\|html]` | generate documentation (*planned*) |
| `tsootr add <pkg>[@ver]` / `tsootr remove <pkg>` | manage dependencies (*planned*) |
| `tsootr update [pkg]` | update the lock file (*planned*) |
| `tsootr vendor` | copy dependencies into `vendor/` (*planned*) |
| `tsootr audit --system [path] [--std] [--format json]` | list the system code of a package and its dependencies ([below](#tsootr-audit---system)) |
| `tsootr audit --caps [path] [--bin name] [--target t] [--format json]` | list the capabilities of a program, and the packages that can go round them ([below](#tsootr-audit---caps)) |
| `tsootr audit` | vulnerability advisories (*planned*) |
| `tsootr expand <file>` | print the code that each derive generates for the types of a file; for a derive that is built into the compiler, code that does the same |
| `tsootr parse <file> [--tree]` | report syntax errors; `--tree` prints the syntax tree (for working on the compiler) |
| `tsootr dump sir [--raw] [path]` | print the compiler's intermediate code of a package or a file that checks without errors; `--raw` prints it before the ownership pass; a function the compiler can't lower yet is printed without its body, with the reason ([SIR](https://github.com/tsootr/bootstrap/blob/main/docs/internals/specs/sir.md); for working on the compiler) |
| `tsootr dump lir [--release] [--bin name] [path]` | print the low-level code of a program, with `--release` that of a [release build](#release-builds) ([LIR](https://github.com/tsootr/bootstrap/blob/main/docs/internals/specs/lir.md)) |
| `tsootr explain <code>` | explain a diagnostic |
| `tsootr query '<q>'` / `tsootr context <symbol>` | structured code queries for tools and AI agents (*planned*) |
| `tsootr lsp` | language server (*planned*) |
| `tsootr repl` | interactive REPL (*planned*) |
| `tsootr watch [cmd]` | re-run a command on file changes (*planned*) |
| `tsootr db migrate\|new\|status` | SQL migrations ([std/sql](https://github.com/tsootr/std-docs/blob/main/sql.md#migrations)); `migrate --resolved <name>` marks a migration that stopped partway as complete, after a repair by hand (*planned*) |
| `tsootr wire snapshot\|check` | record the layout of public `Wire` types in `wire.lock` / fail on incompatible changes ([std/wire](https://github.com/tsootr/std-docs/blob/main/wire.md#the-compatibility-check)) (*planned*) |
| `tsootr wire schema <Type> [--format json\|proto]` | export a type's schema, for example as a `.proto` file (*planned*) |
| `tsootr gen proto <file.proto>` | generate Tsootr types from a Protocol Buffers schema (*planned*) |
| `tsootr ci` | fmt check, check, lint, `wire check`, deterministic tests, doc tests (`test --docs`), audit, release build (*planned*) |
| `tsootr debug dump <pid>` | dump the task tree of a running process (*planned*) |
| `tsootr gpu info` | list the GPUs, backends, drivers and features the program would see (*planned*) |

## `tsootr.toml`

Every package has a `tsootr.toml` in its directory ([modules](modules.md#packages)). It is written in TOML ([std/toml](https://github.com/tsootr/std-docs/blob/main/toml.md)). The book shows a complete example in [10](https://github.com/tsootr/book/blob/main/10-modules-and-packages.md#packages).

| Section | Field | Value |
|---|---|---|
| `[package]` | `name` | required. The package's path: segments of lowercase ASCII letters, digits, `_`, `-` and `.`, separated by `/`, each starting with a letter or a digit, such as `logstat` or `github.com/acme/billing` |
| | `version` | required. `MAJOR.MINOR.PATCH`, each part a number |
| | `edition` | required. The language edition; the only edition is `"2026"` |
| | `license`, `description` | optional strings |
| `[dependencies]`, `[dev-dependencies]` | a package's path | a version requirement such as `"1.4"`, or a table `{ version = "2.1", features = ["tls"] }`. `{ path = "../shapes" }` is the package in a directory, relative to this file ([packages](modules.md#packages)) |
| `[[bin]]`, once per binary | `name` | required. The name of the executable: letters, digits, `_`, `-` and `.`, not starting with `.`. No two binaries have the same name |
| | `main` | required. The file that declares `main`, relative to the package directory. It must exist. Without a `[[bin]]`, the package has one binary, with its own name, if one of its modules declares `main` |
| `[build]` | `targets` | a list of target names, such as `["linux-x64"]` |
| | `std_features` | a list of optional parts of the standard library, such as `["http3"]` |
| | `release.lto` | `true` or `false` |
| | `comptime_steps` | the step budget of compile-time code ([attributes](attributes.md#comptime)), a positive integer. The default is 10000000 |
| `[image]` | `address`, `load_address`, `stack` | where a program without an operating system is in memory ([system layer](system-layer.md#the-image)) |
| `[gpu]` | `targets` | the GPU and NPU code to include ([19](https://github.com/tsootr/book/blob/main/19-gpu-programming.md#targets)) |
| `[system]` | `code` | `true` lets the package contain system code ([system layer](system-layer.md#permission)) |
| | `allow` | a list of the dependencies that may contain it, also of those used through others, such as `["github.com/acme/virtio"]` |
| `[interop]` | `c` | `true` lets the package declare C functions with `@extern` ([calling C](interop.md)) |
| | `libs` | a list of the C libraries that these functions are in, such as `["libz.so.1"]`. Only with `c = true` |
| `[lints]` | a lint's name | `"allow"`, `"warn"` or `"deny"` ([17](https://github.com/tsootr/book/blob/main/17-tooling-and-ai.md#lints)) |
| `[workspace]` | `members` | a list of package directories, relative to this file. A last segment `*` means every directory there |

1. A version requirement has one to three numeric parts. `"1.4"` accepts any `1.x.y` with `x.y` at least `4.0` . A dependency without a `path` can be listed, but not imported (`E1205`), because packages can't be downloaded yet (*planned*).
2. `[package]` is required, except in a file that has `[workspace]` and describes no package of its own.
3. A section or a field that isn't in this table, a value of the wrong type, and a missing required field are errors (`E1204`).
4. The modules of a package are the directories under its `src/` directory that contain `.tsr` files; `src/` itself is the root module, `~` ([modules](modules.md#modules)). When the `main` of a binary isn't under `src/`, the files in its directory are a module too, which no other module can import. Directories whose name starts with `.` are not modules. Files named `*_test.tsr` belong to their module only when tests are compiled ([11](https://github.com/tsootr/book/blob/main/11-testing.md)).

## `tsootr build`

`tsootr build [flags] [path]` checks the package of the current directory, or the package or `.tsr` file at `path`. When it has no errors, it writes each [binary](#tsootrtoml) of the package to `target/debug/<name>`. For a single file, `target` is in the current directory.

| Flag | Meaning |
|---|---|
| `--emit=exe\|obj` | what to write. `exe`, the default, is a program. `obj` is an object file, `target/debug/<name>.o`, for another linker |
| `--bin <name>` | builds only this binary of the package |
| `--contracts=all\|pub\|none` | which contract clauses the program checks ([contracts](contracts.md#checking)); the default is `all` |
| `--strip` | leaves out what only a debugger needs: the names of functions, the lines, and the variables. The program runs the same, and a panic still reports its lines |
| `--release` | a [release build](#release-builds), in `target/release/`, which checks no contract |
| `--target t` | the system that the program is for. `linux-x64`, the default, is Linux on x86-64. `none-x64` is for [programs without an operating system](system-layer.md#programs-without-an-operating-system), in `target/none-x64/debug/<name>`; it is the default when `[build] targets` names only this one, and can't be used with `--emit=obj` |

The object file holds the whole program with its standard library, and starts at the symbol `_start`. `ld -o app target/debug/app.o` makes the same program of it. Its code has to be below 2 GiB and can't be moved when the program starts, so a linker that makes such programs by default needs the option `-no-pie`.

The same source gives the same program, byte for byte, with the same version of `tsootr` and the same flags. It doesn't matter in which directory the package is, or where `tsootr build` runs. So anyone can build a published program again and compare. The files are named as seen from the package, such as `src/main.tsr` or `../shapes/src/shapes.tsr`, also in the lines of a panic.

### Release builds

`tsootr build --release` is for a finished program: it checks no contract. *Planned*: an optimiser makes the program faster.

1. The program does the same as one built with `--contracts=none`: the same output, the same panics with the same messages and backtraces, and values destroyed in the same order. Only what depends on time or memory can differ, such as when tasks give way, or how deep a recursion can go before the stack is used up.
2. It is written to `target/release/<name>`, or to `target/none-x64/release/<name>` for `none-x64`.
3. `--release` can be used with every other flag except `--contracts`. Together they are an error.
4. `--release` accepts the same programs as a build without it, and reports the same errors. In addition, it warns about each `todo()` that the program can reach.
5. *Planned*: `gdb` works as described below, but shows more variables as `<optimized out>`.

### Debugging

A program contains what a debugger needs, so `gdb` shows it by its source:

```
$ tsootr build
$ gdb target/debug/app
(gdb) break main.tsr:12
(gdb) run
(gdb) next
(gdb) print total
(gdb) backtrace
```

1. The program names its source files as seen from the package, so start `gdb` there. When it runs in another directory, `directory /path/of/the/package` says where to look. With the script of rule 4, `gdb` finds the package by itself, as long as the program stays in `target/debug`.
2. `print` takes the names of variables, fields such as `user.name`, and arithmetic. It doesn't evaluate Tsootr: it can't call a method. The fields of a tuple and of a variant are `_0`, `_1` and so on: `print pair._0`.
3. A variable that has no value at this point is shown as `<optimized out>`: before its declaration, and after its value was moved.
4. The program contains a script that writes values as Tsootr does, such as `["a", "b"]` and `some(7)`. `gdb` runs a script inside a program only after you allow it, with this line in `~/.config/gdb/gdbinit`, for the directory of your projects:
   ```
   add-auto-load-safe-path /home/me/projects
   ```
   Without the script, `gdb` shows how the value is stored: `{at = 0x41a210 "a", len = 1, owner = 0x0}`.
5. `step` goes into the functions of the program and of most modules of the standard library, whose text `gdb` doesn't have. `finish` leaves such a function. `step` goes over the functions of the runtime.
6. Each worker is a thread for `gdb`. `info threads` lists the tasks that run now, but not those that wait.

## `tsootr check`

`tsootr check` reports every error of a package without building it.

1. Without a path, it checks the package of the current directory: the nearest directory, going up, that has a `tsootr.toml`. A path to a directory starts the search there. In a workspace directory, it checks every member.
2. A path to a `.tsr` file checks the package the file belongs to. A file outside any package is a program of its own and is checked alone.
3. The files checked are those of the package's [modules](#tsootrtoml), including `*_test.tsr`: the files under `src/`, and those next to the `main` of a binary. A path to another file in the directory of a package is refused.
4. When a file has syntax errors (`E0002`), only the syntax errors of the package and the errors of its `tsootr.toml` are reported: names and types are checked once every file parses.
5. The errors are written as text to standard error, followed by their number. With `--format json`, they are written to standard output instead, one JSON object per line and nothing else. [17](https://github.com/tsootr/book/blob/main/17-tooling-and-ai.md#diagnostics) shows both forms.
6. The exit code is 0 without errors, 1 with errors, and 2 when the check couldn't run, for example because there is no `tsootr.toml`. Warnings don't change it.

## `tsootr audit --system`

`tsootr audit --system` lists the [system code](system-layer.md#system-code-in-packages) of a package and of the packages it depends on, each with its `Safety:` text. Whoever reviews a package reads this list first, because the compiler can't check these places.

```
$ tsootr audit --system
github.com/acme/virtio 1.2.0, not allowed
  ../virtio/src/queue/queue.tsr:41  @system fn Pages.give_back
      `page` came from `take_page`, and nothing uses it any more.
  ../virtio/src/queue/queue.tsr:44  block in Pages.give_back
      the caller answers for `page`, so it can join the free ones.
  ../virtio/src/queue/queue.tsr:80  @system impl Send for Pages
      a `Pages` is the only owner of its memory, which any thread can give back.
  1 function, 1 block, 1 impl; 9 of 212 lines are system code (4%)

1 of 3 packages has system code
```

1. The path means the same as for [`tsootr check`](#tsootr-check). A `.tsr` file outside a package has no system code, so it is refused.
2. The list has the package, or each member of the workspace, and then every package it depends on, also through others. What a package needs only for its own tests is left out. A package without system code is only counted. One with `code = true` is listed even without an entry, because `allow` has to name it.
3. A package with system code is listed whether or not `allow` names it, so that it can be reviewed first. When a package that is built needs it and doesn't name it, the list says "not allowed".
4. An entry is a `@system` function, a `@system` block or a `@system impl`. The entries of a package are in the order of their files and lines. A block inside another one is an entry too.
5. An entry has its place, written as in an error, what it is, and its `Safety:` text without that word, up to the first empty line. For a block, it also names the function or the derive around it. A method has the name of its type, as in `Pages.next`. A missing text is shown as "no `Safety:` text".
6. Code that only tests use is left out: `test` blocks, files named `*_test.tsr`, and the directory `tests/`.
7. A line of code is a line with more than spaces and comments. It is system code if a part of a `@system` block is on it. The body of a `@system` function counts only where it has blocks.
8. The standard library is the same for every program, so the list doesn't have it. `--std` lists it instead of a package.
9. Functions of C aren't listed. The section `[interop]` of a package says whether it calls any ([calling C](interop.md)).
10. The list goes to standard output. With `--format json`, it is one JSON object per line and nothing else: one for each entry, and one for each package after its entries.
11. The packages don't have to be free of errors. But every file has to parse, and every `tsootr.toml` has to be right, except for its `allow`. Otherwise these errors are reported instead of the list. The exit code is 0 with a list, 1 with such errors, and 2 when the command couldn't run.

| Object | Field | Value |
|---|---|---|
| entry | `kind` | `"function"`, `"block"` or `"impl"` |
| | `package`, `file`, `line` | where it is |
| | `name` | the function, or the function or derive around a block, or the text of the `impl` up to its body. `null` for a block outside of both |
| | `safety` | the text, or `null` if it is missing |
| package | `kind` | `"package"` |
| | `package`, `version` | its path and its version |
| | `allowed` | whether every package that is built and needs it names it in `allow`; for a package that is built, whether it has `code = true` |
| | `functions`, `blocks`, `impls` | how many entries it has |
| | `lines`, `system_lines` | its lines of code, and those that are system code |

## `tsootr audit --caps`

`tsootr audit --caps` lists the [rights of a program](capabilities.md#the-rights-of-a-program): the capabilities that it uses, and the packages whose code can go round them.

```
$ tsootr audit --caps
notes 0.1.0, program notes for linux-x64
  Fs     src/main.tsr:12, through github.com/acme/store
  Stdio  src/main.tsr:9
  `main` has no `with` clause; this one is enough: `with Fs, Stdio`

packages that can reach the system without a capability:
  github.com/acme/store 1.2.0  system code
  github.com/acme/zlib 0.3.1   functions of C
```

1. The path, `--bin` and `--target` mean the same as for [`tsootr build`](#tsootr-build). Without `--bin`, every program of the package is listed. A single `.tsr` file can be listed too.
2. A capability is used when code of `main` requires it from outside, by the rules of [`E1001`](capabilities.md#requiring-capabilities). So it is listed also when the function that `main` calls names it in its clause and never gets to use it. What a `using` provides isn't listed, unless it is the implementation of the system.
3. A capability has the first place in `main` that requires it. When the function called there is of another package, the list names that package, but not the standard library.
4. When `main` has a clause, the list also has the capabilities that it names and doesn't use, as "declared, not used". Without a clause, the list shows one that would be enough.
5. A package is listed with "system code" when it has `[system] code = true`, and with "functions of C" when it has `[interop] c = true`. What a package needs only for its own tests is left out, and so is the standard library, because it is the same for every program.
6. The program has to be free of errors, also of those that its target causes for its capabilities. The exit code is 0 with a list, 1 with such errors, and 2 when the command couldn't run.
7. With `--format json`, the list is one JSON object per line and nothing else.

| Object | Field | Value |
|---|---|---|
| capability | `kind` | `"capability"` |
| | `program`, `target` | the program that it belongs to |
| | `name` | such as `"Fs"` |
| | `declared`, `used` | whether the clause of `main` names it, and whether the program uses it |
| | `file`, `line`, `through` | the place in `main`, and the other package. `null` if there is none |
| package | `kind` | `"package"` |
| | `package`, `version` | its path and its version |
| | `system_code`, `c` | what it has |

## Lints

A lint finds code that is allowed and is probably a mistake. `tsootr check` runs the lints, and so does every command that checks a program first. The [list of lints](https://github.com/tsootr/book/blob/main/17-tooling-and-ai.md#lints) gives their names and default levels.

1. A lint has one of three levels. With `allow` it says nothing, with `warn` it gives a warning, and with `deny` an error. The section `[lints]` of `tsootr.toml` sets the level for the files of its package: `prefer-val = "deny"`.
2. A name in `[lints]` that is no lint is an error (`E1204`). So is a lint that isn't built yet (`E0003`).
3. Lints look only at the code of the package, and not at what derives generate.
4. `unread-variable` is about a variable of a `val` or `mut` statement whose value nothing reads. Assigning to it, or to a part of it, doesn't read it. The lint leaves out a variable whose name starts with `_`, and one whose type implements `Drop`, because such a variable can be there for what happens at its end.
5. `prefer-val` is about a statement `mut name = …;` when nothing assigns to the variable again, changes a part of it, or lends it to a `mut` parameter.
6. `unused-label` is about the label of a loop that no `break` and no `continue` names.
7. `large-plain` is about a type with `@derive(Plain)` whose values have more than 64 bytes. The size of a generic type isn't known, so the lint leaves it out.
8. `committed-only` is about `@only` on a test. Its default level is `deny` when the environment variable `CI` is set, and `allow` otherwise.
9. `unnamed-literal-arg` is about a `Bool` or a number in a call, where nothing says what it is for ([functions](functions.md#arguments)).
10. `pub-error-type` is about a public function of a library that `fails Error` ([errors](errors.md#error-types)).
11. `needless-catch` is about a `catch` after an expression that can't fail ([errors](errors.md#catch)).
12. `unchecked-block` is about a `bench` or a `fuzz` block. The commands for them are *planned*, and until then nothing checks what the block contains.

## `tsootr test` flags

`tsootr test [filter]` runs the tests of the package of the current directory whose full name contains `filter`. The rules are in [tests](testing.md#running-tests).

| Flag | Effect |
|---|---|
| `--json` | print one JSON object per test (see below) |
| `--cases <n>` | run each [property test](testing.md#property-tests) for `n` inputs |
| `--seed <n>` / `--seed random` | other inputs for the property tests; the default seed is 0 |
| `--deterministic` | tasks run in a fixed order; for now they always do in tests |
| `--explore <n>` | run each test under `n` interleavings of its tasks. `--seed` also chooses the interleaving (*planned*) |
| `--integration` | include `@integration` tests |
| `--docs [paths]` | test the code blocks of Markdown documentation instead of the source: compile every `tsootr` and `tsootr no_run` block, run the `tsootr` ones and compare their output; check that `compile_fail` blocks fail with their error code. Default paths: `docs/` and `examples/`. Rules: [doc tests](https://github.com/tsootr/bootstrap/blob/main/docs/internals/specs/doc-tests.md) |
| `--update-snapshots` | store the new text of every [snapshot](testing.md#snapshots) that changed |
| `--contracts=all\|pub\|none` | which contract clauses are checked ([contracts](contracts.md#checking)); the default is `all` |
| `--coverage [--html]` | coverage report (*planned*) |
| `--mutate` | mutation testing (*planned*) |
| `--sys-check` / `--no-sys-check` | check each access of [system code](system-layer.md#testing-system-code) to an address; on for a package with system code |
| `--leaks` | report `Rc` cycles and tasks still alive (*planned*) |
| `-j <n>` | parallelism (*planned*) |
| `--gpu=cpu` / `--gpu=all` | run tests that provide `CpuGpu` only on the CPU (default), or again on every GPU backend of the machine ([19](https://github.com/tsootr/book/blob/main/19-gpu-programming.md#testing-without-a-gpu)) (*planned*) |

With `--json`, each test, or each row of a table, is one line with one object. An error of the check is one line too, as in `tsootr check --format json`.

| Field | Value |
|---|---|
| `name` | the full name |
| `file`, `line` | where the test is declared |
| `status` | `"passed"`, `"failed"`, `"flaky"` or `"skipped"` |
| `time_ms` | how long it ran, in milliseconds |
| `failures` | the assertions that didn't hold: `assertion` (the source), `file`, `line`, and `values`, a list of objects with `label` and `text` |
| `ended_by` | the error or the panic that ended the test, or `null` |
| `input` | for a property test that failed: `values`, the smallest input that fails, as a list of objects with `label` and `text`; `number`, which input failed first; `steps`, how many smaller ones were found; and `seed`. Otherwise `null` |
| `reason` | why it was skipped, or `null` |
| `output` | what it wrote to the standard streams |

With `--docs --json`, each block is one object: `file`, `line` (where the block starts), `status` (`"passed"` or `"failed"`), `time_ms`, and `failures`, a list of texts.

## `tsootr run`

It checks the package of the current directory, or the package or `.tsr` file at `path`, prints every error, and runs `main` when there is none. The arguments after `--` are given to the program. The exit code is that of the program ([runtime](runtime.md#exit-codes)); it is 1 when the check finds an error, and 2 when there is nothing to run.

When the package has several [binaries](#tsootrtoml), `--bin <name>`, written before the path, says which one to run.

`--contracts=all|pub|none`, written before the path, says which contract clauses are checked ([contracts](contracts.md#checking)). The default is `all`.

`--sys-check`, written before the path, checks each access of [system code](system-layer.md#testing-system-code) to an address.

For now, `tsootr run` uses the interpreter of the compiler, except for programs that [call C](interop.md#running-and-testing) or have system code, and with `--sys-check`. It follows the same rules as the machine code of [`tsootr build`](#tsootr-build), but is much slower.

## `tsootr equiv` flags

*Planned.*

Without a symbol, it checks every function whose body changed since the base revision ([11](https://github.com/tsootr/book/blob/main/11-testing.md#old-and-new-version-of-a-function-tsootr-equiv)).

| Flag | Effect |
|---|---|
| `--base <rev>` | the git revision to compare with (default `HEAD`: your uncommitted changes) |
| `--time <duration>` | total time to spend, shared between the functions (default `60s`) |
| `--seed <s>` | replay a reported difference |
| `--json` | structured results: `different`, `no_difference` or `not_checked` for each function, with the input or the reason |

The exit code is 0 if no difference was found and 1 if there is one. Functions that were not checked are listed but don't change the exit code.

## Environment variables

| Variable | Effect |
|---|---|
| `TSOOTR_STD` | a directory with the sources of the standard library, used instead of the copy inside the `tsootr` binary (for working on the library). Its errors are reported with those of the package |
| `TSOOTR_WORKERS` | scheduler worker threads |
| `TSOOTR_IO` | who does the calls for files that may take long, on Linux: helper threads (`epoll`) or the kernel (`uring`). By default, the kernel does them in a program with two or more workers |
| `TSOOTR_BACKTRACE=1` | capture backtraces for errors (*planned*) |
| `TSOOTR_TRACE=tasks` | task lifecycle tracing (*planned*) |
| `TSOOTR_SHUTDOWN_GRACE` | graceful shutdown timeout (*planned*) |
| `TSOOTR_ALLOC_STATS=1` | allocator statistics at exit (*planned*) |
| `TSOOTR_GPU` | choose the GPU or NPU: `cuda:0`, `vulkan:1`, `metal`, `ascend:0`, `cpu` ([gpu](https://github.com/tsootr/std-docs/blob/main/gpu.md#devices)) (*planned*) |
| `TSOOTR_TRACE=gpu` | trace GPU launches, copies and waits (*planned*) |
| `TSOOTR_GPU_TUNE=off` | use default kernel variants instead of measuring ([gpu/ops](https://github.com/tsootr/std-docs/blob/main/gpu-ops.md#speed)) (*planned*) |
