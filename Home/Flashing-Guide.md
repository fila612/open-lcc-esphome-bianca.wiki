# Flashing Guide — ESPHome for the Lelit Bianca Open-LCC Build

This page covers how to flash the ESP32-S3 side (ESPHome) of the Open-LCC Lelit Bianca conversion: hardware layout, repo structure, the local component patches that must survive any re-vendoring, and situational procedures for flashing a board. It is written for `open-lcc-esphome-bianca` (fork of `variegated-coffee/open-lcc-esphome-bianca`).

> This page describes the OLED-variant build (not TFT). See "Hardware" below.

## Hardware

- Open-LCC conversion of a Lelit Bianca: **Main Board R2C** + **Debug Board R2A**, dual-MCU. The RP2040 drives the machine through the built-in Gicar 9600046 controller; the ESP32-S3 handles WiFi / Home Assistant / display.
- OLED variant: the ST7789V TFT driver (`esphome-st7789v-fast`) is commented out, and display-page switching (on_press/on_release) is removed — the OLED renders a single lambda with no pages.
- **USB ports:** the Main Board has no USB connector of its own. Both flashing paths go through the **Debug Board (R2A)**, which carries two separate USB ports:
  1. Wired to the **ESP32-S3** — used for ESPHome flashing, serial logs, and WiFi/HA duties. This is the port this whole page is about.
  2. Wired to the **RP2040**'s native USB — only enumerates once the RP2040 is rebooted into its ROM bootloader (BOOTSEL). Normally reached via the ESPHome-exposed "Reboot RP2040 to BOOTSEL" button (driven by the ESP32-S3), not by anything on the Debug Board directly. Once in BOOTSEL, it mounts as a `RPI-RP2` USB mass-storage volume for dropping a `.uf2` file (RP2040 firmware is a separate repo/flow, not covered here).

## Repository layout

- `esphome.yaml` — frozen reference copy of the upstream config. Not meant to be flashed.
- `openlcc-template.yaml` — the generic starting point for a board: sets `name_add_mac_suffix: true` and has no fixed `wifi.use_address`, so a board can safely join a real WiFi network without colliding with any other board's hostname/IP. Your own active, machine-specific config (WiFi target, fixed IP, personal tweaks) is expected to be your own copy derived from this, kept out of version control where it contains anything machine- or credential-specific.
- `open-lcc/` — upstream assets vendored locally instead of loaded via `external_components: type: git`: fonts (`5x7.bdf`, `9x15.bdf`), xbm icons, `custom_partitions.csv`, and `components/` (`open_lcc_bianca`, `stream_server` — both locally patched, see below).
- `secrets.yaml` — not in version control; see `secrets.yaml.example` for the expected fields: `wifi_ssid`, `wifi_password`, `api_key`, `ota_password`.

## Local component patches — must survive any re-vendoring

If `open-lcc/components/` is ever re-synced from upstream, these patches need to be re-applied — they are not upstream yet:

- **`open-lcc/components/open_lcc_bianca`**: adds `#include "esp_random.h"`, required for ESP-IDF ≥ 5.x. (Original: `open-lcc/esphome-lcc-bianca-component`.)
- **`open-lcc/components/stream_server`**: removes a debug log call to `network::get_use_address()` — this internal ESPHome function no longer exists from ESPHome ≥ 2026. Note: the YAML key `wifi: use_address:` itself is a different thing and remains valid/required.
- **`open-lcc/components/open_lcc_bianca/binary_sensor/__init__.py`**: `water_tank_low` and `operational_ready` must be generated *before* `brewing` / `filling_service_boiler` (not in schema order), if any `on_press`/`on_release` lambda on those entities cross-references the other two by id — e.g. a lambda referencing `id(water_low_sens)` / `id(operational_ready_sens)` on `brewing`. The old generation order caused a real "Circular dependency detected" compile abort on newer ESPHome versions (a codegen coroutine stuck waiting on a value only its own not-yet-reached code further down could produce). `esphome config` does **not** catch this — only a real `esphome compile` run does. **Any future `on_press`/`on_release`/lambda cross-reference between these entities needs the `to_code()` generation order checked again.**
- **`ESPSystemStatusMessage`** (`esp-protocol.h`) is deliberately kept backward-compatible: new fields are only ever appended at the end, never inserted in the middle. `OpenLCCBianca.cpp`'s `handleSystemStatusMessage()` accepts `header.length <= sizeof(ESPSystemStatusMessage)` and reads exactly `header.length` bytes — an older RP2040 firmware that doesn't know a newer field just leaves it at its default (e.g. `false`) instead of rejecting the message. This keeps the ESPHome side compatible with the unmodified upstream RP2040 firmware (`variegated-coffee/open-lcc-rp2040-bianca`), not just a patched sibling repo. **Any future extension of this struct must append at the end, never insert.** (Side fix bundled with this: on a length mismatch, the already-sent bytes are now always fully drained from the UART buffer, even when the message can't be interpreted — previously this caused the next message to mis-parse, visible as garbage `Error: XXu` values in the log.)

## Known ESPHome-version fixes to keep in mind

- ESPHome ≥ 2024.2 requires an explicit `platform: esphome` under `ota:`.
- ESPHome ≥ 2025 requires a `type:` (here `BINARY`) per entry under `image:`.

## If you flash from more than one place

If you maintain more than one independent path to the same physical machine — e.g. a local CLI/`.venv` checkout *and* Home Assistant's own ESPHome add-on (which keeps its own separate copy of your config, secrets, and `open-lcc/components/`) — treat them as needing to stay in lockstep, not as interchangeable:

1. **Match the ESPHome version on every side** before flashing from any of them (Home Assistant exposes this as the `update.esphome_update` entity's `installed_version` attribute). A stale toolchain on one side flashing an older/incompatible build than the other side expects is a real way to end up with a bad OTA.
2. **Keep `secrets.yaml` identical everywhere it's duplicated.** There's generally no automated sync for this — check it by hand whenever either copy changes.
3. **Diff your config and any `open-lcc/components/` changes** between copies before compiling, if the other side may have changed since you last looked.
4. **Actively verify boot success after every flash** — check logs, network reachability, and that entities come back live. A successful upload only confirms the file transfer, not that the new firmware booted cleanly. A normal reboot window is on the order of 15–30s; several minutes of unreachability is a red flag.

## Network settings relevant to flashing

- `wifi: use_address:` — pinning this to a fixed, reserved address is a reachability hint for OTA/API/mDNS fallback; it does not itself assign the address (that still needs to happen via DHCP reservation or similar on your network).
- `power_save_mode: NONE` is worth setting if the board has weak WiFi reception (e.g. inside a metal enclosure) — ESPHome's WiFi power-save mode otherwise drives latency up noticeably.
- `ap:` (a fallback access point) is what a board opens if it can't join its configured WiFi. For boards that will be handed to someone else, this is the actual intended mechanism: the new owner enters their own WiFi through this AP without needing to rebuild firmware.

## Situational procedure: flashing a spare or test board

Use this when flashing a Main+Debug Board pair that is **not** your production machine — e.g. validating hardware on a spare board. Don't reuse your own machine-specific config for this (a fixed IP / fixed hostname risks colliding with your production machine's identity on the network) — use `openlcc-template.yaml` instead.

1. Connect the Debug Board's **ESP32-S3** USB port. `esptool.py chip_id` should confirm the chip (QFN56, PSRAM, MAC) responds.
2. Flash **`openlcc-template.yaml`**. Its WiFi placeholders don't need to be real for this path.
3. **Gotcha:** `esphome upload` does **not** recompile even if the YAML changed — it re-flashes whatever was last built. Always run `esphome compile` explicitly first, or use `esphome run`.
4. The default `logger: initial_level: WARN` is nearly silent. To see I2C bus recovery/scan results and other CONFIG-level hardware diagnostics, temporarily set `logger: initial_level: DEBUG`, reflash, inspect, then **revert before committing** — this is a throwaway diagnostic aid, not meant for the buyer-facing template.
5. With no real WiFi configured, the board opens its fallback AP after `ap_timeout`. Seeing it in a WiFi scan already confirms a working radio/antenna, even before joining it.
6. **Gotcha:** while in AP-fallback (not joined to a real network), `captive_portal:` unconditionally hijacks the exact `/` path and serves only the WiFi-credentials form — the full `web_server:` entity UI (including any "Reboot RP2040 to BOOTSEL" button) is unreachable until the board actually joins a real network. There's no URL workaround; give it working credentials through that same form (or `/wifisave`).
7. Once it joins a real network, the full UI works. Useful raw REST calls (ESPHome `web_server: version: 3`):
   - `curl -N http://<ip>/events` (SSE) dumps every entity's current id/state on connect — the fastest way to check whether the RP2040 side is actually talking (e.g. an uptime sensor counting up), without depending on the externally-loaded JS asset (`oi.esphome.io/v3/www.js`) actually rendering. If the web page looks nearly empty, check this raw stream before suspecting a hardware fault.
   - `curl -X POST --data "" http://<ip>/button/<object_id>/press` (needs `--data ""` or curl sends no `Content-Length` and gets `411`).
8. Confirm the RP2040↔ESP32 UART link via the `/events` stream: an uptime sensor incrementing and boiler-temperature sensors reporting plausible (if unconnected) values is stronger end-to-end proof than anything in the USB serial log.

### WiFi STA join troubleshooting

A board trying to join a real WiFi network using compiled-in credentials (rather than ones entered live through the captive portal) can show failure modes that are **not** proof of a hardware defect on their own:
- A silent "connected" state that never obtains a real IP.
- Repeated `Handshake Failed` / `Auth Expired` / `Association Expired` — association succeeds (radio/antenna fine), but the WPA key exchange fails, before falling back to the AP.

**The real hardware bar to clear is whether the board's own fallback AP comes up and is reachable** — that exercises the same radio/antenna without needing the STA handshake to succeed. Worth investigating if this keeps recurring: whether your `wifi: networks:` entry needs an explicit `min_auth_mode` override (ESPHome ≥ 2026.8 defaults to requiring `WPA2`, which can collide with a router's WPA2/WPA3-transition mode), and whether entering credentials through the captive portal instead of a compiled-in config sidesteps it.

## Troubleshooting summary

| Symptom | Likely cause |
|---|---|
| `esphome upload` flashes old behavior after a YAML edit | Upload doesn't auto-recompile — run `esphome compile` (or `esphome run`) first |
| Web UI nearly empty after joining WiFi | External JS asset (`oi.esphome.io/v3/www.js`) failed to load — check `/events` SSE stream directly before suspecting hardware |
| Web UI unreachable while board is in AP-fallback mode | `captive_portal:` hijacks `/` unconditionally until the board joins a real network — no URL workaround |
| "Circular dependency detected" on compile | Binary-sensor `to_code()` generation order vs. a lambda cross-reference — see the local-patches section above |
| Garbage `Error: XXu` values in RP2040↔ESP32 UART log | Should be fixed by the `ESPSystemStatusMessage` length-mismatch drain fix; if seen again, check `handleSystemStatusMessage()` |
| STA WiFi join fails with handshake/auth errors | Not necessarily a hardware fault — check whether the board's own AP comes up instead; see WPA2/WPA3 note above |
| Minutes of unreachability after a flash | Red flag, not normal — normal reboot window is ~15–30s |
