# 文档格式化与压缩

一个纯声明式的 Winc 插件，用于格式化与压缩文档，不依赖 Node.js、TypeScript 或 JavaScript。

- **格式化**基于 [dprint](https://dprint.dev/)（Rust）及其 WebAssembly 插件。默认预设采用 dprint 接近 Prettier 的风格：2 空格缩进、双引号、分号、LF 换行、行宽 120。也可以切换到项目或全局 `dprint.json` 进行完整自定义（包括 Prettier 默认的 80 列行宽）。
- **压缩**基于 [tdewolff/minify](https://github.com/tdewolff/minify)（Go）。

## 依赖要求

以下两个命令行工具需要已安装并位于 `PATH` 中：

| 工具 | 用途 | 安装方式 |
| --- | --- | --- |
| `dprint` | 格式化 | <https://dprint.dev/install/>（例如 `scoop install dprint`、`brew install dprint` 或 `cargo install dprint`） |
| `minify` | 压缩 | [tdewolff/minify releases](https://github.com/tdewolff/minify/releases)、`go install github.com/tdewolff/minify/v2/cmd/minify@latest` 或 `scoop install minify` |

在终端中用 `dprint --version` 和 `minify --version` 检查安装；如果 Winc 已经在运行，请重启 Winc。

dprint 本身不内置格式化插件：首次使用时它会从 `plugins.dprint.dev` 下载 `configs/dprint.json` 中固定版本的 `.wasm` 插件并缓存，之后可离线使用。minify 不需要额外的下载或配置文件。

## 功能

### 格式化

- **格式化文档**：使用 dprint 格式化当前文档并替换编辑器内容，支持包含未保存修改的文档。
- 插件贡献了 **Winc 格式化器条目**，因此 Winc 内置的“格式化文档”操作和**保存时格式化**也可用；其输出与插件命令一致（使用内置预设或项目配置）。
- 支持的扩展名：
  - JavaScript 系列：`js`、`mjs`、`cjs`、`jsx`
  - TypeScript 系列：`ts`、`mts`、`cts`、`tsx`
  - 数据与文档：`json`、`jsonc`、`md`、`markdown`、`toml`、`yaml`、`yml`、`graphql`、`gql`
  - Web 与样式：`html`、`htm`、`xml`、`svg`、`css`、`scss`、`less`、`sass`
- JSONC 由“格式化文档”命令通过 dprint 的 JSON 插件处理。Winc 0.4.0 没有独立的 `jsonc` 语言标识，因此插件不贡献单独的 JSONC 保存时格式化条目。

### 压缩

- **压缩文档**：压缩当前文档并替换编辑器内容。
- **压缩选区**：仅压缩选中的文本并替换选区。
- **压缩文档并保留原文件**：把当前文档压缩到同目录文件 `<文件名><后缀>.<扩展名>`（默认后缀 `-min`）并打开它，原文档保持不变。后缀可在设置中修改；如果目标文件已存在会被覆盖。
- **原地压缩文件**：直接压缩磁盘上的文件（编辑器和文件右键菜单可用）。启用设置“保存时原地压缩文件”后，保存受支持的文件时也会自动执行，Winc 会重新载入变化后的文件。
- 支持的扩展名与压缩类型：`html`/`htm`（HTML）、`css`（CSS）、`js`/`mjs`/`cjs`（JavaScript）、`json`（JSON）、`svg`（SVG）、`xml`（XML）、`xhtml`（XHTML）、`rss`（RSS）、`webmanifest`（Web App Manifest）、`php`/`phtml`（PHP）、`asp`（ASP）、`ejs`（EJS）、`gohtml`（Go HTML 模板）、`hbs`/`handlebars`（Handlebars）、`mustache`（Mustache）、`tmpl`（Go 模板）。
- TypeScript、JSX、SCSS、Less、Sass、JSONC、Vue 和 Twig **不支持压缩**，因为 tdewolff/minify 没有对应的专用压缩器。

### 界面集成

- 当前文件受支持时，工具栏显示“格式化文档”和“压缩文档”按钮。
- 编辑器右键菜单包含格式化、压缩文档、压缩到新文件、原地压缩文件。
- 选区右键菜单包含“压缩选区”。
- 文件右键菜单包含“原地压缩文件”。
- 快捷键：
  - `Ctrl+Alt+M`：压缩文档
  - `Ctrl+Alt+N`：压缩文档并保留原文件

## 设置项

| 键 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `format.useProjectConfig` | 布尔 | `false` | 使用 dprint 配置发现（项目或全局 `dprint.json`）代替内置预设。 |
| `minify.onSave` | 布尔 | `false` | 保存时原地压缩受支持的文件。 |
| `minify.suffix` | 选择 | `-min` | 保留原文件时的后缀：`-min`、`.min`、`-minified`、`.minified`。 |
| `minify.keepHtmlComments` | 布尔 | `false` | 保留所有 HTML 注释（`--html-keep-comments`）。 |
| `minify.keepHtmlConditionalComments` | 布尔 | `false` | 保留 HTML 条件注释（`--html-keep-conditional-comments`）。 |
| `minify.keepHtmlQuotes` | 布尔 | `false` | 保留 HTML 属性引号（`--html-keep-quotes`）。 |
| `minify.keepHtmlWhitespace` | 布尔 | `false` | 保留 HTML 空白（`--html-keep-whitespace`）。 |
| `minify.keepSvgComments` | 布尔 | `false` | 保留 SVG 注释（`--svg-keep-comments`）。 |
| `minify.jsKeepVarNames` | 布尔 | `false` | 保留 JavaScript 变量名和参数名（`--js-keep-var-names`）。 |
| `minify.jsPrecision` | 数字（0–20） | `0` | JavaScript 有效数字位数（`--js-precision`），`0` 表示保留全部数字。 |
| `minify.cssPrecision` | 数字（0–20） | `0` | CSS 有效数字位数（`--css-precision`），`0` 表示保留全部数字。 |
| `minify.jsonPrecision` | 数字（0–20） | `0` | JSON 有效数字位数（`--json-precision`），`0` 表示保留全部数字。 |
| `minify.jsonKeepNumbers` | 布尔 | `false` | 保留 JSON 数字的原始写法（`--json-keep-numbers`）。 |
| `minify.xmlKeepWhitespace` | 布尔 | `false` | 保留 XML 空白（`--xml-keep-whitespace`）。 |

## 格式化风格与项目配置

默认设置（`format.useProjectConfig: false`）下：

- 插件命令使用 `configs/dprint.json`。
- 贡献给 Winc 的格式化器通过 `--plugins` 传入相同的固定插件 URL，因此手动格式化和保存时格式化的输出一致。
- 内置预设使用 `lineWidth: 120`、`indentWidth: 2`、`useTabs: false`、`newLineKind: "lf"`。

如需使用项目或全局 dprint 配置，将 `format.useProjectConfig` 设为 `true`。dprint 会从文件所在目录逐级向上查找 `dprint.json`、`dprint.jsonc`、`.dprint.json` 或 `.dprint.jsonc`，或使用全局配置。项目必须已有 dprint 配置（例如用 `dprint init` 创建），否则格式化会报 dprint 的 “No config file found” 错误。

接近 Prettier 风格的 `dprint.json` 示例：

```json
{
  "lineWidth": 80,
  "indentWidth": 2,
  "useTabs": false,
  "newLineKind": "lf",
  "typescript": {
    "quoteStyle": "preferDouble",
    "trailingCommas": "onlyMultiLine"
  },
  "json": {},
  "markdown": {},
  "malva": {},
  "markup": {},
  "yaml": {},
  "graphql": {},
  "plugins": [
    "https://plugins.dprint.dev/typescript-0.104.2.wasm",
    "https://plugins.dprint.dev/json-0.28.3.wasm",
    "https://plugins.dprint.dev/markdown-0.31.1.wasm",
    "https://plugins.dprint.dev/toml-0.11.3.wasm",
    "https://plugins.dprint.dev/g-plane/malva-v0.16.2.wasm",
    "https://plugins.dprint.dev/g-plane/markup_fmt-v0.28.0.wasm",
    "https://plugins.dprint.dev/g-plane/pretty_yaml-v0.6.0.wasm",
    "https://plugins.dprint.dev/g-plane/pretty_graphql-v0.2.3.wasm"
  ]
}
```

Winc 编辑器的格式化设置优先于插件贡献的 `formatOnSave`；如不需要保存时自动格式化，可在 Winc 设置中关闭或调整。

## 说明与限制

- 插件完全声明式，仅以明确的进程权限调用两个原生工具（`dprint` 与 `minify`）。
- 压缩会重写代码（移除空白/注释、缩短名称和数字）。覆盖重要文件前请检查压缩结果；压缩工具出错时不会替换文档。
- “原地压缩文件”和 `minify.onSave` 直接操作磁盘上的文件，而不是编辑器中未保存的内容。
- dprint 首次运行需要下载固定的 Wasm 插件，首次保存时格式化可能超过 Winc 的 3 秒保存格式化超时；如遇失败，请先手动执行一次“格式化文档”预热缓存。

## 开发

在此目录中运行插件检查：

```sh
winc plugin check .
winc plugin pack . -o doc-format-minify-0.1.0.zip
```

然后在 Winc 的插件设置中从文件夹加载开发插件。提交 Winc Registry 时，将此目录放置为插件仓库中的 `plugins/community.doc-format-minify/`，并按 registry 说明提交 PR。

## 许可证

MIT。dprint、tdewolff/minify 及相关 dprint Wasm 插件为独立项目，遵循各自许可证。
