# Third-party notices

The SteamyPlayer-ESP firmware is built with the open-source software listed below. Each part remains under its own licence, and nothing in the SteamyPlayer-ESP licence restricts the rights these licences give you.

| Component | Used for | Licence |
|---|---|---|
| Arduino core for ESP32 (Espressif Systems), version 3.3.13 – includes the SD, FS, SPI, Preferences and Update libraries | Core runtime, SD card, settings, firmware update | GNU Lesser General Public License v2.1 (LGPL-2.1) |
| ESP-IDF (Espressif Systems) and the components it includes (FreeRTOS, newlib and others) | Operating system and hardware drivers | Apache License 2.0; components under their own licences (MIT, BSD and others) as listed in ESP-IDF's COPYRIGHT file |
| miniz / tinfl (Rich Geldreich) | Unpacking compressed UEF, CSW and TZX data | Public domain |
| TFT_eSPI 2.5.43 (Bodmer) | Display driver and graphics | FreeBSD (BSD 2-Clause) licence; includes code from Adafruit_ILI9341 (MIT) and Adafruit_GFX (BSD) |
| TFT_eWidget 0.0.5 (Bodmer) | Signal meter | 0BSD |
| Tektur Medium font (The Tektur Project Authors, https://github.com/hyvyys/Tektur) | Headings on screen (converted to a bitmap font) | SIL Open Font License 1.1 – licence text included: [licenses/Tektur-OFL.txt](licenses/Tektur-OFL.txt) |

The full licence texts are in the [licenses](licenses/) folder.

## LGPL-2.1: Arduino core for ESP32

The firmware is statically linked with the Arduino core for ESP32, which is licensed under the LGPL-2.1. As the LGPL requires:

- **Source code of the library:** the exact version used (3.3.13) is available from https://github.com/espressif/arduino-esp32. Steamy's Retro Lab has not modified it.
- **Relinking:** on request, Steamy's Retro Lab will provide the SteamyPlayer-ESP firmware in object-code form, so that it can be relinked with a modified version of the library. Write to: steamysretrolab@btinternet.com. This offer is valid for at least three years after the last unit of each firmware version was shipped.
