# Contributing to `itop`

Thanks for your interest in contributing to **`itop`**!

## Prerequisites

- macOS on Apple Silicon (`arm64`)
- [`iyi`](https://iyi.dev/) (`0.22.0+`)
- Optional VS Code extension: `ext install iyilang.iyi`

## Local Workflow

```sh
iyi fmt itop.iyi src/ tests/
iyi check itop.iyi
iyi vet itop.iyi
iyi test
iyi build --release -o bin/itop itop.iyi
```

Before opening a pull request, make sure:

- `iyi fmt --check itop.iyi src/ tests/` exits cleanly
- `iyi check itop.iyi` passes with 0 errors
- `iyi vet itop.iyi` reports 0 findings
- `iyi test` passes

## Architecture Boundaries

- **`src/sys/`** — Only place where `@[Unsafe]` bindings and OS API calls (`Mach`, `libproc`, `IOKit`, `sysctl`, `statfs`, `getifaddrs`) are allowed.
- **`src/core/`** — Pure, platform-independent snapshot models, ring-buffer compaction, sorting, filtering, event tracking, and process tree logic.
- **`src/ui/`** — Pure, safe, diff-based rounded-box and braille TUI rendering plus TrueColor themes.
- **`tests/`** — Deterministic unit tests using synthetic snapshots (no live hardware dependency).

Please avoid spawning external subprocesses (`ps`, `lsof`, `ioreg`, etc.) in hot paths and keep v1 features `sudo`-free.

## Good First Issues

- Add a Linux backend under `src/sys/linux.iyi`
- Add new color themes in `src/ui/themes.iyi`
- Add unit tests for edge cases in `tests/core_test.iyi`
- Add UTF-8 multi-byte keyboard decoding in `src/sys/darwin.iyi`
- Add collapsible process tree branches (`Tab`) in `src/core/history.iyi` & `src/ui/render.iyi`
