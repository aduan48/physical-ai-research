# Easy projects (a weekend each)

Start here. Both projects mostly run Arduino's own examples, then you change them. You learn the core pattern (sketch → Bridge → Python → Brick) that every harder project reuses.

## Parts to buy
Every link below was checked and loaded on 2026-12-01. **Prices are not listed** — check them at checkout. Citations `[A#]` are in [../README.md](../README.md#sources). Everything needs the [UNO Q 4GB](https://store-usa.arduino.cc/products/uno-q-4gb) you already have, plus a USB-C PD power supply.

| Part | For | Needed? |
|---|---|---|
| [Arduino 8-in-1 USB-C Hub](https://store.arduino.cc/products/usb-c-hub-8-in-1) (has PD) [A1][A7] | E1 | Yes |
| [Logitech C270 HD Webcam](https://www.logitech.com/en-us/products/webcams/c270-hd-webcam.960-000694.html) (camera + built-in mic, one USB plug) | E1 (mic) | Yes, or the mic below |
| [Adafruit Mini USB Microphone](https://www.adafruit.com/product/3367) | E1 | Alternative to the webcam |
| [Arduino Modulino Movement](https://store.arduino.cc/products/modulino-movement) [A4] | E2 | Yes |
| [SparkFun Qwiic Cable 100 mm](https://www.sparkfun.com/products/14427) (only if your Modulino did not come with one) | E2 | Maybe |
| [Arduino Modulino Buzzer](https://store.arduino.cc/products/modulino-buzzer) (plugs into Qwiic, no soldering) | E2 | Optional local alarm |
| [SparkFun Digital Multimeter – Basic](https://www.sparkfun.com/products/12966) | Both | Strongly recommended |

Also: a USB-C PD power bank for the hub if you run the board away from a wall plug (H1 needs one).

## E1. "Hey Arduino" Waterville weather buddy
**What it does:** Say a wake word. The LED matrix shows tomorrow's Waterville weather as an icon (snow, rain, sun).
**AI:** On-device keyword spotting [A3].
**Extra gear:** USB mic or webcam mic, PD hub.
**Walkthrough:**
1. Run the `keyword-spotting` and `weather-forecast` examples on their own first [A10].
2. Merge them: when the keyword fires, call the weather Brick for Waterville.
3. Map the forecast to 3–4 icons. Send the icon name to the sketch over Bridge; the sketch draws it on the 8×13 matrix (copy from the `led-matrix-painter` example [A10]).
4. Stretch: add a "snow day?" icon when snowfall is forecast.
**You'll learn:** C++ sketch basics, drawing to an LED matrix with bitmaps, calling a web API from Python, your first Bridge message. **Do by hand:** draw your own icons as 8×13 bit arrays instead of copying.
**Time:** a weekend.

## E2. Laundry or machine "sick sound" detector
**What it does:** Stick an accelerometer on a dorm fan, washer, or 3D printer. It learns what "normal" vibration feels like and texts you when something is off, or when the cycle is done.
**AI:** Edge Impulse anomaly detection model via the `vibration_anomaly_detection` Brick [A4].
**Links to research:** a toy version of FOR-4 (predictive maintenance for paper mills).
**Extra gear:** Modulino Movement + Qwiic cable [A4].
**Walkthrough:**
1. Run Arduino's `vibration-anomaly-detection` example on a desk fan as-is [A4].
2. Tap the fan or block a blade. Watch the anomaly score jump on the web dashboard.
3. Add the `telegram_bot` Brick so an anomaly sends a message to your phone [A9].
4. Move it to a real machine. Tune the threshold slider until false alarms stop.
**You'll learn:** I2C, accelerometer axes and units (g vs m/s²), sampling rate, what an anomaly score is. **Do by hand:** read raw IMU registers once without the Modulino library, then train your own anomaly model in Edge Impulse instead of the stock one.
**Time:** a weekend.
