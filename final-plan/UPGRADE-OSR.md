# Upgrade Path: NASA JPL Open Source Rover

**Key takeaway:** build the small rover and the lidar system first. Once your lidar, app and auto mode work, the same parts and code can move onto JPL's Open Source Rover (OSR), a 6-wheel, Mars-style rover that climbs over obstacles. Budget about $1,421 in parts, plus roughly $500 in extras if you don't already have them, and 100+ hours of building [F33][F34].

## What the OSR is
| | OSR | Source |
|---|---|---|
| Design | Scaled-down version of JPL's 6-wheel Mars rover design | [F33] |
| Suspension | Rocker-bogie: all 6 wheels stay on the ground while climbing obstacles | [F33] |
| Steering | 6-wheel Ackermann; 4 corner steering servos | [F33][F34] |
| Frame | Aluminum, mostly goBILDA parts; no machining required | [F33][F34] |
| Brain | Raspberry Pi 3, 4 or 5 (only the Pi 5 can talk to the motor controllers and use Bluetooth at the same time) | [F34] |
| Motor control | 3× RoboClaw 2×7A; 6× goBILDA 5203 motors with encoders | [F34] |
| Power | 4S LiPo, over 14 V, 4,000 mAh+; "A 12V battery will not work adequately" | [F34] |
| Software | ROS 2 (tested on Foxy), Python 3; Gazebo simulation | [F35] |
| Cost | ~$1,600 headline; parts list totals $1,421.18 before goBILDA's 15% education discount and shipping, plus ~$500 if you lack the extras | [F33][F34] |
| Build time | "no less than 100 person-hours" | [F34] |
| Sensors | No lidar in the parts list. JPL suggests add-ons such as sonar, an IMU, and a camera | [F33] |
| License | Apache 2.0, © 2018 California Institute of Technology | [F36] |

## Why it fits search and rescue (author analysis)
- Rocker-bogie handles rubble, curbs and uneven floors far better than a small skid-steer rover.
- It's bigger, so it can carry the lidar higher with a clearer view, a bigger battery, and later a 3D lidar.
- It's already ROS 2, so your mapping stack (`sllidar_ros2` → `slam_toolbox` → Nav2) plugs in the same way.

## What carries over from your small rover
| Your part | On the OSR |
|---|---|
| RPLIDAR A1, IMU, camera, distance sensor | Mount on a new top plate (your CAD skills) |
| UNO Q | **Sensor and app computer**: lidar, camera, web app, mapping. The Pi keeps driving the wheels exactly as JPL documents |
| Your pilot app, map view, auto-explore code | Same, but send drive commands to the OSR's ROS 2 topics instead of your own motor sketch |
| Your 12 V motors, drivers, 8×AA pack | Not reused; the OSR has its own drivetrain |

Hooking the UNO Q to the Pi (one ROS 2 network over Ethernet or Wi-Fi) is my suggested design. I haven't tested it.

## When to upgrade
Only after your small rover can map the mock course in both Manual and Auto. That way, any problem on the OSR is a drivetrain problem, not a lidar problem.

## Funding ideas
At ~$1,600–2,100, this needs a sponsor. Possible routes: a Colby research or independent-study budget, a club, or a department. Ask; I haven't checked any program's terms.

## Using JPL's work in your own repo (Apache 2.0) [F36]
- **Link** to JPL's build docs. Don't copy them. Then you have nothing to relicense.
- If you copy or change any of their files: include the Apache 2.0 license, keep their copyright notices, and mark the files you changed.
- Don't use NASA or JPL names or logos in a way that implies they endorse your project. Say "based on the JPL Open Source Rover" in plain text.

Official build docs: https://open-source-rover.readthedocs.io/ · CAD: Onshape model linked from the repo README [F33] · Community: OSR Slack, linked from the README; it's run by the public, not JPL [F33].
