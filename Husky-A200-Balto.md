# Husky A200 Balto

**Author:**  
**Date:** 2026-10-06  
**Status:** Draft

## Summary

Notes for our Clearpath Husky A200 robot, named **balto**: how it is set up, how to
connect to it from ROS 2 Humble on a Windows laptop (WSL Ubuntu-22.04), and how to
drive it with the keyboard.

## Details

### Setup overview

| Part | What runs there |
|------|-----------------|
| Husky onboard computer | Clearpath robot stack (motor drivers, `cmd_vel` controller) |
| Laptop – WSL Ubuntu-22.04 | ROS 2 Humble, workspace `~/ros2_ws`, our `husky_key_teleop` package |

The laptop does **not** have the `clearpath_*` packages installed — it only talks to
the robot as a remote ROS 2 node over the network.

### Networking (WSL)

WSL2's default NAT networking blocks ROS 2 (DDS) discovery, so the laptop won't see the
robot's topics. Fix it once in `C:\Users\<you>\.wslconfig`:

```ini
[wsl2]
networkingMode=mirrored
```

Then run `wsl --shutdown` in PowerShell and reopen Ubuntu.

Also make sure both machines use the same `ROS_DOMAIN_ID` and are on the same network.

### Check the connection

```bash
source /opt/ros/humble/setup.bash
ros2 topic list
```

You should see the robot's topics. On Clearpath robots they are usually namespaced,
e.g. `/a200_XXXX/cmd_vel` — note the exact name, you need it below.

### Safety before driving

- Know where the **e-stop** is and keep someone near it.
- For a first test, put the Husky **on blocks with the wheels off the ground**.
- Start with low speed in an open space.

## Steps: drive with the arrow keys

1. Build the workspace (only needed after code changes):

   ```bash
   cd ~/ros2_ws
   colcon build --packages-select husky_key_teleop
   source install/setup.bash
   ```

2. Start the teleop, pointing it at the robot's `cmd_vel` topic:

   ```bash
   ros2 run husky_key_teleop arrow_teleop --ros-args -p cmd_vel_topic:=/a200_XXXX/cmd_vel
   ```

3. Keys:

   | Key | Action |
   |-----|--------|
   | ↑ / ↓ | drive forward / back |
   | ← / → | turn left / right |
   | Space | stop now |
   | w / x | change linear speed (±10%) |
   | a / d | change angular speed (±10%) |
   | q or Ctrl-C | quit |

   Hold an arrow to move, let go to stop (the robot stops ~0.35 s after the last keypress).

### Teleop parameters

| Parameter | Default | Meaning |
|-----------|---------|---------|
| `cmd_vel_topic` | `/cmd_vel` | Topic to publish to |
| `stamped` | `false` | Publish `TwistStamped` instead of `Twist` |
| `linear_speed` | `0.3` | m/s |
| `angular_speed` | `0.6` | rad/s |
| `publish_rate` | `20.0` | Hz |
| `hold_timeout` | `0.35` | s without a keypress before stopping |

If the robot doesn't move, try `-p stamped:=true` — newer Clearpath setups expect
`TwistStamped`. Check with `ros2 topic info /a200_XXXX/cmd_vel`.

## References

- [Clearpath Husky A200 docs](https://docs.clearpathrobotics.com/docs/robots/outdoor_robots/husky/user_manual_husky)
- [ROS 2 Humble docs](https://docs.ros.org/en/humble/)
- [WSL networking (mirrored mode)](https://learn.microsoft.com/windows/wsl/networking)
