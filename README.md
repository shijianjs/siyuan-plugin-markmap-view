# Siyuan markmap view plugin

<p align="center"><img src="icon.png" width="120" alt="siyuan-plugin-markmap-view"></p>

[![zread](https://img.shields.io/badge/Ask_Zread-_.svg?style=flat&color=00b0aa&labelColor=000000&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB3aWR0aD0iMTYiIGhlaWdodD0iMTYiIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPHBhdGggZD0iTTQuOTYxNTYgMS42MDAxSDIuMjQxNTZDMS44ODgxIDEuNjAwMSAxLjYwMTU2IDEuODg2NjQgMS42MDE1NiAyLjI0MDFWNC45NjAxQzEuNjAxNTYgNS4zMTM1NiAxLjg4ODEgNS42MDAxIDIuMjQxNTYgNS42MDAxSDQuOTYxNTZDNS4zMTUwMiA1LjYwMDEgNS42MDE1NiA1LjMxMzU2IDUuNjAxNTYgNC45NjAxVjIuMjQwMUM1LjYwMTU2IDEuODg2NjQgNS4zMTUwMiAxLjYwMDEgNC45NjE1NiAxLjYwMDFaIiBmaWxsPSIjZmZmIi8%2BCjxwYXRoIGQ9Ik00Ljk2MTU2IDEwLjM5OTlIMi4yNDE1NkMxLjg4ODEgMTAuMzk5OSAxLjYwMTU2IDEwLjY4NjQgMS42MDE1NiAxMS4wMzk5VjEzLjc1OTlDMS42MDE1NiAxNC4xMTM0IDEuODg4MSAxNC4zOTk5IDIuMjQxNTYgMTQuMzk5OUg0Ljk2MTU2QzUuMzE1MDIgMTQuMzk5OSA1LjYwMTU2IDE0LjExMzQgNS42MDE1NiAxMy43NTk5VjExLjAzOTlDNS42MDE1NiAxMC42ODY0IDUuMzE1MDIgMTAuMzk5OSA0Ljk2MTU2IDEwLjM5OTlaIiBmaWxsPSIjZmZmIi8%2BCjxwYXRoIGQ9Ik0xMy43NTg0IDEuNjAwMUgxMS4wMzg0QzEwLjY4NSAxLjYwMDEgMTAuMzk4NCAxLjg4NjY0IDEwLjM5ODQgMi4yNDAxVjQuOTYwMUMxMC4zOTg0IDUuMzEzNTYgMTAuNjg1IDUuNjAwMSAxMS4wMzg0IDUuNjAwMUgxMy43NTg0QzE0LjExMTkgNS42MDAxIDE0LjM5ODQgNS4zMTM1NiAxNC4zOTg0IDQuOTYwMVYyLjI0MDFDMTQuMzk4NCAxLjg4NjY0IDE0LjExMTkgMS42MDAxIDEzLjc1ODQgMS42MDAxWiIgZmlsbD0iI2ZmZiIvPgo8cGF0aCBkPSJNNCAxMkwxMiA0TDQgMTJaIiBmaWxsPSIjZmZmIi8%2BCjxwYXRoIGQ9Ik00IDEyTDEyIDQiIHN0cm9rZT0iI2ZmZiIgc3Ryb2tlLXdpZHRoPSIxLjUiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPgo8L3N2Zz4K&logoColor=ffffff)](https://zread.ai/shijianjs/siyuan-plugin-markmap-view)
![Downloads](https://img.shields.io/badge/dynamic/json?url=http%3A%2F%2Fbazaar.b3logfile.com%2Fbazaar%2Findex.json&query=%24%5B%22shijianjs%2Fsiyuan-plugin-markmap-view%22%5D.downloads&label=Downloads)

[中文版](./README_zh_CN.md)


## Operations
- Install the plugin
- An icon will appear in the top right toolbar
- Open a document
- Click the icon to pop up the markmap view
    - Or use the shortcut key `Ctrl + Alt + M`

## Configuration

### Global Configuration
- Operation
    - Click the plugin's configuration button
- Supports most official configuration options:
    - Thanks to [adadaadadade](https://github.com/adadaadadade) for providing the [pr](https://github.com/shijianjs/siyuan-plugin-markmap-view/pull/9)

### Document-level Configuration
Reference: https://markmap.js.org/docs/json-options
- That is, add two `---` at the beginning of the document, and fill in the configuration items between them, the syntax is `yaml`;
- The document's `Option List` is the list of supported configuration items;

Example:
```markdown
---
markmap:
  initialExpandLevel: 4
---

SiYuan note markdown content

```

## Integration tests (Playwright)

This repository ships Playwright end-to-end tests that run against an **already running SiYuan kernel** (default `http://127.0.0.1:8950`, override with the `SIYUAN_BASE_URL` environment variable).

Prerequisites:

1. The kernel is running and this repository is linked into its workspace as `data/plugins/siyuan-plugin-markmap-view` (`pnpm make-link`).
2. The plugin is enabled in the SiYuan marketplace settings; when disabled, the setup enables it temporarily and restores the previous state afterwards.
3. `pnpm exec playwright install chrome` (the config uses the installed Chrome channel).

Commands:

| Command | Description |
|---------|-------------|
| `pnpm test` | Runs `build:dev` (output in `dev/`) and then the whole suite |
| `pnpm test:only` | Runs the suite without rebuilding |
| `pnpm test:headed` / `pnpm test:ui` | Headed / UI mode for debugging |
| `pnpm test:typecheck` | Type checks the test code |

Test conventions:

- Documents are created in the `Markmap E2E Testing` notebook with a feature prefix and a unique suffix.
- Passing tests delete the documents they created; failed, timed-out, or interrupted runs preserve them and attach them to the report.
- Global UI state (dock, settings panel) is restored after each test.

### Continuous integration

`.github/workflows/e2e.yml` runs the same suite on every push / pull request:

1. install dependencies and run `build:dev`, copying the output into a throwaway workspace;
2. download the official desktop AppImage and start `SiYuan-Kernel serve` from it (the desktop frontend assets are required, the browser build deliberately refuses to load plugins);
3. run Playwright with `SIYUAN_BASE_URL=http://127.0.0.1:6806`;
4. upload `playwright-report`, `test-results` and the kernel log on failure.

A single file can be run manually: `gh workflow run e2e.yml -f spec=tests/markmap-dock.spec.ts`.

## Changelog

| Version | Changes |
|---------|---------|
| v1.6.3 | Keep the dock toolbar buttons always visible |
| v1.6.1 | Fix toolbar duplicate display issue |
| v1.6.0 | Support opening in side window |
| v1.5.0 | Fix markdown export mode config issues, add multiple configuration options |
| v1.4.0 | Add node max width config, support auto word wrap |
| v1.3.0 | Export image feature, improve collapsed node display |
| v1.2.0 | Adaptive light/dark theme |
| v1.1.0 | Keyboard shortcut support, default collapse level config |
| v1.0.1 | Multiple optimizations, fix block reference nesting |
| v1.0.0 | 🎉 Initial release |


## Credits

- [markmap](https://markmap.js.org/)
- [siyuan](https://github.com/siyuan-note/siyuan)