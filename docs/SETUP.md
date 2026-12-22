# Setup and configuration

1. Create a device in ESPHome and use `config/esp32-media-player.yaml` as the starting point.
2. Use your existing ESPHome secrets for Wi-Fi, API encryption and fallback access point credentials. Do not publish real credentials.
3. Set the `ha_media_player_entity` substitution to your actual Home Assistant media player entity ID. This single setting supplies the metadata and progress sensors used by the OLED.
4. Check ESPHome compatibility of the Sendspin/media-source components and install the required versions or external components if your setup requires them.
5. Confirm PSRAM detection, I²S pin wiring, OLED address and the GPIO11 jack detection polarity.
6. Flash via USB first; verify logs and each control before relying on OTA or automatic deep sleep.

## Behavior and caveats
- Audio output: stereo, 48 kHz, 16-bit I²S.
- Initial volume: 80%; configured minimum 4%, maximum 96%.
- The announcement mixer reduces the media input by 40 dB while announcing, then restores it.
- Plug removal starts a 10-minute timer to deep sleep; wake is configured on GPIO11. Verify actual wake behavior on your board.
- Memory metrics are published every 15 seconds. The PSRAM display unit is MB (not mB).
- The original code uses `on_client_connected` to initiate sleep if no plug is present; consider whether this suits your network workflow.

## Release checklist
- [ ] Compile on the ESPHome version you intend to support
- [ ] Test with the actual PCM5102A and OLED
- [ ] Verify metadata/progress Home Assistant entity IDs
- [ ] Check mute, volume, jack polarity and deep-sleep wake
- [ ] Add original upstream GPL license text and preserve upstream notices
- [ ] Remove personal credentials, tokens and identifying details
- [ ] Add photos and a tested wiring diagram when available
