# Resources to Get Started

**Key takeaway:** watch the free SLAM lectures, use the three open-source packages below, and borrow NIST's test ideas. Everything here is free.

## Learn the ideas
| Resource | What you get | Source |
|---|---|---|
| Cyrill Stachniss, *Robot Mapping* (SLAM) lectures, YouTube | A full university SLAM course: Kalman filters, scan matching, graph SLAM | [F18] — [playlist](https://www.youtube.com/playlist?list=PLgnQpQtFTOGQrZ4O5QzbIHgl3b1JHimN_) |
| StachnissLab *Mobile Sensing and Robotics* I & II | Sensors, motion, mapping basics | [F18] |
| *Probabilistic Robotics* (Thrun, Burgard, Fox) | The standard SLAM textbook. **Unverified:** I could not open the publisher's page. Check Colby's library | — |
| [HOW-LIDAR-WORKS.md](HOW-LIDAR-WORKS.md) | The short version, in this folder | — |

## Learn the tools
| Resource | What it's for | Source |
|---|---|---|
| [ROS 2 docs](https://docs.ros.org/en) | Install ROS 2, then do the beginner CLI and client-library tutorials | [F19] |
| [Nav2 docs](https://docs.nav2.org/) | Path planning for auto mode: "First-Time Robot Setup Guide" and "Navigating while Mapping (SLAM)" tutorial | [F17] |
| Arduino App Lab examples | How Bridge works between sketch and Python | [A10] |

## Code you'll use
| Package | Job | Source |
|---|---|---|
| [sllidar_ros2](https://github.com/Slamtec/sllidar_ros2) | Official RPLIDAR driver for ROS 2. Test with `ros2 launch sllidar_ros2 view_sllidar_a1_launch.py` | [F15] |
| [slam_toolbox](https://github.com/SteveMacenski/slam_toolbox) | Builds the map; can save it and keep extending it later | [F14] |
| [rf2o_laser_odometry](https://github.com/MAPIRlab/rf2o_laser_odometry) | Estimates motion from lidar alone; good for slipping tracks | [F16] |

## Search-and-rescue context
| Resource | Why read it | Source |
|---|---|---|
| [NIST Standard Test Methods for Response Robots](https://www.nist.gov/el/intelligent-systems-division-73500/standard-test-methods-response-robots) | How real rescue robots are tested and compared | [F12] |
| [DARPA Subterranean Challenge](https://www.darpa.mil/research/challenges/subterranean) | What state-of-the-art robot mapping for responders looks like; watch the final-event videos | [F13] |

## On campus and nearby (ask, don't assume)
- Colby CS and physics departments: borrowing tools, a 3D printer, a faculty advisor for an independent study.
- Colby Facilities or Security: permission for a hallway or basement test course.
- Local fire departments and Maine emergency management: ask what they'd want from a map like this. Their answer is great material for your write-up. Organizations only; no personal contacts are listed here.

## Suggested first week
1. Watch the first 2–3 Robot Mapping lectures [F18].
2. Install ROS 2 on your laptop (or in a Docker container) and do the turtlesim tutorial [F19].
3. Order the parts in [PARTS.md](PARTS.md). Lidar and motors first; Pololu items may be on backorder.
