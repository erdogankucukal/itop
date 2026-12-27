# CLAUDE.md

Guidance for Claude Code when working in `itop`.

## Project Overview

`itop` is a lightweight, `btop`-style terminal system monitor for **macOS** written in [**iyi**](https://iyi.dev/), inspired by [`sdogruyol/wtop`](https://github.com/sdogruyol/wtop), using `std/term` and a safe custom diff-based renderer (zero external dependencies).

Target platform: **macOS on Apple Silicon (`arm64`)**.
Current state: Working **v0.4** built with `iyi 0.22.0` (`bin/itop`, `459 KB` Mach-O arm64 binary, zero external dependencies, zero `sudo`). Uses `std/term` + a safe diff-based rounded-box & braille TrueColor renderer in `src/ui/render.iyi` with 6 themes in `src/ui/themes.iyi`.

## Core Design Principles

1. **Follow `iyi`'s one rule:** Keep module interfaces clean, minimal, and explicit. Modules compile against declarations, never dependency bodies.
2. **Isolate unsafe OS code:** All `@[Unsafe]` bindings and macOS API calls (`Mach`, `libproc`, `sysctl`, `getifaddrs`, `statfs`, `IOKit`) belong **only** under `src/sys/`.
3. **Pure snapshots in core & UI:** `src/core/` (ring-buffer history with compaction, peak detection, event tracking, filtering, sorting, process tree) and `src/ui/` (themes + diff-based renderer) must stay safe and testable without live OS state.
4. **No `sudo` & no hot-path subprocesses:** Never spawn `ps`, `lsof`, or `ioreg` during sampling.
5. **Exact box alignment:** All border lines must match terminal width using `visible_len` / `fit_cell`.

## Directory Layout

- `itop.iyi` — Entry point (`--once [WxH]`, `--port`, `--file`, interactive raw-mode TUI)
- `src/sys/darwin.iyi` — macOS data collectors (`@[Unsafe]` allowed here only)
- `src/core/snapshot.iyi` — Snapshot & metric structs + formatters
- `src/core/history.iyi` — 1-hour ring buffer with compaction, `START`/`EXIT` events, filter, sort, tree
- `src/core/demo.iyi` — Synthetic Apple Silicon data generator for `--demo` mode
- `src/ui/themes.iyi` — 6 `wtop`-inspired TrueColor themes
- `src/ui/render.iyi` — Safe diff-based rounded-box & braille renderer
- `tests/core_test.iyi` — Deterministic unit tests against synthetic snapshots

## Verification Commands

```sh
iyi fmt --check itop.iyi src/ tests/
iyi check itop.iyi
iyi vet itop.iyi
iyi test
iyi build --release -o bin/itop itop.iyi
```

## Conventions

- Keep changes small, modular, and easy to review.
- Keep documentation (`README.md`, `CLAUDE.md`, `AGENTS.md`) accurate whenever module layout or build commands change.
- Never fabricate benchmarks, binary sizes, or RAM numbers—only record measured values.
