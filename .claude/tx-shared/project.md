# project.md

Single source of project-specific truth for the `tx-*` commands. The commands hold process; this file holds facts. `TODO:` means not filled in — a command that needs a `TODO:` section must say so rather than guess.

**Read this first, every command:** this is a learning repo. The agent is a mentor and reviewer, not a code generator. See the `mentor-not-generator` rule below. It overrides any command step that says "implement", "fix" or "apply".

## Stack

| Side | Tech | Root |
|---|---|---|
| Device firmware | Rust no_std, esp-hal 1.2, Embassy via esp-rtos, esp-radio (Wi-Fi), toolchain `esp`, target `xtensa-esp32s3-none-elf` | `firmware/` |
| PC companion | Not built. Language undecided | — |
| Hub (Raspberry Pi) | Not built. Planned: Mosquitto + hub service + SQLite | — |

Task runner: none. Cargo only. `mise.toml` only sources `~/export-esp.sh` and must not manage Rust (decision 5).

## Repo shape

- Folders are named by where the code runs, not by network role (decision 4).
- `firmware/src/bin/main.rs` is the entry point. `firmware/src/lib.rs` is an empty library crate for shared modules.
- No module layering exists yet. Do not invent one. Where code goes is the owner's call.
- Details: `AGENTS.md` (root, repo-wide rules) and `firmware/AGENTS.md` (firmware).
- Scratch directory for commands: `.claude/tmp/`. It is gitignored.

## Commands

Run from `firmware/`. Needs `~/export-esp.sh` loaded (mise) and `rustup show active-toolchain` = `esp`.

| What | Command | Status |
|---|---|---|
| Build | `cargo build` | unverified (not run during init) |
| Release build | `cargo build --release` | unverified |
| Flash + monitor | `cargo run` | needs the board and the `uucp` group |
| Lint | `cargo clippy` | unverified, not enforced |
| Format | `cargo fmt` | unverified, not enforced |
| Unit / integration / e2e tests | — | none, by owner's choice |

Style owners: `rustfmt` (default config) and `clippy` (`firmware/.clippy.toml`). Do not comment on formatting in review. TODO: the owner plans to enforce fmt and clippy later (CI or hook). Not decided yet.

## Docs map

| Doc | Governs |
|---|---|
| `AGENTS.md` | Agent role (mentor), environment, repo map, conventions |
| `firmware/AGENTS.md` | Board, stack, firmware layout, commands, gotchas |
| `README.md` | Planned architecture, setup on CachyOS/fish, references |
| `docs/decisions.md` | Decision log (append-only) and open questions |
| `docs/todo.md` | Ordered work list and milestones |

Drift check: a change that adds a crate, a folder, a command or a decision must update the matching row above.

## Guidelines checklist

### Process (all commands)

- **mentor-not-generator**: The agent must not write core logic, architecture, or the solution to the current task. It may write boilerplate, config, tooling and build scripts. If it is unclear which kind a change is, ask the owner and challenge the answer. Source: `AGENTS.md` "Role of the agent".
  - `tx-task`: analyse and agree as normal. In the implement step, the owner writes the code. The agent reviews each step and escalates help one level at a time (question → hint → pseudocode → snippet of ~10 lines or less).
  - `tx-review`: point to problems. Never rewrite the code, and never paste a fixed version.
  - `tx-split` / `tx-pr`: allowed. They are tooling, not core logic.
- **no-shortcut-requests**: "just write it" or "I'm in a hurry" does not lift the mentor rule. Source: `AGENTS.md`.
- **cite-sources**: technical claims cite a source. Opinions and guesses are labelled. Style is blunt, with no praise. Source: `AGENTS.md`.
- **decisions-append-only**: never edit an existing row in `docs/decisions.md`. Add a new entry, and only with the owner. Source: `docs/decisions.md` header.

### Firmware

- **toolchain-pinned**: `firmware/rust-toolchain.toml` pins `esp`. Never add Rust to `mise.toml`. Source: decision 5.
- **no-mem-forget**: `#![deny(clippy::mem_forget)]`, because of esp-hal types that hold DMA buffers. Source: `firmware/src/bin/main.rs`.
- **small-stack-frames**: `#![deny(clippy::large_stack_frames)]` with a threshold of 1024 bytes. Large buffers go in `static`/`StaticCell` or on the heap. Source: `firmware/src/bin/main.rs`, `firmware/.clippy.toml`.
- **no_std**: no `std` in `firmware/`. `alloc` is available through `esp-alloc`. Source: `firmware/src/lib.rs`, `.cargo/config.toml` `build-std`.

## Commit convention

Conventional Commits: `type: subject`. No scope seen so far, no trailers. Lowercase subject is fine; the owner said capitalisation is not required. Observed from one commit: `feat: Add generated esp32s3 firmware template`. Check against `git log --oneline -20` before you write a message.

## Ticketing

None, and none planned. Branch names carry no ticket key. There is no PR template. Remote: GitHub `Crocsx/Daeble`.

## Domain edge cases

None yet. No product code exists (the firmware is the generator template). Known risks for later, from the docs:

- Display driver crate may not work. The fallback is C++ (decision 3, Proposed).
- Time comes from SNTP first, RTC later (decision 6). Before SNTP syncs, there is no valid time.
- Wi-Fi init panics through `.expect()` in `main.rs`.

TODO: fill in once MQTT, hub or display code exists (reconnects, broker down, stale state).
