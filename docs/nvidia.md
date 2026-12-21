# NVIDIA

Only the open-source driver included in Fedora (`nouveau`, with Mesa's NVK) has been tested so
far, in a Fedora Live session. The rest of this page lists what to check.

## Driver

The GPU works with `nouveau` without installing anything. OpenGL and Vulkan both work, also
under a 25-second load and after waking the GPU from its powered-off state three times.

Measured on AC power in Performance mode, with kernel 7.2.11 and Mesa 26.3.2, one run:

| Test | Result |
|---|---|
| Single-precision compute (clpeak, Vulkan) | 23.9 TFLOPS |
| Memory bandwidth (clpeak, Vulkan) | 609 GB/s |
| OpenGL terrain, 3840x2160 off-screen (glmark2) | 574 FPS |
| OpenGL refract, 3840x2160 off-screen (glmark2) | 1075 FPS |

`vulkaninfo --summary` fails on this GPU with `ERROR_OUT_OF_HOST_MEMORY`. Other Vulkan
programs work.

To check: installing NVIDIA's driver from
[RPM Fusion](https://rpmfusion.org/Howto/NVIDIA), with Secure Boot enabled, and how much
faster it is.

## Power saving

With `nouveau`, the GPU powers off completely (D3cold) within seconds of becoming idle.

To check: what wakes it, whether that slows down opening apps, and whether NVIDIA's driver
also lets it power off.

## Advanced Optimus

The internal display can be connected to either the Intel or the NVIDIA GPU.

By default the Intel GPU drives it, which limits it to 144 Hz. The BIOS setup has an option
called **Enable Hybrid Graphics / Advanced Optimus**, which is on. To check:

- Whether turning that option off lets the NVIDIA GPU drive the display at 300 Hz
- Whether it can be switched on Linux, with or without a reboot
- Whether G-SYNC works on the internal display

## External displays

- Which GPU each port (HDMI, USB-C) is connected to
