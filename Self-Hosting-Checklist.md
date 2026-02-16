# Self-Hosting Checklist

Roadmap for making the Whist compiler self-hosting. The w0 bootstrap compiler is ~13K lines of C.
Each item below is a small, shippable feature with a concrete test program.

The strategy: close the gap between what the C compiler uses and what Whist can express,
then port module-by-module (lexer -> parser -> checker -> codegen).

---

## Phase 1: String Operations [COMPLETE]

The compiler does 125 `strcmp` calls, 50 `sprintf` calls, and constant string slicing.
This is the single biggest gap -- strings are the compiler's lifeblood.

- [x] **1. String length** -- `string.length()` method returning `i64` [#66](https://github.com/shanehyde/whist/issues/66)
- [x] **2. String equality** -- `==` / `!=` operators for `string` type [#67](https://github.com/shanehyde/whist/issues/67)
- [x] **3. String concatenation** -- `+` operator for strings [#68](https://github.com/shanehyde/whist/issues/68)
- [x] **4. Character indexing** -- `string[i]` returning `char` [#69](https://github.com/shanehyde/whist/issues/69)
- [x] **5. Substring / slicing** -- `s[1:4]` slice syntax [#70](https://github.com/shanehyde/whist/issues/70)
- [x] **6. String formatting** -- `std.format(fmt, ...)` returning `string` [#71](https://github.com/shanehyde/whist/issues/71)
- [x] **7. String <-> integer conversion** -- `std.parse_i64(s)`, `std.to_string(n)` [#72](https://github.com/shanehyde/whist/issues/72)
- [x] **8. String searching** -- `string.contains(s)`, `string.starts_with(s)`, `string.ends_with(s)` [#73](https://github.com/shanehyde/whist/issues/73)

**Milestone:** can write a simple lexer in Whist.

---

## Phase 2: Match Statement [COMPLETE]

The compiler has 44 `switch` statements, almost all dispatching on `node->type` or `type->kind`.

- [x] **9. Match on enums** -- `match (expr) { Variant1 => { ... }, Variant2 => { ... } }` [#74](https://github.com/shanehyde/whist/issues/74)
- [x] **10. Match with payload binding** -- `match (opt) { Some(v) => use(v), None => ... }` [#75](https://github.com/shanehyde/whist/issues/75)
- [x] **11. Match exhaustiveness checking** -- error when not all variants covered [#76](https://github.com/shanehyde/whist/issues/76)

**Milestone:** can write an expression evaluator with AST dispatch in Whist.

---

## Phase 3: HashMap Collection [COMPLETE]

- [x] **12. HashMap\<K,V\> built-in type** -- `new HashMap<K,V>{}` with methods [#77](https://github.com/shanehyde/whist/issues/77)
- [x] **13. String hashing** -- strings usable as HashMap keys [#78](https://github.com/shanehyde/whist/issues/78)

**Milestone:** can implement a symbol table in Whist.

---

## Phase 4: Foreach over Collections

- [x] **14. Foreach over Vec\<T\>** -- `foreach (const item in vec) { ... }` [#79](https://github.com/shanehyde/whist/issues/79)
- [x] **15. Foreach over Span\<T\>** -- `foreach (const item in span) { ... }` [#80](https://github.com/shanehyde/whist/issues/80)
- [ ] **16. Foreach over HashMap keys** -- `foreach (const key in map) { ... }` [#81](https://github.com/shanehyde/whist/issues/81)
- [x] **16b. Foreach over string** -- `foreach (const c in str) { ... }` yielding `char` [#104](https://github.com/shanehyde/whist/issues/104)

**Milestone:** can iterate all compiler data structures idiomatically.

---

## Phase 5: Casting & Type Coercions [COMPLETE]

- [x] **17. Explicit casts** -- `expr as Type` syntax [#82](https://github.com/shanehyde/whist/issues/82)
- [x] **18. Char <-> integer** -- `c as i32`, `65 as char` [#83](https://github.com/shanehyde/whist/issues/83) (PR [#121](https://github.com/shanehyde/whist/pull/121))

**Milestone:** lexer can be fully ported. (~462 lines)

---

## Phase 6: First-Class Functions [COMPLETE]

- [x] **19. Function pointer types** -- `func(i32, i32): bool` as a type [#84](https://github.com/shanehyde/whist/issues/84) (PR [#190](https://github.com/shanehyde/whist/pull/190))
- [x] **20. Anonymous functions (stretch)** -- inline function expressions [#85](https://github.com/shanehyde/whist/issues/85) (PR [#245](https://github.com/shanehyde/whist/pull/245))

**Milestone:** can write generic tree walkers.

---

## Phase 7: Error Handling [COMPLETE]

- [x] **21. Result\<T,E\> in std library** -- standard Result enum [#86](https://github.com/shanehyde/whist/issues/86)
  - Result, Option, and Drop now provided by the implicit prelude module ([#161](https://github.com/shanehyde/whist/issues/161))
- [x] **22. String error messages** -- `Result<Node, string>` pattern [#87](https://github.com/shanehyde/whist/issues/87)

**Milestone:** parser can return structured errors instead of printing to stderr.

---

## Phase 8: I/O and Process [COMPLETE]

- [x] **23. stderr output** -- `std.eprint(s)` / `std.eprintln(s)` [#88](https://github.com/shanehyde/whist/issues/88) (PR [#184](https://github.com/shanehyde/whist/pull/184))
- [x] **24. Process arguments** -- `std.argc()`, `std.argv(n)` [#89](https://github.com/shanehyde/whist/issues/89)
- [x] **25. Process exit** -- `std.exit(code: i32)` [#90](https://github.com/shanehyde/whist/issues/90)
- [x] **26. Run shell command** -- `std.system(cmd: string): i32` [#91](https://github.com/shanehyde/whist/issues/91)

**Milestone:** `main.c` can be ported -- CLI arg parsing, file reading, pipeline orchestration.

---

## Phase 9: Quality of Life

- [ ] **27. Multi-line strings** -- triple-quoted `"""..."""` or backtick strings [#92](https://github.com/shanehyde/whist/issues/92)
- [x] ~~**28. Top-level variables**~~ -- **Won't do.** Top-level `var` intentionally rejected ([#93](https://github.com/shanehyde/whist/issues/93), PR [#183](https://github.com/shanehyde/whist/pull/183)). Only top-level `const` is allowed. Shared mutable state should be passed through context structs.
- [x] **29. Enum integer values** -- `enum TokenType { Plus = 43 }` [#94](https://github.com/shanehyde/whist/issues/94)

---

## Additional Features (shipped since original checklist)

These were not on the original checklist but have been implemented:

- [x] **Prelude module** -- Option, Result, Drop available in every file without `import` ([#161](https://github.com/shanehyde/whist/issues/161), PR [#175](https://github.com/shanehyde/whist/pull/175))
- [x] **Option/Result query methods** -- `value()`, `expect()`, `value_or()`, `error()` (PR [#180](https://github.com/shanehyde/whist/pull/180))
- [x] **Try operator** -- `?` for Result/Option propagation
- [x] **Eq trait + sameref** -- value equality via `==`/`!=` for structs implementing Eq (PR [#191](https://github.com/shanehyde/whist/pull/191))
- [x] **Self type** -- `Self` usable in traits and impl blocks (PR [#188](https://github.com/shanehyde/whist/pull/188))
- [x] **StringBuilder** -- efficient string building type (PR [#187](https://github.com/shanehyde/whist/pull/187))
- [x] **Vec methods** -- contains, sort, first, last, insert, remove, swap_remove, reserve, shrink_to_fit
- [x] **Const enforcement** -- top-level `var` rejected, const params, const fields, const bindings (PR [#183](https://github.com/shanehyde/whist/pull/183))
- [x] **Whist runtime library** -- generic C helpers extracted to `lib/` for multi-unit linking (PR [#168](https://github.com/shanehyde/whist/pull/168))

### Still open

- [ ] **Vec equality** -- element-wise `==` and `!=` [#107](https://github.com/shanehyde/whist/issues/107)
- [ ] **Safe Vec pop** -- `pop()` returning `Option<T>` instead of panicking [#112](https://github.com/shanehyde/whist/issues/112)
- [ ] **Struct initializers** -- `func init()` in impl blocks, `new Type(args)` syntax [#192](https://github.com/shanehyde/whist/issues/192)
- [ ] **Built-in unit testing** -- `test` blocks, `assert` builtin, `w0 test` command [#194](https://github.com/shanehyde/whist/issues/194)
- [ ] **Test runner in Whist** -- dogfooding project, requires `fs.list_dir` and `std.exec` [#195](https://github.com/shanehyde/whist/issues/195)

---

## Remaining Items Summary

Only **8 items** remain before the self-hosting feature set is complete:

| # | Feature | Priority | Issue |
|---|---------|----------|-------|
| 16 | Foreach over HashMap keys | High | [#81](https://github.com/shanehyde/whist/issues/81) |
| ~~20~~ | ~~Anonymous functions~~ | ~~Stretch~~ | ~~[#85](https://github.com/shanehyde/whist/issues/85)~~ |
| 27 | Multi-line strings | Medium | [#92](https://github.com/shanehyde/whist/issues/92) |
| -- | Vec equality | Medium | [#107](https://github.com/shanehyde/whist/issues/107) |
| -- | Safe Vec pop | Medium | [#112](https://github.com/shanehyde/whist/issues/112) |
| -- | Struct initializers | High | [#192](https://github.com/shanehyde/whist/issues/192) |
| -- | Built-in unit testing | High | [#194](https://github.com/shanehyde/whist/issues/194) |
| -- | Test runner in Whist | Medium | [#195](https://github.com/shanehyde/whist/issues/195) |

---

## Porting Milestones

Once features are in place, port the compiler module by module:

| Order | Module | C Lines | Key Dependencies |
|-------|--------|---------|------------------|
| 1 | **Lexer** | 462 | strings (1-8), casts (17-18) |
| 2 | **AST** | 279+460 | enums, structs, match (9-11) |
| 3 | **Parser** | 2,061 | lexer, AST, Vec, HashMap (12-16) |
| 4 | **Types** | 577+177 | enums, strings, HashMap |
| 5 | **Print AST** | 462 | AST, strings, formatting (6) |
| 6 | **Checker** | 3,167 | everything above, Result (21-22) |
| 7 | **Codegen** | 4,258 | everything above, multi-line strings (27) |
| 8 | **Main** | 399 | I/O (23-26), process args |

**Total: ~12,900 lines of C to port.**

The compiler can be self-hosting once all 8 modules compile with w0 and produce
correct output. At that point, wc (the Whist-written compiler) replaces w0 as the
primary compiler.
