# Decisions

One entry per decision. The owner writes the reason. If a decision changes, add a new entry. Do not edit the old one.

| # | Date | Decision | Reason | Status |
|---|---|---|---|---|
| 1 | 2026-11-14 | Device language: Rust | Rust for fun. A driver for the AXS15231B exists in Rust (and in C, not in C#). | Accepted |
| 2 | 2026-11-14 | Firmware stack: no_std, esp-hal, Embassy | The only Rust AXS15231B driver is built on esp-hal. | Accepted |
| 3 | 2026-11-14 | Fallback: if the display crate fails after one weekend of real attempts, use C++ for the device | A dead screen blocks the whole project. | Proposed |
| 4 | 2026-11-14 | Folder names by where the code runs (`firmware/`) | Network roles can change. | Accepted |
| 5 | 2026-11-14 | mise does not manage Rust | mise sets `RUSTUP_TOOLCHAIN`, which overrides `rust-toolchain.toml`. | Accepted |
| 6 | 2026-11-14 | Time: SNTP first. RTC later. | Simplest path for milestone 1. | Accepted |

## Open questions

- PC app language: C#, TypeScript or Rust.
- How device and PC/hub share message formats if the languages differ.
- Device role on the network. The architecture drawing uses MQTT through a broker on the Pi.
- Boot order of RTC and SNTP (milestone 2).
