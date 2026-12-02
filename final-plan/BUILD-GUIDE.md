# Build Guide

**Key takeaway:** build it in layers, and test each layer before adding the next: drive → safety stop → lidar dots → your own scan matcher → real SLAM → the rescue demo. Plan on about 12 weeks at 5–8 hours a week (author estimate).

## System diagram
```
  USB-C PD power bank
          │
   USB-C hub (PD pass-through) ──USB── RPLIDAR A1 (dongle)
          │                     └─USB── webcam (stretch)
          │
   ┌──────┴──────────── Arduino UNO Q ─────────────────────┐
   │  Linux side (Python / ROS 2)     MCU side (sketch)     │
   │  - read lidar                    - PWM to TB6612       │
   │  - SLAM, map, web view   ◄─Bridge─► - safety stop      │
   │  - Wi-Fi to laptop               - read BNO085 (Qwiic) │
   └───────────────────────────────────┬───────────────────┘
                                       │ GPIO pins
                         4×AA (6 V) ── TB6612 ── left + right motors
```

## Power: two separate supplies
- **Board + lidar + webcam:** USB-C PD power bank through the hub. The UNO Q needs PD power for standalone use [A1].
- **Motors:** 4×AA holder (~6 V) into the TB6612's motor input. Matches the motors' 6 V rating [F7][F3].
- **Connect the grounds** of both supplies. Never feed motor power into the board.
- Why separate: motors pull big current spikes when they start. On a shared supply that can reset the board (author analysis).

## Wiring (check every pin against the official UNO Q pinout first)
| From | To |
|---|---|
| TB6612 VM | 4×AA + |
| TB6612 VCC | UNO Q 3.3 V (TB6612 accepts 2.7–5 V logic [F5]) |
| TB6612 GND | 4×AA − and UNO Q GND |
| TB6612 PWMA, AIN1, AIN2 | 3 MCU pins (PWMA must be a PWM pin) |
| TB6612 PWMB, BIN1, BIN2 | 3 more MCU pins (PWMB on PWM) |
| TB6612 STBY | an MCU pin, or tie high |
| TB6612 AO1/AO2, BO1/BO2 | left and right motors |
| BNO085 | Qwiic cable → UNO Q Qwiic port |
| Modulino Distance | Qwiic cable → daisy-chain from the BNO085 |
| RPLIDAR A1 | dongle → USB cable → hub |

Mount the lidar **on top, in the center, level, with nothing blocking any side**. Any cable or post in its view becomes a fake wall.

## Software plan
- **MCU sketch:** `drive(left, right)` and `stop()` exposed over Bridge. Watchdog: if no command for 0.5 s, stop. Distance < 15 cm in front → stop. This is the same pattern as idea E3.
- **Linux side, Plan A:** ROS 2 in Docker (the UNO Q runs Docker [A1]; Arduino's own Brick images are `linux/arm64` [A21]). Run `sllidar_ros2` for the lidar [F15], `rf2o_laser_odometry` for motion [F16], `slam_toolbox` for the map [F14].
- **Plan B (if ROS 2 is too slow or won't run):** a small Python script reads the lidar and sends scans over Wi-Fi to your laptop. The laptop runs ROS 2 and SLAM. Same result; the robot just does less thinking.

## 12-week plan
| Week | Goal | Done when |
|---|---|---|
| 1 | Build the tank. Drive it from the sketch | It drives a square on the floor |
| 2 | Safety: watchdog + distance stop. Laptop control over Wi-Fi | It stops by itself before hitting a box |
| 3 | Read the lidar in Python. Plot dots (x = d·cos θ, y = d·sin θ) | Your plot matches the room |
| 4 | **Write your own ICP** to align two scans | You can show the rotation and shift it found |
| 5–6 | Get ROS 2 + sllidar_ros2 + slam_toolbox running (Plan A or B) | A live map grows on your laptop as you drive |
| 7 | Add the IMU, tune SLAM. Try rf2o | A loop around a hallway closes without a big jump |
| 8 | Measure accuracy: compare 10 map distances to a tape measure | You have a mean error in cm |
| 9 | Build a mock collapse course (boxes, chairs, a tarp tunnel), with permission | Course photographed and sketched by hand as "ground truth" |
| 10 | Rescue features: gray "unknown" area shown clearly; auto return to start using Nav2 [F17] | It maps the course and drives home on its own |
| 11 | Stretch: webcam + person detection pinned to the map | A cardboard "victim" shows up as a marker |
| 12 | Write-up and 60 s video | See below |

## How to measure it (borrow NIST's mindset [F12])
- **Map accuracy:** mean and max error in cm, vs. tape measure.
- **Coverage:** % of the course's floor that ended up white or black (not gray).
- **Time to map** the course, and how many times a human had to step in.
- **Failures:** glass, dark surfaces, the tunnel. Photograph each one.

## Safety
- Props aren't involved, but tracks pinch fingers. Switch off motor power before touching it.
- Lidar laser class was not listed on Slamtec's pages [F2]. Don't stare into it; check the datasheet.
- Test only in spaces you have permission to use. Don't use it in a real emergency.
