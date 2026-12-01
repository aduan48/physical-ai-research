# Medium projects (3–6 weeks each)

Here you train your own AI model and, in M2, build your own sensor circuit. This is the level that starts to look strong in a portfolio.

## Parts to buy
Every link below was checked and loaded on 2026-12-01. **Prices are not listed** — check them at checkout. Citations `[A#]` are in [../README.md](../README.md#sources). Everything needs the [UNO Q 4GB](https://store-usa.arduino.cc/products/uno-q-4gb) you already have, plus a USB-C PD power supply.

| Part | For | Needed? |
|---|---|---|
| [Arduino 8-in-1 USB-C Hub](https://store.arduino.cc/products/usb-c-hub-8-in-1) (has PD) [A1][A7] | M1, M2 | Yes |
| [Logitech C270 HD Webcam](https://www.logitech.com/en-us/products/webcams/c270-hd-webcam.960-000694.html) (camera + built-in mic, one USB plug) | M1, M2 | Yes |
| [Edge Impulse](https://edgeimpulse.com/) (free account; trains the custom models) | M1, M2 | Yes (software) |
| [Adafruit Strain Gauge Load Cell, 5 kg](https://www.adafruit.com/product/4541) | M2 | Yes |
| [Adafruit HX711 24-bit ADC](https://www.adafruit.com/product/5974) or [SparkFun HX711 Load Cell Amplifier](https://www.sparkfun.com/products/13879) | M2 | Yes, pick one |
| [Adafruit Half-Size Breadboard](https://www.adafruit.com/product/64) | M2 | Yes |
| [Adafruit Male/Male Jumper Wires](https://www.adafruit.com/product/758) | M2 | Yes |
| [SparkFun Digital Multimeter – Basic](https://www.sparkfun.com/products/12966) | M2 | Yes, for calibration and wiring checks |

Also: a USB-C PD power bank for the hub if you run the board away from a wall plug (H1 needs one).

## M1. Maine bird-feeder species cam
**What it does:** A webcam watches a feeder. It spots birds, names the species (chickadee, blue jay, nuthatch…), saves a photo, logs counts, and texts you rare visitors.
**AI:** Object detection to find birds, then your own species classifier trained in Edge Impulse [A3][A5].
**Links to research:** environmental monitoring; the same camera + custom model pipeline as EN-2 (fish counting at Kennebec dams).
**Extra gear:** USB webcam, PD hub, a feeder near a window (shoot through glass in winter; keeps the board warm and dry).
**Walkthrough:**
1. Start from the `video-generic-object-detection` example. Check whether its default model has a "bird" label. If not, train a "bird / no bird" model first.
2. Collect photos: 50–100 per species from your own feeder. Label them in Edge Impulse. Train a small image classifier.
3. Chain it: on "bird" detected, crop the box and run your species classifier.
4. Log each sighting to `dbstorage_sqlstore` [A3]. Show daily counts in `web_ui`.
5. Telegram alert with photo for species you mark as rare [A9].
**You'll learn:** dataset collection and labeling, training and testing an image model, a two-stage vision pipeline, SQL. **Do by hand:** report your model's accuracy and confusion matrix on photos it never saw.
**Time:** 3–4 weeks (most of it is collecting and labeling photos).

## M2. Dining-hall plate-waste scale + camera
**What it does:** A plate goes on a scale. The camera classifies what food is left (pasta, salad, meat…). The board logs grams wasted per food type.
**AI:** Custom image classifier [A3][A5]. The scale runs on the MCU, the camera on Linux. This uses both brains.
**Links to research:** COL-1 (food waste in Colby dining) is this exact idea at full scale.
**Extra gear:** load cell (5 kg) + HX711 amplifier board, a flat platform, webcam on a small arm above it.
**Walkthrough:**
1. Wire the HX711 to the MCU. Calibrate with known weights. This step matters: an uncalibrated scale makes all your data wrong.
2. Sketch sends `Bridge.notify("weight", grams)` when the reading is stable [A8].
3. Python: when weight appears, grab a frame and classify it.
4. Store `(time, food_class, grams)` in SQLite. Plot waste by category in `web_ui`.
5. Test on your own plates first. Only take it to a dining hall with Colby Dining's permission, and point the camera at the plate only, never at people.
**You'll learn:** load cells and Wheatstone bridges, amplifier boards, calibration, linking two processors. **Do by hand:** write your own HX711 read function from the datasheet timing diagram instead of using a library.
**Time:** 4–6 weeks.
