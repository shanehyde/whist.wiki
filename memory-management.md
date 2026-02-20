# Memory Management

Automatic memory management using reference counting with cleanup function pointers.

## Goals

1. **Safety** — No use-after-free, double-free, or memory leaks
2. **Predictable** — Deterministic destruction (no GC pauses)
3. **Ergonomic** — Minimal annotation burden on the programmer
4. **Efficient** — Low overhead, optimize common patterns
5. **C-compatible** — Must compile to reasonable C code

## Model: Simple Reference Counting

All references are equal — there is no owner/borrower distinction. Every heap-allocated value has a reference count; the last reference to leave frees the memory. This is the simplest mental model and the most flexible.

```whist
func example() {
    var a = new Point{x: 10, y: 20}   // refcount = 1
    var b = a                          // refcount = 2
    // b out of scope → refcount = 1
    // a out of scope → refcount = 0 → freed
}

func escape() -> Point {
    var point = new Point{x: 10, y: 20}
    return point   // ownership transferred to caller
}
```

Future ownership annotations (`&T` borrows, `move` transfers) will layer on top of this model as optional optimizations. See [[Ownership|ownership]] for details.

## RC-Managed Types

The following types are heap-allocated and reference-counted:

| Type | Description |
|---|---|
| `new Struct{...}` | User-defined structs allocated with `new` |
| `Vec<T>` | Dynamic arrays |
| `StringBuilder` | Mutable string builder |
| `string` | Immutable strings (RC-managed, contents are `const char*`) |
| `Box<T>` | Heap-allocated value wrapper with auto-deref |
| Enums with RC fields | Enums where any variant contains an RC-managed type |

Value types (`i64`, `f64`, `bool`, `char`, `u8`) are stack-allocated and copied — they have no RC overhead.

## Allocation

```whist
// Heap allocation with new — refcount starts at 1
var point = new Point{x: 10, y: 20}

// Box<T> wraps a value type in an RC-managed heap allocation
var score = new Box<i64>{value: 0}

// Autoboxing shorthand
var ^score = 0   // Equivalent to new Box<i64>{value: 0}
```

All `new` allocations use `__rc_alloc`, which prepends an `__RcHeader` containing the reference count and a cleanup function pointer.

## Scope-Based Cleanup

The compiler tracks which variables in each scope are RC-managed and emits cleanup code automatically:

```whist
func example() {
    var a = new Foo{x: 1}        // RC tracked at scope depth 0
    if condition {
        var b = new Bar{y: 2}    // RC tracked at scope depth 1
        use(b)
        // End of if-block: __rc_dec(b)
    }
    use(a)
    // End of function: __rc_dec(a)
}
```

Cleanup is emitted at:
- **Block exit** — variables declared in the block are decremented
- **Return statements** — all live RC variables are decremented before returning
- **Implicit void returns** — cleanup emitted at end of function body when the last statement isn't `return`

## Cleanup Function Pointers

Each `__RcHeader` stores a cleanup function pointer, set at allocation time:

```c
typedef struct {
    int32_t refcount;
    void (*cleanup)(void*);
} __RcHeader;
```

When `__rc_dec` drops the refcount to zero, it calls the cleanup function (if non-NULL) before freeing the memory. The cleanup function handles:

1. **Drop trait** — calling the user-defined `drop()` method if the type implements `Drop`
2. **Nested RC fields** — decrementing any RC-managed fields within the struct

```c
// Generated for a struct with RC fields and a Drop impl
void __MyStruct_cleanup(void* raw) {
    MyStruct* self = (MyStruct*)raw;
    self->__drop(self);              // Call Drop trait
    __rc_dec(self->name);            // Dec RC field
    __rc_dec(self->items);           // Dec RC field
}
```

This means `__rc_dec` is universal — the same function handles all RC types. Type-specific behavior is embedded in the cleanup pointer at allocation time.

**Exception:** Enum value types use `__rc_dec_EnumName(v)` since they are not heap-allocated and don't have an `__RcHeader`.

## Drop Trait

Types can implement `Drop` for custom cleanup logic (closing files, releasing resources):

```whist
trait Drop {
    func drop()
}

impl Drop for FileHandle {
    func (FileHandle) drop() {
        close_file(self.fd)
    }
}
```

The `drop()` method is called automatically by the cleanup function when the refcount reaches zero. It runs before nested RC fields are decremented.

The compiler sets `has_drop` and `has_rc_fields` flags on struct types during type checking. Generic Drop is supported — the checker falls back to `lookup_generic_def` for impl targets, and flags are propagated during instantiation.

## Assignment and Copying

Assignment of RC types increments the reference count — both variables share the same heap object:

```whist
var a = new Point{x: 10, y: 20}
var b = a          // __rc_inc(a) — refcount = 2, both point to same object
b.x = 99
print(a.x)         // 99 — same object
```

## Function Parameters

Currently, passing an RC value to a function increments the reference count on entry and decrements on return:

```whist
func process(item: Item) {
    // __rc_inc(item) on entry
    use(item)
    // __rc_dec(item) on return
}
```

This is safe but has RC overhead for every function call. See [[Ownership|ownership]] for planned `&T` borrow annotations that eliminate this cost.

## Returning RC Values

When a function returns a local RC variable, the variable's scope cleanup is skipped — ownership transfers to the caller without an extra inc/dec pair.

When a function returns a borrowed reference (a parameter), the codegen emits `__rc_inc` to transfer ownership to the caller. This is handled by the `needs_borrow_inc` flag and `emit_rc_inc_for_return()`.

## Vec Index RC Handling

When a Vec contains RC-managed elements, indexing requires special care:

**Read:** Reading `v[i]` where the element is RC-managed sets the `is_rc_elem` flag on the index node. This ensures proper RC incrementing when the value is stored elsewhere.

**Write:** Writing `v[i] = x` when `is_rc_elem` is set:
1. Saves the new value to a temporary
2. Increments the temporary (`__rc_inc`)
3. Decrements the old value (`__rc_dec`)
4. Assigns the temporary

The temporary avoids use-after-free when the old value contains the new value's source.

## Anonymous `new` in Call Arguments

Passing `new` expressions directly as function arguments requires special handling to avoid leaks:

```whist
items.push(new Item{value: 10})
```

The `push` method increments the refcount (1 → 2), but the caller's reference from `__rc_alloc` is never decremented. The fix uses a **hoist pattern**: the codegen hoists each `new` argument to a temporary variable before the call, then emits `__rc_dec(temp)` after:

```c
Item* __temp_0 = (Item*)__rc_alloc(sizeof(Item), __Item_cleanup);
__temp_0->value = 10;
__Vec_Item_push(items, __temp_0);
__rc_dec(__temp_0);
```

## Lambda Captures

Lambdas capture RC-managed variables by incrementing their reference count (shared ownership). Both the lambda and the enclosing scope hold valid references.

Assigning to a captured **value type** inside a lambda is a compile error — the write would modify a copy, invisible to the outer scope. The error suggests using `Box<T>` for shared mutable value types. See [[Ownership|ownership]] for details.

## Runtime Header

Generic RC helpers are extracted into the Whist runtime library:

- **`lib/include/whist_runtime.h`** — `__RcHeader`, `__rc_alloc`/`__rc_inc`/`__rc_dec`, bounds checking, string methods, `__std_format`
- **`lib/whist_runtime.c`** — `__w0_argc`/`__w0_argv` globals, `std__argc()`/`std__argv()` accessors

Codegen emits `#include <whist_runtime.h>` instead of inlining these helpers. Type-specific helpers (`__Vec_T_push`, `__TypeName_cleanup`, etc.) are still emitted per-program.

An RC debug mode is available via `#define WHIST_RC_DEBUG` before including the runtime header, which logs all inc/dec/alloc/free operations.

## Generated C Code

```whist
var point = new Point{x: 10, y: 20}
var copy = point
```

Generates:

```c
Point* point = (Point*)__rc_alloc(sizeof(Point), __Point_cleanup);
point->x = 10;
point->y = 20;
// refcount = 1

Point* copy = point;
__rc_inc(copy);
// refcount = 2

// end of scope
__rc_dec(copy);    // refcount = 1
__rc_dec(point);   // refcount = 0 → __Point_cleanup() → free
```

## Handling Reference Cycles

RC's classic problem: cycles never get freed.

```whist
var a = new Node{value: 1, next: null}
var b = new Node{value: 2, next: a}
a.next = b   // cycle: a → b → a — neither can be freed
```

Currently, the programmer is responsible for breaking cycles manually. Future options:

1. **Weak references** — references that don't prevent freeing; auto-nil when the target is freed
2. **Cycle collector** — periodic scan for unreachable cycles (adds GC-like behavior)
3. **Arenas / regions** — allocate related objects together, free the entire arena at once

## Implementation History

**Phase 1: Simple RC** — *(complete)*
- `new Type{fields}` allocates with inline `__RcHeader` (refcount=1)
- Refcount increments on variable copy, decrements at scope exit
- Freed when refcount reaches 0; no owner/borrower distinction

**Phase 2: Drop Trait and Nested RC Fields** — *(complete)*
- `has_drop` and `has_rc_fields` flags on struct types
- Cleanup functions decrement RC fields and call `drop()` on destruction
- Generic Drop supported

**Phase 3: Cleanup Function Pointers** — *(complete)*
- `__RcHeader` stores a `void (*cleanup)(void*)` pointer, set at allocation time
- `__rc_dec` calls the cleanup function before freeing
- Universal `__rc_dec` replaces per-type `__rc_dec_TypeName` functions (except for enum value types)
- Per-type cleanup functions (`__TypeName_cleanup`) handle Drop + field dec

**Phase 4: Box\<T\> and Autoboxing** — *(complete)*
- `Box<T>` built-in type for heap-allocated value wrappers
- Auto-deref: `box_var == 42` and `box_var = 10` work transparently
- `var ^name = value` autoboxing syntax

**Next: Ownership Annotations** — *(planned)*
- `&T` borrow annotations for zero-cost parameter passing
- `move` for ownership transfer (required for `spawn` concurrency)
- See [[Ownership|ownership]]

## References

- Swift ARC: https://docs.swift.org/swift-book/documentation/the-swift-programming-language/automaticreferencecounting/
- Lobster: https://aardappel.github.io/lobster/memory_management.html

## Related Features

- [[Ownership|ownership]] — Planned borrow and move annotations
- [[Concurrency|concurrency]] — Spawn capture semantics require move
- [[Closures|closures]] — Lambda capture uses RC sharing
