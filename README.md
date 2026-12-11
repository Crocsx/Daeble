# Daeble

A desk screen that shows context information from my PC. This is a learning project. The focus is device communication and system structure.

## Architecture (planned)

```
COMPUTER                     PI (hub)                        ESP32-S3 (board)
Sources (hooks, LoL API)     Mosquitto (MQTT broker, 1883)   Firmware (render state)
  -> Companion (relay)  <->    <-> Hub Service (priority) <->   -> Screen
                               <-> SQLite (history, config)
```

Status: only `firmware/` exists. The rest is not built yet.

## Repo layout

| Folder | What | Runs on |
|---|---|---|
| `firmware/` | Rust, no_std, esp-hal + Embassy | Waveshare ESP32-S3-Touch-LCD-3.5B |
| (later) | PC app, language not decided | Linux PC |
| (later) | Hub service | Raspberry Pi |
| `docs/` | Decisions and notes | - |

Folders are named by where the code runs, not by network role.

## Setup (CachyOS, fish)

1. rustup must be in `PATH`: `fish_add_path ~/.cargo/bin`, then `rustup default stable`.
2. mise must NOT manage Rust in this repo. See `AGENTS.md`, "Environment".
3. Install the ESP toolchain:
   ```fish
   cargo install espup --locked
   espup install --targets esp32s3
   cargo install esp-generate espflash --locked
   ```
4. `mise.toml` at the repo root loads `~/export-esp.sh` (Xtensa linker in `PATH`). Run `mise trust` once.
5. Check:
   ```fish
   cd firmware
   rustup show active-toolchain   # must say: esp
   cargo build
   ```

## Run on the board

```fish
cd firmware
cargo run    # build, flash and open the serial monitor (espflash)
```

The serial port needs the `uucp` group on Arch-based systems: `sudo usermod -aG uucp $USER`, then log out and in.

## References

- The Rust on ESP Book: https://docs.esp-rs.org/book/
- esp-hal: https://github.com/esp-rs/esp-hal
- Embassy: https://embassy.dev/book/
- Board wiki: https://docs.waveshare.com/ESP32-S3-Touch-LCD-3.5B
- Display driver candidate: https://gitlab.com/omegastareu/axs15231b-esp-hal
