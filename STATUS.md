# STATUS

Last verified: 2026-12-31, Blood 0.0.28, `blood check` clean, `blood test --engine vm` → 12/12 passed.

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

## Not done yet
- enums, arrays, switch, continue, globals, multi-file input, printf/stdio mapping.

## Pitfalls found (Blood 0.0.28)
- Returning `c.toks[i]` is a *view* into the parameter and fails `view_escapes` — `.clone()`
  into an owned `str` when storing in a field or an error value.
- `Ctx.i` is a plain field: `c.i += 1` inside a `mut c: Ctx` helper plus reading
  `c.toks[...]` after the mutation is fine, but the borrowed element must be cloned first.
- A `for` header is written `init; cond; post ) body` — the post clause must be scanned
  first (find the closing `)`), because the body's tokens come after it, not before.
- In tests, `assert a == b` prints both strings on failure — the cheapest way to print a
  translated result or a caught `CError` (via `std.text.show(err)`).
