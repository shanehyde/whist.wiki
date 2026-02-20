# Closures / Lambdas

Anonymous functions with variable capture.

## Status

Core closures are **implemented**. Box<T> and autoboxing syntax are planned (#285, #286, #287).

## Syntax

```whist
// Full syntax with types and return type
var add = |a: i64, b: i64| -> i64 { return a + b; }

// Inferred return type
var multiply = |a: i64, b: i64| { return a * b; }

// Single expression (implicit return)
var square = |x: i64| x * x

// Type inference from context
var items = filter(list, |x| x > 0)

// Zero-parameter lambda
var greet = || { print("hello"); }
```

## Variable Capture

Closures automatically capture variables from their enclosing scope by value:

```whist
func make_adder(n: i64) -> func(i64) -> i64 {
    return |x| x + n;  // captures 'n'
}

var add5 = make_adder(5);
print(add5(10));  // 15
```

### Capture Semantics

All captures are **by value (copy)**:

- **Value types** (integers, floats, bool, char): copied into the closure environment. The closure gets its own independent copy.
- **RC types** (structs, strings, vecs, enums with RC fields): the pointer is copied and refcount incremented. Both the closure and the outer scope share the same heap object.

This means mutations to a captured RC struct's fields are visible to both sides, but mutations to a captured value type only affect the closure's copy.

### Mutable Shared State with Box

Assigning to a captured value type is a **checker error**, since it modifies the closure's copy — not the original:

```whist
var total = 0
var adder = |x: i32| { total += x; }  // ERROR: cannot assign to captured value type 'total'
```

Use `var ^name` (autoboxing) to create a shared mutable `Box<T>` (#285, #286):

```whist
var ^total = 0                          // Box<i64>, heap-allocated, RC-managed
var adder = |x: i32| { total += x; }   // captures Box pointer, RC inc'd
adder(5)
adder(10)
print(total)                            // 15 — both sides share the same heap cell
```

`Box<T>` is fully transparent — auto-derefs in all expression contexts. After `var ^total = 0`, `total` looks and acts like a regular integer.

See [Box](box.md) for full details on the Box<T> type.

## Function Types

```whist
// Function type syntax
type Predicate = func(i64) -> bool

// In function signatures
func filter(items: Span<i64>, pred: func(i64) -> bool) -> Vec<i64> {
    // ...
}
```

## Implementation

### Closure Representation

A closure is a fat pointer containing a function pointer and an optional environment:

```c
typedef struct {
    void* fn;   // pointer to lambda function
    void* env;  // pointer to capture environment (NULL if no captures)
} __Closure;
```

### Capture Environment

Each lambda with captures gets a heap-allocated environment struct:

```c
// var ^total = 0
// var adder = |x: i32| { total += x; }

typedef struct {
    __RcHeader __rc;
    __Box_i64* total;  // captured Box pointer
} __lambda_0_env;

int64_t __lambda_0(void* __env, int32_t x) {
    __lambda_0_env* __cenv = (__lambda_0_env*)__env;
    __cenv->total->value += x;
}
```

### Type Erasure

All closures with the same signature share the `__Closure` type. This enables dynamic dispatch — a `func(i64) -> bool` can hold any closure or named function with that signature.

Named functions used as closure values get a **thunk** wrapper that adapts them to the closure calling convention (accepts and ignores the `void* env` parameter).

### Memory Management

- Capture environments are RC-allocated via `__rc_alloc`
- RC-managed captures are `__rc_inc`'d when stored in the environment
- Environment cleanup functions `__rc_dec` any RC captures when the environment is freed
- As long as any reference to the closure exists, all captured values remain alive

## Grammar

```bnf
lambda_expr = "|" lambda_params? "|" ("->" type)? (block | expression)
            | "||" ("->" type)? (block | expression)

lambda_params = lambda_param ("," lambda_param)*
lambda_param  = IDENTIFIER (":" type)?
```

## Examples

```whist
// Map over array
var doubled = numbers.map(|x| x * 2)

// Sort with custom comparator
sort(items, |a, b| a.name < b.name)

// Find in collection
var found = nums.find(|x| x > 25)

// Filter and transform
var evens = numbers
    .filter(|x| x % 2 == 0)
    .map(|x| x * x)

// Shared mutable state
var ^count = 0
var increment = || { count += 1; }
increment()
increment()
print(count)  // 2
```

## Open Questions

1. Should we support `async` closures later?
2. Method references: `point.move` as closure?

## Related Features

- [Box](box.md) - Heap-allocated value types for shared mutable state
- [Traits](traits.md) - For abstracting over callable types
