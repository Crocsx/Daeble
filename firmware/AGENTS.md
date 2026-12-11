# firmware/AGENTS.md

Rust firmware for the desk screen. Nothing depends on it yet. Later it will subscribe to state from the hub (see `../README.md`).

The mentor rules in `../AGENTS.md` apply here.

## Hardware and stack

- Board: Waveshare ESP32-S3-Touch-LCD-3.5B (ESP32-S3R8, 8 MB octal PSRAM, 16 MB flash).
- Display: AXS15231B over QSPI. Touch: AXS15231B over I2C. RTC: PCF85063. PMIC: AXP2101.
- Stack: Rust no_std, esp-hal, Embassy, esp-radio (Wi-Fi), `log` + esp-println, esp-backtrace.
- Toolchain: `esp` (Xtensa). Target: `xtensa-esp32s3-none-elf`.
- Generated with: `esp-generate --headless -o esp32s3 -o unstable-hal -o alloc -o embassy -o wifi -o log -o esp-backtrace firmware`.

Crates in `Cargo.toml` that the list above does not name:

| Crate | Role |
|---|---|
| `esp-rtos` | Runs the Embassy executor (`#[esp_rtos::main]`, `esp_rtos::start`) and the scheduler esp-radio needs |
| `esp-alloc` | Heap (`heap_allocator!` in `src/bin/main.rs`) |
| `esp-bootloader-esp-idf` | App descriptor for the ESP-IDF bootloader (`esp_app_desc!()`) |
| `embassy-net`, `smoltcp` | TCP/IP stack. Declared, not used yet |
| `static_cell`, `critical-section` | Declared, not used yet |

Display driver candidate: `axs15231b-esp-hal` (https://gitlab.com/omegastareu/axs15231b-esp-hal). It is **not** a dependency yet. Fallback: decision 3 in `../docs/decisions.md`.

## Layout

| Path | What |
|---|---|
| `src/bin/main.rs` | Entry point: logger, clocks, heap, esp-rtos start, Wi-Fi controller, main loop |
| `src/lib.rs` | Empty `#![no_std]` library. Shared modules go here so `main.rs` stays thin (generator layout) |
| `build.rs` | Generated. Adds `linkall.x` and checks that the Xtensa linker is in `PATH` |
| `.cargo/config.toml` | Target, `build-std`, runner (`espflash flash --monitor --chip esp32s3`) |
| `.cargo/esp-config.toml` | Runtime config: `ESP_LOG="info"` |
| `rust-toolchain.toml` | Pins `channel = "esp"` |
| `.clippy.toml` | `stack-size-threshold = 1024` |

There is no module structure yet. Where drivers, network and render code go is the owner's decision. Ask; do not propose a full tree.

## Commands

Run from `firmware/`. `~/export-esp.sh` must be loaded (mise does this).

| What | Command |
|---|---|
| Build | `cargo build` |
| Release build | `cargo build --release` |
| Flash + serial monitor | `cargo run` |
| Lint | `cargo clippy` |
| Format | `cargo fmt` |
| Check the toolchain | `rustup show active-toolchain` (must say `esp`) |

Tests: none, and none until the owner asks. Lint and format are not enforced (no CI, no `rustfmt.toml`). The owner plans to add them later.

## Lints with teeth

- `#![deny(clippy::mem_forget)]` in `main.rs`: `mem::forget` on esp-hal types that hold DMA buffers is unsafe.
- `#![deny(clippy::large_stack_frames)]` with a threshold of 1024 bytes (`.clippy.toml`). `main` is exempt through `#[allow]`.

## Gotchas

- **Build uses `stable`, not `esp`.** `RUSTUP_TOOLCHAIN` is set (usually by mise managing rust). Unset it. See decision 5.
- **`build.rs` panics with "Xtensa linker ... was not found".** `~/export-esp.sh` is not sourced. Run `mise trust` at the repo root, or `source ~/export-esp.sh`.
- **`cargo run` cannot open the port.** The user is not in the `uucp` group.
- **`esp-hal` `unstable` feature is on.** APIs behind it can change between minor versions. `esp-hal` is pinned with `~1.2.2`.
- **`esp-radio` is `1.0.0-beta.1`.** Expect API changes when you upgrade.
- **Heap is 73744 bytes in reclaimed RAM** (generator default). The 8 MB PSRAM is not mapped into the heap yet. A full RGB565 framebuffer will not fit in this heap. At 320×480 (resolution from memory, not from a repo file: check the board wiki) it is 307 200 bytes.
- **`opt-level = "s"` in the dev profile** is a generator default. Unoptimized builds are too slow and too big for the device.
- **Wi-Fi init uses `.expect()`**, so a failed init panics. esp-backtrace prints the panic over serial.
