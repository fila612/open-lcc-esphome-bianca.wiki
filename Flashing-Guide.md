# Flashing Guide — ESPHome for the Lelit Bianca Open-LCC Build

This page covers how to flash the ESP32-S3 side (ESPHome) of the Open-LCC Lelit Bianca conversion: hardware layout, repo structure, the local component patches that must survive any re-vendoring, the two independent deployment paths that exist for this specific machine, and situational procedures (production flash vs. test/validation flash of a spare board). It is written for `fila612/open-lcc-esphome-bianca` (fork of `variegated-coffee/open-lcc-esphome-bianca`).

> This page describes the OLED-variant build (not TFT). See "Hardware" below.

## Hardware

- Open-LCC conversion of a Lelit Bianca: **Main Board R2C** + **Debug Board R2A**, dual-MCU. The RP2040 drives the machine through the built-in Gicar 9600046 controller; the ESP32-S3 handles WiFi / Home Assistant / display.
- OLED variant: the ST7789V TFT driver (`esphome-st7789v-fast`) is commented out, and display-page switching (on_press/on_release) is removed — the OLED renders a single lambda with no pages.
- **USB ports:** the Main Board has no USB connector of its own. Both flashing paths go through the **Debug Board (R2A)**, which carries two separate USB ports:
  1. Wired to the **ESP32-S3** — used for ESPHome flashing, serial logs, and WiFi/HA duties. This is the port this whole page is about.
  2. Wired to the **RP2040**'s native USB — only enumerates once the RP2040 is rebooted into its ROM bootloader (BOOTSEL). Normally reached via the ESPHome-exposed "Reboot RP2040 to BOOTSEL" button (driven by the ESP32-S3), not by anything on the Debug Board directly. Once in BOOTSEL, it mounts as a `RPI-RP2` USB mass-storage volume for dropping a `.uf2` file (RP2040 firmware is a separate repo/flow, not covered here).

## Repository layout

- `esphome.yaml` — **frozen**, reference only. Never edit or flash from this file.
- `openlcc.yaml` — active working copy for the production machine. Has a fixed `wifi: use_address:` (DHCP-reserved IP) and no MAC suffix on the hostname — flashing it onto the wrong board will make it collide with the real machine's identity on the network.
- `openlcc-template.yaml` — derived from `openlcc.yaml`, for spare/resale boards and general testing. Sets `name_add_mac_suffix: true` and has **no fixed `wifi.use_address`**, so a test board can safely join a real WiFi network without colliding with the production machine's hostname/IP.
- `openlcc_old.yaml` — historical intermediate state, not used for flashing.
- `open-lcc/` — upstream assets vendored locally instead of loaded via `external_components: type: git`: fonts (`5x7.bdf`, `9x15.bdf`), xbm icons, `custom_partitions.csv`, and `components/` (`open_lcc_bianca`, `stream_server` — both locally patched, see below).
- `secrets.yaml` — not in git (`.gitignore`); see `secrets.yaml.example` for the template. Holds `wifi_ssid`, `wifi_password`, `api_key`, `ota_password`.

## Local component patches — must survive any re-vendoring

If `open-lcc/components/` is ever re-synced from upstream, these patches need to be re-applied — they are not upstream yet:

- **`open-lcc/components/open_lcc_bianca`**: adds `#include "esp_random.h"`, required for ESP-IDF ≥ 5.x. (Original: `open-lcc/esphome-lcc-bianca-component`.)
- **`open-lcc/components/stream_server`**: removes a debug log call to `network::get_use_address()` — this internal ESPHome function no longer exists from ESPHome ≥ 2026. Note: the YAML key `wifi: use_address:` itself is a different thing and remains valid/required.
- **`open-lcc/components/open_lcc_bianca/binary_sensor/__init__.py`**: `water_tank_low` and `operational_ready` must be generated *before* `brewing` / `filling_service_boiler` (not in schema order). `brewing`'s `on_press` lambda in `openlcc.yaml` references `id(water_low_sens)` and `id(operational_ready_sens)`; the old generation order caused a real "Circular dependency detected" compile abort on newer ESPHome versions (a codegen coroutine stuck waiting on a value only its own not-yet-reached code further down could produce). `esphome config` does **not** catch this — only a real `esphome compile` run does. **Any future `on_press`/`on_release`/lambda cross-reference between these entities needs the `to_code()` generation order checked again.**
- **`ESPSystemStatusMessage`** (`esp-protocol.h`) is deliberately kept backward-compatible: new fields are only ever appended at the end, never inserted in the middle. `OpenLCCBianca.cpp`'s `handleSystemStatusMessage()` accepts `header.length <= sizeof(ESPSystemStatusMessage)` and reads exactly `header.length` bytes — an older RP2040 firmware that doesn't know a newer field just leaves it at its default (e.g. `false`) instead of rejecting the message. This keeps the ESPHome side compatible with the unmodified upstream RP2040 firmware (`variegated-coffee/open-lcc-rp2040-bianca`), not just the patched sibling repo. **Any future extension of this struct must append at the end, never insert.** (Side fix bundled with this: on a length mismatch, the already-sent bytes are now always fully drained from the UART buffer, even when the message can't be interpreted — previously this caused the next message to mis-parse, visible as garbage `Error: XXu` values in the log.)

## Known ESPHome-version fixes already baked in — don't revert by accident

- ESPHome ≥ 2024.2 requires an explicit `platform: esphome` under `ota:`.
- ESPHome ≥ 2025 requires a `type:` (here `BINARY`) per entry under `image:`.

## Two independent deployment paths to the same physical machine

There are two separate places this firmware gets built and flashed from, and they do **not** share state automatically:

1. **This local repo**, via a Python `.venv` (`esphome compile` / `esphome upload` / `esphome run` from the CLI).
2. **Home Assistant's own ESPHome add-on** — its own separate copy of `openlcc.yaml`, `secrets.yaml`, and `open-lcc/components/`.

Flashing the production machine from the "wrong side" without checking the other side first has caused real incidents (an ESP-IDF OTA rollback from a stale local `.venv` still on ESPHome 2025.7.5/Python 3.10, and separately a full WiFi outage after a flash whose cause was never fully pinned down). Because of that, run through this checklist **before every flash to the production machine, from either side**:

### Pre-flash checklist (production machine)

1. **Compare ESPHome version on both sides.**
   - Local: `esphome version` (inside the activated `.venv`).
   - Home Assistant side: entity `update.esphome_update` ("ESPHome Device Builder"), attribute `installed_version`.
   - They must match exactly.
2. **Keep `secrets.yaml` (`wifi_ssid`, `wifi_password`, `api_key`, `ota_password`) identical on both sides.** This stays a manual task — Home Assistant's file-access integration deliberately refuses to read/write `secrets.yaml` even when the `esphome/` directory is otherwise exposed to it. Re-check manually any time either copy changes.
3. **Diff `openlcc.yaml` and `open-lcc/components/` between the local copy and the Home Assistant copy** before compiling, if the other side may have changed.
4. Only once 1–3 are clean (or their absence is a deliberate, accepted risk): compile, then upload.
5. **Actively verify boot success after every flash** — `esphome logs`, network reachability, Home Assistant entities coming back live. "OTA successful" on the upload command only confirms the file transfer, not that the new firmware booted cleanly. A normal reboot window is ~15–30s; several minutes of unreachability is a red flag, not normal.

### Network settings relevant to flashing

- `wifi: use_address: 10.1.5.213` (production `openlcc.yaml` only) — the fixed, DHCP-reserved address. It's an OTA/API/mDNS reachability hint, it does not itself assign an IP.
- `power_save_mode: NONE` — deliberate, due to weak WiFi reception inside the metal enclosure (~ -90 dBm); ESPHome's WiFi power-save mode otherwise drives latency up.
- `ap:` ("Smart-LCC Setup") — the fallback access point if the board can't join the configured WiFi. For resale/buyer units this is the actual intended mechanism: buyers enter their own WiFi via this AP without rebuilding firmware.

## Situational procedure: test/validation flash of a spare or resale board

Use this when flashing a Main+Debug Board pair that is **not** the production machine — e.g. validating hardware before resale. Do **not** use `openlcc.yaml` for this (fixed IP / no MAC suffix — risks colliding with the production machine's identity on the network).

1. Connect the Debug Board's **ESP32-S3** USB port. `esptool.py chip_id` should confirm the chip (QFN56, PSRAM, MAC) responds.
2. Flash **`openlcc-template.yaml`**, not `openlcc.yaml`. `secrets.yaml`'s WiFi placeholders don't matter for this path.
3. **Gotcha:** `esphome upload` does **not** recompile even if the YAML changed — it re-flashes whatever was last built. Always run `esphome compile` explicitly first, or use `esphome run`.
4. The default `logger: initial_level: WARN` is nearly silent. To see I2C bus recovery/scan results and other CONFIG-level hardware diagnostics, temporarily set `logger: initial_level: DEBUG`, reflash, inspect, then **revert before committing** — this is a throwaway diagnostic aid, not meant for the buyer-facing template.
5. With no real WiFi configured, the board opens the **"Smart-LCC Setup"** AP after `ap_timeout`. Seeing it in a WiFi scan already confirms a working radio/antenna, even before joining it.
6. **Gotcha:** while in AP-fallback (not joined to a real network), `captive_portal:` unconditionally hijacks the exact `/` path and serves only the WiFi-credentials form — the full `web_server:` entity UI (including any "Reboot RP2040 to BOOTSEL" button) is unreachable until the board actually joins a real network. There's no URL workaround; give it working credentials through that same form (or `/wifisave`).
7. Once it joins a real network, the full UI works. Useful raw REST calls (ESPHome `web_server: version: 3`):
   - `curl -N http://<ip>/events` (SSE) dumps every entity's current id/state on connect — the fastest way to check whether the RP2040 side is actually talking (e.g. `sensor-rp2040_uptime` counting up), without depending on the externally-loaded JS asset (`oi.esphome.io/v3/www.js`) actually rendering. If the web page looks nearly empty, check this raw stream before suspecting a hardware fault.
   - `curl -X POST --data "" http://<ip>/button/<object_id>/press` (needs `--data ""` or curl sends no `Content-Length` and gets `411`).
8. Confirm the RP2040↔ESP32 UART link via the `/events` stream: `sensor-rp2040_uptime` incrementing and boiler-temperature sensors reporting plausible (if unconnected) values is stronger end-to-end proof than anything in the USB serial log.

### WiFi STA join troubleshooting (real WiFi credentials in `secrets.yaml`)

Since `secrets.yaml` started holding real credentials (network "HoMe") instead of placeholders, a fresh test board tries to join the **real** network first using the compiled `wifi: networks:` list. Observed failure modes that are **not** proof of a hardware defect on their own:
- Silent "connected" state that never obtains a real IP.
- Repeated `Handshake Failed` / `Auth Expired` / `Association Expired` — association succeeds (radio/antenna fine), but the WPA key exchange fails, before falling back to the AP.

**The real hardware bar to clear is whether the board's own AP ("Smart-LCC Setup") comes up and is reachable** — that exercises the same radio/antenna without needing the STA handshake to succeed. Worth investigating if this keeps recurring: whether `wifi: networks:` entries need an explicit `min_auth_mode` override for ESPHome ≥ 2026.8's `WPA2` default, and whether entering credentials through the captive portal instead of `secrets.yaml` sidesteps it.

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

---
*Generated from the project's `CLAUDE.md` and accumulated session notes. Keep this page in sync when the pre-flash checklist, local patches, or known gotchas change.*
