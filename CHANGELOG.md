# Change log

What changed in the language, the standard library and the compiler, for each [version](versions.md). The newest one is at the top. *Next version* has the changes that aren't published yet.

## Next version

### Added

- `tsootr build --release` makes a [release build](cli.md#release-builds), which checks no [contract](contracts.md#checking) and warns about each `todo()` that the program can reach. An optimiser makes the program faster. So far, it keeps fewer variables in memory.

## 0.0.1

28 December 2026.

The first version. The [core](versions.md#the-core) is frozen from here on. The [grammar](grammar.md#changes-since-version-0) lists the changes of the syntax that came before.
