# Handoff notes

Working notes for picking up development, on any machine or in a new Claude Code session. `README.md` covers the hardware, pins, protocol and build; this file covers where things stand and why. Update it when an item is settled.

Last updated: 2026-11-13.

## Status

- **Builds:** all five presets (`nucleo`, `nucleo-debug`, `nucleo-vcp`, `custom`, `custom-debug`) build with zero warnings. Release builds use ~90 KB flash, debug builds ~275 KB flash and ~32 KB RAM.
- **Debugging works on the Nucleo** (`Debug: nucleo-debug` in VS Code): the debug build reaches `main()`, stops at breakpoints and runs without faults, and USB enumerates.
- **FS-DB01 driver** (`drivers/fsdb01/`) generates the signal with TIM1 PWM (rewritten 2026-11-13) and is **verified on the scope** on the Nucleo's PA10 (`nucleo-debug`, 2026-11-13): clean, stable pulses. The old `k_timer`/GPIO version's pulse widths varied by ±0.3 ms (see Decisions). **Works with a real FS-DB01 module** (2026-11-13). The jittery GPIO version also made the module react noticeably late to RC changes; with clean timing that delay is gone, so the module probably discards frames with out-of-tolerance pulses.
- **`main()`** checks devices, starts the CRSF receiver and the control thread, and blinks `led0`. **FS-DB01 output is enabled at boot** with the failsafe frame.
- **Mapping and control thread** (`src/mapping.cpp`, `src/control.cpp`) are done, with hardcoded rules. **Not tested with a receiver yet.** `map_channels()` passed a host-side test of every rule in the table, and of rules with an invalid channel; that test isn't in the repo either.
- **Shell** (`src/shell_*.cpp`): `leds` drives the driver by hand, `voltage` reads the two voltage sense inputs, `dfu` reboots into the USB DFU bootloader; see README.
  - Release builds (`prj.conf`) turn off `kernel`, `device`, `devmem`, `date`, `retval` and the VT100 commands (`clear`); prompt `> `.
  - Debug builds (`debug.conf`) turn `kernel`, `device`, `devmem` and VT100 back on; prompt `DBG > `.
- **Logging** goes through the shell's log backend (`CONFIG_SHELL_LOG_BACKEND`, no UART log backend), so it always appears where the shell is: CDC ACM, or USART2 in `nucleo-vcp`. `printk()` goes into the log too.
- **DFU flashing works on hardware**, apart from the `EMPTY` gotcha (see below). The MPU fix in the `dfu` jump is in place, but the full `dfu` → `dfu-util` flow hasn't been re-run since.
- **CRSF parser** (`src/crsf*.cpp`) is done and **receives frames from a real ELRS receiver** on the Nucleo (2026-11-08, after enabling the USART RX FIFO). `main()` starts it. `crsf status` and `crsf channels` show what it gets. The parser logic passed a host-side test: the CRC-8/DVB-S2 check value, a channel pack/unpack round trip, resync after garbage and bad lengths, CRC errors, timeouts across timer wraparound, and link statistics. That test isn't in the repo.

## Decisions and why

### FS-DB01 driver

- **Lives in the app, not a Zephyr module** (`drivers/`, binding in `dts/bindings/`, top-level `Kconfig` sources `drivers/Kconfig`). It's only used by this app.
  - Sources are added with `target_sources(app …)`. `zephyr_library()` does **not** work from an app: Zephyr warns and leaves the library out of the link, which shows up as `undefined reference to __device_dts_ord_N`.
- **API:** `fsdb01_set_frame()` (atomic, callable from anywhere, latched at the next frame start), `fsdb01_get_frame()`, `fsdb01_enable()`/`fsdb01_disable()` (mutex, not ISR-safe), `fsdb01_is_enabled()`.
  - No queue or dedicated thread for the driver: only the latest frame matters, so an atomic value is enough.
- **Bit timing: TIM1 in PWM mode** (decided 2026-11-13). Counts in µs, period 3 ms = one bit cell, compare value 1000/2000 µs for a 0/1 and 0 for the gap cell. Compare preload is on, so each value takes effect exactly at the next update event; the update ISR loads the value for the *following* cell and has a full 3 ms of slack. The frame is latched when bit 0 is loaded (at the start of the gap).
  - Both output pins are TIM1 channels (AF2): PA8 = CH1 on the custom board, PA10 = CH3 on the Nucleo. The binding takes `timer`, `channel` and `pinctrl-0`; `timers1` is `okay` but its `pwm`/`counter` children stay disabled, as the driver programs TIM1 directly with the LL API (Zephyr's PWM API has no per-period callback).
  - **Why not software timing:** the first version toggled a GPIO from a `k_timer` with absolute deadlines. The deadlines were correct, but on a `nucleo-debug` build with no USB attached the pulse widths still varied between 0.7 and 1.1 ms. On the Cortex-M0+ SysTick has the same priority as device IRQs (only 4 levels) and `irq_lock`/spinlocks mask everything (no BASEPRI), so any ISR or locked section delays an edge.
  - Disabled = output forced inactive (`OCxM` forced inactive), counter stopped.
  - TIM1 keeps running when the core is halted in the debugger, repeating the last preloaded cell.
- **`invert` DT property** inverts every level (frames, gap, disabled state, level at boot) for an inverting level shifter, via the channel's output polarity (`CCxP`).

### Custom board vs. schematic

- **Custom board DTS matches schematic rev. 1** (checked pin by pin through Konnect on 2026-11-07): PB7 CRSF RX, PA8 FS-DB01 out, PB0 blue LED (`led0`), PB1 red-orange LED (`led1`), PA0 Vin sense, PA1 VBUS sense, PA11/PA12 USB, PA13/PA14 SWD.
  - The LEDs are wired anode to 3V3, cathode to the GPIO, so they're `GPIO_ACTIVE_LOW`.
  - PB6 (USART1 TX) isn't connected on the board, so the custom board can't send CRSF telemetry. The DTS still muxes it as TX; that's harmless.

### CRSF input

- **Parsing happens in the UART RX ISR** (`CONFIG_UART_INTERRUPT_DRIVEN`), with no ring buffer or thread. Only the latest values matter, as with the FS-DB01 frame. Each byte costs a table CRC lookup, and decoding a whole frame takes a few µs.
  - The latest `crsf::Status` (channels, link statistics, the `k_uptime_ticks()` of each, counters) sits behind a spinlock. `crsf::get_status()` returns a copy and can be called from any context. Failsafe can be built on the timestamps.
  - Nothing notifies a consumer when a frame arrives. When the control thread exists, it can poll, or a semaphore or `k_event` can be added.
- **Split in two:** `crsf_parser.{h,cpp}` is pure C++ (bytes in, CRC-checked frames out, decoders), so it can be tested on the host. `crsf.{h,cpp}` is the Zephyr UART part.
- **Resync:** the parser waits for `0xC8`, rejects lengths outside 2–62, and drops a partial frame if it takes longer than 1750 µs from its sync byte (Betaflight's `CRSF_TIME_NEEDED_PER_FRAME_US`), timed with `k_cycle_get_32()`. Only `0xC8` is accepted as a sync byte.
- **UART errors:** `uart_err_check()` is called before reading, because the STM32 driver's `uart_fifo_read()` clears the overrun flag without reporting it.
- **USART RX FIFO enabled** (`fifo-enable` on `usart1`, both boards). Without it, the first test with a receiver (2026-11-08, `nucleo-debug`) showed ~150 UART errors/s and no valid frames: bytes were dropped (a captured frame started `C8 16` with the length byte missing). With one byte buffered, any ISR latency over ~24 µs overruns. The `-O0` debug build (and probably other interrupts, e.g. USB) exceeded that. With the FIFO, the same setup gets ~244 RC frames/s (ELRS 250 Hz) and ~10 link statistics frames/s, with no UART, CRC or length errors. The 8-byte FIFO gives ~190 µs.

### Mapping and failsafe (decided 2026-11-07)

- **Rules:** CRSF channel (1–16), inclusive min/max in **µs** (converted with `crsf::channel_to_us()`), the FS-DB01 bits, and a behaviour (added 2026-11-14): **temporary** (bits on while the channel is in the interval) or **toggle** (bits toggle when the channel enters the interval; it must leave to re-arm). An output is on if a temporary rule matches or it's toggled on. The toggled state is per output, not per rule, so two rules can toggle the same output. It survives link loss, is evaluated in manual mode too, and starts armed: a channel already inside a toggle interval on the first RC frame toggles the output on. No default rule uses toggle yet, and it's untested on hardware. The first table is in README; it's hardcoded until the rules are configurable from the CLI and stored in flash.
- **Failsafe:** send `FSDB01_NO_SIGNAL_FAST` (bit 6 only, not 6+7) from boot until RC frames arrive, and again when none have arrived for 500 ms. The output is enabled at boot, unlike before.
  - Link loss is detected only from the RC frame timeout. Link statistics (e.g. LQ 0) aren't used.
- **Control thread** (`control`, priority 5) polls `crsf::get_status()` every 10 ms instead of being woken per frame. The FS-DB01 latches a new frame only every 30 ms, so that's enough.
- **Manual mode:** `leds on/off/toggle` set manual mode, so the control thread stops setting frames. Otherwise their changes would be overwritten within 10 ms. `leds auto` switches back. Manual mode isn't persisted.

### Voltage sensing

- **PA0/PA1 (ADC1 IN0/IN1) on both boards**, behind 100k/33k dividers. Described in devicetree as `voltage-divider` nodes (aliases `vsense0`, `vsense1`) and read through Zephyr's voltage-divider sensor driver, so the divider ratio lives in DT rather than in code. Needs `CONFIG_ADC` and `CONFIG_SENSOR`.
- With `CONFIG_SENSOR` on, the stock Nucleo board's `die_temp` and `vref` sensors (ADC1 channels 12/13) are built in too. Harmless; disable them in the overlay if the space matters.
- Accuracy depends on VDDA being 3.3 V. If that's not good enough, measure VREFINT and correct for it. **Not verified on hardware yet.**

### Build presets and modes

- **Presets combine a board with a mode:** hidden `nucleo-board`/`custom-board` presets set `BOARD`, hidden `debug`/`release` presets set `APP_BUILD_MODE`. `CMakeLists.txt` appends `debug.conf`/`release.conf` to `EXTRA_CONF_FILE` before `find_package(Zephyr)`, so every board gets them. A preset's own `EXTRA_CONF_FILE` is merged after the mode file.
  - A preset-only approach doesn't work: with multiple inheritance, only one preset's `EXTRA_CONF_FILE` survives. `FILE_SUFFIX` doesn't fit either: `prj_debug.conf` replaces `prj.conf` instead of adding to it.
- **`nucleo-vcp`** is a debug build with console/shell on the ST-LINK virtual COM port (USART2, 115200) via `boards/nucleo_vcp_console.overlay`. Avoids wiring a USB connector to PA11/PA12. Production stays CDC-ACM-only.
- **Debug builds use `-O0`, not `-Og`.** The Cortex-M0+ has 4 hardware breakpoints, and at `-Og` single source lines resolved to 2–6 addresses each, so Cortex-Debug failed with `Can not find free FPB Comparator` and stayed in `reset.S`. At `-O0` every line is one address. Stepping (`next`/`finish`) also uses a breakpoint briefly, so keep to about 3 breakpoints.
- **Debug builds need bigger stacks.** At `-O0`, default stacks overflowed (HardFault at `0xaaaaaaaa`, then `arch_system_halt`). `debug.conf` therefore sets `CONFIG_HW_STACK_PROTECTION` (MPU stack guard) and raises `UDC_STM32_STACK_SIZE` to 1024, `MAIN_STACK_SIZE` to 2048, `USBD_THREAD_STACK_SIZE` to 2048 and `SHELL_STACK_SIZE` to 3072. Release builds keep the defaults.
  - Peak use measured on the Nucleo by scanning the `0xaa` stack fill (boot, USB enumeration, idle): `usbd` 1348/2048, `shell_uart` 1740/3072, `main` 1156/2048, `sysworkq` 748/1024, `usb@40005c00` (UDC) 700/1024, `logging` 716/4096, `idle` 128/256. Re-measure (`kernel thread stacks` in debug builds) when adding threads or heavier code. A stop in `arch_system_halt()` most likely means a stack overflow.
- **Launch configs** (`Debug: nucleo-debug`, `Debug: nucleo-vcp`, `Debug: custom-debug`, `Attach: custom-debug`) use the debug builds.

### Flashing

- **OpenOCD on both boards.** The stock Nucleo board defaults to the STM32CubeProgrammer runner, which isn't in the container (ST's download is login-gated, so the Dockerfile can't fetch it). `nucleo-board` sets `BOARD_FLASH_RUNNER=openocd`. Adding CubeProgrammer to the image is deferred; it would need the Linux zip placed in `.devcontainer/` by hand.
- **Firmware update via the `dfu` shell command**, not the BOOT0 pin. Option bytes stay at their factory defaults (`nBOOT_SEL=1`), so PA14-BOOT0 is ignored.
  - `dfu` sets a `.noinit` marker and reboots. A `PRE_KERNEL_1` priority-0 `SYS_INIT` (before the clock driver at priority 1) then disables the MPU and jumps to the system bootloader at `0x1FFF0000`.
  - The MPU must be disabled: Zephyr enables it in `arch_kernel_init()`, before `PRE_KERNEL_1`, and its regions make flash read-only, so the bootloader erased fine and then hung on its first write.
  - The bootloader enumerates as `0483:df11` with three alt settings, all reported as `@Internal Flash /0x08000000/256*02Kg`. Use alt 0, and `-d 0483:df11` so other DFU devices (e.g. the laptop webcam) aren't picked.
  - **Gotcha:** the bootloader leaves `FLASH_ACR.EMPTY` (bit 16) set after the download, so the chip boots into the bootloader again until a real power-on reset (`:leave`, NRST and system resets don't clear it). On the Nucleo, the ST-LINK USB keeps the MCU powered, so unplug that too. Clearing the bit over SWD (`mmw 0x40022000 0 0x00010000`) and resetting also works.
  - Power-cycling from DFU mode without a download starts the existing firmware; only an erase sets `EMPTY`.

## Open items

- **FS-DB01 output pin on the Nucleo:** PA10 is still a placeholder. The custom board uses PA8 (final, per the schematic). A replacement must also be a TIM1 channel (or change `timer`).
- **Configurable mapping:** rules are hardcoded in `src/mapping.cpp`. Next: edit them from the shell and store them in flash (e.g. Zephyr settings on NVS/ZMS, which needs a storage partition in both boards' DTS).
- **Control thread stack:** 1024 bytes, not measured yet. Check it with `kernel thread stacks` in a debug build with a receiver connected.
- **CRSF on hardware:** test with a real ELRS receiver: frames arrive, no CRC or UART errors, and channel values match the radio.
- **Hardware verification:** CRSF input (above) and the full `dfu` → `dfu-util` flow with the MPU fix.
- **`release.conf`** is empty. Release-only Kconfig currently lives in `prj.conf` and is undone in `debug.conf`.
- **USB VID/PID** is still Zephyr's test ID.
- **PCB:** schematic rev. 1 is done (`pcb/2026-020-crft-to-fsdb01/`, built from `pcb/INSTRUCTIONS.md`, see `pcb/PLAN.md`). Layout started 2026-11-07: placed and routed, with GND pours on both layers. Silkscreen cleanup and a final review are still to do.
  - 2 layers, all parts on top. Narrow strip, 50 × 16 mm, 1 mm corner radius (origin at 100,100 in KiCad).
  - J1 (CRSF in) on the left short edge, J2 (FS-DB01 out) on the right one. The right-angle pins point straight out, with the pin row 1.8 mm from the edge.
  - J4 (SWD, PicoBlade) faces out of the top edge above the power section (D1, U2, C1, C3, C4, C9, R1). U1 is in the middle with C6–C8/C10 in a column on its left and C2/C5/R2 below it. J3 (USB-C) faces out of the bottom edge right of U1, with U3, R3–R6 above it. The LEDs (D2/D3, R7/R8) are next to J2.
  - **Routing** (2026-11-07): autorouted with Freerouting 2.3.0 (needs Java 25), all at 0.2 mm track / 0.2 mm clearance, with 0.6/0.3 mm vias. VIN carries < 0.5 A, so no power netclass. 242 tracks, 75 vias. GND isn't routed: each SMD GND pad gets a short fanout track and via, with GND pours on F.Cu and B.Cu plus stitching vias.
    - Konnect's Specctra export refuses this board (it only takes circle/rect pads, and the 0603 pads are roundrect). The workaround: export the DSN with `pcbnew.ExportSpecctraDSN` from a copy of the saved board, add the GND fanouts and a B.Cu plane first, run Freerouting headless, then validate the result on a copy with `kicad-cli pcb drc`. The final session file was imported in KiCad with File → Import → Specctra Session.
    - Freerouting necks tracks down to 0.15/0.12 mm near pads even with `--router.automatic_neckdown=false`. They were widened to 0.2 mm afterwards, and one fanout via was moved to keep 0.2 mm clearance.
    - Live DRC: 0 unconnected items. 8 errors, all on J3: the 4 accepted hole-clearance errors (see below), and 4 starved thermals on its GND pads A1/B12/A12/B1. Those pads are also tied to the shield tabs by tracks, so the starved thermals are cosmetic. A solid pad connection on J3 would clear them.
  - **Elecrow rules** (2026-12-07): `2026-020-crft-to-fsdb01.kicad_dru` holds the limits for Elecrow's regular 2-layer service, taken from their spec PDF and the Eagle `.dru` files in `Documentation/`. To meet them, all copper was moved to at least 0.7 mm from the board edge, and the reference designators got 0.15 mm lines. This was done with the `pcbnew` API on a copy, because Konnect can't move vias or edit silkscreen text. DRC: only the same 8 J3 errors as above.
  - **J3 shield slots** (2026-12-07): widened from 0.6 to 0.8 mm (Elecrow's minimum), with the pads widened from 1.0 to 1.2 mm to keep a 0.2 mm ring. Slot lengths are unchanged. The pegs still locate the part, and the board is hand-soldered, so the extra play is fine. J3 now differs from its library footprint on purpose: **don't run "Update Footprints from Library" on it**, that would bring back the 0.6 mm slots.
  - Open, ask Elecrow before ordering: is 0.19 mm from J3's pegs to copper OK? U1 and J3 also have 0.2 mm pad gaps, below their 0.25 mm solder mask dam, so the mask between those pads may be left out.
  - Open: J3's library footprint fails the board's 0.25 mm hole clearance between its own NPTH pegs and GND pads (0.19 mm). This needs a rule exception or a lower hole clearance; moving the part can't fix it. DRC also reports J3 as differing from its library copy.

## Environment notes

- The `devcontainer` CLI on the original host is at `~/.devcontainers/bin/devcontainer`, which isn't on the PATH of non-interactive shells.
- Without the CLI, `docker exec` into the running container also works (workspace at `/workspaces/2026-020-crsf-to-fsdb01`).
- The STM32G0 reference manual (RM0444) is in `Documentation/`.
