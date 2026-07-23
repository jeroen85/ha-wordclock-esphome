# Home Assistant Wordclock for ESPHome

ESPHome configuration for a Dutch word clock with 114 SK6812 RGBW LEDs, an LDR for automatic brightness, date display, two minute modes and an optional color cycle.

This version replaces the removed ESPHome `custom_component` implementation with native components:

- ESP32 with ESP-IDF
- `esp32_rmt_led_strip` for the SK6812 strip
- an `addressable_lambda` effect for the clock rendering
- Home Assistant time with SNTP fallback

## Hardware

The supplied configuration targets:

- Wemos D1 Mini ESP32
- 114 SK6812 RGBW LEDs on GPIO27
- LDR voltage divider on GPIO35

Do not power 114 LEDs from the ESP32 board. Use a suitable fused 5 V supply, connect the grounds, and preferably use a 3.3 V-to-5 V logic level shifter on the LED data line. Keep GPIO35 below 3.3 V. The startup test drives one color channel at a time with the strip limited to 10% master brightness. This startup limit does not cap normal manual or LDR-controlled output, which can still reach 100%.

The former ESP8266 firmware cannot be updated to this ESP32 build over OTA; the ESP32 must be flashed over USB for the first installation.

## Installation

1. Install ESPHome 2026.6.2 or newer.
2. Copy `secrets.yaml.example` to `secrets.yaml`.
3. Fill in the Wi-Fi, static IP, API and OTA values.
4. Generate the API encryption key with:

   ```sh
   openssl rand -base64 32
   ```

5. Validate and flash:

   ```sh
   esphome config wordclock.yaml
   esphome run wordclock.yaml
   ```

If a static IP is not wanted, remove the complete `manual_ip` block. With the supplied static configuration, the router is the primary DNS resolver and `1.1.1.1` is the fallback for SNTP lookups. Change `dns2` if external DNS is blocked on the local network.

## Startup behavior

At boot, the LED buffer is first cleared at 1%. The original red, green, blue and white LED test then runs as a non-blocking animation at 10% master brightness. A six-second fail-safe prevents the startup sequence from waiting indefinitely. After the test, automatic mode starts at 50%; the measured brightness takes over once both time and the first valid LDR reading are available. LED 0 blinks while time is invalid.

Home Assistant is the primary time source. SNTP remains available if Home Assistant is offline. Wi-Fi and API connection loss do not force periodic reboots, so the clock keeps running from SNTP or its already synchronized system clock. Bluetooth proxy support is enabled; remove `bluetooth_proxy` and `esp32_ble_tracker` if it is not needed.

## Calibration

The included LDR calibration maps 0.07 V to 1% and 1.0 V to 100%. Adjust the `calibrate_linear` points in `wordclock.yaml` to measurements from your own voltage divider and room lighting.
