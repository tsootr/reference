# Built-in types and the prelude

Everything here is available without `import`. The complete API of each type is in the [standard library reference](https://github.com/tsootr/std-docs/blob/main/README.md), starting with [the prelude](https://github.com/tsootr/std-docs/blob/main/prelude.md).

## Scalars

| Type | Size | Plain | Notes |
|---|---|---|---|
| `Int`, `Int64` | 8 | ✓ | default integer |
| `Int8`, `Int16`, `Int32`, `Int128` | 1/2/4/16 | ✓ | |
| `UInt`, `UInt64`, `UInt32`, `UInt16`, `UInt8` (`Byte`), `UInt128` | 8/8/4/2/1/16 | ✓ | |
| `Float`, `Float32` | 8/4 | ✓ | IEEE 754 |
| `Float16`, `BFloat16` | 2/2 | ✓ | 16-bit floats for GPU and model data ([19](https://github.com/tsootr/book/blob/main/19-gpu-programming.md), [gpu/ops](https://github.com/tsootr/std-docs/blob/main/gpu-ops.md#numbers-in-8-and-16-bits)); arithmetic on the CPU converts to `Float32` |
| `F8E4M3`, `F8E5M2` | 1/1 | ✓ | 8-bit floats for model weights and caches; storage types that convert to and from `Float32` ([gpu/ops](https://github.com/tsootr/std-docs/blob/main/gpu-ops.md#numbers-in-8-and-16-bits)) |
| `Bool` | 1 | ✓ | |
| `Char` | 4 | ✓ | Unicode scalar value |
| `Duration` | 8 | ✓ | signed nanoseconds; literals `5s`, `100ms` |
| `()` | 0 | ✓ | unit |
| `Never` | 0 | — | uninhabited; type of `return`, `fail`, `panic(..)` |

`Int64` is another name for `Int`, `UInt64` for `UInt`, and `Byte` for `UInt8`: each pair is one type.

Common integer methods: `abs`, `pow`, `min`, `max`, `clamp`, `checked_*`, `saturating_*`, `wrapping_*`, `div_euclid`, `gcd`, `to_str`, `parse` (on `Str`), bit methods (`rotate_left`, `count_ones`…) and byte order (`to_le_bytes`…, *planned*). Float methods: `floor`, `ceil`, `round`, `sqrt`, `pow`, `ln`, trigonometry, `total_cmp` and `approx_eq` (*planned*). The complete tables are in [std/math](https://github.com/tsootr/std-docs/blob/main/math.md); `Decimal` and `BigInt` (*planned*) are imported from there.

## Types the compiler implements

Most of the standard library is Tsootr code that anyone could have written. A few types can't be: their operations compile to specific processor or GPU instructions, or the compiler checks them specially. They are documented in their modules, but their implementation is part of the compiler:

| Type | Module | Why the compiler implements it |
|---|---|---|
| scalars above, `[T; N]`, tuples, `Option`, `Result` | prelude | the building blocks of every other type |
| `Simd<T, N>`, `Mask<N>` | [simd](https://github.com/tsootr/std-docs/blob/main/simd.md) | each operation is one vector instruction of the target, or a loop where there is none |
| `Buffer<T>`, `ReadBuffer<T>`, `Shared<[T; N]>`, `Tile16<T>`, and the `gpu.*` functions used inside kernels | [gpu](https://github.com/tsootr/std-docs/blob/main/gpu.md), [19](https://github.com/tsootr/book/blob/main/19-gpu-programming.md) | they compile to the memory, barrier and matrix instructions of each GPU family |
| `Tile<T>`, and `Tensor<T>` inside a tile kernel | [19](https://github.com/tsootr/book/blob/main/19-gpu-programming.md#tile-kernels), [gpu/ops](https://github.com/tsootr/std-docs/blob/main/gpu-ops.md) | the compiler spreads tiles over threads, vector units and matrix units |
| the functions of `std/crypto/raw` | [crypto/raw](https://github.com/tsootr/std-docs/blob/main/crypto-raw.md) | AES, carry-less multiplication and SHA instructions, with constant-time fallbacks |
| `sys.*` | [system layer](system-layer.md) | addresses, system calls and stack switching, for the standard library and for [packages that ask for it](system-layer.md#system-code-in-packages) |

Everything built on top of them (the GPU runtime, the inference operations, the codecs, TLS) is ordinary Tsootr.

In the standard library's sources, the compiler finds the items it needs by the attribute `@builtin`. These are the types above, the types that literals and operators produce (`Str`, `List`, `Map`, `Range`, `Ordering`), the core traits that operators, `for`, `try` and string interpolation call, `Type` and `Code` for [reflection and derives](attributes.md#reflection), the functions `panic`, `todo` and `unreachable`, and what [tests](testing.md) need to run, some of it in `std/testing`. A type the compiler implements is declared with no fields, `@builtin pub struct Int;`. Its methods are declared in an ordinary `impl` block, or in an `impl Trait for Type` block: a method the compiler implements is marked `@builtin` and has no body, `@builtin pub fn len(self) -> Int;`, and the others are ordinary Tsootr. `@builtin` is accepted only in the standard library and only on the names the compiler knows (`E1901`).

## Text and bytes

| Type | Description |
|---|---|
| `Str` | UTF-8 string, COW, small-string optimised. See [07](https://github.com/tsootr/book/blob/main/07-strings-and-collections.md#str) and [std/str](https://github.com/tsootr/std-docs/blob/main/str.md) |
| `StrBuilder` | efficient incremental building |
| `Bytes` | immutable, shareable byte buffer |
| `BytesBuilder` | growable byte buffer |

## Option and Result

```tsootr fragment
enum Option<T> { some(T), none }          // no T? shorthand
enum Result<T, E> { ok(T), err(E) }       // failures stored as values
```

`some`, `none`, `ok` and `err` are the only lower-case variant names in the language. They are so common that they read like keywords, and the naming rule exempts them.

Functions declare failure with a `fails` clause ([08](https://github.com/tsootr/book/blob/main/08-errors.md)). `Result` is only for storing failures as values.

| Method | `Option<T>` | `Result<T, E>` |
|---|---|---|
| `map(f)` | ✓ | ✓ (on success) |
| `map_err(f)` | — | ✓ |
| `and_then(f)` | ✓ | ✓ |
| `map_or(default, f)` | ✓ | ✓ |
| `is_some` / `is_none` | ✓ | — |
| `is_ok` / `is_err` | — | ✓ |
| `ok_or(e)` | ✓ → `Result<T, E>` | — |
| `ok()` | — | ✓ → `Option<T>` |
| `get()` | — | `-> T fails E`: turns the value back into a failing call |
| `Result.of(fn() => f())` | — | captures a failing call as a value |
| unwrap | none: use `??`, `is some`, `guard` or `try`; `?? panic("reason")` for bugs | none: `try r.get()` or `match` |

## Collections

| Type | Description |
|---|---|
| `List<T>` | growable array, literal `[a, b]` |
| `Map<K, V>` | insertion-ordered hash map, literal `[k: v]`, empty `[:]`; `m[k]` returns `Option<V>` |
| `Set<T>` | insertion-ordered hash set |
| `[T; N]` | fixed-size inline array |
| `Range<T>` | `a..b`, `a..=b` |

Full APIs: [list](https://github.com/tsootr/std-docs/blob/main/list.md), [map](https://github.com/tsootr/std-docs/blob/main/map.md), [set](https://github.com/tsootr/std-docs/blob/main/set.md). More in [`std/collections`](https://github.com/tsootr/std-docs/blob/main/collections.md): `Deque`, `PriorityQueue`, `SortedMap`, `SortedSet`, `LruCache`, `Arena`/`Id`, `BitSet`, `SmallList`.

## Ownership and sharing

| Type | Description | `Send` |
|---|---|---|
| `Box<T>` | unique heap value | if `T` |
| `Rc<T>` | shared, read-only, single task | ✗ |
| `Arc<T>` | shared, read-only, atomic count | if `T` |
| `Weak<T>` | non-owning handle to an `Rc` (single task) | ✗ |
| `Cell<T>` | runtime-checked exclusive mutation (single task) | ✗ |

`Mutex` and `Atomic` live in `std/sync`. *Planned*: `RwLock`, `Once`, `Lazy` and `Semaphore`. Full API: [std/sync](https://github.com/tsootr/std-docs/blob/main/sync.md).

## Concurrency

| Item | Description |
|---|---|
| `Task<T, E>` | handle from `spawn` (second-class): `join() -> T fails E`, `cancel()`, `is_done()` |
| `Spawner` | handle from `scope as s` (second-class) |
| `channel<T>(capacity: n)` | returns `(Sender<T>, Receiver<T>)` |
| `sleep(d)`, `timeout(d) { }`, `race { }`, `check_cancel()` | prelude functions |
| `TimedOut`, `TaskPanicked` | standard errors |

## Time

| Type | Description |
|---|---|
| `Time` | UTC instant (wall clock), nanosecond precision, plain |
| `Instant` | monotonic clock reading, plain |
| `Duration` | span, plain |
| `Date`, `DateTime`, `TimeZone` | in `std/time`; full API: [std/time](https://github.com/tsootr/std-docs/blob/main/time.md) |

## Core traits

`Eq`, `Ord`, `Hash`, `Show`, `Debug`, `Copy`, `Plain`, `Default`, `Drop`, `Send`, `Error`, `Iterator`, `Iterable`, `From`, `TryFrom`, `Parse`, `Add`, `Sub`, `Mul`, `Div`, `Rem`, `Neg`, `Index`, `Contains`, `IntoResponse` (std/http), `Arbitrary` (testing). See [09](https://github.com/tsootr/book/blob/main/09-traits-and-generics.md#standard-traits).

Required methods of each core trait (what a hand-written `impl` must provide). Complete examples for each trait are in [`examples/traits/`](https://github.com/tsootr/examples/blob/main/README.md).

| Trait | Required methods | Notes |
|---|---|---|
| `Eq` | `fn eq(self, other: Self) -> Bool` | gives `==` and `!=` |
| `Ord` | `fn cmp(self, other: Self) -> Ordering` | requires `Eq`; `enum Ordering { Less, Equal, Greater }`; gives `<`, `<=`, `>`, `>=`, sorting, and `fn min(own self, own other: Self) -> Self` and `max` |
| `Hash` | `fn hash(self, mut h: Hasher) -> ()` | requires `Eq`; values that are `==` MUST produce the same hash; `Hasher`: [std/hash](https://github.com/tsootr/std-docs/blob/main/hash.md#hasher-and-the-hash-trait) |
| `Show` | `fn show(self) -> Str` | used by `"{x}"` |
| `Debug` | `fn debug(self) -> Str` | used by `"{x:?}"` and test failure messages |
| `Copy` | `fn copy(self) -> Self` | `copy` is a reserved method name ([09](https://github.com/tsootr/book/blob/main/09-traits-and-generics.md#reserved-method-names)) |
| `Plain` | — | marker: implicit copies; includes `Copy`; only derivable, on a type whose fields are all `Plain` (`E0609`) |
| `Default` | `fn default() -> Self` | |
| `Drop` | `fn drop(mut self) -> ()` | called by the compiler only; must not fail |
| `Send` | — | marker: implemented automatically |
| `Error` | `fn source(self) -> Option<Error>`, `fn code(self) -> Str` | requires `Show` and `Debug`; both methods have default implementations |
| `Iterator` | `type Item;` `fn next(mut self) -> Option<Self.Item>` | adapters (`map`, `filter`, …) come with the trait |
| `Iterable` | `type Iter: Iterator;` `fn iter(self) -> Self.Iter` | makes a type usable in `for x in value`; the returned iterator borrows `self`, so it is second-class like every iterator ([07](https://github.com/tsootr/book/blob/main/07-strings-and-collections.md#iteration-and-iterators)) |
| `From<T>` | `fn from(own x: T) -> Self` | used by `try` to convert errors, and by [literals](names-and-bindings.md#literals-and-numbers) that take their type from context |
| `TryFrom<T>` | `type Error;` `fn try_from(own x: T) -> Self fails Self.Error` | conversions that can fail. The number types have a function of the same name that gives an `Option` ([numbers](names-and-bindings.md#literals-and-numbers)) |
| `Parse` | `type Error;` `fn parse(s: Str) -> Self fails Self.Error` | used by `s.parse<T>()` and by `std/config` |
| `Add<R = Self>`, `Sub`, `Mul`, `Div`, `Rem` | `type Output = Self;` `fn add(self, other: R) -> Self.Output` (`sub`, `mul`, `div`, `rem`) | operators `+ - * / %` |
| `Neg` | `fn neg(self) -> Self` | unary `-` |
| `Index<K>` | `type Output;` `fn index(self, key: K) -> Self.Output` | read access `x[k]`; for in-place access use `subscript` ([06](https://github.com/tsootr/book/blob/main/06-memory.md)) |
| `Contains<T>` | `fn contains(self, x: T) -> Bool` | the `x in value` operator |

### Implementations of the built-in types

The implementations of the core traits for the scalar and structural types belong to the compiler: they aren't written in the standard library.

| Types | Implement |
|---|---|
| integer types | `Eq`, `Ord`, `Hash`, `Show`, `Debug`, `Copy`, `Plain`, `Default`, `Add`, `Sub`, `Mul`, `Div`, `Rem`; the signed ones also `Neg` |
| float types | the same as signed integers except `Hash`. `Eq` and `Ord` compare by IEEE 754, under which `NaN` is unordered ([operators](operators.md#arithmetic)) |
| `Bool`, `Char` | `Eq`, `Ord`, `Hash`, `Show`, `Debug`, `Copy`, `Plain`, `Default` |
| `Duration` | `Eq`, `Ord`, `Hash`, `Show`, `Debug`, `Copy`, `Plain`, `Default`, `Add`, `Sub`, `Neg` |
| tuples, `[T; N]` | `Eq`, `Ord`, `Hash`, `Show`, `Debug`, `Copy`, `Plain`, `Default`, each when every item type implements it |
| `Never` | every trait |

Every type implements `Send` except those listed in [concurrency](concurrency.md#send). The other built-in types, such as `Str`, `List`, `Map`, `Option` and `Result`, implement the core traits through `impl` blocks of the standard library, which state their conditions: `impl<T> Eq for List<T> where T: Eq`. `Option<T>` is also `Plain` when `T` is ([memory](memory.md#plain-types-and-copies)); `Result` never is.

### How values are shown

`"{x}"` uses `Show` and `"{x:?}"` uses `Debug`. For the prelude types:

| Value | `Show` (`"{x}"`) | `Debug` (`"{x:?}"`) |
|---|---|---|
| `Int`, `UInt…` | decimal: `42`, `-7` | the same |
| `Float…` | shortest form that reads back exactly, always with a `.` or an exponent: `2.0`, `0.30000000000000004`, `1e-9` | the same |
| `Bool`, `Char` | `true`, `a` | `true`, `'a'` |
| `Str` | the text itself | quoted and escaped: `"a\"b"` |
| `Duration` | the largest exact unit: `90s`, `1500ms`, `2h` | the same |
| `Time` | RFC 3339 in UTC: `2026-01-01T00:00:00Z` | the same |
| `()` | `()` | `()` |
| `List<T>`, `[T; N]` | `[a, b, c]`, items with `Show` | `[a, b, c]`, items with `Debug` |
| `Map<K, V>` | `[k: v, k2: v2]` in iteration order, `[:]` when empty | the same, with `Debug` |
| `Set<T>` | `{a, b}` in iteration order | the same, with `Debug` |
| tuples | `(a, b)` | the same, with `Debug` |
| `Option<T>` | `some(x)`, `none` | `some(x)` with `Debug`, `none` |
| `Result<T, E>` | `ok(x)`, `err(e)` | the same, with `Debug` |
| `Styled` ([term](https://github.com/tsootr/std-docs/blob/main/term.md)) | the text without styles | the text without styles, quoted and escaped like a `Str` |

Derived implementations follow these rules:

1. **`@derive(Debug)` on a struct** shows `Name { field: value, … }` with the fields in declaration order, a tuple struct as `Name(value, …)`, and a struct without fields as `Name {}`.
2. **`@derive(Debug)` on an enum** shows the variant name only, never the type name: `Variant` for a variant without data, `Variant(field: value, …)` for named fields, and `Variant(value, …)` for positional ones.
3. **Values inside** a derived `Debug` use their own `Debug`, so nesting shows the whole value: `User(Create(CreateUser { email: "ada@example.com", admin: true }))`.
4. **`@derive(Show)`** is allowed only on an enum whose variants have no data, and shows the variant name as declared: `Info`. Every other `Show` is written by hand, because text for users is a design decision (`E0603`, [diagnostics](diagnostics.md#e0603)).
5. **Fields.** `@derive` of `Eq`, `Ord`, `Hash`, `Debug` or `Copy` requires every field to implement the trait, and `@derive(Default)` every field without a default value in its declaration (`E0604`). `Plain` has its own rule ([memory](memory.md#plain-types-and-copies)), and so has `Error` ([errors](errors.md#error-types)).
6. **Required traits.** A type that derives `Ord` or `Hash` must also implement `Eq`, and one that derives `Error` must implement `Debug`, by a derive or by hand (`E0604`).
7. **Type parameters.** A generic type has a derived trait for the type arguments that implement the trait: `@derive(Eq)` on `Pair<T>` gives `impl<T: Eq> Eq for Pair<T>`. Lengths don't count, `Plain` looks at the fields instead, and a derived `Error` requires `Show` and `Debug` of the type arguments. A field of type `I.Item` needs a bound on the type itself: `where I.Item: Debug`.
8. **`@derive(Default)` on an enum** gives the first variant without data. An enum without one can't derive it (`E0604`).

#### Visible escapes

Wherever text is shown so that a reader sees exactly what it contains, characters that would be invisible or would act on the terminal are written as escapes. This applies to `Str` and `Char` with `Debug`, to values inserted into `term"…"` ([term](https://github.com/tsootr/std-docs/blob/main/term.md#styles-styled-and-term)), and to the log formatters ([log](https://github.com/tsootr/std-docs/blob/main/log.md)):

| Character | Shown as |
|---|---|
| `"` in a `Str` shown with `Debug`; `'` in a `Char` shown with `Debug` | `\"`, `\'` (only there, where the value is quoted) |
| backslash | `\\`; not in `term"…"`, whose text is for reading |
| line feed, tab, carriage return, NUL | `\n`, `\t`, `\r`, `\0` |
| any other control character (U+0001–U+001F, U+007F, U+0080–U+009F) | `\u{h}`, in lower-case hexadecimal without leading zeros: `\u{1b}` |

These are the escapes of string literals ([grammar](grammar.md)), so shown text can be pasted back into code. Every other character, including accented letters and emoji, is shown as it is.

Values of secret types (`SecretKey`, `PasswordHash`, `tls.PrivateKey`, configuration fields marked `secret`) show as `***` with both `Show` and `Debug`.

## Prelude functions

| Function | Description |
|---|---|
| `print(s)`, `println(s)`, `eprintln(s)` | requires `Stdio` |
| `assert(cond, msg?)` | panics if false |
| `panic(msg) -> Never` | |
| `todo(msg?) -> Never` | marks unfinished code; `tsootr build --release` warns |
| `unreachable(msg?) -> Never` | |
| `discard(own x)` | drop a value early |
| `isolate(f) -> Result<T, TaskPanicked> fails E` | runs `f` in its own task scope; a panic inside becomes `err(TaskPanicked { message, backtrace })`, errors of `f` propagate ([16](https://github.com/tsootr/book/blob/main/16-contracts.md#handling-violations)) |
| `expect`, `expect_eq`, … | available only in tests ([tests](testing.md#assertions)) |

## Capabilities (prelude names)

`Clock`, `Net`, `Fs`, `Env`, `Rand`, `Log`, `Stdio`, `Process`, `Metrics`, `Std` (all of them). Lowercase module aliases `fs`, `env`, `log`, `rand`, `net` give convenient free functions that use the corresponding capability. See [12](https://github.com/tsootr/book/blob/main/12-capabilities.md).
