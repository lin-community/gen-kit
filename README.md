# gen-kit

English | [简体中文](README.zh-CN.md)

Pure-Lin deterministic source-code writer, string escaping, identifier casing, and keyword/sanitization helpers for `std.gen` generators.

## Features

- **`CodeWriter`**: Indentation-aware `StringBuilder` wrapper (`New`, `WithCapacity`, `Indent`, `Dedent`, `Line`, `Blank`, `LineParts`, `Raw`, `Len`, `Build`).
- **Escaping & JSDoc**: Zero-alloc fast-path `EscapeLinString` / `AppendEscapedLinString` / `QuoteLinString` / `AppendQuotedLinString` (escaping `"`, `\`, `\n`, `\r`, `\t`, `$`, C0/DEL as `\xhh`), plus `EscapeTsString` and `SanitizeJsDocText` (handling C0/C1, DEL, U+2028/U+2029, and `*/`).
- **Casing**: Option-driven `ToPascalCaseWith` / `ToCamelCaseWith`, defaults `ToPascalCase` / `ToCamelCase`, plus `ToSnakeCase`, `ToKebabCase`, `ToUpperSnake`, and `ToUpperSnakeCase`.
- **Keywords & Sanitization**: Canonical 41-word `IsLinKeyword`, 48-word `IsReservedTsKeyword`, 38-word `IsReservedCKeyword`, `SanitizeLinIdent`, `SanitizeTsIdent`, `IsValidTsBareIdent`, `SanitizeCIdent`, and ASCII byte helpers.

## Usage

```lin
import gen_kit

fun EmitExample() -> String {
	var w = gen_kit.CodeWriter.New()
	w.Line("pub fun Greeting() -> String {")
	w.Indent()
	w.Line(gen_kit.QuoteLinString("Hello, \${USER}!"))
	w.Dedent()
	w.Line("}")
	w.Build()
}
```

## Performance Baselines (`0.1.2` → `0.1.3`)

Measured with `lin bench --opt speed --samples 5 --time 200ms .` on `Lin 0.22.0-rc.1` (`aarch64-macos`):

| Benchmark | `0.1.2` Median (`B/op`, `allocs`) | `0.1.3` Median (`B/op`, `allocs`) | Speedup |
| :--- | ---: | ---: | ---: |
| `BenchEscapeLinStringPlain64B` | `123.7 ns` (`0 B / 0`) | **`33.9 ns`** (`0 B / 0`) | **3.65×** |
| `BenchQuoteLinString` | `592.8 ns` (`168 B / 3`) | **`163.2 ns`** (`48 B / 1`) | **3.63×** |
| `BenchEscapeLinStringSpecial` | `479.1 ns` (`100 B / 2`) | **`187.2 ns`** (`48 B / 1`) | **2.56×** |
| `BenchToPascalCaseMixed` | `327.7 ns` (`36 B / 1`) | **`151.7 ns`** (`20 B / 1`) | **2.16×** |
| `BenchSanitizeTsIdent` | `128.3 ns` (`12 B / 1`) | **`83.0 ns`** (`8 B / 0`) | **1.55×** |
| `BenchCodeWriter1000Lines` | `21.4 us` (`32.0 KB / 2`) | **`20.8 us`** (`32.0 KB / 2`) | **1.03×** |

*Notes*: `0.1.3` (`0 unsafe`, pure Lin) adds safe `core.simd.U8x16` fast-path escape scanning, 256-byte `.rodata` LUTs (`LIN_ESCAPE_CODE`, `IDENT_CLASS`), first-byte jump-table keyword matching, stack-buffered single-allocation escaping/casing/sanitization for small identifiers (`<= 60` bytes), and chunked tab indentation in `CodeWriter`.

## Known Limitations

- Casing and identifier helpers operate on ASCII bytes only; no Unicode case-folding or normalization (NFC/NFKC) is performed.
- `IsLinKeyword` uses the canonical 41-word compatibility superset (including `extern`, `is`, and `while`) so older generated golden fixtures stay stable.
- `CodeWriter` only accepts a capacity hint and imposes no hard output size cap; callers control maximum emitted size.

## License

Apache-2.0 — see [LICENSE](LICENSE).
