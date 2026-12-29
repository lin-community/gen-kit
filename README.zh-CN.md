# gen-kit

[English](README.md) | 简体中文

面向 `std.gen` 生成器的纯 Lin 确定性源码写入、字符串转义、大小写转换与关键字/标识符清洗工具库。

## 功能概览

- **`CodeWriter`**：带缩进状态的确定性 `StringBuilder` 包装（`New`、`WithCapacity`、`Indent`、`Dedent`、`Line`、`Blank`、`LineParts`、`Raw`、`Len`、`Build`）。
- **转义与 JSDoc**：无转义零分配快路径的 `EscapeLinString` / `AppendEscapedLinString` / `QuoteLinString` / `AppendQuotedLinString`（转义 `"`、`\`、`\n`、`\r`、`\t`、`$` 及 C0/DEL 为 `\xhh`），以及 `EscapeTsString`、`SanitizeJsDocText`（处理 C0/C1、DEL、U+2028/U+2029 与 `*/`）。
- **大小写转换**：支持参数化的 `ToPascalCaseWith` / `ToCamelCaseWith`、默认 `ToPascalCase` / `ToCamelCase`，以及 `ToSnakeCase`、`ToKebabCase`、`ToUpperSnake`、`ToUpperSnakeCase`。
- **关键字与标识符清洗**：规范 41 词 `IsLinKeyword`、48 词 `IsReservedTsKeyword`、38 词 `IsReservedCKeyword`、`SanitizeLinIdent`、`SanitizeTsIdent`、`IsValidTsBareIdent`、`SanitizeCIdent` 与 ASCII 字节辅助函数。

## 快速上手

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

## Performance Baselines（性能基线）

在 `lin 0.20.2`（`aarch64-macos`）下执行 `lin bench . --samples 5 --time 200ms` 实测：

| 基准测试 | Median | B/op | allocs/op |
| :--- | ---: | ---: | ---: |
| `BenchEscapeLinStringPlain64B` | 2.0 us | 0 B | 0 |
| `BenchEscapeLinStringSpecial` | 4.7 us | 100 B | 2 |
| `BenchQuoteLinString` | 5.8 us | 168 B | 3 |
| `BenchCodeWriter1000Lines` | 176.4 us | 32.0 KB | 2 |
| `BenchToPascalCaseMixed` | 8.2 us | 69 B | 2 |
| `BenchSanitizeTsIdent` | 3.2 us | 16 B | 1 |

*说明*：每个 `@Bench` 轮转 4 组多样固定样本并调用 `b.Keep(...)` 防止死代码消除；`EscapeLinString` 无转义快路径保持 0 分配，其余微秒级开销主要来自当前 `Lin 0.20.2` 对 `StringBuilder` 的代码生成。

## Known Limitations（已知限制）

- 大小写转换与标识符清洗仅处理 ASCII 字节，不做 Unicode 大小写折叠或规范化（NFC/NFKC）。
- `IsLinKeyword` 采用包含兼容超集（`extern`、`is`、`while`）的规范 41 词集合，以保证既有生成产物 golden 稳定。
- `CodeWriter` 仅接收容量提示，不设硬性输出上限，由调用方负责预算控制。

## 许可证

Apache-2.0 — 详见 [LICENSE](LICENSE)。
