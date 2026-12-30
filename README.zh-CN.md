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

## Performance Baselines（性能基线：`0.1.2` → `0.1.3`）

在 `Lin 0.22.0-rc.1`（`aarch64-macos`）下执行 `lin bench --opt speed --samples 5 --time 200ms .` 实测：

| 基准测试 | `0.1.2` Median（`B/op`, `allocs`） | `0.1.3` Median（`B/op`, `allocs`） | 提速比 |
| :--- | ---: | ---: | ---: |
| `BenchEscapeLinStringPlain64B` | `123.7 ns`（`0 B / 0`） | **`33.9 ns`**（`0 B / 0`） | **3.65×** |
| `BenchQuoteLinString` | `592.8 ns`（`168 B / 3`） | **`163.2 ns`**（`48 B / 1`） | **3.63×** |
| `BenchEscapeLinStringSpecial` | `479.1 ns`（`100 B / 2`） | **`187.2 ns`**（`48 B / 1`） | **2.56×** |
| `BenchToPascalCaseMixed` | `327.7 ns`（`36 B / 1`） | **`151.7 ns`**（`20 B / 1`） | **2.16×** |
| `BenchSanitizeTsIdent` | `128.3 ns`（`12 B / 1`） | **`83.0 ns`**（`8 B / 0`） | **1.55×** |
| `BenchCodeWriter1000Lines` | `21.4 us`（`32.0 KB / 2`） | **`20.8 us`**（`32.0 KB / 2`） | **1.03×** |

*说明*：`0.1.3`（零 `unsafe`、纯 Lin）引入安全 `core.simd.U8x16` 无转义快路径扫描、256 字节 `.rodata` 查找表（`LIN_ESCAPE_CODE`、`IDENT_CLASS`）、首字节跳转表关键字判定、短字符串（`<= 60B`）栈缓冲单次分配转义/大小写/清洗，以及 `CodeWriter` 分块制表符缩进。

## Known Limitations（已知限制）

- 大小写转换与标识符清洗仅处理 ASCII 字节，不做 Unicode 大小写折叠或规范化（NFC/NFKC）。
- `IsLinKeyword` 采用包含兼容超集（`extern`、`is`、`while`）的规范 41 词集合，以保证既有生成产物 golden 稳定。
- `CodeWriter` 仅接收容量提示，不设硬性输出上限，由调用方负责预算控制。

## 许可证

Apache-2.0 — 详见 [LICENSE](LICENSE)。
