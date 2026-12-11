# extension-math

> [!IMPORTANT]
> **Cryptography: what this extension uses, and where**
>
> - **[Cryptography](contract/cryptography.md)**: every algorithm, protocol, key and certificate.
> - **[Cryptographic bill of materials (CBOM)](contract/cbom.cdx.json)**: the same facts in machine-readable form (CycloneDX 1.6).

Math for Silica: integer helpers, int64/float64 conversion and rounding, and float functions such
as `sqrt`. It is pure Silica: no C code, no effects and no allocation.

```bash
silica install math
```

```silica
use math_float;
use math_convert;

// The length of the diagonal of a w by h rectangle.
fn diagonal(w: int64, h: int64) -> float64 {
    math_float@hypot(math_convert@float64_of_int64(w), math_convert@float64_of_int64(h))
}
```

| Module | What it has |
|--------|-------------|
| `math_int` | `min`, `max`, `abs`, `sign`, `clamp`, `gcd`, `lcm`, `pow`, `isqrt`, floor division, overflow-checked arithmetic |
| `math_convert` | int64 to float64 and back, and `trunc`, `floor`, `ceil`, `round` |
| `math_float` | `sqrt`, `hypot`, `lerp`, `min`, `max`, `abs`, `clamp`, NaN and infinity tests, `pi`, `e` |

Every function, with its edge cases, is in [SPEC.md](SPEC.md).

## Develop

```bash
silica test src                  # every *_test.silica under src/
tools/package.sh                 # dist/extension-math.zip, as the release builds it
python3 -I tools/check_cbom.py   # the CBOM is well formed and agrees with the source

cd examples/distance             # try the zip the way a user would
silica install ../../dist/extension-math.zip
silica run .
```

Every merge into `main` is released by the [Build and release](.github/workflows/release.yml)
workflow. The same workflow lints and tests each pull request on every platform, so a merge is not
tested again: it is packaged and released.

## License

Apache License 2.0. See [LICENSE](LICENSE).
