# WiZ ESP-NOW & BLE Protocol Notes

This document summarizes what was observed from a **Philips WiZ Smart Dial Switch** (`929003792301` / EAN `8720169077027`, ESP-NOW) and a **WiZ 8-button BLE Smart Dimmer** (2026 model, BLE manufacturer `0x0617`) on an ESP32-C3 running ESPHome `2026.11.2`.

## BLE vs. ESP-NOW Across WiZ Accessories

Although product pages for the WiZ Smart Dial Switch mention Bluetooth (used in the WiZ ecosystem/app pairing), **button presses and rotary dial turns are broadcast over ESP-NOW**, whereas the **2026 8-button WiZ Smart Dimmer** broadcasts **BLE manufacturer advertisements (`0x0617`)**. This unified ESPHome bridge handles **both** transports on a single ESP32 and emits identical `esphome.wiz_dimmer_button` events.

| Accessory | Transport | Handled by |
|---|---|---|
| WiZ Smart Dial Switch (`929003792301`) | ESP-NOW broadcast frames | This bridge (ESP32 + ESPHome `espnow`) |
| Classic WiZmote | ESP-NOW broadcast frames | This bridge (ESP32 + ESPHome `espnow`) |
| WiZ 8-button BLE Smart Dimmer (2026) | BLE advertisements (`0x0617` / `1559`) | This bridge (ESP32 + ESPHome `esp32_ble_tracker`) |

## 13-Byte ESP-NOW Frame Layout

Each action sends a 13-byte broadcast frame to destination `FF:FF:FF:FF:FF:FF`:

```text
Byte(s)  Example       Description
-------  ------------  ------------------------------------------------------
0        81 / 91       Frame header / program byte (0x91 seen on some ON taps)
1..4     9A 02 00 00   32-bit little-endian sequence counter (increments +1)
5        20            Fixed payload marker (0x20)
6        09            Button / dial action byte
7        01            Action sub-byte (0x01)
8        23            Battery indicator byte (e.g. 0x22..0x23)
9..12    6C F8 75 9E   4-byte integrity / MIC trailer
```

## 23-Byte BLE Manufacturer Data (`0x0617` / `1559`) Frame Layout

Each button press on the BLE 8-button dimmer broadcasts AD type `0xFF` with company ID `0x0617` (little-endian `17 06`) followed by a 23-byte payload wrapping the same 13-byte WiZ frame (e.g., for remote MAC `AA:BB:CC:DD:EE:FF`):

```text
Byte(s)  Example              Description
-------  -------------------  ------------------------------------------------
0        40                   WiZ BLE manufacturer payload prefix (0x40)
1..6     AA BB CC DD EE FF    6-byte remote MAC address (MSB-first)
7..9     01 01 00             Fixed BLE header bytes
10..22   91 32 00 00 00 ...   Embedded 13-byte WiZ frame (same structure above:
                                byte 10 = 0x81/0x91, 11..14 = LE seq, 15 = 0x20,
                                byte 16 = action, 17 = 0x01, 18 = battery,
                                bytes 19..22 = 4-byte MIC)
```

## Observed Button & Dial Codes

| Physical Input | Byte (`data[6]` ESP-NOW / `d[16]` BLE) | Code | Emitted `action` |
|---|---|---|---|
| Dial tap / ON button | `0x01` | `0101` | `on` |
| Long-press dial / OFF button | `0x02` | `0201` | `off` |
| Night / Moon (WiZmote) | `0x03` | `0301` | `night` |
| Rotate left / `-` Dimmer button | `0x08` | `0801` | `dimmer` |
| Rotate right / `+` Brighter button | `0x09` | `0901` | `brighter` |
| Scene 1 (short press / Button 1) | `0x10` | `1001` | `scene_1` |
| Scene 2 (short press / Button 2) | `0x11` | `1101` | `scene_2` |
| Scene 1 long press / Button 3 | `0x12` | `1201` | `scene_3` |
| Scene 2 long press / Button 4 | `0x13` | `1301` | `scene_4` |
| Any other byte `0xNN` | `0xNN` | `NN01` | `button_<nn>` |

> **Hardware verification note:** On real hardware tested with both the ESP-NOW Smart Dial Switch and the 2026 BLE 8-button Smart Dimmer, **`0x08` is `dimmer` (dim down / CCW)** and **`0x09` is `brighter` (brighten up / CW)** across both transports. Some third-party documentation/older revisions swap `0801`/`0901`; if a particular remote dims in the opposite direction, swap `0x08` and `0x09` in [wiz_espnow_bridge.yaml](../esphome/packages/wiz_espnow_bridge.yaml).

## Multi-Channel Sweep, BLE Repeats, & Deduplication

- **ESP-NOW:** Because a battery-powered ESP-NOW remote does not associate with your Wi-Fi AP, it sweeps Wi-Fi channels on each click or dial notch and repeats the **exact same sequence number** 3–6 times (~95 ms apart).
- **BLE:** Each press broadcasts repeated BLE advertisements carrying the same 32-bit sequence counter.

The bridge deduplicates independently per transport and source MAC using the 32-bit sequence counter:

```cpp
if (it != last_seq.end() && seq <= it->second && (it->second - seq) < 16) {
  return; // (or continue in BLE loop)
}
```

- Repeated transmissions of the same press/notch are ignored (`seq == prev`).
- Out-of-order late repeats are also ignored (`prev - seq < 16`), while recovering cleanly if the remote's counter resets after a battery change (`seq` jumps back by > 16 or overflows).
- `espnow: auto_add_peer: false` ensures `on_unknown_peer` handles any number of WiZ ESP-NOW remotes without exhausting ESP-NOW's 20-peer hardware limit.
- `wifi: power_save_mode: light` is required by ESP-IDF when `esp32_ble_tracker` enables Wi-Fi + BLE software coexistence; paired with passive BLE scanning (`active: false`, `interval: 100ms`, `window: 50ms`), both ESP-NOW and BLE events are received reliably alongside the Home Assistant API connection.
