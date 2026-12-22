# ESP32-S3 Smart Media Player

**A DIY ESPHome network audio player with a 128×64 OLED interface, physical controls, and Home Assistant / Music Assistant integration.**

![ESPHome](https://img.shields.io/badge/ESPHome-ESP32--S3-03A9F4) ![Audio](https://img.shields.io/badge/audio-I%C2%B2S%2048kHz-green) ![License](https://img.shields.io/badge/license-GPL--3.0-blue)

> **Project status:** Working on the author's hardware. Public configuration is a sanitized starting point; verify pins, entity IDs, and your ESPHome version before flashing. Photos and enclosure files may be added later.

## Highlights

- ESP32-S3 DevKitC-1 N16R8 + PCM5102A stereo I²S DAC
- ESPHome `speaker_source` media player with HTTP and Sendspin sources
- 128×64 SSD1306 OLED showing artist/title, marquee scrolling, playback progress and volume
- Rotary encoder volume control and dedicated mute button
- WS2812 onboard LED: green playing, blue announcement, red muted
- Announcement ducking through an audio mixer
- Audio jack detection with 10-minute delayed deep sleep and wake pin
- Home Assistant sensors for internal SRAM, PSRAM, IRAM and largest allocation block

## Hardware

See [hardware and wiring](docs/HARDWARE.md). The configuration targets an **ESP32-S3-DevKitC-1 N16R8** with **PCM5102A DAC**. A compatible SSD1306 OLED, rotary encoder, mute switch and jack detection circuit are also required for the complete build.

## Getting started

1. Install ESPHome and connect your ESP32-S3 to your computer.
2. Configure your own Wi-Fi and API credentials using the standard ESPHome `!secret` references.
3. Review `config/esp32-media-player.yaml` and set `ha_media_player_entity` to your Home Assistant media player entity ID.
4. Verify the hardware pinout and your installed ESPHome component versions. The configuration uses `sendspin`, `media_source`, `speaker_source` and related components whose availability may vary by release.
5. Compile and flash through ESPHome, then add the device to Home Assistant.
6. Test audio, display, rotary encoder, mute, jack detection and deep sleep before enclosing the hardware.

See [configuration and setup](docs/SETUP.md) for details and important safety notes.

## Controls and display

- **Encoder clockwise / counterclockwise:** volume up / down (configured in 1% increments).
- **Mute button:** toggles mute.
- **OLED:** title and artist scroll if longer than the screen width; progress bar and elapsed/total time appear when available; volume appears briefly after changes.
- **LED:** red for mute, blue for announcement, green for playback, off otherwise.
- **Jack detection:** removing the plug starts a 10-minute sleep countdown; reconnecting cancels it.

## Credits and license

This project began from the ESP32-S3 + PCM5102A concept and base code in [cofw2005/ha-simple-media-player](https://github.com/cofw2005/ha-simple-media-player). Many additions and customizations were subsequently developed for this build, including the display, physical controls and status/monitoring features. Thank you to the original author and the ESPHome community.

The upstream project is **GPL-3.0 licensed**. If distributing adapted upstream code, retain its copyright notices and distribute under the applicable GPL terms. **Before public release, copy the upstream LICENSE file and any required copyright notices into this repository**; this package intentionally does not claim that attribution review is complete.

## Known publication checks

- This package is prepared from the code shared in conversation; it has **not been compiled or hardware-tested** here.
- The supplied display lambda contained an apparent transcription/syntax issue (`auto regel = & {`); the sanitized YAML uses a conventional capturing lambda.
- Your original Home Assistant entity ID is replaced by a placeholder. Set it for your installation.
- Add photos, a tested bill of materials, and an exact ESPHome version when available.
