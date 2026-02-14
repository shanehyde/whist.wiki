# Traits / Interfaces

Polymorphism beyond generics - define shared behavior across types.

## Phase 1 (Implemented)

Phase 1 covers trait declarations, `impl` blocks, and trait bounds on generic struct type parameters. All dispatch is static (monomorphized). No runtime overhead.

### Trait Declaration

```whist
trait Greetable {
    func greet(): string;
    const func id(): i64;
}
```

Traits define required method signatures. Methods are declared without a receiver or body — just the function signature followed by a semicolon. Use `const func` for methods that require an immutable receiver. Impl blocks must match the const-ness exactly.

### Impl Blocks

```whist
struct Dog {
    name: string,
}

impl Greetable for Dog {
    func greet(): string {
        return self.name;
    }
}
```

An `impl` block provides concrete method implementations for a trait on a specific struct type. Methods inside `impl` blocks do not specify a receiver — it is inferred from the `for Type` clause. Use `const func` for immutable-receiver methods. For generic types, specify the type parameters on the impl header: `impl Drop for Box<T>`. Signatures (parameter types and return type) must match the trait's declaration. All trait methods must be implemented — missing methods are a compile error.

### Trait Bounds on Generic Structs

```whist
trait HasValue {
    func value(): i64;
}

struct Box<T: HasValue> {
    item: T,
}
```

Generic struct type parameters can have trait bounds. When instantiating the generic (`Box<Wrapper>`), the compiler verifies the concrete type implements the required trait. If not, it emits: `Type 'X' does not implement trait 'Y'`.

### Error Detection

The checker validates:
- **Missing methods:** `impl Printable for Empty {}` → error if `to_string()` not provided
- **Return type mismatch:** impl method returns `string` but trait declares `i64`
- **Parameter type/count mismatch:** impl method signature differs from trait
- **Trait bound violations:** generic instantiated with a type that doesn't implement the required trait
- **Unknown trait/type:** referencing nonexistent traits or non-struct types in impl blocks

### Implementation Details

- Traits are registered in the checker's first pass (alongside structs and enums) so they can be forward-referenced
- `TYPE_TRAIT` stores method names and function types (signatures without receiver)
- `TraitImpl` records track which types implement which traits
- Impl methods are processed as regular `NODE_FUNC_DECL` nodes — they get mangled names (`Dog_greet`) and registered on the struct type
- No C code is emitted for trait declarations — traits are purely a type-checking concept
- Trait bounds are stored as `type_param_bounds` on `GenericDef` (parallel to `type_params`)

### Grammar

```bnf
<trait-decl>   ::= 'trait' <identifier> '{' { <trait-method> } '}'
<trait-method>  ::= [ 'const' ] 'func' <identifier> '(' [ <param-list> ] ')' [ ':' <type> ] ';'
<impl-decl>   ::= 'impl' <identifier> 'for' <identifier> [ '<' <type-arg-list> '>' ]
                   '{' { <impl-method> } '}'
<impl-method> ::= [ 'const' ] 'func' <identifier> '(' [ <param-list> ] ')' [ ':' <type> ] '{' <block> '}'
<type-param>  ::= <identifier> [ ':' <identifier> ]
```

## Phase 2 (Future)

Features deferred from Phase 1:

### Default Method Implementations

Methods with bodies in trait declarations, used when impl doesn't override:

```whist
trait Eq {
    func eq(other: Self): bool;
    func ne(other: Self): bool { return !self.eq(other); }
}
```

### Trait Inheritance

Traits that require other traits:

```whist
trait Ord: Eq {
    func cmp(other: Self): Ordering;
}
```

### Multiple Bounds

Constraining a type parameter to implement multiple traits:

```whist
func debug_sort<T: Ord + Debug>(items: Span<T>): void { ... }
```

### Generic Traits

Traits parameterized by types:

```whist
trait Iterator<T> {
    func next(): ?T;
}
```

### Associated Types

Types that are part of a trait definition:

```whist
trait Iterator {
    type Item;
    func next(): ?Self::Item;
}
```

### Trait Bounds on Function Type Parameters

Currently bounds only work on generic struct type params. Extending to function-level generics:

```whist
func sort<T: Ord>(items: Span<T>): void { ... }
```

### Where Clauses

For complex bounds:

```whist
func process<K, V>(map: Map<K, V>): void
where
    K: Eq + Hash,
    V: Clone
{ ... }
```

## Phase 3: `dyn Trait` — Dynamic Dispatch ([#201](https://github.com/shanehyde/whist/issues/201))

Runtime polymorphism via vtables. Uses `dyn Trait` syntax (same as Rust) to make dynamic dispatch explicit at the type level.

### Syntax

```whist
// Parameter — accepts any type implementing Animal
func feed(a: dyn Animal): void {
    a.eat();
}

// Variable
var a: dyn Animal = dog;

// Heterogeneous collections
var animals: Vec<dyn Animal> = [];
animals.push(dog);
animals.push(cat);
for a in animals {
    a.eat();  // dynamic dispatch
}

// Struct fields
struct Zoo {
    animals: Vec<dyn Animal>,
}
```

`dyn` is a reserved keyword. The type `dyn TraitName` is an existential — it can hold any concrete type that implements `TraitName`.

### Representation

A `dyn Trait` value is a fat pointer (two words):

```c
typedef struct {
    void* data;            // pointer to RC-managed concrete value
    Animal_vtable* vtable; // pointer to static vtable
} dyn_Animal;
```

### Vtable Layout

Vtables contain only the trait's methods — no drop/cleanup entry needed, since RC cleanup is handled by the cleanup pointer embedded in the RC header ([#202](https://github.com/shanehyde/whist/issues/202)):

```c
typedef struct {
    void (*eat)(void* self);
    void (*sleep)(void* self);
} Animal_vtable;
```

One static vtable is generated per (ConcreteType, Trait) pair:

```c
static Animal_vtable Dog_Animal_vtable = {
    .eat    = (void(*)(void*))Dog_eat,
    .sleep  = (void(*)(void*))Dog_sleep,
};
```

### RC Integration

`dyn Trait` values are always RC-managed (owning). This relies on the RC header cleanup pointer ([#202](https://github.com/shanehyde/whist/issues/202)) — each RC allocation carries a `cleanup` function pointer in its header that knows how to tear down the concrete type.

The lifecycle:

1. **Construction**: `var a: dyn Animal = dog` → `__rc_inc(dog)`, build fat pointer `{ .data = dog, .vtable = &Dog_Animal_vtable }`
2. **Method call**: `a.eat()` → `a.vtable->eat(a.data)` (indirect call)
3. **Scope exit**: `__rc_dec(a.data)` — the cleanup function in the RC header handles Drop and field cleanup for the concrete type, no vtable involvement needed

This works because every RC-allocated object already knows how to clean itself up via its header. The `dyn` call site doesn't need to know the concrete type — it just calls `__rc_dec`.

### Implicit Coercion

Concrete types coerce to `dyn Trait` automatically when:
- Assigning to a `dyn Trait` variable
- Passing to a `dyn Trait` parameter
- Pushing to a `Vec<dyn Trait>`

The checker verifies the impl exists at the coercion site. No explicit cast needed.

### Object Safety

Not all traits can be used with `dyn`. Error at the usage site (not at trait definition):

- **No `Self` in return position** — the concrete return size is unknown
- **No generic methods** — would require infinite vtable entries
- **All methods must have a receiver** — no associated functions

```
error: trait 'Cloneable' cannot be used as 'dyn Cloneable'
  --> file.w:10:15
   | func clone(): Self
   |               ^^^^ returns Self, which has unknown size behind dyn
```

### Grammar

```bnf
<type> = ... | "dyn" <identifier> ;
```

### Deferred

- **Downcasting** — `dyn Animal` back to `Dog` (via pattern matching or `as`)
- **Multiple trait objects** — `dyn Animal + Printable`
- **Borrowed dyn** — `&dyn Trait` (non-owning view, for when borrows are added)

### Orphan Rules

Prevent conflicting implementations — can only implement trait if you own the trait or the type.

### Standard Traits

Core traits the standard library would define: `Eq`, `Ord`, `Clone`, `Debug`, `Default`, `Hash`, `Into<T>`, `From<T>`.

### Operator Overloading

Traits for operator dispatch (`Add`, `Sub`, etc.).

## Open Questions

1. Allow multiple trait impls for same type?
2. Negative trait bounds (`T: !Copy`)?
3. Marker traits (no methods, just tag types)?
4. Const trait methods?
5. Trait aliases?

## Related Features

- [Closures](closures.md) - Traits for callable types (`Fn`, `FnMut`, `FnOnce`)
- Generics - Trait bounds constrain type parameters
- [Pattern matching](pattern-matching.md) - Matching on trait objects
