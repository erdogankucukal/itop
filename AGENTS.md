# AGENTS.md

Instructions for AI coding agents collaborating on `itop`.

## Mission

Build `itop`: a single-binary, low-overhead, `btop`-style terminal system monitor for **macOS** written in [**iyi**](https://iyi.dev/), featuring:
- Live CPU, memory, disk, network, and process metrics (no `sudo` in v1)
- 1-hour rolling history and time-travel (`b` jumps to the busiest spike)
- Developer diagnostics (`:port` lookup, open file lookup, `d` memory-growth sort, `a` recent processes)
- Diff-based rounded-box and braille terminal rendering using `std/term` (zero external dependencies)

Reference inspiration: [`sdogruyol/wtop`](https://github.com/sdogruyol/wtop).

## Environment Notes

- Primary target: macOS (Apple Silicon `arm64`).
- Built and verified with `iyi 0.22.0` (`iyi fmt --check itop.iyi src/ tests/`, `iyi check itop.iyi`, `iyi vet itop.iyi`, `iyi test`, `iyi build --release -o bin/itop itop.iyi`).
- On Apple Silicon, `proc_taskallinfo`'s `pti_total_user` and `pti_total_system` are Mach absolute ticks, so always scale them using `mach_timebase_info`.
- `History.push` compacts older snapshots to keep 1-hour RAM bounded while preserving the full live snapshot.

## Architectural Boundaries

| Directory | Responsibility | `@[Unsafe]` Allowed? |
| --- | --- | --- |
| `src/sys/` | macOS/Darwin bindings (`sysctl`, Mach `host_statistics64`, `host_processor_info`, `libproc`, `getifaddrs`, `statfs`, `IOKit`) | Yes |
| `src/core/` | Snapshot types, 1-hour ring buffer, compaction, peak detection, sorting/filtering, tree, synthetic `--demo` data | No |
| `src/ui/` | TUI layout, themes, keybindings, diff-based frame rendering using `std/term` | No |
| `tests/` | Deterministic unit tests using synthetic snapshots | No |

## Rules for Agents

1. **Respect module boundaries:** Use `iyi mod context` (when `iyi` is installed) to read dependency declarations instead of pulling unnecessary implementation bodies into context.
2. **Keep `src/core/` testable:** Never call OS APIs, read `/proc`, or shell out from `src/core/` or `src/ui/`.
3. **Avoid shelling out in hot paths:** Use direct macOS APIs in `src/sys/` instead of spawning `ps`, `lsof`, or `top` every second.
4. **Stay `sudo`-free for v1:** Defer Apple Silicon power/thermal metrics requiring elevated privileges or undocumented APIs to v2.
5. **Be honest about verification:** Only report builds, tests, binary sizes, and RAM/CPU measurements that you actually ran and observed.
6. **Keep docs in sync:** Update `README.md` roadmap checkboxes and platform tables as milestones ship.

## Keybindings

- `↑` / `↓`, `j` / `k`, `PgUp` / `PgDn` — Move selection (pinned by PID)
- `Enter` — Toggle details pane for selected process
- `x` / `s` / `r` — `SIGTERM` (confirm) / `SIGSTOP` (confirm) / `SIGCONT` (blocked in time travel; self-kill refused)
- `b` / `[` `]` / `{` `}` — Jump to peak / step `±5s` / `±60s` in history
- `Space` — Pause / resume live sampling
- `:` / `f` — Multi-line TCP port / open file lookup
- `e` / `/` / `a` — Process tree / filter / recent `START`/`EXIT` events
- `c` / `m` / `d` — Sort by CPU / Memory / Growth
- `T` — Cycle themes (`itop`, `nord`, `gruvbox`, `dracula`, `gray`, `light`)
- `Esc` / `q` — Close overlay or exit / quit
