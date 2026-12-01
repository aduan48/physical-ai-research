# Hard projects (a semester each)

Several models, moving parts, and real testing. Do at least one easy and one medium project first.

## Parts to buy
Every link below was checked and loaded on 2026-12-01. **Prices are not listed** — check them at checkout. Citations `[A#]` are in [../README.md](../README.md#sources). Everything needs the [UNO Q 4GB](https://store-usa.arduino.cc/products/uno-q-4gb) you already have, plus a USB-C PD power supply.

| Part | For | Needed? |
|---|---|---|
| [Arduino 8-in-1 USB-C Hub](https://store.arduino.cc/products/usb-c-hub-8-in-1) (has PD) [A1][A7] | H1, H2 | Yes |
| [Logitech C270 HD Webcam](https://www.logitech.com/en-us/products/webcams/c270-hd-webcam.960-000694.html) (camera + built-in mic, one USB plug) | H1, H2 | Yes |
| [Adafruit Mini USB Microphone](https://www.adafruit.com/product/3367) | H1 | Optional, if the webcam mic is too far from you |
| [Adafruit Mini Round Robot Chassis Kit, 2WD with DC motors](https://www.adafruit.com/product/3216) | H1 | Yes |
| [Adafruit TB6612 Motor Driver Breakout](https://www.adafruit.com/product/2448) or [Arduino Motor Shield Rev3](https://store.arduino.cc/products/arduino-motor-shield-rev3) | H1 | Yes, pick one. Check it accepts the UNO Q logic voltage before buying |
| [Adafruit 6×AA Battery Holder, 5.5/2.1 mm plug](https://www.adafruit.com/product/248) (6×1.5 V = 9 V, inside the 7–24 V input range [A1]) | H1 | Yes, for the board. Check in the UNO Q docs where the 7–24 V input connects |
| [Adafruit 6 mm Tactile Buttons, 20-pack](https://www.adafruit.com/product/367) | H1 | Yes, for the hard-stop button |
| [Adafruit Half-Size Breadboard](https://www.adafruit.com/product/64) | H1 | Yes |
| [Adafruit Male/Male Jumper Wires](https://www.adafruit.com/product/758) | H1 | Yes |
| [SparkFun Digital Multimeter – Basic](https://www.sparkfun.com/products/12966) | H1 | Yes |
| [Arduino Modulino Buzzer](https://store.arduino.cc/products/modulino-buzzer) (plugs into Qwiic, no soldering) | H2 | Yes, or the piezo below |
| [Adafruit Piezo Buzzer PS1240](https://www.adafruit.com/product/160) | H2 | Alternative buzzer |

Also: a USB-C PD power bank for the hub if you run the board away from a wall plug (H1 needs one).

## H1. Talk-to-it robot rover
**What it does:** You say "go find the water bottle." The rover turns your speech into text, a local language model turns it into a plan, and the camera steers it to the object. No cloud.
**AI:** Three models on one board: `asr` (Whisper, offline) → `llm` (local Qwen/Gemma) → `video_objectdetection` [A6][A7][A5]. This is where 4GB of RAM helps.
**Links to research:** COL-4 (campus robots for public works), LOG-3 (warehouse robots).
**Extra gear:** 2-wheel robot chassis with DC motors, a motor driver (a shield or a driver board; check it works with the UNO Q's logic voltage before buying), a battery pack wired to the 7–24 V input [A1], a USB-C PD power bank for the hub, webcam + mic.
**Walkthrough:**
1. **Motors first, no AI.** Sketch exposes `forward`, `turn`, `stop` with `Bridge.provide` [A8]. Drive it from Python with keyboard keys.
2. **Vision.** Add `video_objectdetection`. Write "turn until the bottle's box is centered, drive until it's big, stop" [A5].
3. **Voice.** Add `asr`. Print what it hears.
4. **Brain.** Give the local `llm` a system prompt: "Reply only with JSON like `{"action":"find","object":"bottle"}`." Parse it and call step 2. Reject anything that is not valid JSON.
5. Add a hard stop: a physical button on the MCU that cuts the motors, no matter what the AI says.
**You'll learn:** motor drivers and PWM, separate motor vs logic power, wheel encoders, a feedback loop (PID), prompting an LLM to output strict JSON. **Do by hand:** write the PID steering loop yourself and plot its error over time.
**Time:** a semester. Expect the LLM to be slow; keep its job small (one short command).

## H2. Private fall-alert room monitor
**What it does:** A camera watches a room. If a person ends up lying on the floor and does not get up within ~60 s, it sends an alert. Video never leaves the board.
**AI:** `pose_estimation` (17 body keypoints per person, up to 10 people) plus your own "on the floor" rule or custom pose [A11].
**Links to research:** HC-2 (fall detection in nursing homes), one of the top-ranked opportunities.
**Extra gear:** wide-angle USB webcam, PD hub, a wall mount.
**Walkthrough:**
1. Run `pose_estimation` and print the keypoints.
2. Write the rule: hips and shoulders near the same height and near the floor line → "down". Start a timer.
3. If "down" lasts > 60 s: Telegram alert + LED matrix warning + buzzer on the MCU [A9].
4. Test with friends doing falls on a mattress. Count false alarms (sitting on the floor, bending to tie shoes). Tune.
5. Stretch: teach custom poses with training photos [A11].
6. Only test on yourself and willing friends. A real pilot needs a care facility partner and consent rules.
**You'll learn:** pose keypoints and geometry, state machines with timers, measuring false-alarm rate, privacy-by-design. **Do by hand:** write the "down" rule from keypoints yourself and report precision/recall on your test falls.
**Time:** a semester. The hard part is cutting false alarms, not the code.
