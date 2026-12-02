# Final Plan: Search-and-Rescue Mapping Rover

**Key takeaway:** build a small tracked rover that drives into a space people can't easily enter (a mock collapsed room, a crawlspace, a dark basement). It carries a spinning lidar, builds a floor map as it goes, and hands that map to a responder before anyone goes in. It runs on your Arduino UNO Q (4GB). Extra parts cost about **$246 + €30** at prices checked on 2026-12-01 ([PARTS.md](PARTS.md)).

This replaces idea P1 (lidar SLAM rover) in [../arduino-uno-q-ideas/portfolio-standouts/](../arduino-uno-q-ideas/portfolio-standouts/README.md). Same core tech, different goal: not "map a hallway" but "map a space nobody can see into, and show it in a way a rescuer can use."

## Files in this folder
| File | What's in it |
|---|---|
| [budget.csv](budget.csv) | Budget sheet: every part, qty, price, link, date checked. Opens in Excel/Sheets |
| [PARTS.md](PARTS.md) | What to buy beyond the UNO Q, with checked prices and links |
| [HOW-LIDAR-WORKS.md](HOW-LIDAR-WORKS.md) | How lidar measures distance, how scans become a map, what SLAM is |
| [BUILD-GUIDE.md](BUILD-GUIDE.md) | Wiring, power, software, and a 12-week build plan |
| [RESOURCES.md](RESOURCES.md) | Free courses, code, docs, and test standards to learn from |

## Why search and rescue
- Real teams already do this. DARPA's Subterranean Challenge (final event September 21–24, 2021) had robots "map, navigate, and search underground tunnel, urban, and cave spaces" for first responders [F13].
- NIST publishes standard test methods for response robots (mobility, sensors, communications, and more) so robots can be compared with numbers [F12]. You can borrow these ideas to test your rover fairly.
- Link to this repo's research: the candidate sector "public safety and search and rescue" in `CLAUDE.md`. Not yet researched; this build could be the first evidence for it.

## What the rover does (the demo)
1. A responder drives it by laptop (Wi-Fi) into a space they can't see into.
2. The lidar scans 360° several times a second. The rover builds a 2D map as it moves.
3. The map shows **open space** (white), **walls and debris** (black), and **never-seen space** (gray). The gray tells the rescuer "we don't know what's here yet."
4. Stretch goal: a webcam flags people-shaped objects and pins them on the map.
5. When it's done, the rover drives back to its start point on its own, using the map it just made.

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

UNO Q facts (7–24 V input, Qwiic connector, PD hub needed in standalone mode, Docker) are from [A1]/[A2] in [../arduino-uno-q-ideas/README.md](../arduino-uno-q-ideas/README.md#sources).
