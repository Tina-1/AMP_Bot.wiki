# Force-Torque Sensor Driver

ROS 2 driver for our force-torque (FT) sensor, which connects through a **NetFT box**.
We use the `netft_utils` package, with one change described below.

## Status

- `netft_utils` edited so the driver no longer requests calibration information from the
  NetFT box — the calibration values are hardcoded instead (2026-10-07).

## Fix: calibration request error

### Problem

On startup the driver requests calibration information from the NetFT box. Our box always
replies to the calibration request with **force readings** instead, so the reply doesn't match
what the driver expects and the driver throws an error.

### Solution

Our original ROS 1 driver handled this by **hardcoding the calibration values**, taken from a
manual lookup, instead of asking the box for them. We did the same in `netft_utils`.

## Fix: force/torque postprocessing

### Problem

The ros2 branch of netft_utils appears to have only done a partial port from ros. Therefore, only netft_node is operational, and netft_util is not properly configured to run in ROS2. This deprives us of a rebiasing service as well as the transform from f/t frame to our desired task frame.

### Solution

We implement our own wrapper around the driver to perform the necessary computations under package amp_utils.


*(to do)* — record:
- which file / function in `netft_utils` was changed,
- the hardcoded calibration values and where they were looked up,
- where our edited copy of `netft_utils` is kept (repo / branch / commit).
