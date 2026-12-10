# WiZ ESP-NOW Bridge for Home Assistant

Use the **Philips WiZ Smart Dial Switch** (`929003792301` / `8720169077027`), **WiZmote**, and other WiZ ESP-NOW remotes directly in **Home Assistant**—with **no WiZ bulbs, WiZ app, or cloud account required**.

An always-on **ESP32 / ESP32-C3 / ESP32-S3** running ESPHome listens for WiZ ESP-NOW broadcast frames, deduplicates multi-channel repeats per remote MAC, and emits `esphome.wiz_dimmer_button` events straight onto the Home Assistant event bus. Two ready-to-import automation blueprints let you control **any** Home Assistant lights (Hue, Zigbee, Matter, Govee, WLED, etc.) and custom actions.

## Why ESP-NOW instead of Bluetooth?

Although product listings for the WiZ Smart Dial Switch mention Bluetooth (for ecosystem/app setup), button presses and rotary dial turns are broadcast using Espressif's **ESP-NOW** protocol over 2.4 GHz Wi-Fi—not Bluetooth Low Energy advertisements. A Bluetooth proxy won't see it, whereas any ESP32 running ESPHome's built-in `espnow` component receives it reliably.

See [docs/protocol.md](docs/protocol.md) for the reverse-engineered 13-byte frame layout and button codes.

## What's Included

- **Reusable ESPHome package:** [esphome/packages/wiz_espnow_bridge.yaml](esphome/packages/wiz_espnow_bridge.yaml)
- **Ready-to-flash board examples:**
  - [esphome/examples/esp32-c3.yaml](esphome/examples/esp32-c3.yaml)
  - [esphome/examples/esp32.yaml](esphome/examples/esp32.yaml)
  - [esphome/examples/esp32-s3.yaml](esphome/examples/esp32-s3.yaml)
- **USB-only packet sniffer:** [esphome/sniffer/wiz_espnow_sniffer.yaml](esphome/sniffer/wiz_espnow_sniffer.yaml) (for inspecting new remotes without Wi-Fi)
- **Home Assistant automation blueprints:**
  - [blueprints/automation/wiz_espnow_bridge/smart_dial.yaml](blueprints/automation/wiz_espnow_bridge/smart_dial.yaml) — dedicated to the **WiZ Smart Dial Switch**
  - [blueprints/automation/wiz_espnow_bridge/remote_8_buttons.yaml](blueprints/automation/wiz_espnow_bridge/remote_8_buttons.yaml) — for classic **WiZmote / 8+ button remotes**

## Requirements

- An **ESP32, ESP32-C3, or ESP32-S3** board powered via USB (ESP8266 is not recommended here; ESPHome's `espnow` destination/RSSI handling and ESP-IDF support require ESP32).
- **ESPHome 2025.6+** (uses the built-in `espnow` component and `esp-idf` framework).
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

> **Adding to an existing ESPHome device?** Include `esphome/packages/wiz_espnow_bridge.yaml` in your node's `packages:` section, ensure `framework: type: esp-idf` is set, and set `power_save_mode: none` under `wifi:`.

### 3. Add to Home Assistant & Enable Actions (Required)

1. In Home Assistant, go to **Settings → Devices & services** and add the discovered **WiZ ESP-NOW Bridge** ESPHome device (or add **ESPHome** manually using its IP and API encryption key).
2. Open the **WiZ ESP-NOW Bridge** integration entry, click the **gear / Configure** icon, and enable:
   **"Allow the device to perform Home Assistant actions"**
   *(Without this permission, Home Assistant silently ignores `homeassistant.event` calls from ESPHome.)*

### 4. Find Your Remote's MAC Address

Press any button or turn the dial on your WiZ remote. Its uppercase MAC address and decoded action will appear immediately in the **`Last WiZ Event`** entity on your bridge device (e.g. `AA:BB:CC:DD:EE:FF: brighter`), and on the Home Assistant event bus under **`esphome.wiz_dimmer_button`**.

One bridge forwards **all** nearby WiZ ESP-NOW remotes simultaneously—just filter by `address` in your automations.

---

## Home Assistant Blueprints

### 1. WiZ ESP-NOW Smart Dial Switch (`smart_dial.yaml`)

[![Import Smart Dial Blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fbobbyzero%2Fha-wiz-espnow-bridge%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fwiz_espnow_bridge%2Fsmart_dial.yaml)

- **Tap dial (`on`):** Synchronized toggle restoring previous brightness and color (`light.turn_off` if any target light is on, otherwise `light.turn_on`).
- **Long-press dial (`off`):** Generic Home Assistant **Action selector**—assign any scene, script, light, or service call.
- **Rotary dial (`brighter` / `dimmer`):** Smooth brightness stepping designed to work cleanly even with rate-limited bridges like Philips Hue (~1 s state-update cadence). Turning right when off turns on at 1 step; turning left when off does nothing; dimming down stops at `1%`.
- **Scene 1 / Scene 2 (short & long press):** Four generic **Action selectors** mapped to `scene_1`, `scene_2`, `scene_3` (Scene 1 long press), and `scene_4` (Scene 2 long press).

### 2. WiZ ESP-NOW Remote / WiZmote (`remote_8_buttons.yaml`)

[![Import 8-Button Remote Blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fbobbyzero%2Fha-wiz-espnow-bridge%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fwiz_espnow_bridge%2Fremote_8_buttons.yaml)

- Dedicated `on` (configurable `on_brightness`), `off`, smooth `+` / `-` dimming, four optional `scene.*` pickers (`scene_1`–`scene_4`), and an optional **Night button action** (`night` / code `0301`).

---

## Event Payload Reference

Every deduplicated press or dial notch fires:

```yaml
event_type: esphome.wiz_dimmer_button
data:
  address: "AA:BB:CC:DD:EE:FF"
  action: "brighter"   # on, off, night, brighter, dimmer, scene_1..scene_4, or button_<xx>
  code: "0901"
  rssi: "-54"
  sequence: "850"
  battery: "31"
```

## Troubleshooting

- **Events appear in ESPHome logs / `Last WiZ Event`, but automations never trigger:** Check **Settings → Devices & services → ESPHome → WiZ ESP-NOW Bridge → Configure** and confirm **"Allow the device to perform Home Assistant actions"** is enabled.
- **Missed dial turns or delayed clicks:** Ensure `power_save_mode: none` is set under `wifi:` on the ESPHome node.
- **Dial dims in the wrong direction:** Some BLE-only WiZ dimmers use `0x08` = brighter / `0x09` = dimmer, while ESP-NOW WiZ remotes use `0x08` = dimmer / `0x09` = brighter. If you encounter an ESP-NOW model with swapped codes, swap `0x08` and `0x09` in [wiz_espnow_bridge.yaml](esphome/packages/wiz_espnow_bridge.yaml).
- **Inspecting an unknown WiZ remote:** Flash [esphome/sniffer/wiz_espnow_sniffer.yaml](esphome/sniffer/wiz_espnow_sniffer.yaml) over USB to log raw ESP-NOW hex frames on channel 1.

## Acknowledgements

This project builds directly on the event schema, button naming, and 8-button automation blueprint framework created by [@janbro2](https://github.com/janbro2) in [janbro2/ha-wiz-ble-smart-dimmer](https://github.com/janbro2/ha-wiz-ble-smart-dimmer) (**WiZ BLE Smart Dimmer (Unofficial)**).

## License

MIT — see [LICENSE](LICENSE).
