# System Structure

An overview of the parts of AMP_Bot and how they fit together.

## Lab computer

| Item | Version |
|------|---------|
| OS | Ubuntu **24.04** |
| ROS | ROS 2 **Jazzy** |
| Kernel | Real-time kernel **7.2.0**, **rt5** patch |
| GPU | GA104M |

See [[Ubuntu 24.04 and ROS 2 Jazzy|Ubuntu-24.04-and-ROS-2-Jazzy]] and [[Real-Time Kernel|Real-Time-Kernel]].

## Hardware

| Device | ROS 2 driver | Page |
|--------|--------------|------|
| Universal Robots (UR) Manipulator with PolyScope 5 Teach Pendant | UR ROS 2 driver, Jazzy branch | [[UR Driver\|UR-Driver]] |
| Azure Kinect camera | Azure Kinect ROS 2 driver (needs Sensor SDK 1.4) | [[Azure Kinect ROS 2 Driver\|Azure-Kinect-ROS-2-Driver]] |
| Force-torque sensor (via NetFT box) | `netft_utils` (edited) | [[Force-Torque Sensor Driver\|Force-Torque-Sensor-Driver]] |

*(to do)* — add a diagram or photo of how the devices connect to the lab computer.
