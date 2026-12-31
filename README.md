# c2blood

[![Written in Blood](https://raw.githubusercontent.com/build-on-blood/brand-kit/main/bob-brand-kit/badges/written-in-blood.svg)](https://github.com/build-on-blood/awesome-blood)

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

8 tests: exact `add` translation, while→loop, for→init/guard/body/post,
type mapping, if/else, suffix stripping, pointer + unsupported-type rejection,
lexer token count.

## Layout

- `c2b.blood` — lexer, parser/emitter, type mapping, errors
- `tests.blood`, `main.blood`

## Roadmap

- structs/enums/typedefs, pointer-free arrays, `switch`, `break`/`continue` in loops,
  global variables, comments preserved, `#include`-free mode only.

## License

MIT
