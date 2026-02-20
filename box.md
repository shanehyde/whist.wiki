# Box<T>

Heap-allocated value wrapper with reference counting. Enables shared mutable access to value types, particularly across lambda captures.

## Status

Planned — tracked in #285 (Box<T> type), #286 (autoboxing syntax), #287 (checker error for captured value types).

## Motivation

Closures capture variables by value. For RC types (structs, strings, vecs), both sides share the same heap object, so mutations are visible everywhere. But for value types (integers, floats, bool, char), the closure gets an independent copy — assignments inside the lambda don't affect the original:

```whist
var total = 0
var adder = |x: i32| { total += x; }   // ERROR: cannot assign to captured value type
adder(5)
print(total)  // would still be 0 without the error
```

`Box<T>` solves this by putting a value type on the heap with RC management, so both the closure and the enclosing scope share the same cell.

## Autoboxing Syntax

The `^` prefix on a `var` declaration creates a `Box<T>`:

```whist
var ^total = 0              // Box<i64>
var ^count: i32 = 0         // Box<i32>, explicit inner type
var ^ratio = 0.5            // Box<f64>
```

After declaration, the variable is fully transparent — it auto-derefs in all expression contexts:

```whist
var ^total = 0
total += 5          // auto-derefs: total->value += 5
print(total)        // auto-derefs: print(total->value)
var x: i64 = total  // auto-derefs: copies value out
if total > 10 { }   // auto-derefs for comparison
```

### Sharing

`var y = total` where `total` is `Box<T>` infers `y: Box<T>` and shares the box (RC increment), consistent with how all RC types work:

```whist
var ^x = 10
var y = x       // y: Box<i64>, shares same heap cell
y += 1
print(x)        // 11
```

To explicitly copy the inner value out, use a type annotation:

```whist
var ^x = 10
var y: i64 = x  // y is a plain i64, independent copy
```

## Lambda Capture

The primary use case. When a `Box<T>` is captured by a lambda, the pointer is RC-inc'd into the closure environment. Both sides share the heap cell:

```whist
var ^total = 0
var adder = |x: i32| { total += x; }
adder(5)
adder(10)
print(total)  // 15

// Works with multiple closures sharing the same box
var ^count = 0
var inc = || { count += 1; }
var dec = || { count -= 1; }
inc(); inc(); dec()
print(count)  // 1
```

## C Representation

```c
// Box<i64>
typedef struct {
    __RcHeader __rc;
    int64_t value;
} __Box_i64;

// var ^total = 0
__Box_i64* total = __rc_alloc(sizeof(__Box_i64), NULL);
total->value = 0;

// total += 5  (auto-deref)
total->value += 5;

// Lambda capture: both sides share the pointer
__lambda_0_env* __cenv = __rc_alloc(sizeof(__lambda_0_env), __lambda_0_env_cleanup);
__cenv->total = total;
__rc_inc((void*)total);
```

No cleanup function is needed for `Box<T>` when `T` is a value type (no nested RC fields to decrement).

## Checker Error

Assigning to a captured value type (non-Box) inside a lambda is a checker error:

```
error: cannot assign to captured value type 'total' in lambda
  note: value types are copied into the closure — assignment modifies the copy, not the original
  note: use 'var ^total' to create a shared mutable Box
```

This applies to direct assignment (`=`), compound assignment (`+=`, `-=`, etc.), and increment/decrement if added later.

The error does NOT apply to:
- Captured `Box<T>` — auto-deref writes to shared heap cell (the intended pattern)
- Captured RC struct field assignment (`obj.field = x`) — shared via RC
- Reading a captured value type — the copied value is correct at capture time

## Grammar

```bnf
var_decl = "var" "^"? IDENTIFIER (":" type)? "=" expression
```

The `^` is only valid on local `var` declarations, not function parameters or struct fields.

## Boxing RC Types

Boxing an already-RC type (`var ^name = "hello"`) is legal but unnecessary — string is already a shared pointer. The checker may emit a warning for this.

## Related Features

- [[Closures|closures]] — Primary motivation for Box<T>
- [[Memory Management|memory-management]] — RC system that Box builds on
