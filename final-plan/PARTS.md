# Parts to Buy (scratch-built wheeled rover)

**Budget sheet:** every price is in [budget.csv](budget.csv). It opens in Excel or Google Sheets for budget requests. A `phase` column splits it: **phase 1 (lidar system only) = $150.95 + €16.89**, phase 2 = the rover, and the JPL OSR upgrade as a later line.

**Key takeaway:** the must-buy parts with checked prices total **$502.36 + €29.99** (prices read 2026-12-01). The four motors are the biggest cost ($215.80). The lidar is next ($99.95). Arduino's store lists prices in euros incl. VAT. A few cheap items are "price not checked"; get a quote for those.

## Kit or scratch? (author analysis)
- **Scratch build, with wheels (chosen).** You design the frame in CAD and 3D-print it. You choose and wire every motor. You learn CAD, tolerances, power and drivetrain. It costs more, mostly because of motors with encoders.
- **Tracks from scratch: not recommended.** Track tension, links that slip off, and custom sprockets eat weeks before any lidar work.
- **Kit (Devastator, $84.90 [F3]):** cheapest and fastest. It's kept in the budget sheet as an "alternative" row if the budget request comes back small.

## Must buy
| Part | Qty | Why | Unit price | Source |
|---|---|---|---|---|
| [Slamtec RPLIDAR A1](https://www.adafruit.com/product/4010) | 1 | 360° laser scanner; USB dongle included | $99.95 | [F1] |
| [Pololu 25D 12V 47:1 gearmotor, 48 CPR encoder](https://www.pololu.com/product/4865) | 4 | One per wheel. 170 RPM, 1.8 A stall. Encoders count wheel turns for odometry. 4 mm D-shaft | $53.95 | [F22] |
| [Pololu 25D bracket pair](https://www.pololu.com/product/2676) | 2 | Bolt motors to your printed frame (M3) | $10.95 | [F23] |
| [Pololu 80×10 mm wheel 2-pack](https://www.pololu.com/product/3690) | 2 | Fits the 4 mm D-shaft directly; no hub needed | $11.95 | [F24] |
| [Pololu DRV8874 motor driver](https://www.pololu.com/product/4035) | 2 | One per side; each drives 2 motors. 4.5–37 V, 2.1 A continuous, 3.3 V logic OK, current-sense pin for jam detection | $11.94 | [F25] |
| [Adafruit 8×AA holder with switch](https://www.adafruit.com/product/875) | 1 | Motor battery: 9.6 V NiMH or 12 V alkaline. The switch is your motor kill switch | $5.95 | [F26] |
| [Adafruit BNO085 IMU (Qwiic)](https://www.adafruit.com/product/4754) | 1 | Heading, keeps the map straight; no soldering | $29.50 | [F6] |
| [Logitech C270 webcam](https://www.logitech.com/en-us/products/webcams/c270-hd-webcam.960-000694.html) | 1 | Live video for the pilot; person detection. 720p, 55° view | $29.99 list | [F27] |
| [Prusament PLA, 1 kg](https://www.prusa3d.com/product/prusament-pla-prusa-galaxy-black-1kg/) | 1 | Frame material. Skip if a campus makerspace supplies filament | $29.99 | [F30] |
| [SparkFun multimeter](https://www.sparkfun.com/products/12966) | 1 | Check voltages before connecting | $21.50 | [F10] |
| [Arduino Modulino Distance](https://store.arduino.cc/products/modulino-distance) | 1 | Front safety stop, Qwiic | €13,10 | [F8] |
| [Arduino USB-C Hub 8-in-1](https://store.arduino.cc/products/usb-c-hub-8-in-1) | 1 | Lidar + webcam plug in; passes PD power to the board | €16,89 | [F9] |

**Price not checked:** USB-C PD power bank, 8 AA NiMH batteries + charger, M3 screw/nut/heat-set insert kit, wire and jumpers.

## Ways to cut cost
- Put encoders on only 2 motors (one per side). Pololu sells the same motor without an encoder as item #3229 [F22]; I did not check its price.
- Use the Devastator kit instead of the 4 motors + brackets + wheels + filament ($291.59 of rows → $84.90). You lose the CAD part of the project.
- The C270 was on sale for $19.99 on 2026-12-01 [F27]; the sheet uses the $29.99 list price to be safe.

## Watch out
- **Stock:** on 2026-12-01 the Adafruit 8×AA holder and the Prusament filament were listed out of stock [F26][F30]. Pololu items were listed with backorders allowed [F22]. Order early or swap for equivalents.
- **Encoder voltage:** the encoders need 3.5–20 V [F22], so power them from 5 V. Then **measure the A/B output with your multimeter** before connecting it to the UNO Q. If it reads ~5 V, add a resistor voltage divider. Check the UNO Q pinout for the safe input voltage.
- **Driver current:** two motors in parallel stall at about 2 × 1.8 A = 3.6 A [F22], under the DRV8874's 4.4 A default limit [F25]. Still, cut power in code if the current-sense pin reads high for more than a second (author analysis).
- **Old parts not needed now:** the TB6612 and 4×AA holder from the first plan are too weak for 4 motors and too low-voltage for 12 V motors.
