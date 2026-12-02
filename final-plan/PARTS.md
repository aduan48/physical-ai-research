# Parts to Buy (on top of the Arduino UNO Q 4GB)

**Budget sheet:** every price below is also in [budget.csv](budget.csv). It opens in Excel or Google Sheets for budget requests.

**Key takeaway:** the must-buy list is **$245.75 + €29.99** (about 8 parts). The lidar is 40% of it. Prices were read from each store page on 2026-12-01 [F#]. Arduino's store shows euros incl. VAT; your US price may differ. Items marked "price not checked" you can source anywhere.

## Must buy
| # | Part | Why you need it | Price | Source |
|---|---|---|---|---|
| 1 | [Slamtec RPLIDAR A1](https://www.adafruit.com/product/4010) | The 360° laser scanner. Comes with a USB-serial dongle, so it plugs into the hub | $99.95 | [F1] |
| 2 | [DFRobot Devastator tank, metal gear motor](https://www.dfrobot.com/product-1477.html) | Tracks climb over small debris and cables better than wheels (author analysis). 3 kg payload | $84.90 | [F3] |
| 3 | [Adafruit TB6612 motor driver](https://www.adafruit.com/product/2448) | Lets the UNO Q's pins control motor speed and direction | $6.95 | [F5] |
| 4 | [Adafruit BNO085 IMU (Qwiic)](https://www.adafruit.com/product/4754) | Knows which way the rover is turned. Keeps the map from bending. Plugs into the UNO Q's Qwiic port, no soldering | $29.50 | [F6] |
| 5 | [Arduino Modulino Distance](https://store.arduino.cc/products/modulino-distance) | Front "about to hit something" sensor for the safety stop | €13,10 | [F8] |
| 6 | [Arduino USB-C Hub 8-in-1](https://store.arduino.cc/products/usb-c-hub-8-in-1) | Lidar + webcam plug in here; the hub passes power from the power bank to the board | €16,89 | [F9] |
| 7 | [Adafruit 4×AA holder with switch](https://www.adafruit.com/product/830) | Separate motor battery: ~6 V, matches the motors' 6 V rating | $2.95 | [F7][F3] |
| 8 | [SparkFun basic multimeter](https://www.sparkfun.com/products/12966) | Check every voltage before you plug anything in | $21.50 | [F10] |
| | **Total** | | **$245.75 + €29.99** | |

## Also needed (price not checked)
- **USB-C PD power bank** that the hub can pass through. Powers the board, lidar and webcam. Without PD power the UNO Q won't boot standalone [A1].
- **AA batteries** (NiMH rechargeables are cheaper long-term).
- Jumper wires, a small breadboard, M3 standoffs and screws, zip ties, double-sided foam tape.
- Something flat on top of the tank (a cut piece of plywood or acrylic) to mount the lidar high and level.

## Nice to have
| Part | Why | Price |
|---|---|---|
| [Logitech C270 webcam](https://www.logitech.com/en-us/products/webcams/c270-hd-webcam.960-000694.html) | Stretch goal: spot people and photograph what the rover found | not checked |
| [Devastator, plastic gear version](https://www.dfrobot.com/product-1219.html) | Saves $15 vs. #2. Fine on flat indoor floors | $69.90 [F4] |
| [Adafruit Mini Round Robot Chassis](https://www.adafruit.com/product/3216) | Cheapest start for desk tests only; too small for debris | $19.95 [F21] |

## Watch out
- **Motor current vs. driver.** The metal motors draw up to 2.3 A when stalled [F3]. The TB6612 is rated 1.2 A continuous per channel, 3 A for ~20 ms [F5]. If the tracks jam, the driver can overheat. Fix: ramp speed up slowly, and cut power in code if the rover is commanded to move but the IMU says it isn't (author analysis). If this becomes a problem, upgrade to a bigger driver.
- **Cheaper lidar?** Time-of-flight lidars like the LD19 exist for similar money, but the Waveshare page lists it as discontinued [F20]. The RPLIDAR A1 has an official ROS 2 driver [F15], which matters more than a few dollars.
- **Logic levels.** TB6612 accepts 2.7–5 V logic [F5]. Check the UNO Q pinout before wiring.
