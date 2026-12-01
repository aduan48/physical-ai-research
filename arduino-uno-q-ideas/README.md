# Arduino UNO Q (4GB) Project Ideas

Six AI projects for the UNO Q, from easy to hard: two of each. Each one is a small, hands-on version of an opportunity in this repo's research (`research/opportunities.csv`). So every build is also a prototype you can show to a Maine partner.

Facts about the board are cited `[A#]` (list at the bottom). Part suggestions with no citation are my own judgment. **I did not get prices**: the Arduino store blocked automated requests. Check prices yourself before you buy.

## Why this board fits AI projects
The UNO Q has two brains on one board [A1][A2]:

| Part | What it is | What you use it for |
|---|---|---|
| Linux side (MPU) | Qualcomm Dragonwing QRB2210, 4× Cortex-A53 @ 2.0 GHz, Debian Linux [A2] | Python, cameras, AI models, web dashboards |
| Microcontroller (MCU) | STM32U585, Cortex-M33 up to 160 MHz, runs Arduino sketches on Zephyr [A2] | Sensors, motors, LEDs, exact timing |
| Bridge | Built-in RPC link between the two [A2] | Sketch sends sensor data to Python; Python sends commands to the sketch |
| On board | 8×13 LED matrix, 4 RGB LEDs, Qwiic connector, Wi-Fi 5, Bluetooth 5.1, 7–24 V input [A1][A2] | Displays, plug-in sensors, alerts |

Your 4GB version is the one Arduino recommends for running the board as a standalone computer with monitor and keyboard [A1][A2].

**Bricks are the shortcut.** Arduino App Lab ships ready-made Python "Bricks" [A1]. The list includes: `object_detection`, `video_objectdetection`, `image_classification`, `pose_estimation`, `keyword_spotting`, `asr` (speech to text), `llm` (local language model), `vlm`, `tts`, `vibration_anomaly_detection`, `visual_anomaly_detection`, `telegram_bot`, `web_ui`, `dbstorage_sqlstore`, `weather_forecast` [A3]. Some run Edge Impulse models, so you can train your own model and drop it in [A4][A5]. The `llm` and `asr` bricks run locally, with no internet [A6][A7].

## How every project works (the pattern)
1. The **sketch** (MCU) reads a sensor or drives a motor.
2. It calls `Bridge.notify("name", values...)` to push data to Python [A8].
3. **Python** registers that name with `Bridge.provide("name", function)`, feeds data into a Brick, and reacts [A8].
4. Python shows results with the `web_ui` Brick, or sends a phone alert with `telegram_bot` [A8][A9].

Learn this once on the first project. Every other project reuses it.

## Day-one setup (1 evening)
- **Install App Lab** on your Mac (macOS 11+) [A1].
- **Plug in** the board by USB-C. Run the built-in Blink example, then the LED matrix example [A10].
- **Buy a USB-C hub with Power Delivery (PD)**. You need it for a webcam or mic. Without PD power the board will not boot in standalone mode [A1][A7].
- **Run one AI example unchanged** before you write any code: `video-generic-object-detection` with a USB webcam [A10].

## Shopping list
Each folder has its own linked parts list. Buy these two first, since almost every project needs them: [Arduino 8-in-1 USB-C Hub](https://store.arduino.cc/products/usb-c-hub-8-in-1) and a [Logitech C270 webcam](https://www.logitech.com/en-us/products/webcams/c270-hd-webcam.960-000694.html). A [basic multimeter](https://www.sparkfun.com/products/12966) is the best tool you can own.

## The projects
| Folder | Projects | Time |
|---|---|---|
| [easy/](easy/README.md) | E1 "Hey Arduino" weather buddy · E2 machine "sick sound" detector | a weekend each |
| [medium/](medium/README.md) | M1 Maine bird-feeder species cam · M2 dining-hall plate-waste scale | 3–6 weeks each |
| [hard/](hard/README.md) | H1 talk-to-it robot rover · H2 private fall-alert room monitor | a semester each |

Each folder has the full walkthrough, what you'll learn, and a parts list with links.

## Learning and portfolio
Each project has a **You'll learn** line and a **Do by hand** step, so you build real coding and hardware skill, not just stack Bricks. See [LEARNING.md](LEARNING.md) for the skill path and how to turn each build into a portfolio piece.

## Suggested order
E2 → E1 → M1 → M2 → H2 or H1. E2 teaches Bridge + Bricks + alerts in one weekend. Everything after reuses it.

## Sources
- [A1] Arduino UNO Q product page, Arduino — https://www.arduino.cc/product-uno-q (accessed 2026-12-01). 2GB/4GB variants, 4GB recommended standalone, LED matrix, Qwiic, 7–24 V input, App Lab + Bricks, PD hub required, App Lab on macOS 11+.
- [A2] Arduino UNO Q docs, Arduino — https://docs.arduino.cc/hardware/uno-q/ (accessed 2026-12-01). QRB2210 and STM32U585 specs, Debian, Wi-Fi 5/BT 5.1, Bridge RPC, standalone SBC use. Page partly read (truncated).
- [A3] `arduino/app-bricks-py` repo, list of Bricks — https://github.com/arduino/app-bricks-py/tree/main/src/arduino/app_bricks (accessed 2026-12-01).
- [A4] Vibration Anomaly Detection example + Brick README — https://github.com/arduino/app-bricks-examples/tree/main/inspirational/common/vibration-anomaly-detection (accessed 2026-12-01). Modulino Movement, Edge Impulse model, threshold slider.
- [A5] Video Object Detection Brick README — https://github.com/arduino/app-bricks-py/tree/main/src/arduino/app_bricks/video_objectdetection (accessed 2026-12-01). USB camera, callbacks, custom Edge Impulse models.
- [A6] LLM Brick README — https://github.com/arduino/app-bricks-py/tree/main/src/arduino/app_bricks/llm (accessed 2026-12-01). Local models (Qwen, Gemma).
- [A7] ASR Brick README — https://github.com/arduino/app-bricks-py/tree/main/src/arduino/app_bricks/asr (accessed 2026-12-01). Offline Whisper, USB mic, PD hub tip.
- [A8] Vibration example code (`sketch.ino`, `python/main.py`) — same repo as [A4]. `Bridge.notify`, `Bridge.provide`, `web_ui`.
- [A9] Telegram Bot Brick README — https://github.com/arduino/app-bricks-py/tree/main/src/arduino/app_bricks/telegram_bot (accessed 2026-12-01).
- [A10] `arduino/app-bricks-examples` repo, example list — https://github.com/arduino/app-bricks-examples (accessed 2026-12-01).
- [A11] Pose Estimation Brick README — https://github.com/arduino/app-bricks-py/tree/main/src/arduino/app_bricks/pose_estimation (accessed 2026-12-01).
