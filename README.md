# Linux on the Alienware 18 Area-51 (AA18250)

Notes from running Fedora on one AA18250: what works, what needed fixing, and how to
undo each fix.

> Unofficial. Not affiliated with or endorsed by Dell, Alienware or the Fedora Project.

> [!NOTE]
> Dell does not officially support Linux on this laptop.

## Installation

> [!IMPORTANT]
> Before installing Fedora 45, set the storage mode in the BIOS setup to **AHCI/NVMe**. With
> **RAID On** (Intel RST with VMD), the installer does not see any SSD.

The setting is called **SATA/NVMe Operation**. You may need to turn on
**Advanced Setup** in the top left of the BIOS setup to see this option.

**If Windows is already installed** with RAID On, it may fail to boot after switching to
AHCI/NVMe, with `INACCESSIBLE_BOOT_DEVICE` (0x7B). If it happens, switching back should make it
boot again. **Always have your BitLocker recovery key ready before touching storage /
firmware / booting settings.**

With AHCI/NVMe, the Fedora 45 Workstation Live image starts normally with Secure Boot
enabled, with a working display and no workarounds, and sees both SSDs. Everything else in
this repository was tested in that Live session.

### Why RAID On does not work in the installer

The Fedora 45 Workstation image has kernel 7.2.11, which cannot set up this laptop's VMD
controller (`8086:ad0b`), so the SSDs behind it never appear. The kernel log shows this
message from `vmd`:

```
Unknown Bus Offset Setting (3)
```

This is the same message as on the Dell Pro Max 18 Plus (MB18250), which also has a Core Ultra
200HX processor.

Kernel 7.3.10 sets up the controller. After installing with AHCI/NVMe and updating to
kernel 7.3.10, RAID On can be turned on: both SSDs appear behind the VMD controller and Fedora
boots normally.

## Test machine

**Ownership**: I currently have this device

| | |
|---|---|
| CPU | Intel Core Ultra 9 275HX |
| Memory | 32 GB DDR5 (2x 16 GB), 6400 MT/s |
| Storage | Samsung PM9C1b 1 TB (factory) + Crucial T500 4 TB (added), both PCIe 4.0 x4 |
| GPUs | Intel (integrated) + NVIDIA GeForce RTX 5080 Laptop, 16 GB, with Advanced Optimus |
| Display | 18-inch LCD (BOE), 2560x1600, 300 Hz, G-SYNC, non-touch |
| Camera | 8 MP with IR |
| Input | Cherry MX ultra low-profile mechanical keyboard with per-key RGB lighting, touchpad with lighting |
| Battery | 6-cell, 96 Wh |
| Charger | 360 W, 7.4 mm barrel plug |
| BIOS | 2.3.1 (2026-04-27), Secure Boot enabled |
| OS | Fedora Workstation 45 Live, kernel 7.2.11, GNOME 51 on Wayland |
| NVIDIA driver | `nouveau` (included in Fedora); NVIDIA's own driver not installed yet |

Last checked: 2026-12-22. Other configurations and versions may behave differently.

## Hardware status

As of Fedora 45.

| | Meaning |
|---|---|
| ✅ | Works out of the box |
| ✳️ | Works, but worth a look, for example something to optimise |
| ☑️ | Works after extra steps, such as installing a driver or running a script |
| ❗ | Works, but with a problem that seriously affects use |
| 🔄 | Work in progress |
| ❌ | Does not work, or no solution found yet |
| ❓ | Unknown or not tested |

| Hardware | ID | Status | Notes |
|---|---|---|---|
| Intel graphics | `8086:7d67` | ✅ Works | `i915` |
| Internal display | | ✳️ Works, but only up to 144 Hz | The panel supports 300 Hz, but `i915` does not offer it. PSR2 works |
| NVIDIA graphics | `10de:2c59` | ✅ Works with the included driver | `nouveau`. Powers off when idle. [Test results](docs/nvidia.md). NVIDIA's own driver not tested yet |
| Advanced Optimus (display switching) | | ❓ Not tested | [What to check](docs/nvidia.md#advanced-optimus) |
| Wi-Fi 7 (Killer BE1750, Intel BE200) | `8086:272b` | ✅ Works | `iwlwifi` |
| Ethernet (Killer E5000, Realtek RTL8126A) | `10ec:5000` | ❗ Disappears after suspend until a restart, and wastes about 5 W | [Details](docs/power.md#ethernet). `r8169`. Not tested with a cable yet |
| Suspend (s2idle) | | ✳️ Works, except for Ethernet | [Tested once, for 13 minutes](docs/power.md#suspend) |
| Webcam (8 MP) | `0bda:558c` | ✅ Works | Privacy light works |
| IR camera | `0bda:558c` | ✅ Works | |
| Speakers, microphone | | ✅ Works | SoundWire, Realtek RT722 and RT1320 |
| 3.5 mm jack | | ✅ Works | Tested with headphones, not with a headset microphone |
| Bluetooth | `8087:0036` | ✅ Works | `btusb` |
| Keyboard | `0d62:9abc` | ☑️ Works, but M1 to M4 and the performance key (F6) need setting up | [Setup, and what each special key does](docs/keyboard.md) |
| Touchpad | `06cb:cff2` | ✅ Works | |
| Lighting (AlienFX) | `187c:0551` | ❓ Not tested | |
| Thunderbolt 5, DisplayPort over USB-C | `8086:5780` | ❓ Not tested | |
| Battery status and charging | | ✅ Works | With the BIOS setup's Adaptive charging, it charged at 81% but not at 94%. GNOME cannot set charge limits; the BIOS setup can |
| Fan control and performance modes | | ✅ Works | `alienware-wmi`. GNOME's power modes also change the laptop's own mode. [In Performance the fans run fast even when idle](docs/power.md#power-modes-and-fans) |
| Ambient light sensor | | ✅ Works | Automatic screen brightness in GNOME |
| Presence sensor | | ✅ Works | GNOME does not use it. Takes about 4 seconds to detect someone after it is turned on |
| SD card reader | `10ec:525a` | ✅ Works | `rtsx_pci`. Push-in slot without a spring, the card sticks out about 11 mm |
| HDMI | | ❓ Not tested | |
| NPU | `8086:ad1d` | ☑️ Works, but stays at 733 MHz after boot until its driver is loaded again | [OpenVINO needs Intel's NPU compiler, which Fedora does not include](docs/npu.md) |

## Guides

- [Keyboard](docs/keyboard.md): what the special keys do, setting up M1 to M4 and the performance key
- [Power use](docs/power.md): suspend, Ethernet problems, idle power, power modes and fans
- [NPU](docs/npu.md): setup, the 733 MHz problem, driver tests, and inference speed and power compared with the CPU and GPU
- [NVIDIA](docs/nvidia.md): test results with the included driver, and what is left to check

## Licence

[MIT](LICENSE)
