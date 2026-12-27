# CLAUDE.md

Guidance for Claude Code when working in `itop`.

## Project Overview

`itop` is a lightweight, `btop`-style terminal system monitor for **macOS** written in [**iyi**](https://iyi.dev/), inspired by [`sdogruyol/wtop`](https://github.com/sdogruyol/wtop) and using [`canermastan/itui`](https://github.com/canermastan/itui) for the terminal UI.

Target platform: **macOS on Apple Silicon (`arm64`)**.
Current state: Working **v0.1** built with `iyi 0.22.0` (`bin/itop`, ~300 KB Mach-O arm64 binary, zero external dependencies). Uses `std/term` + a custom diff-based TrueColor ANSI renderer in `src/ui/render.iyi` (note: `canermastan/itui` currently reports module identity mismatch `github.com/canermastan/iyi-tui` under `iyi get`).

## Core Design Principles

1. **Follow `iyi`'s one rule:** Keep module interfaces clean, minimal, and explicit. Modules compile against declarations, never dependency bodies.
2. **Isolate unsafe OS code:** All `@[Unsafe]` bindings and macOS API calls (`Mach`, `libproc`, `sysctl`, `getifaddrs`, `statfs`, `IOKit`, `IOReport`) belong **only** under `src/sys/`.
3. **Pure snapshots in core & UI:** `src/core/` (ring-buffer history, peak detection, diffing, leak/growth sorting, port/file filtering) and `src/ui/` (rendering via `itui`) must work strictly on plain snapshot structs so they are testable without live OS state.
4. **No `sudo` for v1:** Do not introduce privileged helpers, kernel extensions, or commands requiring root.
5. **Diff-based rendering:** Only write changed terminal cells per frame to keep CPU overhead negligible at a 1-second refresh interval.

## Directory Layout

- `src/sys/` — macOS data collectors (`@[Unsafe]` allowed here only)
- `src/core/` — Platform-independent snapshots, 1-hour history ring buffer, search & sorting
- `src/ui/` — `itui` layout and diff-based terminal renderer
- `tests/` — Unit tests against synthetic snapshots

## Working With `iyi`

Once `iyi` is installed:
- Prefer `iyi mod context` to inspect module surfaces before reading full implementation bodies.
- Build and verify with `iyi build` / `iyi build --release` and `iyi run`.
- Do not add speculative `.toml`/`.yml` project configs unless generated or documented by `iyi init`.

## Conventions

- Keep changes small, modular, and easy to review.
- Keep documentation (`README.md`, `CLAUDE.md`, `AGENTS.md`) accurate whenever module layout or build commands change.
- Never fabricate benchmarks, binary sizes, or RAM numbers—only record measured values.
