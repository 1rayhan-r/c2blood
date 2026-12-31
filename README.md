# c2blood

[![Written in Blood](https://raw.githubusercontent.com/build-on-blood/brand-kit/main/bob-brand-kit/badges/written-in-blood.svg)](https://github.com/build-on-blood/awesome-blood)

<video src="media/c2blood-demo.mp4" poster="media/poster.png" controls muted width="540"></video>

*20 s launch film (Remotion): a C `for` loop translated live to Blood — `total.c` → `total.blood` — then `blood check` and 18/18 VM tests.*

A small **C → Blood source transpiler** written in Blood. It lexes C, parses a
function-level C subset and emits compilable-shaped Blood source.

Supported today:
- functions: `int/long/short/char/float/double/void`, `unsigned`, `long long`, `const`,
  `static`, `inline`, multiple parameters, `(void)` parameter lists
- bodies: blocks, local declarations (`int x = 0;` / `int x;` → `let x: i32 = 0`),
  assignment and compound assignment, `return`, `if / else / else if`, `while`,
  `for (init; cond; post)`, expression statements, function calls
- expressions: arithmetic, comparison, logical, unary `!` / `-`, parentheses, calls
- number suffix stripping (`10L` → `10`, `3.5f` → `3.5`)
- `struct Name { type field; ... };` definitions; struct-typed parameters, returns and
  locals (`struct Point p;` → `let p: Point = Point { x: 0, y: 0 }`)
- `typedef` aliases (`typedef int myint;`, `typedef struct { ... } Pair;`, `typedef struct S Name;`) — expanded at translation time
- `break;` inside `while`/`for`
- `switch (x) { case K: … break; case A: case B: … default: … }` → Blood `match x {`
  with stacked labels joined by `|`, enum-constant cases rewritten (`case RED:` → `Color.RED`),
  `default:` → `_`, `return` arms, and fallthrough rejected
- `enum Name { A, B, C };` → `pub enum Name { A, B, C }`; enum-typed params, returns and
  locals (`enum Color c;` → `let c: Color = Color.RED`); bare constants in expressions
  are rewritten (`if (c == RED)` → `if c == Color.RED`, `return GREEN` → `return Color.GREEN`);
  explicit enum values (`A = 1`) are rejected
- fixed-size arrays as locals: `int a[4];` → `let a: [i32; 4] = [0, 0, 0, 0]` (floats get
  `0.0`, 1–256 elements; initialisers and larger sizes are rejected)

Deliberately rejected: pointers (`*` declarators), `struct`/`typedef` types, global
variables — the parser fails with a typed `CError` instead of emitting wrong code.

## Mapping

| C | Blood |
|---|---|
| `int` / `unsigned int` / `long` / `unsigned long` | `i32` / `u32` / `i64` / `u64` |
| `short` / `unsigned short` | `i16` / `u16` |
| `char` / `unsigned char` | `i8` / `u8` |
| `float` / `double` | `f32` / `f64` |
| `while (c) body` | `loop { if !(c) { break } body }` |
| `for (init; c; post) body` | `init; loop { if !(c) { break } body; post }` |
| local `int s;` | `let s: i32 = 0` |
| `struct Point { int x; int y; };` | `pub struct Point {` + `x: i32` + `y: i32` |
| `struct Point p;` | `let p: Point = Point { x: 0, y: 0 }` |
| `typedef int myint;` | alias → `i32` (not emitted) |

## Example

Input:
```c
int sum(int n) { int s = 0; int i = 0; while (i < n) { s = s + i; i = i + 1; } return s; }
```

Output:
```blood
pub fn sum(n: i32) -> i32 {
    let s: i32 = 0
    let i: i32 = 0
    loop {
        if !(i < n) { break }
        s = s + i
        i = i + 1
    }
    return s
}
```

## API

```blood
c2blood.translate(src) fails { CError } -> str   // C text in, Blood text out
c2blood.lex(src) fails { CError } -> Vec<str>   // tokens
c2blood.accepts(src) -> bool                    // true when translate succeeds
```

## Commands

```sh
blood check
blood test --engine vm
```

18 tests: exact `add` translation, while→loop, for→init/guard/body/post,
type mapping, if/else, suffix stripping, pointer + unsupported-type rejection,
lexer token count, struct definition + zero-init local + member assignment,
typedef alias expansion, anonymous struct typedef, `break`.

## Layout

- `c2b.blood` — lexer, parser/emitter, type mapping, errors
- `tests.blood`, `main.blood`

## Roadmap

- `continue`, global variables, array initialisers and returns, `break` inside loops nested
  in a `switch` arm, comments preserved, `#include`-free mode only.

## License

MIT
