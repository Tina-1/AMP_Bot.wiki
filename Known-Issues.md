# Known Issues

Problems we have hit and how we got past them. Details are on the linked pages.

| Issue | Status | Where |
|-------|--------|-------|
| UR robot network configuration | Solved — robot connected | [[UR Driver\|UR-Driver]] |
| Microsoft no longer ships the Kinect packages for 24.04 — had to add the **18.04** package repo | Workaround | [[Azure Kinect ROS 2 Driver\|Azure-Kinect-ROS-2-Driver]] |
| `libk4a` needs `libsoundio` >= 1.0.1, not available from apt | Workaround — install the Debian `.deb` | [[Azure Kinect ROS 2 Driver\|Azure-Kinect-ROS-2-Driver]] |
| Kinect driver includes `cv_bridge` / `tf2` headers as `.h`, newer versions use `.hpp` | Workaround — edit the driver includes | [[Azure Kinect ROS 2 Driver\|Azure-Kinect-ROS-2-Driver]] |
| Kinect `libusb` permission errors | Workaround — install udev rules | [[Azure Kinect ROS 2 Driver\|Azure-Kinect-ROS-2-Driver]] |
| FT driver errors on startup: NetFT box answers the calibration request with force readings | Solved — calibration values hardcoded in `netft_utils` | [[Force-Torque Sensor Driver\|Force-Torque-Sensor-Driver]] |
