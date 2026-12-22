# Hardware and wiring

## Confirmed hardware
- ESP32-S3-DevKitC-1 N16R8 (16 MB flash, 8 MB octal PSRAM)
- PCM5102A external stereo I²S DAC
- SSD1306 128×64 I²C OLED at `0x3C`
- Rotary encoder, mute pushbutton, plug detection input, onboard WS2812

## Pins from the supplied configuration

| Function | ESP32-S3 GPIO |
|---|---|
| I²C SDA / SCL | 8 / 9 |
| I²S LRCLK / BCLK / DOUT | 15 / 17 / 16 |
| Encoder A / B | 4 / 5 |
| Mute switch | 6 (pull-up, active low) |
| Plug detection and deep-sleep wake | 11 |
| Onboard WS2812 | 48 |

**Important:** These are firmware pin assignments, not a verified electrical wiring diagram. Confirm DAC power supply, logic levels, common ground, jack detection polarity, and wake behavior against your actual hardware before powering it. Do not connect headphones directly to an unamplified output unless supported by the DAC/output circuit.
