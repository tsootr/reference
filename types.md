# Types

The rules for structs, enums, methods, layout, traits and generics. The book explains them in [05](https://github.com/tsootr/book/blob/main/05-structs-and-enums.md) and [09](https://github.com/tsootr/book/blob/main/09-traits-and-generics.md). The built-in types are in [built-in types](builtin-types.md), and attributes and derives in [attributes](attributes.md).

## Structs

1. A struct declares named fields `name: Type`, separated by commas. A field may have a default value, `name: Type = expr`, evaluated each time a literal leaves the field out. Two fields can't have the same name (`E1210`).
2. A field, named or positional, is private to the module unless it is marked `pub` or `pub(pkg)` (named fields only), or its struct is `@open` (rule 7). Reading, setting or naming a private field outside the module is an error (`E1202`). Visibility levels are in [modules](modules.md#visibility).
3. A struct literal `T { field: value, … }` gives every field that has no default, each at most once (`E0210`). `T { name }` is shorthand for `T { name: name }`. `T { field: value, ..base }` takes the remaining fields from `base`, moving or copying them by the usual rules ([memory](memory.md)).
4. Outside the struct's module, a literal can't be written when the struct has a private field.
5. A tuple struct `struct UserId(Int);` has positional fields, read as `.0`, `.1`, …, or with a [pattern](expressions.md#patterns), `Rgb(r, _, b)`. A positional field takes no visibility modifier: it is private to the module unless the struct is `@open` (rule 7). Outside the module, `T(…)` and `.0` are allowed only when the fields are visible. A unit struct `struct Marker;` has no fields.
6. A struct with one field is a distinct type from that field's type: no conversion between them is implicit (`E0201`), except that a [literal](names-and-bindings.md#literals-and-numbers) converts when the struct implements `From` for it.
7. `@open` on a `pub` or `pub(pkg)` struct gives every field, named or positional, the visibility of the struct.
8. Naming a field that the struct doesn't have, in a literal, a pattern or after `.`, is an error (`E0204`).
9. `@open` is an error (`E1203`) on a struct without `pub` or `pub(pkg)`, on a struct with a field that has its own visibility modifier, and on a struct that declares an `invariant` ([contracts](contracts.md#type-invariants)).

## Enums

1. An enum declares variants, separated by commas. A variant has no data, named fields `V(name: T, …)`, or positional fields `V(T, …)`.
2. A variant is written `Type.Variant(…)`, or `.Variant(…)` where the expected type is known. In patterns, variant names resolve against the scrutinee's type. A variant name the enum doesn't have is an error (`E0204`), and so are two variants, or two fields of one variant, with the same name (`E1210`).
3. With `@repr(Int)`, an enum whose variants carry no data stores each variant as an integer, and each variant may be given a value: `Low = 1`. A variant without one gets the value of the variant before it plus one, and the first variant gets 0. Two variants with the same value are an error (`E1210`), and so is a value in an enum without `@repr(Int)` (`E1301`). The enum has the functions `fn from_int(n: Int) -> Option<Self>` and `fn to_int(self) -> Int`.
4. A recursive struct or enum reaches itself only through a type that stores its value elsewhere: `Box<T>`, `List<T>`, `Map<K, V>` or another collection. One that contains itself is an error (`E0216`).

## Methods

1. Methods are declared in `impl T { … }`. A type may have several such blocks, all in the module that declares the type (`E0607`).
2. A method's first parameter is `self`, `mut self` or `own self`, with the conventions of [memory](memory.md#parameter-conventions). `self` at another place, or in a function outside an `impl` block or a trait, is an error (`E0124`). A function in an `impl` block without `self` is an associated function, called as `T.name(…)` and not on a value (`E0204`).
3. An `impl` block may declare associated constants, always with their type: `val NAME: T = expr;`. A constant is read as `T.NAME`, and can't be changed (`E0120`).
4. In an `impl` block, `Self` denotes the implementing type. It stands wherever the name of that type can: `Self { … }`, `Self.NAME`, and `Self` alone as the value of a struct without fields.
5. The methods, functions and constants in the `impl T` blocks of a type have different names, also when they are in different blocks (`E1210`). `impl Id<Int>` and `impl Id<Str>` are blocks for different types, so both may declare the same name. A function without `self` or a constant can't have the name of a variant of the type.
6. A method may have the name of a field or of a variant: `p.size` is the field and `p.size()` calls the method, `Result.ok(x)` is the variant and `r.ok()` calls the method.

## Layout

1. The compiler chooses the order of fields and the padding of a struct, and the representation of an enum. A program can't observe addresses.
2. `@repr(C)` and `@repr(packed)` fix the layout of a struct, for bytes that something else reads or writes: a file format, a device, the operating system. The types with a *fixed layout* are the integer and float types, `Bool`, `Char`, `sys.Ptr` and `sys.PtrMut`, arrays of such types, and the structs with one of these attributes. They have the same layout on every target.
3. `@repr(C)` lays out the fields in declaration order, as a C compiler does. Each field starts at the next multiple of its alignment, and the size of the struct is rounded up to a multiple of its own alignment:

   | Type | Size | Alignment |
   |---|---|---|
   | a number, `Bool`, `Char`, an address | 1, 2, 4, 8 or 16 bytes. `Bool` has 1, `Char` 4 and an address 8 | its size |
   | `[T; N]` | `N` times the size of `T` | that of `T`, also when `N` is 0 |
   | a struct with `@repr(C)` | as above; 0 without fields | the largest one of its fields; 1 without fields |
   | a struct with `@repr(packed)` | the sum of its fields | 1 |

4. `@repr(packed)` lays out the fields in declaration order without padding. A field can start at any byte. Reading, changing and lending it work as for every other struct.
5. Every field of such a struct has a type with a fixed layout, and the struct has no type parameters, except for numbers such as `comptime N: Int`. Anything else is an error (`E1301`). So is one of these attributes on an enum, because bytes from elsewhere may be no variant of it. Use an integer, and `from_int` of an enum with `@repr(Int)`. The types with a fixed layout can't need their own size, as in `struct A { x: [Byte; sys.size_of<A>()] }` (`E0216`).
6. The bytes of the padding have no defined value. A struct that leaves the program declares its padding as fields, such as `unused: [Byte; 3]`, and sets them to 0. Otherwise it may give away what was in memory before.
7. *Planned*, with `std/gpu`: viewing bytes as values of a type (`Buffer.view<U>`) requires a type with a fixed layout for which all bytes are right. So it has no `Bool`, no `Char` and no address in it.

```tsootr fragment
/// The start of a network packet of the protocol UDP. Its numbers have the
/// highest byte first.
@repr(C)
@derive(Plain)
struct UdpHeader { from: UInt16, to: UInt16, length: UInt16, checksum: UInt16 }

@repr(C)
struct Padded { kind: Byte, size: UInt32 }          // 8 bytes: `size` starts at 4

@repr(packed)
struct Tight { kind: Byte, size: UInt32 }           // 5 bytes: `size` starts at 1
```

## Type aliases

`type Name = Type;` gives another name to a type. The alias and the type are the same type. An alias can't refer to itself, directly or through other aliases (`E0216`).

## Traits

1. A trait declares methods, associated types, associated constants and [contracts](contracts.md). It has no fields. A method may have a default body. All of these have different names, in the trait and in each `impl` of it (`E1210`).
2. A type implements a trait only through `impl Trait for Type { … }`, which defines every method without a default body, every associated type without a default and every associated constant without a value, and nothing the trait doesn't declare (`E0605`), or through `@derive`. Each method has the signature that the trait declares: the same receiver, conventions, types, error set and type parameters, and no bounds that the trait's method doesn't have (`E0605`). In it, `Self`, the trait's type parameters and `Self.Item` stand for what the `impl` gives. The names of parameters and of type parameters may differ. Only the trait can give a parameter a default value, because a call may not know which `impl` it runs: a default value in the `impl` is an error (`E0605`). A method that can't fail still repeats the `fails` clause of the trait. An associated type can't be written with itself, directly or through others (`E0216`).
3. A trait may require other traits, `trait Entity: Eq + Hash + Show { … }`; a type that implements it must implement them too, by an `impl` or a derive (`E0604`). An associated type may have bounds, `type Iter: Iterator;`, which the type given by each `impl` must meet (`E0604`).
4. `requires` and `ensures` clauses on a trait method apply to every implementation. An implementation may add `ensures` clauses but not `requires` clauses.
5. An associated constant of a trait is written with its type, `val LIMIT: Int;`, and may have a value, `val LIMIT: Int = 10;`, which an `impl` can replace. The constant of an `impl` has the type that the trait declares (`E0605`). It is read through a type, as `Account.LIMIT`, `Self.LIMIT` or, with the bound `T: Trait`, `T.LIMIT`. A constant in an `impl T` block hides one of a trait with the same name. When two traits in scope give the type a constant with that name, reading it is an error (`E0601`).

### Coherence

1. A program has at most one implementation of a trait for a type (`E0606`). A trait with other type arguments is another trait: a type can implement both `From<Str>` and `From<Int>`, or both `Sub` and `Sub<Duration>`. An argument that is left out stands for its default.
2. The bounds of an implementation count. `impl<T: Data> IntoResponse for T` is for every type that implements `Data`, so a type without `Data` can have an implementation of its own beside it.
3. `impl Trait for Type` is written in the module that declares `Trait` or the module that declares `Type` (the orphan rule, `E0607`).
4. The type of an `impl` block contains no associated type, such as `A.Item` or `T.Item`: which type that is depends on the blocks (`E0124`). The arguments of the trait may contain one, as in `impl From<T.Item> for Holder<T>`.

### Reserved method names

1. Only `impl Copy for T` may define a method called `copy`, and only `impl Drop for T` a method called `drop` (`E0602`). No other trait may declare them.
2. The reservation applies to methods only. Variables, parameters and free functions may use these names.
3. `drop` is never called directly (`E0602`, [memory](memory.md#drop)).

### Operators

1. An operator applies to a type only through its operator trait (`Add`, `Sub`, `Mul`, `Div`, `Rem`, `Neg`, `Index`, `Eq`, `Ord`). There are no user-defined operator symbols.
2. `==` and `!=` always use `Eq`; `<`, `<=`, `>`, `>=` always use `Ord`.
3. An operator applied to a type that doesn't implement its trait is an error (`E0604`).

The operator traits and their methods are listed in [built-in types](builtin-types.md#core-traits).

## Method resolution

For a call `x.name(args)`:

1. A method of an `impl T` block of `x`'s type is chosen first. An array `[T; N]` also has the methods that the `impl` blocks of `List<T>` declare with a plain `self`, without `mut` or `own`.
2. Otherwise, a method of a trait that the type implements and that is in scope is chosen: a trait of the module, an imported one, or one of the prelude. Importing a module, `import std/term;`, puts in scope every trait of that module that the file can see, for its methods only: as a name, the trait is still `term.Style`. When there is none and `x` is a `Box`, `Rc` or `Arc`, the search starts again with the type of the value inside ([memory](memory.md#reading-through-box-rc-and-arc)).
3. When two or more such traits provide `name` and no `impl T` block does, the call is an error that lists the candidates (`E0601`). `Trait.name(x, args)` calls the method of a given trait. A trait that a type implements several times, with different type arguments, counts once for each: the types of the arguments and of the result choose, and the call is an error (`E0601`) when they don't. For a trait `Convert<T>`, `Convert<Int>.name(x)` calls the method of the implementation with the type argument `Int`. Two bounds with the same trait, `T: Convert<Int> + Convert<Str>`, work in the same way.
4. When neither the type nor a trait in scope provides `name`, the call is an error (`E0204`).
5. `T.name(args)`, with the name of a type before the dot, calls a function without `self`. A method with `self` needs a value (`E0204`). The name of a struct without fields is its only value too, so `Marker.name()` can call either.

Consequently, adding an import never changes which method an existing call runs: it either leaves the call unchanged or makes it an error.

## Dynamic dispatch

1. Where a type is expected, the name of a trait is a type, called a *trait type*: its values are the values of every type that implements the trait. `A + B` is the trait type of the values that implement both. In a bound, a supertrait list and before `for` in an `impl`, the name is the trait itself. A trait type is the same type whatever its values are: a `List<Shape>` that holds only circles is still a `List<Shape>`.
2. A value of a type `T: Shape` converts to `Shape` where a `Shape` is expected. Besides a [literal](names-and-bindings.md#literals-and-numbers), which can take its type from context, no other value converts implicitly to another type. It doesn't apply to the argument of a `mut` parameter, which must already have the trait type ([memory](memory.md#parameter-conventions)). A value of a trait type converts in the same way to the trait type of some of its traits or of their supertraits. A type that contains `T` doesn't convert: a `List<Circle>` isn't a `List<Shape>` (`E0201`), but a list literal is one where that type is expected.
3. Every trait can be used as a type. A method with type parameters, without a `self` parameter, or with `Self` in a parameter type, can't be called on a value of a trait type; the error is reported at the call (`E0608`).
4. A method called on a `Shape` that returns `Self` or `Option<Self>` gives a `Shape` or an `Option<Shape>`. So `.copy()` on a `Shape` gives another one; it is available when `Shape` requires `Copy`. A method that has `Self` anywhere else in its return type, such as `List<Self>`, or in its `fails` clause, can't be called on a value of a trait type (`E0608`).
5. `Iterator<Item = Int>` says what an associated type of the trait is. The trait itself must declare it (`E0124`). Only a value whose type has that associated type converts to it (`E0604`). Without it, as in `Iterator`, the associated type is unknown: it is equal to no other type, and a method whose signature uses it can't be called, nor can a `for` loop go through the value (`E0608`).
6. The type `Shape` satisfies the bound `T: Shape` when every method of `Shape` and of its supertraits that has no default body can be called on a value of a trait type, and every constant of theirs has a value. Otherwise it is an error (`E0604`), because generic code may call every method of a bound. So a trait type is never `Eq`, `Ord` or `Hash`, also when the trait requires them: the two values of `a == b` could have different types.
7. In generic code, a method that can't be called on a value of a trait type runs its default body, with the trait type as `Self`, also when the type of the value has its own version. In the same way, `T.LIMIT` is then the value that the trait gives. Every other method runs as the type of the value defines it.
8. A trait type, also one named by a type alias, can't be the type of an `impl` block: neither `impl Named for Shape` nor `impl Shape { … }` is allowed (`E0124`). `impl<T: Shape> Named for T` covers every type that implements `Shape`, and also `Shape` itself when it satisfies the bound (rule 6). Its methods then run with `Shape` as `T`.

## Generics

1. Functions, structs, enums, traits, `impl` blocks and type aliases may take type parameters: `<T>`, `<T: Bound>`, `<T: A + B>`. The type parameters and the `comptime` parameters of one item have different names, and a method can't reuse those of its trait or `impl` block (`E1210`).
2. Bounds may also be written in a `where` clause after the signature. A bound of a type parameter or of a `where` clause may say what an associated type of its trait is: `I: Iterator<Item = Int>`. Inside the item, `I.Item` is then `Int`. The trait itself must declare the associated type, not one of its supertraits (`E0124`). A type can implement a trait several times, with different type arguments: `T.Out` is then the one of the implementation that the bound of `T` names. When two bounds of `T` declare it, a call of a method that uses it is an error (`E0601`), and so is writing `T.Out`. For a type like `Money`, `Money.Out` is an error when its implementations give different types for `Out` (`E0601`), or when none gives one (`E0124`). In an `impl` block, `Self.Out` is the one that the block gives. A trait type gives an associated type in the same way ([dynamic dispatch](#dynamic-dispatch)). Nowhere else can it be (`E0201`): not in the supertraits of a trait, and not in the bounds of an associated type.
3. A type parameter of a trait may have a default, `trait Add<R = Self>`, and so may an associated type of a trait, `type Output = Self;`. An `impl` that leaves the parameter or the associated type out gets the default. Of the other declarations, only functions can have such defaults (`E0002`).
4. A type parameter of a function may have a default too: `fn get<Args = (Request,), H: Handler<Args>>(own h: H)`. A call uses it when nothing else says the type:
   - The arguments, the expected type and the bounds decide first. The default is used at the end of the function that contains the call, for a type of which nothing is known.
   - A closure whose parameters have no types may be the argument for a type parameter such as `H`, with a bound that names the parameter with the default. Then the default is used before the body of the closure is checked, and the closure's parameters get their types from the implementation of the trait for functions with as many parameters. `get(fn(req) => req.path())` works because `Handler<(Request,)>` is implemented for functions of a `Request`.
   - Written type arguments are written for every parameter, also for those with a default (`E0201`).
   - A method in an `impl Trait for Type` block has no defaults of its own (`E0605`): those of the trait count.
5. A type argument is inferred from the arguments when it isn't written. A written type argument constrains the arguments (`E0201`). Only functions and types take them: behind a value or a variant they are an error, and `Option<Int>.some(1)` has them behind the enum (`E0201`).
6. Inside a generic item, a value of type `T` supports only the operations of `T`'s bounds. The same holds for a value of an associated type, such as `I.Item`: its bounds are those of a `where` clause, `where I.Item: Debug`, and those that the trait declares for it. A missing trait is `E0604`, and an unknown method or field is `E0204`. An associated type is a type of its own, equal to another type only when a bound says so: `a + b` has the type `T.Output`, and is a `T` only with `T: Add<Output = T>` (`E0201`).
7. At each use of a generic item, every type argument implements the traits its bounds and `where` clauses require, and has the associated types they give (`E0604`). This is also checked where the type is only written, as in `fn f(x: Shown<Money>)`. A type alias such as `type Twice<T> = Pair<T, T>;` needs no bounds of its own: each use of it must meet those of `Pair`.
8. A generic item is compiled once for each distinct list of type arguments (*monomorphisation*). Identical instances are shared across a build.
9. These are not part of the language: type parameters that take parameters, specialisation, a variable number of type parameters, and values as type parameters other than lengths.

### Length parameters

1. A parameter `comptime N: Int` in a type parameter list is a length. It has no other type than `Int` (`E0411`). It may be used as the length of `[T; N]` and of the vector types `Simd<T, N>` and `Mask<N>`.
2. A length is inferred from the argument types, or written as a type argument: `Grid<Int, 2>`, `size<2>()`. A written length is an integer literal, a module-level `val` of type `Int`, or a length or `comptime` parameter of type `Int`. In system code, the length of an array can also be [`sys.size_of<T>()`](system-layer.md#memory-layout) and the like.
3. A length where the parameter is a type, and a type where it is a length are errors (`E0201`), and so is a negative length (`E0410`). When only a copy of a function knows the length, the error is at the call that asks for this copy (`E1302`). `Grid<Int, 2>` and `Grid<Int, 3>` are different types.
4. Lengths are equal when their values are. The value of a `comptime` expression in a length is computed where it is compared with another length: `val a: [Int; 4] = fill(comptime WIDTH + 1)`. One that uses a type parameter or a `comptime` parameter has no value while the function is checked, so it is equal only to itself (`E0201`).
5. Types can't compute with a length: `[T; N * 2]` is not a type (`E0410`). A relation between lengths is checked with `comptime assert` in the body.
6. Each length used produces a separate copy, like each type argument.
