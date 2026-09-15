# open-lcc-esphome-bianca

ESPHome configuration for the Open-LCC conversion of a Lelit Bianca: a dual-MCU setup where an RP2040 drives the machine through its built-in Gicar controller, and an ESP32-S3 handles WiFi, Home Assistant integration, and the on-machine display.

## Guides

- [Flashing Guide](Home/Flashing-Guide) — hardware layout, repo structure, local component patches to preserve, and step-by-step procedures for flashing a board.
- [Display & Menu Guide](Home/Display-and-Menu-Guide) — the on-machine OLED and button menu: physical button behavior, menu structure, showing/hiding menu entries, and calibrating the OLED position.
