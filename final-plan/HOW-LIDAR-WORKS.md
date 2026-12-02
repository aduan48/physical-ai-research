# How Lidar Works (and How It Becomes a Map)

**Key takeaway:** lidar shines a laser at things and measures how far away they are. Spin it, and you get a ring of distance dots around the robot. Line up many rings as the robot moves, and you get a map. Figuring out *where the robot is* while *building the map* is SLAM.

Explanations here are standard textbook ideas written in my own words (author analysis), except where a source is cited.

## 1. Measuring one distance
There are two common ways:

| Method | How it works | Example |
|---|---|---|
| **Triangulation** | A laser dot lands on a wall. A small camera, a few cm to the side, sees the dot. Near walls put the dot at one spot on the camera; far walls put it at another. Geometry turns that spot into a distance. | RPLIDAR A1 uses "laser triangulation" [F2] |
| **Time of flight (ToF)** | Send a light pulse, time how long it takes to bounce back. Distance = speed of light × time ÷ 2. | LD19 lidar [F20]; also the Modulino Distance's VL53L4CD chip [F8] |

Triangulation is cheap and accurate up close, but gets less precise farther away. ToF holds up better at range (author analysis).

## 2. Spinning it: one scan
The A1's head spins at 2–10 times a second (5.5 Hz typical) and takes over 8,000 measurements a second [F2]. At 5.5 Hz that's about 8,000 ÷ 5.5 ≈ **1,450 dots per turn**, roughly one every 0.25°. Slamtec states the resolution as ≤1° [F2].

Each dot comes out as (angle, distance). Turn it into a point on a floor plan:

```
x = distance × cos(angle)
y = distance × sin(angle)
```

Plot all of them and you see the room's outline around the robot. This is step 1 of the build.

Range is 0.15–12 m [F2]. Anything closer than 15 cm is invisible to it. That's why you also add the Modulino Distance for close-up safety.

## 3. From scans to a map: the occupancy grid
Split the floor into small squares (say 5 cm). Each square holds a guess:
- **Occupied** (black): a laser beam ended here, so something solid is here.
- **Free** (white): a beam passed through here, so it's empty.
- **Unknown** (gray): no beam has reached here yet.

For search and rescue, **gray matters most**. It shows the rescuer exactly which areas are still unknown. slam_toolbox publishes this kind of map (`nav_msgs/OccupancyGrid`) [F14].

## 4. The hard part: where am I? (SLAM)
To place a scan on the map, you need to know where the robot was when it took it. But you need the map to know where you are. SLAM solves both together:

1. **Predict.** Guess how far you moved: from wheel encoders, the IMU, or by comparing two lidar scans. rf2o does that last one, using lidar only. That helps when wheels slip, which skid-steer wheels do every time they turn [F16].
2. **Scan match.** Slide and rotate the new scan until it lines up best with the map. The best fit corrects your guess. The classic algorithm is ICP (iterative closest point). You'll write this yourself in week 3.
3. **Loop closure.** Small errors add up, so a long hallway slowly bends. When the robot returns somewhere it's been, it recognizes the place and pulls the whole map back into shape. slam_toolbox does this with a "pose graph" [F14].

## 5. Where lidar struggles (author analysis, test these yourself)
- **Glass and mirrors:** the beam passes through or bounces away. Windows show up as gaps.
- **Black or very shiny surfaces:** weak or no return.
- **Dust and smoke:** particles reflect the beam and show up as fake obstacles. This matters a lot in real disasters.
- **One flat slice:** a 2D lidar misses anything below or above its height, like a table edge or a hole in the floor. Real rescue robots use 3D lidar plus cameras.
- **Tilt:** on bumpy rubble the scan plane tilts and hits the floor. The IMU helps you detect and drop those scans.

Record each of these in your write-up. Saying where it fails is part of good engineering.
