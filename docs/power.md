# Power use

Everything on this page was measured in a Fedora Live session with kernel 7.2.11, so it still
needs to be repeated on an installed system.

## Suspend

The only suspend mode available is `s2idle`. Tested once, with the lid closed on battery:

| | |
|---|---|
| Time asleep | 13 minutes |
| Time in the deepest idle state (S0ix) | about 99%, nearly all in S0i2.2 |
| Average power | roughly 1.6 W, but the test was too short for a reliable figure |

The fans stopped while asleep. The display, touchpad, keyboard lighting, sound, Wi-Fi and
Bluetooth all worked after waking up, but the Ethernet controller did not come back, see
below. The kernel also reports that the memory temperature sensors (`spd5118`)
failed to resume.

To measure: battery loss over a whole night.

## Ethernet

The Ethernet controller (Realtek RTL8126A, `r8169`) has two problems. No cable was connected in
any of these tests.

**It disappears after suspend.** Happened in the only suspend test so far:

```
r8169 0000:84:00.0: Unable to change power state from D3hot to D0, device inaccessible
```

Only a restart brought it back. None of these did: rescanning the PCI bus, reloading `r8169`,
resetting its PCIe port, or removing the port and rescanning (these were tried on a
controller that had disappeared in the other way described below).

**It keeps the CPU out of deep idle states.** While the controller is present, the CPU package
never goes deeper than C2. Measured in one session, idle in Balanced, brightness at about 10%:

| Ethernet controller | Battery drain | CPU package |
|---|---|---|
| Present, PCIe power saving (ASPM) off, the default | 20 W | 9.3 W, C2 at most |
| Present, ASPM L1 on | 19 W | 9.2 W, C2 at most |
| Gone from the PCI bus | about 14 W | 5.9 W, reaches C8 |

> [!WARNING]
> Do not turn on the deeper ASPM states (L1.1 and L1.2) for this controller. It disappeared
> from the PCI bus right after they were turned on, and only a restart is known to bring it
> back.

To check:

- Turning the controller off in the BIOS setup, for those who do not use it
- Whether unloading `r8169` before suspend keeps the controller from disappearing
- Whether it still happens with newer kernels, and with a cable connected

## Idle

Screen on, nothing running, brightness at about 30%, NVIDIA GPU suspended, on battery:

| Power mode | Battery drain | CPU package |
|---|---|---|
| Performance | Not measured | |
| Balanced | 23.7 W | 9.3 W |

This is high. The CPU cores are idle about 98% of the time, but the CPU package never goes
deeper than C2. The [Ethernet controller](#ethernet) is the main cause found so far.

## Power modes and fans

GNOME's power modes also switch the laptop's own mode, and the fans follow it even when
nothing is running:

| GNOME power mode | Laptop mode | Fan speed when idle |
|---|---|---|
| Power Saver | `quiet` | about 1550–1950 RPM |
| Balanced | `balanced` | about 1800–2200 RPM |
| Performance | `performance` | about 4100–4500 RPM |

In Performance the fans run this fast even with the CPU at 36 °C and the GPU at 30 °C. Using
Performance with quieter fans probably needs a separate setting. To check:

- Keeping GNOME in Performance while setting the laptop's mode to `balanced` in
  `/sys/firmware/acpi/platform_profile`, and how much performance that costs
- The laptop's `custom` mode, and the fan controls of the `alienware-wmi` driver

## Display (PSR)

PSR (Panel Self Refresh) lets the panel show a still image from its own memory, so the GPU
can idle. PSR2 works out of the box on the internal display, with default `i915` settings.

- To measure: the power difference between 144 Hz and 60 Hz
