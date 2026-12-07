# Mardo Plugins

Official plugins for **[Mardo](https://mardo.app/)**, the native macOS Markdown viewer and editor.

Browse the live catalog and install plugins with one click at **[mardo.app/plugins](https://mardo.app/plugins/)**.

## Official plugins

| Plugin | ID | Scope | Description | Install |
| --- | --- | --- | --- | --- |
| [**File Explorer**](https://github.com/mardo-plugins/explorer) | `mardo.explorer` | `app` | 120 Hz native project tree with live Markdown & image preview, Apple Notes / VS Code / Obsidian navigation modes, folder CLI launch, and full file management. | `mardo plugin install mardo.explorer` |
| [**JSX**](https://github.com/mardo-plugins/jsx) | `mardo.jsx` | `editor` | Runs the JSX in MDX documents in place, live as you write: components from the document, its imports, and `mdx-components.jsx`. | `mardo plugin install mardo.jsx` |

See all repositories on GitHub at **[github.com/orgs/mardo-plugins/repositories](https://github.com/orgs/mardo-plugins/repositories)**.

## Build a plugin (with AI or by hand)

A Mardo plugin is a plain local folder containing `plugin.json` and JavaScript running in an isolated worker process outside Mardo's core engine.

**Building with an AI (Claude Code, Codex, etc.)? Have it start at the compact index first:**
- **[Plugin API v1 — AI Index (start here)](https://github.com/FloofLogic/mardo/blob/main/docs/plugin-manual-index.md)** *(or run `mardo plugin manual --index` / MCP `read_plugin_manual`)*
- **[Full Plugin API v1 Manual](https://github.com/FloofLogic/mardo/blob/main/docs/plugin-manual.md)**

```sh
mardo plugin new my-plugin
```

- **[Install Mardo](https://mardo.app/)**
