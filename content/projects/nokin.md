---
title: "Nokin"
summary: "A lightweight code editor for Linux built in Rust around a fast native editor widget, with an integrated terminal and LSP-backed code intelligence."
repo: "https://github.com/shoccho/nokin"
tags: ["Rust", "GTK", "editor"]
details: "Nokin keeps the fast, small feel of a native editor while adding the parts that are usually missing from one. It wraps a native editor widget with GTK and VTE, speaks LSP for completions, hover docs, go-to-definition, references, rename, diagnostics, and formatting, and falls back to a workspace symbol index for C when no language server is running."
highlights:
  - "LSP client wired to clangd and rust-analyzer"
  - "Integrated terminal panel sharing the workspace directory"
  - "Syntax highlighting across a wide language set, with Geany-compatible theme files"
  - "Tabbed editing with multi-select, auto-pairing, and brace-aware indentation"
  - "Per-project build and run commands with path placeholders"
weight: 4
---
