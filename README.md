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

## Performance Baselines

Measured with `lin bench . --samples 5 --time 200ms` on `lin 0.20.2` (`aarch64-macos`):

| Benchmark | Median | B/op | allocs/op |
| :--- | ---: | ---: | ---: |
| `BenchEscapeLinStringPlain64B` | 2.0 us | 0 B | 0 |
| `BenchEscapeLinStringSpecial` | 4.7 us | 100 B | 2 |
| `BenchQuoteLinString` | 5.8 us | 168 B | 3 |
| `BenchCodeWriter1000Lines` | 176.4 us | 32.0 KB | 2 |
| `BenchToPascalCaseMixed` | 8.2 us | 69 B | 2 |
| `BenchSanitizeTsIdent` | 3.2 us | 16 B | 1 |

*Notes*: Benchmarks rotate across 4 diverse fixed samples per call with `b.Keep(...)` to avoid DCE. Minor µs overhead above ideal C-level timings reflects current `Lin 0.20.2` codegen for `StringBuilder` and per-call string slicing; `EscapeLinString` preserves 0 allocations on the plain fast path.

## Known Limitations

- Casing and identifier helpers operate on ASCII bytes only; no Unicode case-folding or normalization (NFC/NFKC) is performed.
- `IsLinKeyword` uses the canonical 41-word compatibility superset (including `extern`, `is`, and `while`) so older generated golden fixtures stay stable.
- `CodeWriter` only accepts a capacity hint and imposes no hard output size cap; callers control maximum emitted size.

## License

Apache-2.0 — see [LICENSE](LICENSE).
