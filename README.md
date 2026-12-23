# GDFU DUAL for Meshtastic

🇵🇹 [Instruções em português: LEIA-ME.md](LEIA-ME.md)

A bootloader for nRF52840 boards that can update **official Meshtastic firmware** two ways: over **Bluetooth**, or over **radio (GFSK)** from much further away. No patched Meshtastic firmware is needed. Boards so far: **Heltec T114**, **RAK4631** and **Seeed Wio Tracker L1 Pro**.

Unofficial: this is not a Meshtastic project, and not the official GDFU.

> ⚠️ **Not yet tested on hardware.** So far it has only run in an nRF52840 emulator with a simulated radio, watchdog and proxy, where it completed full updates to official Meshtastic 2.8.3 on all three boards. Bluetooth transfers and real radio range are untested. **Try it on a board you can reach, never on a roof node.**
>
> ⚠️ **Do not use DUAL r7 or older with Meshtastic.** Meshtastic's 90 s watchdog cuts the radio update off after the firmware has already been erased.

## Download

**[Everything in one zip](https://github.com/maciellePT/gdfu-dual-meshtastic/raw/main/r8/Meshtastic_DUAL_r8.zip)** (includes the instructions in Portuguese), or one file for your board and band:

| Board | GDFU frequency | USB (recommended) | Bluetooth | SWD |
|---|---|---|---|---|
| Heltec T114, 433 MHz | 433.175 MHz | [update.uf2](https://github.com/maciellePT/gdfu-dual-meshtastic/raw/main/r8/T114_433/T114_DUAL_433_update.uf2) | [bootloader_only_ble_ota.zip](https://github.com/maciellePT/gdfu-dual-meshtastic/raw/main/r8/T114_433/T114_DUAL_433_bootloader_only_ble_ota.zip) | [SWD.hex](https://github.com/maciellePT/gdfu-dual-meshtastic/raw/main/r8/T114_433/T114_DUAL_433_SWD.hex) |
| Heltec T114, 868 MHz | 864.1 MHz | [update.uf2](https://github.com/maciellePT/gdfu-dual-meshtastic/raw/main/r8/T114_868/T114_DUAL_868_update.uf2) | [bootloader_only_ble_ota.zip](https://github.com/maciellePT/gdfu-dual-meshtastic/raw/main/r8/T114_868/T114_DUAL_868_bootloader_only_ble_ota.zip) | [SWD.hex](https://github.com/maciellePT/gdfu-dual-meshtastic/raw/main/r8/T114_868/T114_DUAL_868_SWD.hex) |
| RAK4631, 433 MHz version | 433.175 MHz | [update.uf2](https://github.com/maciellePT/gdfu-dual-meshtastic/raw/main/r8/RAK4631_433/RAK4631_DUAL_433_update.uf2) | [bootloader_only_ble_ota.zip](https://github.com/maciellePT/gdfu-dual-meshtastic/raw/main/r8/RAK4631_433/RAK4631_DUAL_433_bootloader_only_ble_ota.zip) | [SWD.hex](https://github.com/maciellePT/gdfu-dual-meshtastic/raw/main/r8/RAK4631_433/RAK4631_DUAL_433_SWD.hex) |
| RAK4631, 868 MHz version | 864.1 MHz | [update.uf2](https://github.com/maciellePT/gdfu-dual-meshtastic/raw/main/r8/RAK4631_868/RAK4631_DUAL_868_update.uf2) | [bootloader_only_ble_ota.zip](https://github.com/maciellePT/gdfu-dual-meshtastic/raw/main/r8/RAK4631_868/RAK4631_DUAL_868_bootloader_only_ble_ota.zip) | [SWD.hex](https://github.com/maciellePT/gdfu-dual-meshtastic/raw/main/r8/RAK4631_868/RAK4631_DUAL_868_SWD.hex) |
| Seeed Wio Tracker L1 Pro / L1, 868 MHz | 864.1 MHz | [update.uf2](https://github.com/maciellePT/gdfu-dual-meshtastic/raw/main/r8/WioL1Pro_868/WioL1_DUAL_868_update.uf2) | [bootloader_only_ble_ota.zip](https://github.com/maciellePT/gdfu-dual-meshtastic/raw/main/r8/WioL1Pro_868/WioL1_DUAL_868_bootloader_only_ble_ota.zip) | [SWD.hex](https://github.com/maciellePT/gdfu-dual-meshtastic/raw/main/r8/WioL1Pro_868/WioL1_DUAL_868_SWD.hex) |

> ⚠️ **The Wio Tracker L1 Pro 1W is a different board. Do not use these files on it.** Its USB ID is the same, so it would accept the wrong bootloader without warning.

- `*_update.uf2`: copy onto the USB drive
- `*_bootloader_only_ble_ota.zip`: install over Bluetooth with the nRF DFU app
- `*_SWD.hex`: recovery with an SWD programmer (right-click, "Save link as")

Version string: `gdfu-2026.11.3-dual-r8`. Checksums: [SHA256SUMS.txt](r8/SHA256SUMS.txt).

## Install (once, on the bench)

1. Back up the node: `meshtastic --export-config > node.yaml`
2. Double-tap RESET and copy `*_update.uf2` for your board and band.
3. Coming from MeshCore only: double-tap RESET and copy the `Meshtastic_nRF52_factory_erase_v3_S140_*.uf2` from the official Meshtastic zip: `6.1.0` for the T114 and RAK4631, `7.3.0` for the Wio Tracker L1 Pro.
4. Double-tap RESET and copy the official Meshtastic `.uf2` for your board. Always do this after changing the bootloader.
5. `INFO_UF2.TXT` on the drive should show `gdfu-2026.11.3-dual-r8`.

## Update over radio

You need a second board running a GDFU proxy on the same band ([kits here](https://github.com/maciellePT/lusofw/releases)), the [GDFU app](https://play.google.com/store/apps/details?id=pt.meshcore.gdfu), and remote admin working on the node (your public key as its Admin Key).
1. Put the proxy in GDFU mode and connect the app to `GFSK DFU PROXY`.
2. Make sure **no computer is connected to the node by USB**, then send `meshtastic --dest '!nodeid' --enter-dfu`. The command normally ends without a confirmation.
3. The node listens on radio for 3 min, then Bluetooth for 5 min, then goes back to Meshtastic.
4. In the app pick the node, choose the official `-ota.zip` for your board (names below), and start. Nothing moves for the first ~16 s while the node erases its flash.

| Board | Official Meshtastic file |
|---|---|
| Heltec T114 | `firmware-heltec-mesh-node-t114-<version>-ota.zip` |
| RAK4631 | `firmware-rak4631-<version>-ota.zip` |
| Wio Tracker L1 Pro / L1 | `firmware-seeed_wio_tracker_L1-<version>-ota.zip` (not `L1_Pro_1W` or `L1_eink`) |

If a radio update fails halfway, the node alternates radio and Bluetooth every 5 min until you try again.

## Good to know

- Don't send `--enter-dfu` to a node connected by USB to a PC or Raspberry Pi: it opens the USB drive and stays there until someone presses RESET.
- If the Meshtastic app offers to update the bootloader, decline: it would replace this one.
- No USB serial DFU and no bootloader screen: use the `.uf2` over USB.
- 864.1 MHz in the EU: about 25 mW and at most 0.1% duty cycle. A full update exceeds that airtime, so use the lowest power that works, and only occasionally.
- To go back: double-tap RESET, copy the official [Meshtastic bootloader](https://github.com/meshtastic/nRF52_Bootloader/releases) `update-*.uf2` for your board, then the Meshtastic firmware again.

## Testing it? Please report

Open an [issue](https://github.com/maciellePT/gdfu-dual-meshtastic/issues) with:
- the board and band
- the contents of `INFO_UF2.TXT`
- whether the radio update completed, and how long it took
- whether a Bluetooth update started from the phone also works

## How it works

| What happens | Result |
|---|---|
| Remote `--enter-dfu`, no computer on USB | radio 3 min, then Bluetooth 5 min, then back to Meshtastic |
| `--enter-dfu` with a computer on USB | USB (UF2) drive, as usual |
| Bluetooth update started from the phone | Bluetooth |
| No valid firmware, or a failed update | radio and Bluetooth, 5 min each, until you retry |
| Double-tap RESET | USB (UF2) drive |

What r8 changed to work under Meshtastic: it feeds Meshtastic's 90 s watchdog during radio updates, it recognises a Bluetooth update started from the phone, and it turns a remote "enter DFU" into radio mode when no computer is connected.

## Source and credits

- Source code: [maciellePT/gdfu-bootloader, branch dual-r8-meshtastic](https://github.com/maciellePT/gdfu-bootloader/tree/dual-r8-meshtastic)
- Based on [jbrazio/gdfu-bootloader](https://github.com/jbrazio/gdfu-bootloader) by João Brázio, who wrote GDFU, and on the OTAFIX and Adafruit nRF52 bootloaders.
- The fix for the Bluetooth hand-over follows the [Meshtastic nRF52 Bootloader](https://github.com/meshtastic/nRF52_Bootloader).
- MIT licence ([LICENSE](LICENSE)). The `*_SWD.hex` files also contain Nordic's S140 SoftDevice, under [Nordic's licence](LICENSE-SoftDevice-Nordic.txt).
