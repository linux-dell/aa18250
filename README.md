# Linux on the Alienware 18 Area-51 (AA18250)

> Unofficial. Not affiliated with or endorsed by Dell, Alienware or the Fedora Project.

## Official support

- No Dell official Linux support
- Not Ubuntu Certified
- Not RHEL Certified

\*As of 2026-12-23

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
| OS | Fedora Workstation 45: the Live image (kernel 7.2.11) and an installed system (kernel 7.3.10), GNOME 51 on Wayland |
| NVIDIA driver | `nouveau` (included in Fedora); NVIDIA's own driver not installed yet |

Last checked: 2026-12-23. Other configurations and versions may behave differently.

> [!NOTE]
> The tests use Fedora, but this repository prefers solutions that work on any
> distribution.

## OS installation

Fedora 45 Workstation only installs in AHCI/NVMe mode.

> [!TIP]
> See
> [firmware-setup](https://github.com/linux-dell/firmware-setup#storage-mode-satanvme-operation)
> for details, workarounds, **especially if Windows is installed**.

## Hardware status

As of Fedora 45.

| | Meaning |
|---|---|
| ✅ | Works out of the box |
| ✳️ | Works, but worth a look, for example something to optimise |
| ☑️ | Works after extra steps, such as installing a driver or running a script |
| ❗ | Works, but with a problem that affects use |
| **⚠️** | **Needs action from the user to avoid a problem** |
| 🔄 | Work in progress by us |
| ❌ | Does not work, or no solution found yet |
| ❓ | Unknown or not tested |
| ➖ | Not supported / not applicable |

| Hardware | ID | Status | Notes |
|---|---|---|---|
| Intel graphics | `8086:7d67` | ✅ | `i915` |
| Internal display | | ✳️ | [Only up to 144 Hz](#internal-display-refresh-rate). PSR2 works |
| NVIDIA graphics | `10de:2c59` | ✅ | `nouveau`. Powers off when idle. [Test results](docs/nvidia.md). NVIDIA's own driver not tested yet |
| Advanced Optimus (display switching) | | ❓ | [What to check](docs/nvidia.md#advanced-optimus) |
| Wi-Fi 7 (Killer BE1750, Intel BE200) | `8086:272b` | ✅ | `iwlwifi` |
| Ethernet (Killer E5000, Realtek RTL8126A) | `10ec:5000` | ❗ | [Disappears after suspend, and wastes about 5 W](#ethernet). `r8169`. Not tested with a cable yet |
| Suspend (s2idle) | | ✳️ | Works, except for Ethernet. [Tested once, for 13 minutes](docs/power.md#suspend) |
| Webcam (8 MP) | `0bda:558c` | ✅ | Privacy light works |
| IR camera | `0bda:558c` | ✅ | |
| Speakers, microphone | | ✅ | SoundWire, Realtek RT722 and RT1320 |
| 3.5 mm jack | | ✅ | Tested with headphones, not with a headset microphone |
| Bluetooth | `8087:0036` | ✅ | `btusb` |
| Keyboard | `0d62:9abc` | ☑️ | M1 to M4 and the performance key (F6) need setting up. [Setup, and what each special key does](docs/keyboard.md) |
| Touchpad | `06cb:cff2` | ✅ | |
| Lighting (AlienFX) | `187c:0551` | ❓ | |
| Thunderbolt 5, DisplayPort over USB-C | `8086:5780` | ❓ | |
| Battery status and charging | | ✅ | |
| Charging limits | | ➖ | GNOME cannot set a limit. With a limit set in the BIOS setup, GNOME shows "fully charged" and displays the correct percentage |
| Fan control and performance modes | | ✅ | `alienware-wmi`. GNOME's power modes also change the laptop's own mode. [In Performance the fans run fast even when idle](docs/power.md#power-modes-and-fans) |
| Ambient light sensor | | ✅ | Automatic screen brightness in GNOME |
| Presence sensor | | ✅ | GNOME does not use it. Takes about 4 seconds to detect someone after it is turned on |
| SD card reader | `10ec:525a` | ✅ | `rtsx_pci`. Push-in slot without a spring, the card sticks out about 11 mm |
| HDMI | | ❓ | |
| **NPU** | `8086:ad1d` | **⚠️ Privacy warning** | **[See below](#npu)** |

## AI capability

See [benchmark](docs/npu.md#inference).

## Known issues

### Ethernet

**Problem:** the Ethernet controller disappears after suspend, and only a restart brings
it back. While it is present, it keeps the CPU out of deep idle states, which costs about
5 W when idle.

**Solution:** none yet. Details: [Power use](docs/power.md#ethernet).

### Internal display refresh rate

**Problem:** the panel supports 300 Hz, but `i915` offers at most 144 Hz.

**Solution:** none yet.

### NPU

**Problem:** OpenVINO lists the NPU, but compiling any model for it fails with
`ZE_RESULT_ERROR_UNSUPPORTED_FEATURE`, because Fedora's `intel-npu-driver` does not include
the model compiler. Also, after every boot the NPU runs at 733 MHz instead of 1600 MHz, so
inference is about half as fast. Also, OpenVINO sends telemetry by default.

**Solution:** use the compiler library from Intel's `linux-npu-driver` release of the same
version, load the driver again after boot, and turn off OpenVINO's telemetry. Steps:
[npu-intel-3720](https://github.com/linux-dell/npu-intel-3720#setup) and
[733 MHz after boot](docs/npu.md#733-mhz-after-boot).

## Guides

- [Keyboard](docs/keyboard.md): what the special keys do, setting up M1 to M4 and the performance key
- [Power use](docs/power.md): suspend, Ethernet problems, idle power, power modes and fans
- [NPU](docs/npu.md): setup, the 733 MHz problem, driver tests, and inference speed and power compared with the CPU and GPU
- [NVIDIA](docs/nvidia.md): test results with the included driver, and what is left to check

## Licence

[MIT](LICENSE)
