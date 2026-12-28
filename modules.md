# Modules and packages

The rules for modules, imports, visibility and packages. The book explains them in [10](https://github.com/tsootr/book/blob/main/10-modules-and-packages.md). The fields of `tsootr.toml` and the commands are in [cli](cli.md).

## Modules

1. A module is a directory. Every `.tsr` file of the directory belongs to the module, and the files share one namespace. Derives have a namespace of their own ([attributes](attributes.md#derives)).
2. A module's path is its directory path. There are no module declarations.
3. The order of items in a module doesn't matter: an item may be used before its declaration.

## Imports

1. An import is written at the top of a file and applies to that file only.
2. An import path starts with `std/` (the standard library), `~` (the root module of the current package, its `src/` directory), or a package name listed in `[dependencies]`. The path continues with directory names.
3. `import path;` binds the module's last path segment, used as `name.item`. The methods of the module's traits can be called too ([method resolution](types.md#method-resolution)). `import path as other;` binds `other` instead. When the last segment isn't an identifier, because it contains `.` or `-` (`zstd-sys`), the import needs `as` (`E1211`).
4. `import path.{A, b};` binds the listed items by their names. It doesn't bind the module name. Each listed name must be an item of that module (`E1207`) that the importing file can see ([visibility](#visibility)).
5. `import ~.{A};` imports items of the package's root module.
6. A package imports its own modules with `~`. Importing them through the package's name is an error (`E1201`).
7. `~` refers only to the current package. Diagnostics name its modules with `~` too, and those of other packages with their full name. A stack trace names the last segment of the module, and the file: `users.find`.
8. There are no imports relative to the current file, and no glob imports.
9. An import that the file doesn't use is an error (`E1208`).
10. A cycle of imports between modules is an error that shows the cycle (`E1209`). The imports of `*_test.tsr` files don't count: tests are compiled after the module they test, so they may import a module that imports theirs.
11. The prelude is imported into every file implicitly ([std/prelude](https://github.com/tsootr/std-docs/blob/main/prelude.md)). Its names are declared in the module `std/prelude`, except the few that belong to another module of the standard library, such as `Path` in `std/fs`.
12. Importing a module that the prelude already provides (`import std/log;`) binds the same module. It is allowed, isn't reported as unused, and changes nothing. `import std/log as l;` adds `l` as a second name for that module.
13. A declaration or an import in a file hides a prelude name with the same spelling, in its scope: the prelude has the lowest priority of all names. Hiding a prelude name is neither an error nor a warning.
14. A name is declared once per module, and bound once per file. Two items with the same name in one module, in the same file or in two of its files, are an error, and so is an import that binds a name already bound in the file by another import or by an item of the module (`E1210`).

## Visibility

| Modifier | Visible to |
|---|---|
| none | the current module |
| `pub(pkg)` | the current package |
| `pub` | every package |

1. The signature of an item can't use a type that is less visible than the item (`E1202`). For a struct, this is about the fields that are visible, and for a method about one that is as visible as its type.
2. An implementation `impl Trait for Type` is visible where both `Trait` and `Type` are.
3. `@internal` on a `pub` item leaves it out of generated documentation (*planned*); its visibility is unchanged.
4. Black-box tests in `tests/` see only what is `pub` ([11](https://github.com/tsootr/book/blob/main/11-testing.md)). Every `.tsr` file there is for tests only. The files of one directory are one module, so they can share helpers, and no other module can import it. A directory in `tests/` with a `tsootr.toml` is a package of its own.
5. A struct field has its own visibility, private by default. `@open` on a struct gives all its fields the struct's visibility ([types](types.md#structs)).
6. The methods, functions, constants and subscripts in an `impl` block of a type have a visibility of their own too, private by default. Those of a trait have the visibility of the trait. A private method doesn't hide a method of a trait with the same name where it can't be seen.
7. Using something outside the places that can see it is an error (`E1202`).

## Packages

1. A package is a directory containing `tsootr.toml`. It holds one library module tree, one or more binaries, or both.
2. A package is identified by a URL-like path such as `github.com/acme/billing`.
3. *Planned*: the version of each dependency is the lowest version that satisfies every requirement in the build (minimal version selection). `tsootr.lock` records the versions and the hashes of their contents.
4. *Planned*: two major versions of one package are two packages (`stripe` and `stripe/v2`). A build holds at most one version of each.
5. A package has no code that runs when it is installed. Code generation runs through `comptime` ([attributes](attributes.md#comptime)), which has no capabilities.
6. *Planned*: the packages of a workspace share one lock file and one build cache.
7. A dependency with a `path` is the package in that directory, seen from the `tsootr.toml` that lists it. It is listed with the name that it gives itself, and its version satisfies the `version` next to the `path`, if there is one. Two packages can't depend on each other, not through others either, and a build can't have two packages with the same name. Anything else is an error (`E1204`).
8. A program contains the code of its dependencies, the files that they embed and the C libraries that they name, but not their tests and binaries. Errors in a dependency are reported; its lints aren't.
9. Only the tests of a package can import what it lists in `[dev-dependencies]` (`E1205`). Packages that use this one don't need those dependencies.

## Editions

1. The `edition` field of `tsootr.toml` fixes the syntax a package is compiled with, and which lints are errors by default. A lint that only warns can come with any [version](versions.md#changes-of-the-core).
2. A compiler compiles every published edition, and packages of different editions link together.
3. Names are added to the prelude only by a new edition. A package keeps the prelude of its edition.
