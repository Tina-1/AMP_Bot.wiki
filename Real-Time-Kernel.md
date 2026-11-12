# Real-Time Kernel

The lab computer runs a real-time kernel: version **7.2.0** with the **rt5** patch.

Note that the NVIDIA driver may be incompatible with the rt kernel. By default, the driver does not build on PREEMPT_RT kernels. The check can be bypassed by setting env variable IGNORE_PREEMPT_RT=1 when building the driver, but this does not guarantee full compatibility. There is a confirmed fix for the driver crashing on Ubuntu 22.04 with driver version 590.44.01, and users reported that the driver has been operational on 24.04. See https://github.com/NVIDIA/open-gpu-kernel-modules/issues/891

*(to do)* — record how it was built/installed and how to check it is active (`uname -a`).

