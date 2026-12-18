# Mardo Plugins

Official plugins for **[Mardo](https://mardo.app/)** (requires Mardo `1.2.0+`), the native macOS Markdown viewer and editor.

Browse the live catalog and install plugins with one click at **[mardo.app/plugins](https://mardo.app/plugins/)** (no Terminal required).

## Official plugins

| Plugin | ID | Scope | Description | CLI install |
| --- | --- | --- | --- | --- |
| [**File Explorer**](https://github.com/mardo-plugins/explorer) | `mardo.explorer` | `app` | 120 Hz native project tree with live Markdown & image preview, Apple Notes / VS Code / Obsidian navigation modes, folder CLI launch, and full file management. | `mardo plugin install mardo.explorer` |
| [**JSX**](https://github.com/mardo-plugins/jsx) | `mardo.jsx` | `editor` | Runs the JSX in MDX documents in place, live as you write: components from the document, its imports, and `mdx-components.jsx`. | `mardo plugin install mardo.jsx` |
| [**Callouts**](https://github.com/mardo-plugins/callouts) | `mardo.callouts` | `editor` | Render Obsidian callouts with custom titles, colors, icons, folding, and autocomplete. Requires Mardo 1.2.9+. | `mardo plugin install mardo.callouts` |
| [**Git Heat**](https://github.com/mardo-plugins/git-heat) | `mardo.git-heat` | `editor` | See uncommitted Git changes and a heatmap of repeated edits beside the line numbers. Requires Mardo 1.2.9+. | `mardo plugin install mardo.git-heat` |
| [**Large Super Search**](https://github.com/mardo-plugins/large-super-search) | `mardo.large-super-search` | `app` | Index and search multi-gigabyte logs, JSON, NDJSON, CSV, and text files with a live progress meter. Requires Mardo 1.2.8+. | `mardo plugin install mardo.large-super-search` |
| [**Vi-Lite**](https://github.com/mardo-plugins/vi-lite) | `mardo.vi-lite` | `editor` | Lightweight Vi modal editing (Normal, Insert, Visual, text objects, registers, dot repeat, wrapped display lines, and Rendered Edit table/markup navigation) with 0 WebKit. Requires Mardo 1.2.8+. | `mardo plugin install mardo.vi-lite` |

CLI commands require **Mardo → Use Mardo from Terminal…** (`mardo --version` should print `1.2.0` or newer). You can also install any plugin `.zip` or `.mardoplugin` folder directly via **Mardo → Settings (`⌘,`) → Plugins → Install…**.

See all repositories on GitHub at **[github.com/orgs/mardo-plugins/repositories](https://github.com/orgs/mardo-plugins/repositories)**.

## Build a plugin (with AI or by hand)

A Mardo plugin is a plain local folder containing `plugin.json` and JavaScript running in an isolated worker process outside Mardo's core engine.

**Building with an AI (Claude Code, Codex, etc.)? Have it start at the compact index first:**
- **[Plugin API v1 — AI Index (start here)](https://github.com/FloofLogic/mardo/blob/main/docs/plugin-manual-index.md)** *(or run `mardo plugin manual --index` / MCP `read_plugin_manual`)*
- **[Full Plugin API v1 Manual](https://github.com/FloofLogic/mardo/blob/main/docs/plugin-manual.md)**

Install and hot-reload a local plugin folder:

```sh
mardo plugin install ./my-plugin
```

- **[Install Mardo](https://mardo.app/)**
