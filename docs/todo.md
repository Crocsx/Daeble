# TODO

The ordered work list. Start at the first unchecked box.

Milestone boundaries are a **proposal**. The owner confirms or changes them, then removes this line.

Rule for order: do the riskiest unknown first. If one step fails, it can change all the steps after it.

## Milestone 0: housekeeping

- [x] Generate the firmware template (`937c2d0`)
- [x] Write `README.md`, `AGENTS.md`, `docs/decisions.md`
- [ ] Define milestones 1 and 2 in this file (they are named in `decisions.md`, never defined)

## Milestone 1: pixels on the screen (decides decision 3)

Time box: one weekend of real attempts. If it fails, decision 3 applies (C++ for the device).

- [ ] Check which `esp-hal` version `axs15231b-esp-hal` needs. Is it compatible with `~1.2.2`?
- [ ] Find the QSPI pins (CS, CLK, D0–D3), reset and backlight in the board schematic. Use the schematic, not the crate README.
- [ ] Find out if the backlight is a GPIO or goes through the AXP2101 PMIC
- [ ] Find out if the driver needs a full framebuffer or can draw parts of the screen
- [ ] If it needs a full framebuffer, map PSRAM into the heap (307 KB does not fit in the 73 KB heap)
- [ ] Fill the screen with one solid color
- [ ] Draw text (embedded-graphics or similar)
- [ ] Write a decision entry: decision 3 is accepted (Rust stays) or rejected (C++)

## Milestone 2: clock on the screen (guess, owner to confirm)

- [ ] Connect to Wi-Fi (credentials not hardcoded in git)
- [ ] Get time over SNTP (decision 6)
- [ ] Show the time on screen and refresh it
- [ ] Handle the "no time yet" state before SNTP syncs
- [ ] Decide the boot order of RTC and SNTP (open question)
- [ ] Read and write the PCF85063 RTC

## Milestone 3: the device talks to something

- [ ] Decide the device's network role (open question). The plan is MQTT through a broker on the Pi.
- [ ] Set up Mosquitto on the Pi (or on the PC first, as a stand-in)
- [ ] Device subscribes to one topic and shows the payload on screen
- [ ] Handle reconnects (Wi-Fi drop, broker down)

## Milestone 4: PC and hub

- [ ] Decide the PC companion language (open question)
- [ ] Decide the message format and how it is shared between languages (open question)
- [ ] PC companion publishes one real piece of context
- [ ] Hub service: priority between sources
- [ ] Hub: SQLite for history and config

## Later / unordered

- [ ] Touch input (AXS15231B over I2C)
- [ ] Enforce `cargo fmt` and `cargo clippy` (hook or CI)
- [ ] Tests, when the owner asks for them
