---
title: "ClaudeMux"
summary: "A Rust library, CLI, and desktop indicator set for multiplexing Claude Code accounts without logging in again on every switch."
repo: "https://github.com/shoccho/ClaudeMux"
tags: ["Rust", "CLI", "developer tools"]
details: "ClaudeMux registers accounts that are already logged in, switches the active one by restoring its credentials and OAuth config, and reports best-effort usage for the 5-hour and weekly limits. The core crate is deliberately GUI-agnostic, with a CLI, a GNOME Shell top-bar indicator, and a StatusNotifier tray indicator built on top of it."
highlights:
  - "GUI-agnostic core crate with CLI and two desktop front ends"
  - "Secrets in the OS credential store by default, file fallback only behind an explicit opt-in"
  - "Detects running sessions and refuses to switch without an explicit confirmation flag"
  - "JSON output for scripting"
weight: 3
---
