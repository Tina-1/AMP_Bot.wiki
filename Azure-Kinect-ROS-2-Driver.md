# Azure Kinect ROS 2 Driver

## Requirements

- Azure Kinect Sensor SDK **1.4** — packages **libk4a1.4**, **libk4a-dev** and **k4a-tools**.
- Microsoft stopped publishing the Kinect packages for newer Ubuntu, so configure the
  Microsoft package repo for **18.04**.
- `libk4a` needs **libsoundio >= 1.0.1**. Get `libsoundio1_1.1.0-1_amd64.deb` from
  <https://ftp.debian.org/debian/pool/main/libs/libsoundio/>.

Install guide: [Azure Kinect Sensor SDK – Installation](https://github.com/microsoft/Azure-Kinect-Sensor-SDK/blob/develop/docs/usage.md#Installation)

## Fixes needed

### `cv_bridge` and `tf2` header names

The driver includes these headers as `.h`, but the newer versions in Jazzy use `.hpp`.
Edit the driver's includes to the `.hpp` names.

### `libusb` permission errors

Install the udev rules and reload them:

```bash
sudo curl https://raw.githubusercontent.com/microsoft/Azure-Kinect-Sensor-SDK/master/scripts/99-k4a.rules -o /etc/udev/rules.d/99-k4a.rules
sudo udevadm control --reload-rules
sudo udevadm trigger
```

*(to do)* — `setup.md` ends at "To fix rules" — finish this section.
