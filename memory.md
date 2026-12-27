# Memory

The rules of ownership, copies, moves, borrows, exclusivity and destruction. The book explains them in [06](https://github.com/tsootr/book/blob/main/06-memory.md). How the runtime allocates and frees memory is in [runtime](runtime.md).

## Values

1. Every variable owns its value. Assigning, passing or returning a value never makes two variables refer to the same mutable data.
2. A program can't take the address of a value, and there is no pointer arithmetic. (The [system layer](system-layer.md) of the standard library is the only exception.)
3. Functions return owned values. A function can't return a borrow.

## Plain types and copies

1. These types are `Plain`: the number types, `Bool`, `Char`, `Duration`, `Time`, `()`, tuples and fixed-size arrays of `Plain` types, `Option<T>` when `T` is `Plain`, and structs and enums declared with `@derive(Plain)`. `@derive(Plain)` requires every field to be `Plain`, and no `impl` block of the type may have a `with` clause (`E0609`). A generic type that derives it is `Plain` for the type arguments that make all its fields `Plain`. `Plain` can't be implemented by hand (`E0609`).
2. A value of a `Plain` type is copied implicitly wherever it is used, also in the arguments of a call that changes the variable it comes from: `self.set(self.n)`. A `Plain` type also implements `Copy`.
3. `@derive(Plain)` on a type larger than 64 bytes is rejected (lint [`large-plain`](cli.md#lints)).
4. Any other value is duplicated only by calling `.copy()`, which exists when the type implements `Copy`. Types that represent a unique resource (`File`, `TcpStream`, `Mutex`, `Task`) don't implement `Copy`.
5. A `Str`, a `Bytes`, an `Rc` or an `Arc` is copied implicitly too, wherever a use needs ownership and isn't the last one, and in the arguments of a call that changes the variable it comes from. So is an `Option` or a tuple made of these types and `Plain` ones. Such a copy shares what is on the heap and counts it, which takes the same short time whatever the size. What a shared `Str` or `Bytes` holds is copied when one of its owners changes it. No other type that isn't `Plain` is copied implicitly: a struct that holds a `Str` needs `.copy()`.

## Moves

1. Where ownership is needed (a binding, an `own` parameter, a struct field, a return value, an escaping capture), the last use of a variable moves its value. A borrow that lasts longer, such as that of a running task, a loop or a `using`, counts as a use until it ends: a value that is copied implicitly is copied before that, and moving any other value is an error (`E0310`).
2. A use that needs ownership and is not the last use of the variable is an error, unless the type is copied implicitly. When the type implements `Copy`, the error is at that use (`E0302`), with a fix-it that inserts `.copy()`. When it doesn't, no copy is possible: the use moves the value, and the error is at the later use (`E0301`).
3. In a loop, the uses of the next pass come after those of this one. A variable declared outside the loop is therefore moved in it only if the loop is left, or the variable gets a new value, before the next use.
4. A value moved in one branch of an `if` or `match` counts as moved after it. Using it there is an error, whichever branch ran.
5. Only an owner can give a value away. Moving out of something borrowed is an error (`E0303`), unless the type is copied implicitly: a default parameter, a `mut` parameter, a variable of a `for` loop without `own`, a variable of a pattern that borrows, an element `v[i]`, a module-level `val`, or a variable captured by a closure. A `mut` parameter may be moved out of when it gets a new value on every path before the function ends, and before anything that can panic, such as a call: the caller must find a value there even after a panic.
6. A field of an owned struct or tuple can be moved on its own. The other fields stay usable, and the whole value isn't usable until the field gets a new value. When the type implements `Drop`, its fields can't be moved out (`E0303`).

### Moves out of patterns

1. A `match`, an `is` test or a destructuring binding borrows the value it looks at, and its variables name parts of that value.
2. When that value is a temporary, or a variable that is owned and not used later, the parts that an arm uses in a place that needs ownership are moved to the variables of the arm. The parts that aren't moved are destroyed when the value would have been.
3. A guard only borrows the variables of its pattern: moving one is an error (`E0303`).

## Parameter conventions

| Convention | Declared as | The callee gets | The caller writes |
|---|---|---|---|
| default | `x: T` | a read-only borrow | `f(x)` |
| `mut` | `mut x: T` | an exclusive mutable borrow of the caller's variable | `f(&x)` |
| `own` | `own x: T` | ownership | `f(x)`, a move on the last use, or `f(x.copy())` |

1. A `mut` argument is a place the caller may mutate: a `mut` variable, a `mut` or `own` parameter, or a projection of one, written with `&`. Leaving the `&` out, writing it for another parameter, and writing it before something that isn't a place are errors (`E0211`). The place has the type of the parameter: a `mut` argument is never converted, because the function may give it any value of that type (`E0201`). The caller sees the changes after the call.
2. An `own` parameter is a variable the callee owns. It can be reassigned and mutated, and it is dropped at the end of the function unless its value is moved on.
3. `&` is written only before such an argument, in `match &place` and in `&place is pattern`. Anywhere else, as in `mut y = &x`, it is an error (`E0211`), because a borrow can't be kept in a variable.
4. A method receiver takes the convention of its `self` parameter; the `&` is implied. Calling a `mut self` method on a `val` binding or a default-convention parameter is an error (`E0120`).
5. An argument of a default parameter is borrowed also when it converts to a trait type, to `Option<T>` or to another function type: after `f(x)`, the caller still owns `x`.

## Borrows

1. A borrow is the access a parameter, a `for` loop, a closure or a projection has to a value owned elsewhere.
2. A borrow lasts at most for the call, the loop or the block that created it. A borrow can't be stored in a variable that outlives it, a struct field, a collection or a closure that escapes, and it can't be returned.

### Projections

1. A field access `v.f` and an index `v[i]` or `v[key]` produce a projection: a borrow of part of `v`.
2. A projection is used like a borrow: read, passed with `&` as a `mut` argument, iterated with `for mut`, or assigned to (`v.f = x`, `v[i] = x`).
3. The entry `m[k]` of a map may be missing, so it is a borrow only where it is looked at: in `match m[k] { … }`, in `m[k] is …`, in `m[k]?.method()`, and in `m[k]?.field` when the type of the field is copied implicitly. In `match &m[k]` and `&m[k] is …`, a name written `mut v` changes the value in the map. The map is borrowed as long as the value is used. Anywhere else `m[k]` is a copy, which needs a value type that implements `Copy` (`E0604`). A pattern that is a name for the whole `Option`, as in `match m[k] { o => … }`, gets such a copy too, and can't be changed in place (`E0120`).
4. A `subscript` declaration in an `impl` block defines a projection for a type, with `yield` in place of `return`. It has at least one parameter besides `self` (`E0212`). A type can have several: the number of values in `x[…]` decides which one is used, so two with the same number of parameters are an error (`E1210`). What it yields is a part of `self` or of another parameter: not a computed value, not a constant, and not a variable (`E0212`). A name from a pattern of `match` or `is` stands for the part that it names, so `match self.slots[i] { some(v) => { yield v; } … }` lends what is inside the `Option`; a name written `mut v` is a variable. What is lent may be read, and assigned to when the base is mutable. Nothing can be changed through it when it is a part of a parameter that the `subscript` only reads, or of a value in an `Rc` or an `Arc` (`E0120`).
5. A `subscript` runs exactly one `yield` on every path to its end; a path that panics needs none (`E0212`). The access lasts as long as the caller uses it, and what was passed to the parameters that borrow exists until then; when a `match` or an `is` test looks at it and the names of the pattern are all copies, it ends before the code after the pattern. Then the `subscript` runs what comes after the `yield`, also when the caller panics during the access. `return` ends it there, without a value: a `subscript` returns nothing. A `yield` can't be in a closure, in a function declared inside, in a task or in a `defer` statement.

## Exclusivity

1. While a value is borrowed `mut`, no other access to it, reading or writing, overlaps that borrow.
2. While a value is borrowed read-only, it isn't mutated (`E0310`).
3. Passing the same variable to two `mut` parameters of one call is an error (`E0311`).
4. Different fields of a struct are separate values: they may be borrowed independently. Two indices of the same collection are not known to be different, so they count as the same value.
5. These checks are made during compilation, within one function.

## Destruction

1. When a variable goes out of scope and still owns its value, the value is destroyed. A moved value is destroyed by its new owner.
2. Local variables are destroyed in reverse order of declaration. The `defer` actions of the scope take part in this order: what comes last in the source is undone first.
3. Destroying a struct runs its `drop` method, if it has one, and then destroys its fields in declaration order. A list destroys its elements from front to back.
4. A value that isn't stored in a variable is destroyed after the call or operator that uses it: in `print_name(load_user())`, the user is destroyed when `print_name` returns. The value that a `match`, an `is` test or a `for` loop looks at is destroyed when the code that can use its parts is done.
5. A panic unwinds the current task and destroys every value in scope ([runtime](runtime.md#panics)).
6. Everything that exists when a panic starts is destroyed exactly once: also the finished parts of a value that was being made, such as the first items of a list, and what a call that hadn't started was going to get. When a `drop` panics, the rest of the value is still destroyed, and then the values after it.
7. A second panic while values are destroyed because of the first one ends the program at once, with exit code 134. Nothing else is destroyed. A panic that `isolate` stops inside a `drop` isn't such a second panic.
8. Destroying a value never uses up the stack, however deep the value is: a chain of a million boxes is destroyed like a short one. This is about the parts of a value, and not about what a `drop` method calls itself.

### `drop`

1. A type gets a `drop` method only through `impl Drop for T`, whose `drop(mut self) -> ()` can't fail. A `drop` that needs a capability names it on the block, `impl Drop for T with Fs`: the value keeps the implementation it was created with ([capabilities](capabilities.md#implementations-that-need-capabilities)).
2. `drop` runs exactly once per value. It can't be called directly (`E0602`); `discard(x)` destroys a value before the end of its scope.

### `defer` and `errdefer`

1. `defer statement;` or `defer { … }` runs when the enclosing scope exits: by reaching its end, `return`, `break`, `continue`, `fail`, propagation by `try`, or unwinding from a panic. Nothing of its own can leave it (`E0207`): no `return`, no `break` or `continue` of a loop around it, and no error, which is handled inside with `catch`.
2. `errdefer` runs only when the scope exits through an error: `fail`, or propagation by `try`.
3. Deferred actions run in reverse order of their `defer` statements. The variables declared before a `defer` still exist when it runs, and those declared after it are already destroyed.

## Initialisation

1. A variable is assigned before every use (`E0304`). A declaration without an initialiser, `val x: T;`, is followed by exactly one assignment on every path before the first use. A second assignment is an error too (`E0304`).
2. No type has an implicit zero value.

## Shared ownership

1. `Rc<T>` and `Arc<T>` give shared access to a value on the heap. The value can't be mutated through them.
2. Shared mutation goes through a type that enforces exclusivity while the program runs: `Cell`, `Mutex`, `RwLock` or `Atomic` ([std/sync](https://github.com/tsootr/std-docs/blob/main/sync.md)).
3. `Rc<T>` isn't `Send`; `Arc<T>` is `Send` when `T` is ([concurrency](concurrency.md#send)).

### Reading through `Box`, `Rc` and `Arc`

1. Where a value of type `T` is only read, a `Box<T>`, `Rc<T>` or `Arc<T>` is accepted, and the value inside is read. For a default parameter that value may also convert to the type of the parameter: a `Box<Circle>` is accepted for `s: Shape`, and an `Rc<Str>` for `s: Option<Str>`. This holds for field access, method calls, indexing, operators, the value of a `for` loop, a default parameter, and a pattern that looks into the value.
2. A pattern that only names the value (`x`, `_`) matches the `Box`, `Rc` or `Arc` itself. Inside a pattern, each part is read through in the same way: `.Add(.Num(a), rest)` matches a variant with two `Box` fields.
3. A method that `Box`, `Rc` or `Arc` has itself, such as `copy`, is chosen before one of the value inside ([types](types.md#method-resolution)).
4. The value in a `Box` can be changed in place, when the `Box` can: `b.field = v`, `f(&b)`, or a `mut self` method. The value in an `Rc` or `Arc` can't (`E0120`).
5. The value can't be moved out this way (`E0303`), so an `own` parameter of type `T` doesn't accept a wrapper (`E0201`). `into_inner()` takes the value out of a `Box`.
6. When the type that a place expects isn't known yet, as for a parameter `x: T` of a generic function, the wrapper itself is passed.

## Functions that don't allocate

Some code must not ask for memory: code that an interrupt enters, code that holds a lock of the allocator, or a loop that has to take the same time in every round. `@no_alloc` on a function makes the compiler check this.

```tsootr fragment
/// The place for the next item. The scheduler calls it with a lock held.
@no_alloc
fn next_slot(mut ring: Ring) -> Option<Int> {
    if ring.used == ring.slots.len() { return none; }
    val at = (ring.first + ring.used) % ring.slots.len();
    ring.used += 1;
    some(at)
}
```

1. A function with `@no_alloc` can't allocate, also not through the functions that it calls (`E0312`). The functions that it calls need no mark. The error is at the last place in the code of the program, and shows the calls that lead there.
2. Every request for memory counts, also one that happens only sometimes, such as `push` on a list that has room. What only gives memory back doesn't count, even though the end of a very long chain of values can ask for a little when the stack is nearly used up. Neither does a copy of a `Str`, an `Rc` or an `Arc`, which shares the memory.
3. A panic doesn't count from the moment it begins: its report, the values in the report of a contract, and the cleanup that belongs to it. A text that the function builds for a panic does count, as in `panic("no slot {n}")`.
4. A closure that the function makes, or a function whose value it uses, counts as if it was called. A function value that it gets from elsewhere doesn't count: whoever made it answers for it. The same holds for what happens when such a value, or a `dyn` value from elsewhere, is destroyed.
5. A method on a `dyn` value or of a capability can be called only if its declaration in the trait has `@no_alloc` too, because the implementation isn't known. The mark in a trait holds for every implementation, which doesn't repeat it. A call of a C function is an error.
6. The attribute stands on a function or a method with a body, or on a method of a trait. It is an error on a C function, a `comptime fn` and `main` (`E0312`).
7. Each copy of a generic function is checked by itself. Only functions that the program can reach are checked, because only for those everything that they call is known. A program or a test that reaches one is compiled, also by `tsootr run` and `tsootr test`.
8. The answer doesn't depend on an optimisation: a call that would never happen counts, unless `if comptime` leaves it out.
