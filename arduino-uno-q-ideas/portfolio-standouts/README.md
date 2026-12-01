# Portfolio Standouts: projects that impress recruiters

**Key takeaway:** recruiters for robotics, embedded and AI roles skim for three things: you built a *whole system*, you *measured* it, and someone *real* used it or reviewed it. These four projects are designed to hit all three. Each builds on the easy/medium/hard projects, so do those first.

Ratings and recruiter advice here are my own judgment, not sourced. Part links were checked on 2026-12-01; prices are not listed. Citations `[A#]` are in [../README.md](../README.md#sources).

| # | Project | Builds on | Why it stands out | Time |
|---|---|---|---|---|
| P1 | Lidar mapping rover (SLAM) | E3, H3 | Lidar + mapping is core self-driving tech | a semester |
| P2 | Drone + rover team | M3, E3 | Multi-robot coordination; a great demo video | a semester |
| P3 | Open-source Brick + UNO Q AI benchmark | any | A merged pull request into Arduino's code; original data nobody has published yet (author analysis) | 4–8 weeks |
| P4 | Real Maine pilot with numbers | M2, H2 or H3 | A real user, real results, tied to your research | a semester |

---

## P1. Lidar mapping rover (SLAM)
**What it does:** A rover spins a laser scanner, builds a floor map of a Colby building as it drives, and knows where it is on that map. This is SLAM (simultaneous localization and mapping).

**Parts**
| Part | Notes |
|---|---|
| [Slamtec RPLIDAR A1 (Adafruit)](https://www.adafruit.com/product/4010) | 360° scans, 12 m range, 2–10 Hz. 5 V power, 3 V logic serial [A20] |
| [DFRobot Devastator Tank Platform](https://www.dfrobot.com/product-1219.html) or the E3 chassis | Indoors, the small chassis is fine |
| [Adafruit TB6612 Motor Driver](https://www.adafruit.com/product/2448) | As in E3 |
| [Arduino Modulino Movement](https://store.arduino.cc/products/modulino-movement) | IMU, helps the map stay straight |
| [Arduino USB-C hub](https://store.arduino.cc/products/usb-c-hub-8-in-1) + USB-C PD power bank | Lidar plugs in by USB |

**Walkthrough**
1. Plot raw lidar scans in Python. Just dots around the robot.
2. Write your own scan matcher (ICP) that lines up two scans. This is the "do by hand" part that proves you understand SLAM.
3. Then use a proper SLAM package. The UNO Q runs Docker [A1], so ROS 2 in a container is a reasonable path. I have not tested ROS 2 on this board; making it run is milestone one, and if it is too slow, stream scans to a laptop.
4. Map one floor of a building. Compare map distances to a tape measure. Report the error in cm.

**Recruiter hook:** "Built a lidar SLAM rover; map accurate to X cm over Y m." Robotics teams use this exact stack.

---

## P2. Drone + rover team
**What it does:** A webcam on the ceiling (wired to the UNO Q) watches a room. It tracks a Crazyflie drone and a ground rover. The drone flies a search pattern; when the camera spots the target object, the rover drives to it.

**Parts:** M3 drone kit ([Crazyflie 2.1+](https://store.bitcraze.io/products/crazyflie-2-1-plus), [Crazyradio 2.0](https://store.bitcraze.io/products/crazyradio-2-0), [Flow deck v2](https://store.bitcraze.io/products/flow-deck-v2)) + E3 rover + [Logitech C270](https://www.logitech.com/en-us/products/webcams/c270-hd-webcam.960-000694.html) on a ceiling or tall mount. Bitcraze's Python library already has a swarm interface for more than one drone [A14].

**Walkthrough**
1. Track both robots from the overhead camera with `video_objectdetection`, trained on your own photos of them [A5].
2. Convert pixel positions to floor coordinates (camera calibration with a printed checkerboard).
3. Write a simple planner: drone sweeps, target found, rover gets waypoints.
4. Safety: auto-land and auto-stop if either robot leaves the camera view.
5. Film it. This is the clip that goes at the top of your portfolio.

**Recruiter hook:** multi-robot coordination, calibration, planning, and a demo anyone understands in 10 seconds.

---

## P3. Open-source Brick + UNO Q AI benchmark
**What it does:** Two things, one theme: become a known name in the UNO Q community.
- **Contribute a Brick** to Arduino's open-source Bricks repo [A21]. Good candidates from your other projects: a MAVLink/drone Brick (from H4), a Crazyflie Brick (from M3), or an HX711 scale Brick (from M2). Check open issues and the contributing guide first, so you build something they want.
- **Publish a benchmark:** for every AI Brick [A3], measure frames per second, latency, RAM use, and power draw on the 4GB board. No such table exists that I could find (author analysis, not exhaustively searched).

**Parts:** nothing new, plus a USB-C power meter (any brand) for the power column.

**Walkthrough**
1. Write a script that runs each Brick for 60 s on the same test video or audio and logs the numbers.
2. Publish results as a table and chart, with your method, so others can repeat it.
3. Open your Brick as a pull request. Respond to review comments. Getting it merged is the goal.

**Recruiter hook:** "Contributor to Arduino App Lab" plus a link to a merged PR. Real code review from a real company's engineers is rare for a student.

---

## P4. Real Maine pilot with numbers
**What it does:** Take one build out of your dorm and into a real place for 2–4 weeks, with a partner who agreed to it. Then report what happened.

| Build | Possible partner (ask, don't assume) | Metric to report |
|---|---|---|
| M2 plate-waste scale | Colby Dining | kg wasted per meal, by food type; before/after a change |
| H3 crack-mapping rover | Colby Facilities or Waterville Public Works | cracks found vs. a person walking the same path |
| H2 fall-alert monitor | a care facility, test room only, with their staff | false alarms per day, falls caught in staged tests |

**Walkthrough**
1. Pitch it in one page: problem, what the device does, what data it keeps (as little as possible), how you'll share results.
2. Run the pilot. Keep a log of every failure.
3. Write a 2–4 page report, like a short paper. Link it to the matching opportunity in this repo's research (`research/opportunities.csv`).
4. Present it at a Colby student symposium.

**Recruiter hook:** "Deployed X with [partner] for 3 weeks; measured Y." This is the line that turns a hobby project into work experience. It also sets you up for grants and research jobs.

---

## Turning these into resume lines
Fill the brackets with your real numbers. Never inflate them.
- "Built a lidar SLAM rover on an Arduino UNO Q; mapped [N] m² with [X] cm mean error."
- "Coordinated a drone and a ground robot with an overhead vision tracker at [N] FPS; [N]/[N] successful search runs."
- "Contributed a [name] Brick to Arduino's open-source App Lab (merged PR #[N]); benchmarked [N] on-device AI models."
- "Piloted a [device] with [partner] for [N] weeks; [result]."

## What makes the write-up land
- 30–60 s video first. Then one diagram. Then numbers.
- Say what failed and what you changed.
- Make the trade-offs clear: "ran on-board for privacy, at the cost of N FPS."
- Full checklist in [../LEARNING.md](../LEARNING.md).
