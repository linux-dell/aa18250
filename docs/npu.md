# NPU

**Status: works on Fedora 45 after two extra steps.** The NPU (Intel NPU 3720, "Intel AI
Boost", PCI `8086:ad1d`) passes Intel's driver tests and runs inference through OpenVINO.
It needs Intel's model compiler, which Fedora does not include, and after every boot it
stays at 733 MHz until its driver is loaded again. Then it runs at its full 1600 MHz in
every power mode, and on this laptop's test model it is faster and uses less energy per
result than the integrated GPU.

## Setup

The kernel driver (`intel_vpu`), the firmware and the user-space driver are all in
Fedora. What is missing is the model compiler: Fedora's `intel-npu-driver` package does
not include it, so OpenVINO lists the NPU but compiling any model for it fails with
`ZE_RESULT_ERROR_UNSUPPORTED_FEATURE`. Intel ships the compiler,
`libnpu_driver_compiler.so`, in the `intel-driver-compiler-npu` package of its
[linux-npu-driver](https://github.com/intel/linux-npu-driver/releases) releases, built
for Ubuntu. Taking the library from the release of the same version as Fedora's driver
(1.32.0) and pointing `LD_LIBRARY_PATH` at it is enough; nothing has to be installed
system-wide.

Tested with:

| | Version |
|---|---|
| Kernel | 7.3.10 |
| `intel-npu-firmware` | 20261124 (firmware version 20261028) |
| `intel-npu-driver` | 1.32.0 |
| `intel-compute-runtime` | 26.44.40734.11 (for the integrated GPU) |
| OpenVINO | 2026.5.1, from pip |

After upgrading `intel-npu-firmware`, run `sudo dracut -f` before rebooting: Fedora puts
the NPU firmware into the initramfs, and the package upgrade does not rebuild it, so the
old firmware stays in use.

## 733 MHz after boot

After every boot, the NPU runs at most at 733 MHz while busy, in every power mode, so
inference is about half as fast. Loading the driver again brings it to 1600 MHz until the
next boot:

```
sudo modprobe -r intel_vpu && sudo modprobe intel_vpu
```

| | NPU clock while busy | Inference (battery, Balanced) |
|---|---|---|
| After boot | 733 MHz | 244 FPS |
| After loading the driver again | 1600 MHz | 529 FPS |

This was the same with firmware 20260820 and 20261028, with kernels 7.2.11 and 7.3.10, in
the Fedora Live session and in the installed system, on battery and on AC, with the screen
on and off, after a suspend, and after a cold boot. Loading the driver with
`pll_min_ratio=48` (the 1600 MHz ratio as the lowest allowed) also gives 1600 MHz, so the
NPU and the processor's power management can run it at full clock. The cause is not known
yet.

## Driver tests

Intel's `npu-kmd-test` and a subset of `npu-umd-test` (from `intel-npu-driver-test`), run
in all four power conditions with the same result:

| | Result |
|---|---|
| `npu-kmd-test` | 91 passed, 5 skipped |
| `npu-umd-test` | 131 passed, 27 skipped, 4 failed |
| NPU clock while busy | 1600 MHz, the maximum, after loading the driver again |

The four failures are `CommandMemoryFill.FillMemoryWithPattern/1` and `/2`, and
`CommandMemoryFill.FillMemoryWithPatternUseEventSync/1` and `/2`. They fail on another
computer with the same NPU as well, and with older firmware. Inference is not affected.

## Inference

A small CNN (12 convolution layers, input 224×224, random weights, ONNX) run with
OpenVINO's `benchmark_app` (throughput mode) for 20 s on each device, 3 runs per power
condition, with the screen off and the backlight at 0. Power is the CPU package power
(RAPL), which includes the integrated GPU and the NPU; idle is the package power with
nothing running. Ranges are over the 3 runs. The NVIDIA GPU is not included: OpenVINO
does not support it.

| | Battery, Balanced | Battery, Performance | AC, Balanced | AC, Performance |
|---|---|---|---|---|
| Idle | 9.6 W | 10.2 W | 9.5 W | 10.0–10.1 W |
| CPU | 178–179 FPS, 65–69 W | 177–178 FPS, 68–69 W | 261–263 FPS, 152 W | 281–282 FPS, 181–182 W |
| Integrated GPU | 354 FPS, 24–25 W | 325–328 FPS, 27–28 W | 354 FPS, 27 W | 355 FPS, 31–33 W |
| NPU | 529 FPS, 20 W | 527 FPS, 23 W | 530 FPS, 21 W | 530 FPS, 23–24 W |

- The NPU runs at 1600 MHz and at about the same speed in every condition. Performance
  mode only adds about 3 W.
- On battery the CPU is held to about 65–70 W in both modes. On AC it reaches 152 W in
  Balanced mode and 181 W in Performance mode, and is about 50–60% faster.
- On battery, Performance mode gives nothing: the integrated GPU is about 8% slower, and
  the battery drain when idle is about 10 W higher (19 W against 30 W), mostly from the
  fans.
- In Balanced mode the NPU gives about 26 FPS per watt (about 48 counting only the power
  above idle), the integrated GPU about 14 (about 22). Other models may give other
  results.
- First compile with an empty cache: NPU about 170–220 ms, but 530 ms on battery in
  Balanced mode; integrated GPU about 0.7–1.2 s. From the cache: NPU about 20–45 ms,
  integrated GPU about 190–340 ms.
