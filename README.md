# Doc Format & Minify

A declarative Winc plugin that formats and minifies documents without Node.js, TypeScript or JavaScript.

- **Formatting** is powered by [dprint](https://dprint.dev/) (Rust) and its WebAssembly plugins. The default preset follows dprint's Prettier-like style: 2-space indentation, double quotes, semicolons, LF line endings and 120-column lines. You can switch to a project or global `dprint.json` for full control (including Prettier's default 80-column width).
- **Minification** is powered by [tdewolff/minify](https://github.com/tdewolff/minify) (Go).

## Requirements

Both command line tools must be installed and available on `PATH`:

| Tool | Used for | Installation |
| --- | --- | --- |
| `dprint` | Formatting | <https://dprint.dev/install/> (for example `scoop install dprint`, `brew install dprint` or `cargo install dprint`) |
| `minify` | Minifying | [tdewolff/minify releases](https://github.com/tdewolff/minify/releases), `go install github.com/tdewolff/minify/v2/cmd/minify@latest`, or `scoop install minify` |

Check the installation in a terminal with `dprint --version` and `minify --version`, then restart Winc if it was already running.

dprint does not bundle its formatter plugins: on first use it downloads the pinned `.wasm` plugins listed in `configs/dprint.json` from `plugins.dprint.dev` and caches them. After that, formatting can work offline. minify needs no additional downloads or configuration files.

## Features

### Formatting

- **Format Document** formats the active document with dprint and replaces the editor contents. It works on unsaved changes.
- Contributed **Winc formatters** for the supported languages enable Winc's built-in Format Document action and **format on save**. They use the same bundled style preset (or project config) as the plugin command.
- Supported extensions:
  - JavaScript family: `js`, `mjs`, `cjs`, `jsx`
  - TypeScript family: `ts`, `mts`, `cts`, `tsx`
  - Data and documents: `json`, `jsonc`, `md`, `markdown`, `toml`, `yaml`, `yml`, `graphql`, `gql`
  - Web and styles: `html`, `htm`, `xml`, `svg`, `css`, `scss`, `less`, `sass`
- JSONC is formatted by the Format Document command through dprint's JSON plugin. Winc 0.4.0 has no standalone `jsonc` language id, so no dedicated JSONC formatter entry is contributed for format-on-save.

### Minifying

- **Minify Document** minifies the active document and replaces its contents.
- **Minify Selection** minifies only the selected text and replaces the selection.
- **Minify Document and Preserve Original** minifies the active document into a sibling file named `<name><suffix>.<ext>` (default suffix `-min`) and opens it, leaving the original document untouched. The suffix is configurable. If the target file already exists, it is overwritten.
- **Minify File in Place** minifies the file on disk (available in the editor and file context menus). When the `Minify saved files in place` setting is enabled, it also runs automatically after saving supported files. Winc reloads the changed file.
- Supported extensions and minifier types: `html`/`htm` (HTML), `css` (CSS), `js`/`mjs`/`cjs` (JavaScript), `json` (JSON), `svg` (SVG), `xml` (XML), `xhtml` (XHTML), `rss` (RSS), `webmanifest` (Web App Manifest), `php`/`phtml` (PHP), `asp` (ASP), `ejs` (EJS), `gohtml` (Go HTML templates), `hbs`/`handlebars` (Handlebars), `mustache` (Mustache), `tmpl` (Go templates).
- TypeScript, JSX, SCSS, Less, Sass, JSONC, Vue and Twig are **not** minified because tdewolff/minify does not provide dedicated compressors for them.

### UI integration

- Toolbar buttons for Format Document and Minify Document when the active file is supported.
- Editor context menu entries for formatting, minifying, minifying to a new file and minifying the file on disk.
- Selection context menu entry for Minify Selection.
- File context menu entry for Minify File in Place.
- Keybindings:
  - `Ctrl+Alt+M`: Minify Document
  - `Ctrl+Alt+N`: Minify Document and Preserve Original

The shortcuts follow MinifyAll's defaults.

## Settings

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `format.useProjectConfig` | boolean | `false` | Use dprint config discovery (project or global `dprint.json`) instead of the bundled preset. |
| `minify.onSave` | boolean | `false` | Minify supported saved files in place. |
| `minify.suffix` | choice | `-min` | Suffix for preserved-original files: `-min`, `.min`, `-minified`, `.minified`. |
| `minify.keepHtmlComments` | boolean | `false` | Keep all HTML comments (`--html-keep-comments`). |
| `minify.keepHtmlConditionalComments` | boolean | `false` | Keep HTML conditional comments (`--html-keep-conditional-comments`). |
| `minify.keepHtmlQuotes` | boolean | `false` | Keep HTML attribute quotes (`--html-keep-quotes`). |
| `minify.keepHtmlWhitespace` | boolean | `false` | Keep HTML whitespace (`--html-keep-whitespace`). |
| `minify.keepSvgComments` | boolean | `false` | Keep SVG comments (`--svg-keep-comments`). |
| `minify.jsKeepVarNames` | boolean | `false` | Keep JavaScript variable and parameter names (`--js-keep-var-names`). |
| `minify.jsPrecision` | number (0–20) | `0` | JavaScript significant digits (`--js-precision`); `0` keeps all digits. |
| `minify.cssPrecision` | number (0–20) | `0` | CSS significant digits (`--css-precision`); `0` keeps all digits. |
| `minify.jsonPrecision` | number (0–20) | `0` | JSON significant digits (`--json-precision`); `0` keeps all digits. |
| `minify.jsonKeepNumbers` | boolean | `false` | Keep original JSON number spelling (`--json-keep-numbers`). |
| `minify.xmlKeepWhitespace` | boolean | `false` | Keep XML whitespace (`--xml-keep-whitespace`). |

## Formatting style and project configuration

With the default settings (`format.useProjectConfig: false`):

- The plugin command passes `configs/dprint.json`.
- The contributed Winc formatters pass the same pinned plugin URLs through `--plugins`, so manual formatting and format-on-save produce the same output.
- The bundled preset uses `lineWidth: 120`, `indentWidth: 2`, `useTabs: false` and `newLineKind: "lf"`.

To use a project or global dprint configuration instead, set `format.useProjectConfig` to `true`. dprint then discovers `dprint.json`, `dprint.jsonc`, `.dprint.json` or `.dprint.jsonc` starting from the file's folder and walking up, or uses the global config. The project must have a dprint config (for example created with `dprint init`); otherwise formatting reports dprint's "No config file found" error.

Example Prettier-like `dprint.json`:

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

Winc's editor formatting settings take precedence over the plugin's `formatOnSave` contribution; disable or customize format-on-save there if you do not want automatic formatting.

## Notes and limitations

- This plugin is purely declarative and only invokes the two native tools (`dprint` and `minify`) with explicit process permissions. No Node.js, TypeScript or JavaScript is used at runtime.
- Minification rewrites code (removing whitespace/comments, shortening names and numbers). Review compressed output before overwriting important files; minify errors leave the document unchanged.
- Minify File in Place and `minify.onSave` operate on the file on disk, not on unsaved editor text.
- Formatting requires the first dprint run to download pinned Wasm plugins, so the very first format-on-save may take longer than Winc's 3-second save-format timeout; run Format Document once manually to warm the cache if needed.

## Development

Run the plugin checks from this directory:

```sh
winc plugin check .
winc plugin pack . -o doc-format-minify-0.1.0.zip
```

Then load the folder as a development plugin from Winc's plugin settings. For the Winc Registry, keep this directory as `plugins/community.doc-format-minify/` in your plugin repository and submit a PR following the registry instructions.

## License

MIT. dprint, tdewolff/minify and the dprint Wasm plugins are separate projects with their own licenses.
