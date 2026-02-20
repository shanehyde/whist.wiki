# Ownership

Shared-by-default ownership with optional borrowing and move annotations.

## Overview

Whist uses **shared reference counting** as the default ownership model. When you assign an RC-managed value or pass it to a function, both sides hold a valid reference — the reference count is incremented automatically. This means code "just works" without ownership annotations, similar to JavaScript or Go.

For performance-sensitive code, two opt-in annotations are available:

- **`&T` (borrow)** — a temporary reference with no RC overhead; the caller guarantees liveness
- **`move` (consume)** — transfers ownership; the caller loses access

These annotations are never required for correctness in single-threaded code. They serve two purposes: performance optimization (avoiding RC inc/dec) and concurrency safety (preventing shared mutable state across threads).

## Design Philosophy

Whist is an application language — for web servers, games, desktop apps — not a systems language. The ownership model reflects this:

1. **It just works by default.** No annotations needed to write correct code. RC handles it.
2. **Optimize later.** `&` borrows are a performance knob you reach for when profiling says RC overhead matters.
3. **Concurrency safety through `move`.** `spawn` requires ownership transfer, preventing data races by construction.
4. **No borrow checker.** No lifetime annotations, no fighting the compiler. Borrows are simple: they can't escape the callee.

### Why not move-by-default (Rust-style)?

Move-by-default forces every programmer to understand ownership from day one. It makes lambda captures complex (Rust needs `Fn`/`FnMut`/`FnOnce` traits and explicit `move` closures). And `consuming` annotations become viral — they propagate up call chains wherever a value is stored.

Whist already has lambdas with implicit capture. RC-shared-by-default means captures just work — the lambda takes an RC interest in the captured variable, and both the lambda and the enclosing scope can use it. No closure trait system needed.

### Why not a full borrow checker?

A borrow checker (lifetime analysis) is the most complex part of the Rust compiler. It provides zero-cost borrowing with static safety guarantees, but at the cost of:

- Significant compiler complexity (NLL, variance, lifetime elision rules)
- Steep learning curve
- "Fighting the borrow checker" — valid patterns that are rejected

Whist's simplified borrows (`&T` can't escape the callee) cover the most common optimization case — passing data to functions that just read it — without any lifetime analysis.

## Syntax

### Function Parameters

```whist
// Shared (default) — RC inc on call, dec on return
// Both caller and callee hold valid references
func process(item: Item) {
    print(item.name)
    store(item)        // Can freely pass to other functions or store
}

// Borrow — no RC cost, caller guarantees liveness
// Cannot store, return, or capture the borrowed reference
func inspect(item: &Item) {
    print(item.name)   // Fine — just reading
}

// Consume — no RC cost, caller loses access
// Callee takes full ownership responsibility
func take(move item: Item) {
    self.items.push(item)   // Fine — we own it now
}
```

Summary:

| Annotation | Syntax | RC cost | Caller after call | When to use |
|---|---|---|---|---|
| Shared | `a: Foo` | inc + dec | Still valid | Default — just works |
| Borrow | `a: &Foo` | None | Still valid | Performance — callee just reads |
| Consume | `move a: Foo` | None | Invalid (moved) | Ownership transfer |

### Variable Assignment

```whist
var a = new Foo{x: 1}
var b = a              // RC inc — both a and b are valid
var c = move a         // Move — a is invalid, c owns it
print(a.x)             // Compile error: use after move
```

### Return Values

Return values transfer ownership to the caller. The caller receives an RC reference with count already set — no additional inc needed.

```whist
func create() -> Item {
    return new Item{name: "hello"}   // Caller gets ownership
}

var item = create()   // item owns the returned value
```

## Lambda Captures

Lambdas capture variables from their enclosing scope by **RC increment** (shared ownership). This is always the case — there is no borrow or move capture mode for lambdas.

```whist
var items = get_items()
var callback = || {
    process(items)     // items is captured — RC inc'd
}
callback()
use(items)             // Fine — items is still valid
```

This works because the lambda might outlive the scope where it captured the variable (it can be stored, returned, passed around). A borrow would dangle. A move would invalidate the outer variable at the point of lambda definition, which is surprising and error-prone.

### Value type captures

Lambdas capture value types (integers, floats, bools) by copy. Assigning to a captured value type inside a lambda is a compile error, because the write would be invisible to the outer scope:

```whist
var count = 0
var f = || {
    count += 1       // Compile error: cannot assign to captured value type 'count'
}
```

The error message suggests using `Box<T>` for shared mutable state:

```whist
var ^count = 0       // Box<i64> — heap-allocated, RC-managed
var f = || {
    count += 1       // Fine — auto-derefs to shared heap cell
}
f()
print(count)         // Prints 1 — both sides see the mutation
```

## Spawn Captures

Spawn uses **move semantics** for all captures. The spawned task takes ownership; the outer scope can no longer use the captured variables. This prevents data races by construction.

```whist
var data = load_data()

spawn(move data) => {
    process(data)      // Task owns data
}

use(data)              // Compile error: data was moved into spawn
```

For values that genuinely need to be shared across tasks, an explicit thread-safe wrapper (e.g., `Shared<T>` with atomic RC) would be required. See [[Concurrency|concurrency]] for details.

### Why lambdas share but spawn moves

| | Lambda | Spawn |
|---|---|---|
| Runs on | Same thread | Different thread |
| Lifetime | May outlive scope | Independent |
| Capture mode | RC inc (shared) | Move |
| Data races possible? | No (single thread) | Yes, if shared |
| Default is safe? | Yes | Yes (move prevents sharing) |

Lambdas run on the same thread, so shared mutable state (via RC) is safe. Spawn runs on a different thread, so shared state would be a data race — move semantics prevent this.

## Borrow Rules

Borrows (`&T`) are intentionally restricted to keep the model simple:

1. A borrowed reference **cannot be stored** in a struct field or container
2. A borrowed reference **cannot be returned** from a function
3. A borrowed reference **cannot be captured** by a lambda
4. A borrowed reference **can be passed** to another function expecting `&T` (transitive borrowing)
5. A borrowed reference **can be read** and its methods called freely

```whist
func good(item: &Item) {
    print(item.name)         // Fine — reading
    log_item(item)           // Fine — if log_item also takes &Item
}

func bad(item: &Item) {
    self.cache = item        // Error: cannot store a borrowed reference
    return item              // Error: cannot return a borrowed reference
    var f = || { use(item) } // Error: cannot capture a borrowed reference
}
```

These rules mean the compiler never needs lifetime analysis. The caller knows the borrow is confined to the callee's execution — when the function returns, the borrow is gone.

## Interaction with Box\<T\>

`Box<T>` wraps a value type in an RC-managed heap allocation, enabling shared mutable access through auto-deref:

```whist
var ^score = 0                   // Box<i64>
var on_hit = || { score += 10 }  // Captures Box — RC inc, shared heap cell
on_hit()
print(score)                     // 10
```

In function signatures, `Box<T>` follows the same rules as any RC type:

```whist
func update(score: Box<i64>) {        // Shared — RC inc/dec
    score += 1
}

func peek(score: &Box<i64>) {         // Borrow — no RC cost
    print(score)                       // Auto-derefs to value
}

func reset(move score: Box<i64>) {    // Consume — caller loses access
    score = 0
}
```

## Implementation Strategy

### Phase 1: Move semantics *(not yet started)*

- `move` keyword on variable assignment and function parameters
- Use-after-move compile error in the checker
- No RC inc/dec for moved values in codegen
- Required for `spawn` capture semantics

### Phase 2: Borrow annotations *(not yet started)*

- `&T` syntax on function parameters
- Escape analysis in the checker (store, return, capture checks)
- No RC inc/dec for borrowed parameters in codegen
- Transitive borrowing through function calls

### Phase 3: RC elision *(future optimization)*

- Compiler automatically detects parameters that don't escape
- Silently skips RC inc/dec even without `&` annotation
- Pure optimization — no semantic change, no programmer action

### C Codegen

The three modes map directly to C:

```c
// Shared: func process(item: Item)
void process(Item* item) {
    __rc_inc(item);
    // ... use item ...
    __rc_dec(item);
}

// Borrow: func inspect(item: &Item)
void inspect(Item* item) {
    // No rc_inc/dec — raw pointer, caller guarantees liveness
    // ... use item ...
}

// Consume: func take(move item: Item)
void take(Item* item) {
    // No rc_inc — ownership transferred from caller
    // ... use item ...
    __rc_dec(item);  // Callee responsible for cleanup
}
```

## Open Questions

1. **`move` on assignment** — Should `var b = move a` be supported from the start, or only in `spawn` captures and function parameters?
2. **Borrow of value types** — Should `func(x: &i64)` be meaningful (pass by pointer, avoid copy)? Value types are already cheap to copy.
3. **Mutable vs immutable borrows** — Is `&T` always immutable, or should `&mut T` exist? Since borrows can't escape, mutable borrows may be safe without additional analysis.
4. **Diagnostic quality** — What error messages for use-after-move? Should the compiler suggest `clone()` or restructuring?
5. **Interaction with generics** — How do borrow/move annotations work in generic type parameters? Does `Vec<&T>` make sense (it shouldn't, since borrows can't be stored)?

## Related Features

- [[Memory Management|memory-management]] — RC system that ownership builds on
- [[Concurrency|concurrency]] — `spawn` capture semantics require move
- [[Closures|closures]] — Lambda capture uses RC sharing
