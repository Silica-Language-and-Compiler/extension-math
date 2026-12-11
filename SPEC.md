# The extension-math Specification

## Related Documents

| Document | Purpose |
|----------|---------|
| [README.md](README.md) | What the extension is, how to build, test and release it |
| [silica.bom](silica.bom) | The bill of materials: name, version, compilers and targets, exported modules |
| Silica language specification (`silica spec --path`) | The language itself, cited here as "Silica §N.M" |

---

## How to Read This Document

- §2 lists every module you may `use`, and §4 every function. Code that calls a function not listed in §4 is wrong.
- §9 lists what must not be done. Check generated code against it.
- Signatures are written as Silica declares them. A call from another module is qualified with `@`: `math_int@gcd(12, 18)`.

---

## 1. Introduction

### 1.1 Overview

`extension-math` provides the numeric functions Silica does not have: integer helpers, conversion between `int64` and `float64`, float rounding, and float functions such as `sqrt`.

### 1.2 Design Principles

- **Pure**: no exported function has an effect (Silica §9), allocates, or runs C code. Each can be called from any context.
- **Fail soft, never fail silent**: an integer function that can fail returns `(boolean, int64)` (§3.2). A float function answers NaN or an infinity, as IEEE 754 does, and never a pair (§3.3).
- **`int64` and `float64` only**.

### 1.3 Supported Compilers and Targets

| Item | Value |
|------|-------|
| Oldest compiler release tested | 999887 |
| Host targets | `macos-applesilicon`, `linux-aarch64`, `linux-x86_64` |
| Dependencies | None |

### 1.4 Installation

```bash
silica install math              # the latest release, into ./ext/math/
silica install math -v v0.1.0    # a given release
```

A folder build includes `ext/`, so `use math_int;` then resolves with no further setup. A project must not have its own module of the same name.

---

## 2. Modules

| Module | Purpose | Effects | Section |
|--------|---------|---------|---------|
| `math_int` | Integer helpers and overflow-checked arithmetic | none | §4.1 |
| `math_convert` | `int64` to `float64` and back; float rounding | none | §4.2 |
| `math_float` | Float constants, tests and functions | none | §4.3 |

The modules do not use one another.

---

## 3. Types and Shapes

### 3.1 Value Types

All values are `int64`, `float64` or `boolean`.

### 3.2 Integer Result Pairs

An integer result that may not exist is `(boolean, int64)`: `(true, result)`, or `(false, 0)` when the function refuses. Check the first field before using the second:

```silica
(ok: boolean, n: int64) <- math_int@isqrt(x);
case ok of {
    true -> n;
    false -> 0
}
```

### 3.3 Float Results

A float function returns a plain `float64`. An invalid input gives NaN: test for it with `math_float@is_nan`. No function puts a `float64` in a tuple, because compiler 999887 can lose its value when the tuple is taken apart.

---

## 4. Functions

No function here has an effect or crashes the calling actor. "Refuses" means it returns `(false, 0)` (§3.2).

### 4.1 `math_int`

| Function | Result | Semantics |
|----------|--------|-----------|
| `min(a: int64, b: int64)` | `int64` | The smaller |
| `max(a: int64, b: int64)` | `int64` | The larger |
| `abs(x: int64)` | `int64` | The absolute value. The smallest `int64` has none and is returned unchanged; `checked_abs` refuses it |
| `sign(x: int64)` | `int64` | -1, 0 or 1 |
| `clamp(x: int64, lo: int64, hi: int64)` | `int64` | `x` limited to `lo..hi`, both included. `lo` when `lo > hi` |
| `is_even(x: int64)`, `is_odd(x: int64)` | `boolean` | Parity, negative numbers included |
| `gcd(a: int64, b: int64)` | `int64` | Greatest common divisor, never negative. `gcd(0, 0)` is 0. A result of 2^63 does not fit and is given as the smallest `int64` |
| `lcm(a: int64, b: int64)` | `(boolean, int64)` | Least common multiple, never negative; 0 when either is 0. Refuses on overflow |
| `pow(base: int64, exponent: int64)` | `(boolean, int64)` | `pow(0, 0)` is 1. Refuses a negative exponent, and overflow |
| `isqrt(x: int64)` | `(boolean, int64)` | The square root rounded down, exact. Refuses a negative `x` |
| `div_floor(a: int64, b: int64)` | `(boolean, int64)` | `a / b` rounded toward negative infinity (Silica's `/` rounds toward zero). Refuses `b == 0`, and the smallest `int64` by -1 |
| `mod_floor(a: int64, b: int64)` | `(boolean, int64)` | The remainder of `div_floor`, with the sign of `b`. Refuses `b == 0` |
| `checked_abs(x: int64)`, `checked_neg(x: int64)` | `(boolean, int64)` | Refuses the smallest `int64` |
| `checked_add`, `checked_sub`, `checked_mul` `(a: int64, b: int64)` | `(boolean, int64)` | Refuses on overflow |

```silica
math_int@clamp(250, 0, 100)      // 100
math_int@gcd(84, 36)             // 12
math_int@pow(2, 10)              // (true, 1024)
math_int@mod_floor(0 - 7, 3)     // (true, 2)
```

### 4.2 `math_convert`

| Function | Result | Semantics |
|----------|--------|-----------|
| `float64_of_int64(n: int64)` | `float64` | The nearest `float64`, ties to even. Exact for every `n` from -2^53 to 2^53 |
| `trunc_int64(x: float64)` | `(boolean, int64)` | `x` rounded toward zero |
| `floor_int64(x: float64)` | `(boolean, int64)` | `x` rounded toward negative infinity |
| `ceil_int64(x: float64)` | `(boolean, int64)` | `x` rounded toward positive infinity |
| `round_int64(x: float64)` | `(boolean, int64)` | `x` rounded to nearest, halves away from zero |
| `round_even_int64(x: float64)` | `(boolean, int64)` | `x` rounded to nearest, halves to even |
| `trunc`, `floor`, `ceil`, `round`, `round_even` `(x: float64)` | `float64` | The same roundings, staying in `float64` |

The `_int64` functions refuse NaN, the infinities, and a result outside `int64`. The others return NaN, the infinities and whole numbers unchanged, and keep the sign of a zero result: `ceil(-0.5)` is -0.0.

```silica
math_convert@round_int64(2.5)       // (true, 3)
math_convert@round_even_int64(2.5)  // (true, 2)
```

### 4.3 `math_float`

| Function | Result | Semantics |
|----------|--------|-----------|
| `pi()`, `tau()`, `e()` | `float64` | The nearest `float64` to π, 2π and e |
| `infinity()`, `neg_infinity()`, `nan()` | `float64` | The special values |
| `is_nan(x: float64)`, `is_finite(x: float64)`, `is_infinite(x: float64)` | `boolean` | NaN is neither finite nor infinite |
| `abs(x: float64)`, `negate(x: float64)` | `float64` | Clears or flips the sign, of zeros and NaN too |
| `copysign(x: float64, y: float64)` | `float64` | `x` with the sign of `y` |
| `min(a: float64, b: float64)`, `max(a: float64, b: float64)` | `float64` | NaN when either is NaN. -0.0 is less than 0.0 |
| `clamp(x: float64, lo: float64, hi: float64)` | `float64` | `x` limited to `lo..hi`. `lo` when `lo > hi`; NaN when any argument is NaN |
| `sqrt(x: float64)` | `float64` | Correctly rounded. NaN for a negative `x`; `sqrt(-0.0)` is -0.0 |
| `hypot(x: float64, y: float64)` | `float64` | `sqrt(x*x + y*y)` without overflow or underflow on the way, within 2 ulp. Infinity when either is infinite, even if the other is NaN |
| `lerp(a: float64, b: float64, t: float64)` | `float64` | From `a` at `t = 0` to `b` at `t = 1`, exact at both ends for finite `a` and `b`. A `t` outside 0..1 extrapolates. NaN when any argument is NaN |

```silica
math_float@sqrt(x)
math_float@lerp(a, b, t)
```

---

## 5. Effects and Capabilities

None. There are no `dangerous_*` modules and no C code.

---

## 6. Actors and Messages

None.

---

## 7. Error Handling

No function crashes the calling actor. A refusal is `(false, 0)` (§3.2); an invalid float operation is NaN (§3.3). §4 gives the conditions for each function.

---

## 8. Examples

```silica
use math_convert;
use math_float;

// The straight-line distance across dx columns and dy rows.
fn distance(dx: int64, dy: int64) -> float64 {
    math_float@hypot(math_convert@float64_of_int64(dx), math_convert@float64_of_int64(dy))
}
```

A whole program is in `examples/distance` in the repository.

---

## 9. Anti-Patterns (Must Not)

| Must not | Instead |
|----------|---------|
| Use the second field of a pair without checking the first | Branch on the `boolean` (§3.2) |
| Test for NaN with `x == math_float@nan()` (always false) | `math_float@is_nan(x)` |
| Use `/` or `%` on negative numbers where a wrapped index is meant | `math_int@mod_floor` |
| Return a `float64` in a tuple and pass it on (compiler 999887 may turn it into 0) | Return a plain `float64` |
| Write `0.5 * (a + b)` (compiler 999887 takes the literal as `float32`) | `half: float64 <- 0.5;`, then `half * (a + b)` |
| Call the builtin `checked_int64_mul` (compiler 999887 accepts -1 times the smallest `int64`) | `math_int@checked_mul(a, b)` |
| Name a project module `math_int`, `math_convert` or `math_float` | Choose another name |

---

## 10. Versioning and Compatibility

Releases are tagged `vMAJOR.MINOR.PATCH`. Within a major version, the name, arity, signature and failure behaviour of every export in §4 stay as they are.

| Version | Change |
|---------|--------|
| 0.1.0 | First release: `math_int`, `math_convert`, `math_float` |
