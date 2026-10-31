# ExpressLRS Backpack

[![Release](https://img.shields.io/github/v/release/ExpressLRS/Backpack?include_prereleases)](https://github.com/ExpressLRS/Backpack/releases)
[![License](https://img.shields.io/github/license/ExpressLRS/Backpack)](https://github.com/ExpressLRS/Backpack/blob/master/LICENSE)
[![Chat](https://img.shields.io/discord/596350022191415318)](http://discord.gg/dS6ReFY)
[![Open Collective backers](https://img.shields.io/opencollective/backers/expresslrs?label=Open%20Collective%20backers)](https://opencollective.com/expresslrs)

The ExpressLRS Backpack adds ESP-NOW–based wireless communication between ExpressLRS TX modules and compatible FPV hardware, allowing for remote configuration, control, and telemetry exchange. Developed and maintained by **ExpressLRS LLC** and its passionate open source community, working together to advance reliable, high-performance radio control technology.

ExpressLRS Backpack is developed and maintained by **ExpressLRS LLC** and its passionate open source community, working together to advance reliable, high-performance radio control technology.

## HDZero goggle backpack

This fork adds features for the ESP32 backpack built into HDZero goggles: HDZero Goggle, Goggle 2 and Box Pro. All three use the same file.

### Updating the goggle backpack

1. Download `firmware.bin` from the [latest release](https://github.com/LVTY-AI/Backpack/releases/latest).
2. Copy it to a folder named `ELRS` at the root of the goggle's SD card, so the file is `ELRS/firmware.bin`.
3. Put the card in the goggle, open Firmware and select Update ESP32.

### Radio side

Releases include the goggle backpack only. Some goggle features also need this firmware on your radio's TX backpack; the goggle firmware's release notes say which. Build it for your module with [PlatformIO](https://platformio.org/):

1. Clone this repository and check out the latest release tag (`ripples-bp-v…`).
2. Pick your module's environment in `targets/txbp_esp.ini`: `ESP_TX_Backpack_*` for an ESP8285 backpack, `ESP32C3_TX_Backpack_*` for an ESP32-C3 one. The suffix sets how it is flashed: `via_UART` over a USB-serial adapter, `via_ETX` through an EdgeTX radio's USB port, `via_PASSTHRU` through the TX module's USB port, `via_WIFI` over Wi-Fi to the backpack at `elrs_txbp.local`.
3. Run `pio run -e <environment> -t upload`.

## What is a "TX Backpack"?

Some of the ExpressLRS TX modules include an additional ESP8285 chip, which lets us communicate wirelessly with other ESP8285 enabled devices using a protocol called espnow. We call this chip the "TX-Backpack". The aim of the TX-Backpack is to allow wireless communication between ExpressLRS, and other FPV related devices for command and control, or for querying config.

## Sounds interesting... What type of FPV devices can it talk to?
 A prime use case is your video receiver module (or VRX). Currently there aren't many VRX modules that have an ESP8285 built in to allow them to communicate with ExpressLRS, so in most cases you need to add your own. A small ESP based receiver can be "piggybacked" onto your VRX module, which allows ExpressLRS to control the band and channel that your goggles are set to. We call this device the "VRX-Backpack". 

## Wow cool, so I'll be able to control the module via ELRS!? Which VRX modules does it work with?
The list of supported modules can be found on the wiki:
https://github.com/ExpressLRS/Backpack/wiki

## Great! I use one of the supported modules. How do I get a VRX-Backpack?
There are a few different options for both DIY or compatible off the shelf backpacks... check the wiki for the current list:
https://github.com/ExpressLRS/Backpack/wiki
