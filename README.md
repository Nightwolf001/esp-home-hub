# esp-home-hub

A DIY smart home assistant and family intercom: ESP32 room terminals (mic, speaker, camera) talking to a hub that does the thinking.

The ESP-IDF learning that feeds this project lives in [esp-in-a-flash](https://github.com/Nightwolf001/esp-in-a-flash).

## Layout

| Path | What lives there |
|---|---|
| `firmware/` | The room terminal firmware (ESP-IDF) |
| `hub/` | The Node service the terminals talk to |

## Hardware on hand

- 2 x DFRobot ESP32-S3 AI Camera Module (DFR1154)
- 1 x 5W 4 ohm speaker
- 1 x CYD ESP32 2.8" resistive touch display (E32R28T)
