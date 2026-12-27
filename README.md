# itop

[![CI](https://github.com/erdogankucukal/itop/actions/workflows/ci.yml/badge.svg)](https://github.com/erdogankucukal/itop/actions/workflows/ci.yml)

A fast, single-binary, `btop`/`wtop`-style terminal system monitor for **macOS (Apple Silicon)** written in [**iyi**](https://iyi.dev/).

Inspired by [`sdogruyol/wtop`](https://github.com/sdogruyol/wtop). Zero external packages, zero subprocesses, and **no `sudo` required**.

![itop screenshot](docs/screenshot.png)

## Demo

![itop demo — live, time travel, process tree, and themes](docs/demo.gif)

---

## Measured Footprint (Apple M3 Pro, 120x36 PTY, 60s run)

- **Binary size:** `459 KB` (`Mach-O 64-bit executable arm64`)
- **CPU usage:** `0.59%` avg (`0.0%`–`1.0%`)
- **Memory (RSS):** `13.7–15.8 MB` over a 60s interactive session (with historical snapshot compaction)
- **Open FDs:** `7` (steady, no leaks)
- **Errors / `stderr`:** `0 bytes`

---

## Features

- **`wtop`-style rounded-border multi-panel UI** with real UTF-8 braille (`U+2800`) graphs and smooth RGB load-gradient `■` meters
- **6 built-in themes (`T`):** `itop`, `nord`, `gruvbox`, `dracula`, `gray`, `light`
- **Apple Silicon CPU:** aggregate `%`, `usr`/`sys`/`idle`, **P-core vs. E-core breakdown**, and per-core mini-meters (`C0..Cn`) via `host_processor_info` and `hw.perflevel0/1.logicalcpu`
- **Apple Silicon GPU:** live `Device %`, `Renderer %`, `Tiler %`, and GPU memory via `IOKit` (`IOAccelerator`, zero `sudo`)
- **Battery & Power:** live charge `%`, charging/time remaining, and system power draw (`W`) via `IOKit` (`AppleSmartBattery`)
- **Memory:** active, wired, compressed, free breakdown + braille history graph via Mach `host_statistics64`
- **Disk:** root `/` capacity bar (`statfs`) + live read/write throughput via `IOKit` (`IOBlockStorageDriver`)
- **Network:** live `RX/TX` rates, 64-bit wrap-safe cumulative totals, and braille history graph via `getifaddrs`
- **Time Travel:** rolling 1-hour history (up to `3600` frames; older frames compact to top CPU/MEM/growth processes to keep RAM bounded). Jump to peak with `b`, scrub with `[`/`]` (`±5s`) and `{`/`}` (`±60s`), or freeze with `Space` — with a bright vertical cursor (`│`) on the CPU, MEM, and NET braille graphs
- **Developer Diagnostics:**
  - `:3000` (or `--port 3000`) — Find all processes holding a TCP port (`libproc`, no `lsof`)
  - `f` (or `--file .log`) — Find all processes with a matching open file (`libproc`, no `lsof`)
  - `d` — Sort by memory growth to spot leaks
  - `a` — View recently started and exited processes (`START`/`EXIT`)
  - `e` — Toggle hierarchical process tree (`ppid`)
  - `/` — Filter processes by name or PID
- **Process Controls:** select with `↑`/`↓` or `j`/`k` (`PgUp`/`PgDn`), pin and inspect with `Enter` (selection and details stay locked to the chosen **PID** even as live sorting reorders the list), and send `SIGTERM` (`x`) or `SIGSTOP` (`s`) with `[y/N]` confirmation, or `SIGCONT` (`r`)
- **Diff-based renderer:** writes only changed terminal rows each frame, with automatic clean redraw on terminal resize

---

## Keybindings

| Key | Action |
| --- | --- |
| `↑` / `↓`, `j` / `k`, `PgUp` / `PgDn` | Select process row |
| `Enter` | Toggle details pane for selected process |
| `x` / `s` / `r` | `SIGTERM` (confirm) / `SIGSTOP` (confirm) / `SIGCONT` |
| `e` | Toggle process tree (`ppid`) |
| `/` | Filter processes by name or PID |
| `c` / `m` / `d` | Sort by CPU / Memory / Memory Growth |
| `b` | Jump to busiest peak in history (toggle live) |
| `[` / `]` and `{` / `}` | Step backward/forward `5s` or `60s` in history |
| `Space` | Pause / resume live sampling |
| `a` | Toggle recent `START`/`EXIT` process events |
| `:` | Open multi-line TCP port owner lookup |
| `f` | Open multi-line open file lookup |
| `T` | Cycle themes (`itop`, `nord`, `gruvbox`, `dracula`, `gray`, `light`) |
| `Esc` | Close overlay / exit search or time travel |
| `q` | Quit |

---

## Build & Run

Requires [**iyi**](https://iyi.dev/) (`0.22.0+`) on macOS (`arm64`):

```sh
curl -fsSL https://raw.githubusercontent.com/iyilang/iyi/master/install.sh | sh
git clone https://github.com/erdogankucukal/itop.git
cd itop
iyi build --release -o bin/itop itop.iyi
```

Checks and tests:

```sh
iyi fmt --check itop.iyi src/ tests/
iyi check itop.iyi
iyi vet itop.iyi
iyi test
```

Usage:

```sh
./bin/itop
./bin/itop --demo
./bin/itop --demo --once 120x36
./bin/itop --once
./bin/itop --once 120x36
./bin/itop --port 3000
./bin/itop --file .log
```

---

## Architecture

```
itop/
├── iyi.mod           # iyi module manifest
├── itop.iyi          # Entry point & raw-mode TUI loop
├── src/
│   ├── sys/
│   │   └── darwin.iyi    # @[Unsafe] Mach, libproc, IOKit, sysctl, statfs, getifaddrs
│   ├── core/
│   │   ├── snapshot.iyi  # Pure snapshot & metric structs + formatters
│   │   ├── history.iyi   # 1-hour ring buffer, compaction, events, filter, sort, tree
│   │   └── demo.iyi      # Synthetic Apple Silicon data for --demo mode
│   └── ui/
│       ├── themes.iyi    # 6 wtop-inspired TrueColor themes
│       └── render.iyi    # Safe diff-based rounded-box & braille renderer
└── tests/
    └── core_test.iyi     # Deterministic unit tests (`iyi test`)
```

All `@[Unsafe]` bindings are isolated inside `src/sys/darwin.iyi`. `src/core/` and `src/ui/` are completely safe and operate only on plain snapshot structs.

---

## Contributing

Contributions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

## Acknowledgements

- [`sdogruyol/wtop`](https://github.com/sdogruyol/wtop) — Architecture, layout, braille rendering, and theme inspiration.
- [`iyi`](https://iyi.dev/) — Fast compiled programming language for humans and AI agents.

## License

MIT — see [LICENSE](LICENSE).
