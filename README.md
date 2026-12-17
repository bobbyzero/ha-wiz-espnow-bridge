# WiZ ESP-NOW + BLE Bridge for Home Assistant

Use the **Philips WiZ Smart Dial Switch** (`929003792301` / `8720169077027`), **WiZ 8-button BLE Smart Dimmer** (2026), **WiZmote**, and other WiZ remotes directly in **Home Assistant**—with **no WiZ bulbs, WiZ app, cloud account, or third-party Home Assistant custom integration required**.

An always-on **ESP32 / ESP32-C3 / ESP32-S3** running ESPHome listens simultaneously for WiZ **ESP-NOW** broadcast frames and **BLE** (`0x0617`) advertisements, deduplicates repeats per remote MAC, and emits `esphome.wiz_dimmer_button` events straight onto the Home Assistant event bus. Two ready-to-import automation blueprints let you control **any** Home Assistant lights (Hue, Zigbee, Matter, Govee, WLED, etc.) and custom actions.

## Why both ESP-NOW and BLE?

WiZ accessories split across two local protocols:
- **ESP-NOW remotes** (such as the **WiZ Smart Dial Switch** and **WiZmote**): although product listings for the Smart Dial mention Bluetooth (used in WiZ app pairing), button presses and rotary dial turns are broadcast using Espressif's **ESP-NOW** protocol over 2.4 GHz Wi-Fi—so a Bluetooth proxy alone won't see them.
- **BLE remotes** (such as the **2026 WiZ 8-button BLE Smart Dimmer**): broadcast button presses inside **BLE manufacturer data (`0x0617`)**, wrapping the exact same 13-byte WiZ payload.

Because a single ESP32 running ESPHome supports both `espnow` and `esp32_ble_tracker` side by side, one flashed board bridges **all** of your WiZ remotes uniformly to Home Assistant.

See [docs/protocol.md](docs/protocol.md) for both the 13-byte ESP-NOW and 23-byte BLE frame layouts and button codes.

## What's Included

- **Reusable ESPHome package:** [esphome/packages/wiz_espnow_bridge.yaml](esphome/packages/wiz_espnow_bridge.yaml)
- **Ready-to-flash board examples:**
  - [esphome/examples/esp32-c3.yaml](esphome/examples/esp32-c3.yaml)
  - [esphome/examples/esp32.yaml](esphome/examples/esp32.yaml)
  - [esphome/examples/esp32-s3.yaml](esphome/examples/esp32-s3.yaml)
- **USB-only ESP-NOW packet sniffer:** [esphome/sniffer/wiz_espnow_sniffer.yaml](esphome/sniffer/wiz_espnow_sniffer.yaml) (for inspecting new ESP-NOW remotes without Wi-Fi)
- **Home Assistant automation blueprints:**
  - [blueprints/automation/wiz_espnow_bridge/smart_dial.yaml](blueprints/automation/wiz_espnow_bridge/smart_dial.yaml) — dedicated to the **WiZ Smart Dial Switch**
  - [blueprints/automation/wiz_espnow_bridge/remote_8_buttons.yaml](blueprints/automation/wiz_espnow_bridge/remote_8_buttons.yaml) — for **8-button BLE dimmers** & classic **WiZmotes**

## Requirements

- An **ESP32, ESP32-C3, or ESP32-S3** board powered via USB (ESP8266 is not supported for ESP-IDF Wi-Fi + BLE coexistence and ESP-NOW destination/RSSI handling).
- **ESPHome 2025.6+** (tested with `2026.11.2`, using built-in `espnow`, `esp32_ble_tracker`, and `esp-idf`).
- **Home Assistant** on the same local network.

---

## Setup Guide

### 1. Prepare `secrets.yaml`

Copy the example secrets file next to the example config you plan to flash (for example into `esphome/examples/secrets.yaml` if compiling from `esphome/examples/`):

```bash
cp esphome/secrets.yaml.example esphome/examples/secrets.yaml
```

Generate a 32-byte base64 API encryption key and fill in your **2.4 GHz** Wi-Fi credentials:

```bash
python3 -c "import base64, os; print(base64.b64encode(os.urandom(32)).decode())"
```

### 2. Flash the ESP32

Pick the example matching your board (`esp32-c3.yaml`, `esp32.yaml`, or `esp32-s3.yaml`) and flash via USB:

```bash
esphome run esphome/examples/esp32-c3.yaml
```

> **Adding to an existing ESPHome device?** Include `esphome/packages/wiz_espnow_bridge.yaml` in your node's `packages:` section, ensure `framework: type: esp-idf` is set, and set `power_save_mode: light` under `wifi:` (required by ESP-IDF when `esp32_ble_tracker` enables Wi-Fi + BLE software coexistence).

### 3. Add to Home Assistant & Enable Actions (Required)

1. In Home Assistant, go to **Settings → Devices & services** and add the discovered **WiZ ESP-NOW Bridge** ESPHome device (or add **ESPHome** manually using its IP and API encryption key).
2. Open the **WiZ ESP-NOW Bridge** integration entry, click the **gear / Configure** icon, and enable:
   **"Allow the device to perform Home Assistant actions"**
   *(Without this permission, Home Assistant silently ignores `homeassistant.event` calls from ESPHome.)*

### 4. Find Your Remote's MAC Address

Press any button or turn the dial on your WiZ remote. Its uppercase MAC address and decoded action will appear immediately in the **`Last WiZ Event`** entity on your bridge device (e.g. `AA:BB:CC:DD:EE:FF: brighter`), and on the Home Assistant event bus under **`esphome.wiz_dimmer_button`**.

One bridge forwards **all** nearby WiZ ESP-NOW and BLE remotes simultaneously—just filter by `address` in your automations.

---

## Home Assistant Blueprints

### 1. WiZ ESP-NOW Smart Dial Switch (`smart_dial.yaml`)

[![Import Smart Dial Blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fbobbyzero%2Fha-wiz-espnow-bridge%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fwiz_espnow_bridge%2Fsmart_dial.yaml)

- **Tap dial (`on`):** Synchronized toggle restoring previous brightness and color (`light.turn_off` if any target light is on, otherwise `light.turn_on`).
- **Long-press dial (`off`):** Generic Home Assistant **Action selector**—assign any scene, script, light, or service call.
- **Rotary dial (`brighter` / `dimmer`):** Smooth brightness stepping designed to work cleanly even with rate-limited bridges like Philips Hue (~1 s state-update cadence). When lights are off, clockwise turn-on is toggleable (`turn_on_by_dimming`, enabled by default) with a configurable consecutive click dead-zone (`turn_on_clicks`, `1`–`10`, default `2`) within ~1.2 s so accidental bumps are ignored; once met, the lights turn on at 1 step. Turning left when off does nothing; dimming down stops at `1%`.
- **Scene 1 / Scene 2 (short & long press):** Four generic **Action selectors** mapped to `scene_1`, `scene_2`, `scene_3` (Scene 1 long press), and `scene_4` (Scene 2 long press).

### 2. WiZ ESP-NOW / BLE Dimmer – 8+ buttons (`remote_8_buttons.yaml`)

[![Import 8-Button Remote Blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fbobbyzero%2Fha-wiz-espnow-bridge%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fwiz_espnow_bridge%2Fremote_8_buttons.yaml)

- **ON / OFF (`on` / `off`):** Dedicated ON (restores previous brightness and color via `light.turn_on`) and dedicated OFF (`light.turn_off`).
- **Smooth dimming (`brighter` / `dimmer`):** Hue-friendly absolute brightness stepping identical to the Smart Dial blueprint (`+` turns lights on from low brightness when off, `-` does nothing when off and clamps at `1%` when on).
- **Buttons 1–4 & optional Night (`scene_1`–`scene_4`, `night`):** Generic Home Assistant **Action selectors** (`default: []`) so each button can trigger any scene, script, light, or service call.

---

## Event Payload Reference

Every deduplicated press or dial notch fires:

```yaml
event_type: esphome.wiz_dimmer_button
data:
  transport: "espnow"  # "espnow" or "ble"
  address: "AA:BB:CC:DD:EE:FF"
  action: "brighter"   # on, off, night, brighter, dimmer, scene_1..scene_4, or button_<xx>
  code: "0901"
  rssi: "-54"
  sequence: "850"
  battery: "31"
```

## Troubleshooting

- **Events appear in ESPHome logs / `Last WiZ Event`, but automations never trigger:** Check **Settings → Devices & services → ESPHome → WiZ ESP-NOW Bridge → Configure** and confirm **"Allow the device to perform Home Assistant actions"** is enabled.
- **Missed presses or Wi-Fi/BLE coexistence issues:** Ensure `power_save_mode: light` is set under `wifi:` and `scan_parameters` uses passive `interval: 100ms` / `window: 50ms`.
- **Dimming or dial works in the wrong direction:** On tested ESP-NOW and 2026 BLE remotes, `0x08` is `dimmer` and `0x09` is `brighter`. If you encounter a revision with swapped codes, swap `0x08` and `0x09` in the matching `switch` block of [wiz_espnow_bridge.yaml](esphome/packages/wiz_espnow_bridge.yaml).
- **Inspecting an unknown WiZ ESP-NOW remote:** Flash [esphome/sniffer/wiz_espnow_sniffer.yaml](esphome/sniffer/wiz_espnow_sniffer.yaml) over USB to log raw ESP-NOW hex frames on channel 1.

## Acknowledgements

This project builds directly on the event schema, button naming, BLE manufacturer `0x0617` framing insights, and 8-button automation blueprint framework created by [@janbro2](https://github.com/janbro2) in [janbro2/ha-wiz-ble-smart-dimmer](https://github.com/janbro2/ha-wiz-ble-smart-dimmer) (**WiZ BLE Smart Dimmer (Unofficial)**).

## License

MIT — see [LICENSE](LICENSE).
