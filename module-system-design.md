# Module System Design

Design decisions for Whist's module system, import mechanics, and the boundary between compiler builtins and the standard library.

## Current Module System

### Library Imports (Qualified)

```whist
import std;

std.print("hello");       // qualified access required
var m = std.HashMap.new(); // types also qualified
```

Library imports (`import <name>;`) load from the `lib/` directory and create a module namespace. All symbols must be accessed via qualification: `module.symbol`.

### Relative Imports (Unqualified)

```whist
import "./helper.w";

helper_function();  // merged into current scope
```

Relative imports merge declarations directly into the current namespace.

### Compiler Builtins (Always Available)

Certain types are always in scope without any import:

| Category | Types |
|----------|-------|
| Primitives | `void`, `bool`, `i8`..`i64`, `u8`..`u64`, `f32`, `f64`, `char`, `string`, `voidptr` |
| Collections | `Vec<T>`, `Span<T>` |
| Error handling | `Option<T>`, `Result<T>` |

These are tied to the parser/checker — `Vec` literals, `?T` nullable syntax, pattern matching on `Option`/`Result`, and span slicing all require compiler knowledge of these types.

## Design Decisions

### 1. Builtins Stay Minimal

The compiler provides only the types that require parser/checker integration:

- **Primitives** — type system fundamentals
- **Vec<T>** — literal syntax `[1, 2, 3]`, bounds checking, span conversion
- **Span<T>** — slice syntax `v[1..3]`
- **Option<T>** — nullable syntax `?T`, pattern matching
- **Result<T>** — error propagation (future: `?` operator)
- **string** — literal syntax, operator overloads (`+`, `==`)

Each builtin has a minimal set of compiler-provided methods (e.g., `Vec.push/pop/clear`, `Option.unwrap`, string methods). These are the methods that require codegen support.

### 2. Stdlib Grows via Traits, Not Builtins

New functionality on builtin types comes from trait implementations in library modules, not from adding more compiler builtins:

```whist
// lib/collections.w
trait Sortable<T> {
    func sort(): void;
}

impl Sortable<i64> for Vec<i64> {
    func sort(): void { ... }
}
```

```whist
// user code
import collections;
use collections.Sortable;  // trait in scope → Vec<i64> gains .sort()

var v: Vec<i64> = [3, 1, 2];
v.sort();
```

**Key rule:** Trait methods are visible on a type only when the trait is in scope (imported or `use`d).

### 3. No Bare Extension Methods

We considered allowing bare extension methods without traits:

```whist
// NOT supported
func (Vec<T>) sum(): T { ... }
```

This was rejected because:
- **Scoping ambiguity:** Is this global or module-local?
- **Conflict resolution:** Two modules defining `func (Vec) sum()` with different semantics would be unresolvable without traits
- **Traits solve this:** `impl Summable for Vec<T>` is explicit, and conflicts require the user to disambiguate by qualifying the trait

### 4. `use` for Unqualified Access

**Status:** Planned ([#113](https://github.com/shanehyde/whist/issues/113))

The `use` statement allows pulling specific symbols out of a module namespace:

```whist
import std;

use std.HashMap;              // single symbol
use std.{HashMap, HashSet};   // multiple symbols

var m: HashMap<string, i64> = HashMap.new();  // unqualified
std.print("still qualified");                  // import unchanged
```

#### Semantics

`use` is syntactic sugar for symbol aliases:

- `use std.HashMap;` ≈ `type HashMap = std.HashMap;` (for types)
- `use std.some_func;` ≈ symbol alias pointing to `std.some_func` (for functions)
- `use std.SomeTrait;` — brings trait into scope, enabling its methods on implementing types

No wildcard imports (`use std.*;`) — every unqualified symbol should be traceable to its source.

#### Grammar

```bnf
use_stmt = "use" IDENTIFIER "." ( IDENTIFIER | "{" IDENTIFIER { "," IDENTIFIER } "}" ) ";"
```

## Symbol Visibility Summary

| How defined | How accessed | Example |
|------------|-------------|---------|
| Compiler builtin | Always unqualified | `Vec<i64>`, `Option<T>`, `string` |
| Library import | Qualified by default | `std.print()`, `std.HashMap` |
| Library import + `use` | Unqualified | `use std.HashMap;` then `HashMap` |
| Relative import | Always unqualified | `import "./helper.w";` then `helper_func()` |
| Trait methods | Available when trait in scope | `use collections.Sortable;` then `v.sort()` |

## Rationale

This design optimizes for:

1. **Readability** — When you see an identifier, you know where it came from. Builtins are a small, known set. Everything else has an import or `use` that traces back to its source.

2. **Compiler simplicity** — The compiler stays small. New stdlib features don't require compiler changes — just new library modules with trait impls.

3. **Consistency** — One mechanism (`import` + optional `use`) handles all library code. Builtins are the only exception, and they're justified by parser/checker integration needs.

4. **Growability** — The stdlib can expand freely. Adding `HashMap`, `Mutex`, `Channel`, etc. just means new library modules. Users opt in via imports.

## Related

- [Traits](traits) — Trait declarations, impl blocks, bounds
- [Type Aliases](type-aliases) — `type` keyword, alias resolution
- [Vectors](vectors) — Vec<T> builtin behavior
- [Result and Option](result-option) — Option<T>/Result<T> builtin behavior
