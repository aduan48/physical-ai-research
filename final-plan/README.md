# Final Plan: Search-and-Rescue Mapping Rover

**Key takeaway:** design and build (CAD + 3D print) a 4-wheel rover with two modes: you pilot it from your phone, or it explores on its own, into a space people can't easily enter (a mock collapsed room, a crawlspace, a dark basement). The app shows live video and a map that grows as the lidar scans, so a responder sees the space before anyone goes in. It runs on your Arduino UNO Q (4GB). Parts with checked prices cost **$502.36 + €29.99** (2026-12-01, [budget.csv](budget.csv)).

This replaces idea P1 (lidar SLAM rover) in [../arduino-uno-q-ideas/portfolio-standouts/](../arduino-uno-q-ideas/portfolio-standouts/README.md). Same core tech, different goal: not "map a hallway" but "map a space nobody can see into, and show it in a way a rescuer can use."

**Public build repo:** this plan is also published as its own repo, `sar-lidar-rover`, on GitHub. Update both copies, or treat that repo as the main one.

## Files in this folder
| File | What's in it |
|---|---|
| [budget.csv](budget.csv) | Budget sheet: every part, qty, price, link, date checked. Opens in Excel/Sheets |
| [PARTS.md](PARTS.md) | What to buy beyond the UNO Q, with checked prices and links |
| [HOW-LIDAR-WORKS.md](HOW-LIDAR-WORKS.md) | How lidar measures distance, how scans become a map, what SLAM is |
| [BUILD-GUIDE.md](BUILD-GUIDE.md) | CAD frame design, power, wiring, firmware, the pilot app with live video + map, auto-explore mode, and a 16-week plan |
| [UPGRADE-OSR.md](UPGRADE-OSR.md) | Later upgrade: move the lidar system onto NASA JPL's 6-wheel Open Source Rover |
| [RESOURCES.md](RESOURCES.md) | Free courses, code, docs, and test standards to learn from |

## Start here: the lidar system first
You can build and test the whole lidar system **before the rover exists**. You only need the lidar, the UNO Q, the hub, and a power bank (phase 1 in [budget.csv](budget.csv)).
1. Plot live scans in the app (week 1).
2. Write your own ICP scan matcher (week 2).
3. **Handheld mapping:** carry the lidar and board on a flat board and walk a hallway. `rf2o` estimates your motion from scans alone [F16], and `slam_toolbox` builds the map [F14]. You get a real map with no wheels at all (weeks 3–4).
4. Then build the rover and put the working lidar system on it.

## Why search and rescue
- Real teams already do this. DARPA's Subterranean Challenge (final event September 21–24, 2021) had robots "map, navigate, and search underground tunnel, urban, and cave spaces" for first responders [F13].
- NIST publishes standard test methods for response robots (mobility, sensors, communications, and more) so robots can be compared with numbers [F12]. You can borrow these ideas to test your rover fairly.
- Link to this repo's research: the candidate sector "public safety and search and rescue" in `CLAUDE.md`. Not yet researched; this build could be the first evidence for it.

## What the rover does (the demo)
1. A responder opens a web page on their phone and drives the rover with a thumb joystick, watching live video, into a space they can't see into.
2. The lidar scans 360° several times a second. The rover builds a 2D map as it moves.
3. The map updates live on the same page. It shows **open space** (white), **walls and debris** (black), and **never-seen space** (gray). The gray tells the rescuer "we don't know what's here yet."
4. Stretch goal: the camera flags people and pins them on the map.
5. Or flip to **Auto**: it explores on its own, driving toward the gray edges of the map until there are none left.
6. When it's done, the rover drives back to its start point on its own, using the map it just made.

## Be honest about the limits (author analysis)
- The RPLIDAR A1 is a **2D** sensor rated for 0–40 °C [F2]. It sees one flat slice of the world. Real rubble needs 3D lidar and a much tougher robot. This is a **proof of concept**, not a field tool.
- Test in a **mock** disaster course: cardboard boxes, chairs, a tarp "tunnel" in a Colby hallway or lab, with permission. Never send it into a genuinely unsafe space.
- Running ROS 2 on the UNO Q is **untested** by me. Plan B is in [BUILD-GUIDE.md](BUILD-GUIDE.md): stream scans to a laptop and run the mapping there.

## Sources
All accessed 2026-12-01. Prices change; check before buying.
- [F1] Slamtec RPLIDAR A1, Adafruit — https://www.adafruit.com/product/4010. $99.95; 12 m range; 8,000 samples/s; 2–10 Hz scan rate; 5 V; 3 V TTL serial; USB-serial dongle included.
- [F2] RPLIDAR A1 overview and spec page, Slamtec — https://www.slamtec.com/en/lidar/a1 and https://www.slamtec.com/en/lidar/a1spec. Laser triangulation; 0.15–12 m; 5.5 Hz typical, 2–10 Hz configurable; angular resolution ≤1°; 5 V, 100 mA; 0–40 °C.
- [F3] Devastator Tank Mobile Robot Platform (Metal DC Gear Motor), DFRobot — https://www.dfrobot.com/product-1477.html. $84.90; motors rated 6 V (2–7.5 V); 133 RPM no-load; locked-rotor 2.3 A; 3 kg load.
- [F4] Devastator Tank Mobile Robot Platform (plastic gear), DFRobot — https://www.dfrobot.com/product-1219.html. $69.90; 3–8 V DC; 36 cm/s max; 780 g.
- [F5] Adafruit TB6612 Motor Driver — https://www.adafruit.com/product/2448. $6.95; 2.7–5 V logic; 4.5–13.5 V motors; 1.2 A continuous, 3 A peak (~20 ms) per channel.
- [F6] Adafruit BNO085 9-DOF IMU, STEMMA QT/Qwiic — https://www.adafruit.com/product/4754. $29.50; sensor fusion on board; 3.3 V or 5 V logic.
- [F7] Adafruit 4×AA Battery Holder with On/Off Switch — https://www.adafruit.com/product/830. $2.95; ~6 V alkaline, ~4.8 V NiMH.
- [F8] Arduino Modulino Distance, Arduino Store — https://store.arduino.cc/products/modulino-distance. €13,10 incl. VAT; VL53L4CD time-of-flight; Qwiic.
- [F9] Arduino USB-C Hub (8 in 1), Arduino Store — https://store.arduino.cc/products/usb-c-hub-8-in-1. €16,89 incl. VAT; 65 W USB-C PD passthrough; USB-A 3.0 and 2.0.
- [F10] SparkFun Digital Multimeter - Basic — https://www.sparkfun.com/products/12966. $21.50.
- [F11] Arduino UNO Q 4GB (ABX00173), DigiKey — https://www.digikey.com/en/products/result?keywords=ABX00173. $79.00 at qty 1 (you already own one).
- [F12] Standard Test Methods for Response Robots, NIST — https://www.nist.gov/el/intelligent-systems-division-73500/standard-test-methods-response-robots. Updated 2024-08-16. Tests for mobility, manipulation, sensors, energy, communications, operator proficiency, logistics, safety; standardized through ASTM E54.09.
- [F13] Subterranean Challenge, DARPA — https://www.darpa.mil/research/challenges/subterranean. Final event Louisville Mega Cavern, Sept 21–24, 2021; robots map, navigate and search; CERBERUS won the Systems Competition.
- [F14] slam_toolbox, GitHub (Steve Macenski) — https://github.com/SteveMacenski/slam_toolbox. 2D SLAM for ROS 2; subscribes to `/scan`, publishes an occupancy-grid `map`; can save and keep extending maps; "the currently supported ROS2-SLAM library."
- [F15] sllidar_ros2, Slamtec GitHub — https://github.com/Slamtec/sllidar_ros2. ROS 2 driver for RPLIDAR A1/A2/A3/C1/S-series; launch with `ros2 launch sllidar_ros2 view_sllidar_a1_launch.py`.
- [F16] rf2o_laser_odometry, MAPIRlab GitHub — https://github.com/MAPIRlab/rf2o_laser_odometry. Estimates 2D motion from consecutive lidar scans only; for robots with poor wheel odometry; has a `ros2` branch.
- [F17] Nav2 docs, Open Navigation — https://docs.nav2.org/. ROS 2 navigation stack; tutorial "Navigating while Mapping (SLAM)"; supports Jazzy, Humble, Kilted, Lyrical, Rolling.
- [F18] Teaching, StachnissLab (Univ. of Bonn) — https://www.ipb.uni-bonn.de/teaching/. Free YouTube recordings incl. Robot Mapping (SLAM) 2013 playlist and Mobile Sensing and Robotics courses.
- [F19] ros2_documentation, GitHub — https://github.com/ros2/ros2_documentation. Source of the official ROS 2 docs hosted at https://docs.ros.org/en.
- [F20] Waveshare D300 / LD19 DTOF lidar — https://www.waveshare.com/dtof-lidar-ld19.htm. Time-of-flight; 0.02–12 m; 5–13 Hz; 4,500 samples/s; page marks it **discontinued** ($95.99).
- [F21] Adafruit Mini Round Robot Chassis Kit — https://www.adafruit.com/product/3216. $19.95; 3–6 V motors.

- [F22] Pololu 47:1 Metal Gearmotor 25Dx67L mm MP 12V with 48 CPR Encoder (#4865) — https://www.pololu.com/product/4865. $53.95; 4 mm D-shaft; 170 RPM; 1.8 A stall; encoder Vcc 3.5–20 V; 2,248.86 counts per output turn; no-encoder version is #3229.
- [F23] Pololu 25D mm Metal Gearmotor Bracket Pair (#2676) — https://www.pololu.com/product/2676. $10.95; M3 screws.
- [F24] Pololu Multi-Hub Wheel 80×10 mm, 2-pack (#3690) — https://www.pololu.com/product/3690. $11.95; collet for 4 mm D-shafts on 25D motors.
- [F25] Pololu DRV8874 Single Brushed DC Motor Driver Carrier (#4035) — https://www.pololu.com/product/4035. $11.94; 4.5–37 V; 2.1 A continuous; 4.4 A default current limit; 1.8–5.5 V logic; phase/enable mode; current-sense ~1.1 V/A.
- [F26] Adafruit 8×AA battery holder with switch (#875) — https://www.adafruit.com/product/875. $5.95; 12 V alkaline / 9.6 V NiMH; out of stock on 2026-12-01.
- [F27] Logitech C270 HD Webcam — https://www.logitech.com/en-us/products/webcams/c270-hd-webcam.960-000694.html. $29.99 list ($19.99 sale); 720p/30 fps; 55° diagonal view.
- [F28] web_ui Brick README, Arduino — https://github.com/arduino/app-bricks-py/tree/main/src/arduino/app_bricks/web_ui. Web server on port 7000; WebSockets; `on_message`, `send_message`, `expose_camera` (MJPEG to an `<img>`).
- [F29] video_objectdetection Brick README, Arduino — https://github.com/arduino/app-bricks-py/tree/main/src/arduino/app_bricks/video_objectdetection. Real-time detection from a USB camera; example `on_detect("person", ...)`.
- [F30] Prusament PLA Prusa Galaxy Black 1 kg, Prusa — https://www.prusa3d.com/product/prusament-pla-prusa-galaxy-black-1kg/. $29.99; out of stock on 2026-12-01.
- [F31] Adafruit Black Nylon Screw and Stand-off Set, M2.5 (#3299) — https://www.adafruit.com/product/3299. $16.95; 380 pieces.
- [F32] Onshape for Education, PTC — https://www.onshape.com/en/education. Browser-based CAD with education plans; free terms not confirmed on this page.

- [F33] nasa-jpl/open-source-rover, GitHub — https://github.com/nasa-jpl/open-source-rover. Scaled-down 6-wheel Mars rover design; rocker-bogie; 6-wheel Ackermann steering; aluminum; ~$1,600; mostly goBILDA parts; suggested add-ons; Onshape CAD; community Slack.
- [F34] OSR parts list, JPL docs — https://open-source-rover.readthedocs.io/en/latest/parts_list/index.html. $1,421.18 before the 15% goBILDA education discount and shipping; ~$500 more for extras; Raspberry Pi 3/4/5; 3× RoboClaw 2×7A; 4S LiPo >14 V; no less than 100 person-hours.
- [F35] nasa-jpl/osr-rover-code, GitHub — https://github.com/nasa-jpl/osr-rover-code. ROS 2 (tested on Foxy), Python 3, Gazebo simulation.
- [F36] OSR LICENSE.txt — https://github.com/nasa-jpl/open-source-rover/blob/master/LICENSE.txt. Apache 2.0; © 2018 California Institute of Technology.

F5 (TB6612) and F7 (4×AA holder) are no longer in the plan; kept so numbering stays stable.

UNO Q facts (7–24 V input, Qwiic connector, PD hub needed in standalone mode, Docker) are from [A1]/[A2] in [../arduino-uno-q-ideas/README.md](../arduino-uno-q-ideas/README.md#sources).
