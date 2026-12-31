# STATUS

Last verified: 2026-12-31, Blood 0.0.28, `blood check` clean, `blood test --engine vm` → 18/18 passed.

## Verified
- `translate("int add(int a, int b) { return a + b; }")` is byte-exact:
  `pub fn add(a: i32, b: i32) -> i32 {` / `    return a + b` / `}`.
- `while (i < n) { ... }` → `loop {` + `if !(i < n) { break }` + body.
- `for (int i = 0; i < 10; i = i + 1) { ... }` → `let i: i32 = 0`, `loop {`, guard,
  body, post line.
- `long f(unsigned int x)` → `f(x: u32) -> i64`; `double g(short a, char c)` → `g(a: i16, c: i8) -> f64`.
- `if / else` (and nested else-if).
- `10L` → `10`.
- pointers rejected (`int f(int *p)`), `struct` rejected; `accepts` true for valid input.
- lexer: identifiers, numbers, two-char operators, comments skipped, token count.

## v0.2 (added)
- `struct Name { ... };` → `pub struct`; fields emitted in order.
- Struct-typed local `struct Point p;` → `let p: Point = Point { x: 0, y: 0 }` (primitive fields zeroed).
- Struct-typed params and return types; unknown struct names rejected (UnsupportedType).
- `typedef int myint;` alias expansion; `typedef struct { ... } Pair;` emits `pub struct Pair`; `typedef struct S Name;` alias.
- `break;` statement; member access `p.x` emitted without spaces.

## v0.3 (added)
- `enum Name { A, B, C };` → `pub enum Name { A, B, C }` (exact single-line form); explicit values rejected.
- Enum-typed params, returns and locals; zero local → first variant (`Color.RED`).
- Bare enum constants inside expressions rewritten to `Enum.NAME` (covers `if (c == RED)` and `return GREEN`).
- Fixed-size array locals `int a[4];` → `let a: [i32; 4] = [0, 0, 0, 0]`, `double b[2]` → `[0.0, 0.0]`; 1..256 elements; `a[0]`-style rejections for 0/300.
- `if`/`else` bodies no longer emit a blank line (brace consumed directly instead of via emit_block).

## v0.4 (added)
- `switch (x) { … }` → `match x { … }` at the same indentation; arms `PATTERN => { … }`.
- Labels: integer / char / enum constants (rewritten to `Enum.NAME`), stacked `case A: case B:` → `A | B`, `default:` → `_`.
- Arm terminators: `break;` (consumed, not emitted) or a `return …;` statement; `}` ends the last arm.
- Fallthrough (a non-empty arm reaching the next `case`/`default` with no break/return) is rejected with `UnsupportedType { tok: "fallthrough" }`.

## Not done yet
- continue, globals, multi-file input, printf/stdio mapping, array returns, `break` inside an `if` within a switch arm.

## Pitfalls found (Blood 0.0.28)
- Returning `c.toks[i]` is a *view* into the parameter and fails `view_escapes` — `.clone()`
  into an owned `str` when storing in a field or an error value.
- `Ctx.i` is a plain field: `c.i += 1` inside a `mut c: Ctx` helper plus reading
  `c.toks[...]` after the mutation is fine, but the borrowed element must be cloned first.
- A `for` header is written `init; cond; post ) body` — the post clause must be scanned
  first (find the closing `)`), because the body's tokens come after it, not before.
- In tests, `assert a == b` prints both strings on failure — the cheapest way to print a
  translated result or a caught `CError` (via `std.text.show(err)`).
