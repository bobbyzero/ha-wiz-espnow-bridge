# WiZ ESP-NOW Protocol Notes

This document summarizes what was observed from a **Philips WiZ Smart Dial Switch** (model `929003792301` / EAN `8720169077027`) over ESP-NOW on an ESP32-C3 running ESPHome `2026.11.2`.

## BLE vs. ESP-NOW Across WiZ Accessories

Although product pages for the WiZ Smart Dial Switch mention Bluetooth (used in the WiZ ecosystem/app pairing), **button presses and rotary dial turns are broadcast over ESP-NOW**, not BLE manufacturer `0x0617` advertisements.

| Accessory | Transport | Handled by |
|---|---|---|
| WiZ 8-button BLE Smart Dimmer (2026) | BLE advertisements (`0x0617`) | Bluetooth proxy / [`wiz_ble_dimmer`](https://github.com/janbro2/ha-wiz-ble-smart-dimmer) |
| WiZ Smart Dial Switch (`929003792301`) | ESP-NOW broadcast frames | This bridge (ESP32 + ESPHome `espnow`) |
| Classic WiZmote | ESP-NOW broadcast frames | This bridge (ESP32 + ESPHome `espnow`) |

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

## Observed Button & Dial Codes

| Physical Input (Smart Dial) | Byte 6 | Code (`data[6..7]`) | Emitted `action` |
|---|---|---|---|
| Dial tap (On) | `0x01` | `0101` | `on` |
| Long-press dial (Off) | `0x02` | `0201` | `off` |
| Night / Moon (WiZmote) | `0x03` | `0301` | `night` |
| Rotate left / Dim down (CCW) | `0x08` | `0801` | `dimmer` |
| Rotate right / Brighten up (CW) | `0x09` | `0901` | `brighter` |
| Scene 1 (short press) | `0x10` | `1001` | `scene_1` |
| Scene 2 (short press) | `0x11` | `1101` | `scene_2` |
| Scene 1 (long press) | `0x12` | `1201` | `scene_3` |
| Scene 2 (long press) | `0x13` | `1301` | `scene_4` |
| Any other byte `0xNN` | `0xNN` | `NN01` | `button_<nn>` |

> **Important difference vs. the BLE 8-button dimmer:** In WiZ's ESP-NOW protocol (`WiZmote` and Smart Dial Switch), **`0x08` is dim down (CCW)** and **`0x09` is brighten up (CW)**—the reverse of the `0x0617` BLE dimmer payload documented in [janbro2/ha-wiz-ble-smart-dimmer](https://github.com/janbro2/ha-wiz-ble-smart-dimmer) where `0801` is brighter and `0901` is dimmer.

## Multi-Channel Sweep & Deduplication

Because a battery-powered ESP-NOW remote does not stay associated with your Wi-Fi AP, it does not know which Wi-Fi channel your always-on receiver uses. On each click or dial notch, the remote repeats the **exact same sequence number** 3–6 times (~95 ms apart) as it sweeps Wi-Fi channels.

The bridge deduplicates per source MAC using the 32-bit sequence counter:

```cpp
if (it != last_seq.end() && seq <= it->second && (it->second - seq) < 16) {
  return;
}
```

- Repeated transmissions of the same press/notch on adjacent channels are ignored (`seq == prev`).
- Out-of-order late repeats are also ignored (`prev - seq < 16`), while still recovering cleanly if the remote's counter resets after a battery drain/recharge (`seq` jumps back by > 16 or overflows).
- `espnow: auto_add_peer: false` ensures `on_unknown_peer` handles any number of WiZ remotes without exhausting ESP-NOW's 20-peer hardware limit.
- `wifi: power_save_mode: none` keeps the radio awake so ESP-NOW broadcasts are received reliably alongside the Home Assistant API connection.
