# Closures / Lambdas

Anonymous functions with implicit variable capture and type inference.

## Syntax

```whist
// Expression body (implicit return)
var square = |x: i64| x * x

// Block body with explicit return type
var abs_val = |x: i64| -> i64 {
    if x < 0 { return -x; }
    return x;
}

// Zero parameters
var get42 = || 42

// Multiple parameters
var add = |a: i64, b: i64| a + b

// Direct call
var x = (|a: i64| a * 2)(21)   // 42
```

### Parameter Type Inference

When a lambda is passed to a function with a known signature, parameter types can be omitted:

```whist
func apply(f: func(i64) -> i64, x: i64) -> i64 {
    return f(x);
}

var result = apply(|x| x + 1, 42)   // x inferred as i64
```

This also works with generic methods like `map` and `filter`:

```whist
var doubled = nums.map(|x| x * 2)
var evens = nums.filter(|x| x % 2 == 0)
var result = nums.map(|x| x * 3).filter(|x| x > 4)   // chained
```

If the compiler can't infer a parameter type: `Cannot infer type for lambda parameter 'x'`.

### Function Types

```whist
var f: func(i64) -> i64 = |x: i64| x * x
var g: func(i64, i64) -> i64 = |a: i64, b: i64| a + b
var h: func() -> i64 = || 42

// In function signatures
func apply(f: func(i64) -> i64, x: i64) -> i64 { return f(x); }
func make_adder(n: i64) -> func(i64) -> i64 { return |x: i64| x + n; }
```

## Variable Capture

Lambdas implicitly capture variables from their enclosing scope. No capture list is needed — the compiler detects which variables are used.

### RC types (structs, strings, vecs, closures)

Captured by **shared reference** — the reference count is incremented. Both the lambda and the enclosing scope share the same heap object.

```whist
var p = new Point{x: 10, y: 20}
var f = |dx: i64| -> i64 p.x + dx   // p captured, RC inc'd
f(5)     // 15
use(p)   // Fine — p is still valid
```

This works for all RC-managed types:

```whist
var greeting = "hello"
var f = |x: string| x + " " + greeting   // string capture

var v = new Vec<i64>{}
var f = |i: i64| v.count + i              // vec capture

var inner = |x: i64| x + 10
var outer = |x: i64| inner(x) + 1         // closure capture
```

### Value types (integers, floats, bools)

Captured by **copy** — the lambda gets its own copy of the value.

```whist
var offset = 10
var f = |x: i64| x + offset   // offset is copied into the closure
```

### Restriction: no assignment to captured value types

Assigning to a captured value type inside a lambda is a compile error. The write would modify the lambda's copy, invisible to the outer scope:

```whist
var total = 0
var adder = |x: i64| { total += x; }
// Error: Cannot assign to captured value type 'total' in lambda;
//        value types are copied into the closure — use 'var ^total' to create a shared mutable Box
```

Use `Box<T>` via the `var ^name` autoboxing syntax for shared mutable state:

```whist
var ^total = 0                           // Box<i64>, heap-allocated, RC-managed
var adder = |x: i64| { total += x; }    // captures Box pointer, RC inc'd
adder(5)
adder(10)
print(total)                             // 15 — both sides share the same heap cell
```

`Box<T>` auto-derefs transparently — `total` looks and acts like a regular integer. See [[Box|box]] for details.

Reading a captured value type is always allowed.

### Nested captures

When a lambda is nested inside another lambda, captured variables propagate through each boundary:

```whist
var x = 42
var outer = |a: i64| -> i64 {
    var inner = |b: i64| -> i64 x + a + b   // x captured transitively
    return inner(1)
}
assert(outer(10) == 53)
```

### Closures outliving their scope

Because captures are RC-managed (not borrowed), closures safely outlive the scope where they were created:

```whist
var out: func(i64) -> i64;
{
    var base = 40
    var src = |x: i64| -> i64 x + base
    out = src   // closure escapes the block
}
assert(out(2) == 42)   // Fine — captured env is heap-allocated
```

## Named Functions as Values

Named functions can be used as closure values. The compiler generates a thunk wrapper matching the closure calling convention:

```whist
func double(x: i64) -> i64 { return x * 2; }

var f: func(i64) -> i64 = double
assert(f(21) == 42)
```

Unbound method references also work:

```whist
var move_fn = Point.move   // func(Point, i64, i64) -> void
```

## Implementation

### Closure Representation

All function types compile to the `__Closure` struct (defined in `whist_runtime.h`):

```c
typedef struct {
    void* fn;   // Pointer to the lambda function
    void* env;  // Pointer to capture environment (NULL if no captures)
} __Closure;
```

All closures with the same signature share this type, enabling dynamic dispatch — a `func(i64) -> bool` can hold any closure or named function with that signature.

### Capture Environment

For capturing lambdas, the compiler generates:

1. An **environment struct** typedef with all captured variables
2. A **cleanup function** (if any captures are RC-managed) that decrements RC fields
3. The **lambda function** taking `void* __env` as its first parameter

```c
// For: var offset = 10; var f = |x: i64| x + offset;

typedef struct {
    int64_t offset;
} __lambda_0_env;

static int64_t __lambda_0(void* __env, int64_t x) {
    __lambda_0_env* __cenv = (__lambda_0_env*)__env;
    return x + __cenv->offset;
}
```

At the use site, the environment is heap-allocated via `__rc_alloc`:

```c
({ __lambda_0_env* __cenv_0 = (__lambda_0_env*)__rc_alloc(
       sizeof(__lambda_0_env), NULL);    // cleanup fn if RC captures
   __cenv_0->offset = offset;
   (__Closure){(void*)__lambda_0, (void*)__cenv_0}; })
```

For RC-managed captures, `__rc_inc` is emitted before storing into the environment, and the cleanup function decrements them when the environment is freed.

### Non-capturing Lambdas

Non-capturing lambdas have `NULL` for the environment — no heap allocation:

```c
(__Closure){(void*)__lambda_0, NULL}
```

### Indirect Calls

Calling through a `__Closure` variable evaluates the callee once and casts the function pointer:

```c
({ __Closure __cl0 = f;
   ((int64_t (*)(void*, int64_t))__cl0.fn)(__cl0.env, 42); })
```

### Named Function Thunks

Named functions used as closure values get a thunk wrapper that accepts and ignores the `void* env` parameter:

```c
static int64_t __double_thunk(void* __env, int64_t p0) {
    (void)__env;
    return double_(p0);
}
```

### RC Tracking

Closure variables are tracked in the RC system via their `.env` field. At scope exit, `__rc_dec(f.env)` is emitted. Since `__rc_dec(NULL)` is a no-op, this is safe for both capturing and non-capturing closures.

## Grammar

```bnf
lambda_expr    = "|" lambda_params? "|" ("->" type)? (block | expression)
               | "||" ("->" type)? (block | expression)

lambda_params  = lambda_param ("," lambda_param)*
lambda_param   = IDENTIFIER (":" type)?

func_type      = "func" "(" type_list? ")" "->" type
```

## Examples

```whist
// Higher-order functions
var doubled = numbers.map(|x| x * 2)

// Filter and chain
var result = numbers
    .filter(|x| x % 2 == 0)
    .map(|x| x * x)

// Closures with capture
var factor = 10
var scaled = v.map(|x| x * factor)

// Returned closures
func make_adder(n: i64) -> func(i64) -> i64 {
    return |x: i64| x + n
}

// Shared mutable state via Box
var ^count = 0
var increment = || { count += 1; }
increment()
increment()
print(count)   // 2
```

## Related Features

- [[Box|box]] — Heap-allocated value types for shared mutable state across closures
- [[Ownership|ownership]] — Lambda captures use RC sharing; contrast with spawn which uses move
- [[Memory Management|memory-management]] — RC system that closures build on
- [[Concurrency|concurrency]] — Spawn captures use explicit move semantics, unlike lambda's implicit RC sharing
