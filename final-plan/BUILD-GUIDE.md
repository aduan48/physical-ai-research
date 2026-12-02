# Build Guide (scratch-built, wheeled, app-piloted)

**Key takeaway:** the rover has two modes, switched from a web page on your phone or laptop. **Manual:** you drive with a joystick and live video. **Auto:** it explores on its own, filling in the gray unknown parts of the map, then comes home. In both modes the map updates live. Build it in layers: CAD frame → drive → safety → app with video → lidar dots → your own scan matcher → live SLAM map → auto mode. About 16 weeks at 5–8 h/week (author estimate).

## 1. System diagram
```
 Phone / laptop browser  ──Wi-Fi──►  http://<rover-ip>:7000   (web_ui Brick [F28])
   video  ◄── MJPEG stream            joystick ──► WebSocket ──► Python
   map    ◄── WebSocket messages

 USB-C PD power bank ── USB-C hub ──USB── RPLIDAR A1
                            │      └─USB── C270 webcam
                            │
 ┌──────────────── Arduino UNO Q ─────────────────────────┐
 │ Linux side (Python, ROS 2)       MCU side (sketch)      │
 │ - web app, video, map  ◄─Bridge─► - PWM to 2× DRV8874   │
 │ - lidar + SLAM                   - read 4 encoders      │
 │                                  - watchdog, safety stop│
 │                                  - BNO085 + distance    │
 │                                    (Qwiic)              │
 └───────────────────────────┬─────────────────────────────┘
                             │ GPIO
 8×AA (9.6–12 V) ── switch ── DRV8874 left  ── 2 left motors
                          └── DRV8874 right ── 2 right motors
```

## 2. Design the frame in CAD
**Tools:** Onshape runs in a browser and has education plans [F32]. Whether it's free for you, check its plans page. Fusion is another common choice; I couldn't verify Autodesk's student terms. Ask Colby whether there's a campus 3D printer or makerspace; I couldn't confirm one online.

**Layout (author suggestion; adjust to your printer bed):**
- **Two decks.** Bottom deck: 4 motors in brackets at the corners, 8×AA pack in the middle (low weight = stable), 2 drivers. Top deck on standoffs: UNO Q, hub, power bank.
- **Lidar mast** in the center of the top deck, ~5 cm above everything else, so nothing blocks its 360° view.
- **Camera** at the front, tilted a little down, behind the lidar's scan height or above it, never in its plane.
- **Modulino Distance** at the front bumper, facing forward.
- **Size:** about 200 × 160 mm per deck. If the bed is smaller, split each deck into two pieces joined with M3 screws.
- **Skid-steer tip:** keep the wheelbase (front-to-back) no longer than the track width (left-to-right), or it fights itself when turning.

**CAD skills you'll practice, in order:**
1. Measure real parts with calipers (or use Pololu's dimension drawings). Model the motor + bracket first.
2. Sketch → extrude a flat plate. Add bracket holes from your measurements.
3. Add 0.2–0.3 mm clearance to holes (printers print holes small). Print one **test coupon** with a few holes and a bracket slot before the full plate.
4. Use **heat-set inserts** or nut traps for M3 screws. Screws straight into plastic strip out.
5. Make an **assembly**: plates, standoffs, motors, wheels, lidar. Check nothing collides and the lidar's view is clear.
6. Version it (v1, v2…). Your v1 will be wrong; that's normal. Photograph each version for your portfolio.

## 3. Power
- **Motors:** 8×AA → holder switch (motor kill switch) → both DRV8874 VIN. 9.6 V NiMH or 12 V alkaline [F26] for 12 V motors [F22].
- **Brain:** USB-C PD power bank → hub → UNO Q. The board needs PD power standalone [A1].
- **Common ground:** connect motor battery − to UNO Q GND. Never send motor power into the board.

## 4. Wiring
| From | To |
|---|---|
| DRV8874 (each) VIN / GND | motor battery + / − |
| DRV8874 PMODE | set to **phase/enable** mode (see Pololu page [F25]) |
| DRV8874 EN | MCU PWM pin (speed) |
| DRV8874 PH | MCU pin (direction) |
| DRV8874 SLEEP | MCU pin, high = awake (1.8–5.5 V logic [F25]) |
| DRV8874 CS | MCU analog pin (current, ~1.1 V/A [F25]) |
| DRV8874 OUT1/OUT2 | both motors on that side, in parallel. Swap a pair's wires if one spins backwards |
| Encoder Vcc / GND | 5 V / GND |
| Encoder A/B | MCU interrupt pins (after checking voltage, see [PARTS.md](PARTS.md)) |
| BNO085 → Modulino Distance | Qwiic daisy chain into the UNO Q Qwiic port |
| Lidar, webcam | USB into the hub |

Check every pin against the official UNO Q pinout before you power on.

## 5. Firmware (MCU sketch)
- `drive(left, right)` and `stop()` via Bridge, as in idea E3.
- **Watchdog:** no command for 0.5 s → stop. If Wi-Fi drops, the rover stops.
- **Safety stop:** front distance < 15 cm and moving forward → stop (reverse still allowed).
- **Jam stop:** CS pin shows high current for > 1 s → stop.
- **Encoders:** count ticks with interrupts. 2,248.86 counts per wheel turn [F22] and an 80 mm wheel [F24] give about 251 mm ÷ 2,249 ≈ **0.11 mm per count**. Send counts to Python 20× per second.

## 6. The pilot app (web_ui Brick)
The web_ui Brick serves your own HTML page at `http://<rover-ip>:7000`. It talks to the browser in real time over WebSockets [F28].
- **Video:** `web_ui.expose_camera(...)` streams the webcam as MJPEG into a plain `<img>` tag [F28].
- **Joystick:** the page sends `{"left": .., "right": ..}` messages. Python handles them with `web_ui.on_message("drive", ...)` [F28] and forwards them to the sketch over Bridge.
- **Live map:** Python sends the latest map with `web_ui.send_message("map", ...)` 1–2× per second [F28]. The page draws it on a `<canvas>`: white = free, black = wall, gray = unknown, plus a dot and arrow for the rover.
- **Person alert (stretch):** the video_objectdetection Brick can call your code when it sees a `"person"` [F29]. Pin a marker on the map where the rover was. I haven't checked whether one webcam can feed both the video stream and the detector at once; test it early.
- **Phone tip:** use touch events for a thumb joystick, and a big red STOP button that sends `stop`.

## 7. Auto-drive mode
The app has a mode switch: **Manual · Explore · Go here · Return home**.

| Mode | What it does |
|---|---|
| Manual | Joystick + video, as above |
| Explore | Drives itself toward the nearest **frontier** (the edge between known free space and gray unknown), maps it, picks the next one, until no frontiers are left |
| Go here | Tap a spot on the map; it plans a path and drives there |
| Return home | Drives back to where it started, using the map |

**How Explore works (frontier exploration, write it yourself; it's a great "do by hand" step):**
1. Take the latest map. Find free cells that touch unknown cells. Those are frontier cells.
2. Group neighboring frontier cells into clusters. Ignore tiny ones (noise).
3. Score each cluster: big and close is best.
4. Send the best one as a goal to Nav2, which plans a path around walls and drives there [F17].
5. Repeat every few seconds as the map grows. No frontiers left → Return home.

**Rules that keep it safe (author analysis):**
- **Manual always wins.** Touching the joystick or STOP immediately switches to Manual.
- The MCU safety layer (watchdog, distance stop, jam stop) runs in **every** mode. Auto code can't turn it off.
- Speed limit in auto: start at 0.15 m/s.
- If it's stuck (no progress for 20 s) or loses its position, it stops and asks for the pilot in the app.
- Low obstacles: the 2D lidar misses anything below its scan height, so the front distance sensor still matters most in auto mode.

**Plan B for auto mode:** if Nav2 is too heavy for the board, run it on the laptop (same as mapping Plan B). Or write a simple version yourself: A* path search on the map grid, then steer toward each waypoint with a PID controller on heading.

## 8. Mapping software
- **Plan A, on the rover:** ROS 2 in Docker on the UNO Q (Docker supported [A1]; untested by me). `sllidar_ros2` [F15] → `slam_toolbox` [F14]. Wheel encoders + IMU give odometry; `rf2o` [F16] is the backup if wheels slip. A small Python node subscribes to `/map` and pushes it to the web page.
- **Plan B, on a laptop:** the rover streams raw scans + encoder counts over Wi-Fi; the laptop runs SLAM and serves the map page. Same app, less load on the board.

## 9. 16-week plan
| Week | Goal | Done when |
|---|---|---|
| 1–2 | CAD: motor/bracket model, test coupon, bottom deck v1 | Motors bolt on snugly |
| 3 | Print both decks, assemble, wire motors + drivers | Drives a square from the sketch |
| 4 | Watchdog, safety stop, jam stop, encoders | Stops on its own; encoder distance within 5% of a tape measure |
| 5 | Pilot app: joystick + video on your phone | You drive it around a room from your phone |
| 6 | Read lidar in Python; draw the dots in the app | Dots match the room |
| 7 | **Write your own ICP** scan matcher | You can show it recovering a known turn |
| 8–9 | ROS 2 + slam_toolbox (Plan A or B); live map in the app | Map grows on your phone as you drive |
| 10 | Tune odometry + IMU; loop closure | A hallway loop closes without a big jump |
| 11 | Accuracy: 10 map distances vs. tape measure | Mean error in cm |
| 12 | Mock collapse course (boxes, chairs, tarp tunnel), with permission | Course photographed and sketched by hand |
| 13 | Search run: pilot it through the course from another room using only the app | Coverage % and time recorded |
| 14 | Auto mode: Go here + Return home with Nav2 | Taps on the map reach within 20 cm |
| 15 | Auto mode: your own frontier Explore | It maps the whole course on its own and comes home |
| 16 | Person markers (stretch), write-up, 60 s video comparing Manual vs. Auto | Done |

## 10. Measure it (NIST mindset [F12])
- Map error (cm), coverage (% not gray), time to map, number of times you lost video or control.
- **Manual vs. Auto:** same course, same start. Compare coverage, time, collisions, and how often a human had to take over.
- Video latency: film a stopwatch through the app next to the real one.
- Failures: glass, dark surfaces, dust, Wi-Fi dropouts through walls. Photograph each one.

## 11. Safety
- Flip the battery switch off before touching the wheels or wiring.
- Charge NiMH cells with a proper charger; don't mix old and new cells.
- Lidar laser class isn't listed on Slamtec's pages [F2]; don't stare into it.
- Test only where you have permission. Not for use in a real emergency.
