# Mini Office

A lightweight, offline-first, cross-platform office suite that keeps only the Office features you need.

## Table of contents

- [Overview](#overview)
- [Installation](#installation)
- [Usage](#usage)
- [License](#license)

## Overview

Mini Office is a desktop office application built with Rust, Tauri 2, React and TypeScript. It handles Microsoft Word (DOCX), Excel (XLSX/CSV) and PowerPoint (PPTX) files in one app. The current source version is 0.1.10; see the [release notes](docs/releases/v0.1.10.md) and the [implementation status](docs/implementation-status.md).

File compatibility and document safety come before feature count. When a file is opened, it is scanned for capabilities. Editability and save policy are graded L0 to L3, and unknown OOXML parts are never silently deleted.

| Level | Meaning | Behaviour |
|---|---|---|
| L0 | Cannot be opened | Reports an error and writes nothing |
| L1 | Preview only | Read-only; complex or protected files keep their original parts |
| L2 | Editable, save as copy | The first save must be a copy, so originals with revisions, comments, charts or pivot tables are not overwritten |
| L3 | Verified safe round trip | Saving is allowed; the container is validated, written to a temporary file, replaced atomically, and the original is backed up |

Main capabilities:

- **Desktop shell:** multi-file tabs, recent files, a command palette (Cmd/Ctrl+K), light and dark themes, autosave recovery and a save prompt before closing.
- **Word:** a customised Word core is the default in 0.1.10. It covers DOCX parsing and paged rendering, styles, headers and footers, tables, images, find and replace, a ruler, tab stops, a table of contents, printing, PDF export and DOCX saving. It also supports [mail merge](docs/word-mail-merge.md) from Excel or CSV data.
- **Excel:** XLSX/CSV opening, a virtual-scroll grid, cell editing, merging, frozen panes, sorting, filtering, images, printing, PDF export and XLSX/CSV saving. The formula engine supports references, cross-sheet references, circular-reference detection and more than 60 functions.
- **PowerPoint:** master and layout inheritance, text editing, object moving, notes, adding, deleting and duplicating slides, thumbnails, fullscreen presentation, and PDF and image ZIP export.
- **Plugins:** declarative `.moext` plugins with integrity checks. See the [plugin architecture](docs/plugin-architecture.md).
- **Fonts:** system font enumeration with substitute fonts for missing ones.

Known limits in 0.1.10:

- PowerPoint charts, animations and media keep their original parts and are not edited.
- DOCX revisions, comments, content controls and embedded objects have no dedicated editing. Documents containing them must be saved as a copy.
- XLSX charts, pivot tables, conditional formats and external links are preserved but not rendered or refreshed. CSV does not store formatting, images or multiple sheets.
- Formulas do not cover VBA, dynamic arrays or Power Query.
- Legacy DOC layout may differ from Microsoft Word.
- Print titles for worksheets are not yet written back to `_xlnm.Print_Titles`.
- Printing and PDF export use browser/WebView rendering (html2canvas and jsPDF).
- macOS builds use ad-hoc signing, with no Developer ID signing or notarisation. Windows signing and auto-update are not done.
- Native macOS blur uses a private API and is unsuitable for Mac App Store distribution.
- Tauri currently uses `csp: null`, which must be tightened before a production release.

## Installation

Requirements:

- Node.js 20 or later
- pnpm 9 or later
- Rust 1.80 or later
- macOS: Xcode Command Line Tools; Windows: MSVC Build Tools; Linux: WebKitGTK and GTK dependencies

Install dependencies and start the web development mode:

```bash
pnpm install
pnpm dev            # http://127.0.0.1:1420
```

Web mode uses the browser file picker, download-based saving and IndexedDB autosave recovery.

For the desktop app:

```bash
pnpm tauri:dev
pnpm tauri:build
```

Manually triggered GitHub Actions workflows for macOS and Windows prepare a tag and a draft release, then upload installers and a SHA256 checksum list. macOS gets a Universal package and an arm64 package; Windows gets an x64 NSIS installer and a ZIP. Drafts are not published automatically. See the [release guide](docs/macos-release-workflow.md).

## Usage

Open a DOCX, XLSX, CSV or PPTX file by picking it, dragging it in, or choosing it from recent files. Desktop mode reads and writes files through `PlatformAdapter`, which calls Tauri commands. On macOS, set Mini Office as the default app in Finder under Get Info, Open with, Change All.

Run the checks:

```bash
pnpm typecheck      # TypeScript 严格类型检查
pnpm test           # Vitest：公式、XLSX 往返、真实 Office 样例
pnpm build          # Web 生产构建
cargo test --workspace
pnpm --filter @mini-office/desktop exec tauri build --debug --bundles app
```

Automated checks and the web build do not replace desktop installation tests, Microsoft Office read-back, physical printing or Windows and Linux testing. More detail is in the [testing notes](docs/testing.md).

The repository holds `apps/desktop` (the Tauri app), `packages` (TypeScript packages), `crates` (Rust crates), `tests` and `docs`. The documentation includes the [architecture](docs/architecture.md), [UI design](docs/ui-design.md) and [compatibility matrix](docs/compatibility-matrix.md).

## License

Licensed under Apache-2.0. See [L
