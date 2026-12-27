# Project Pentagon

Multiple operating systems on Exynos 990 phones, starting with the **Galaxy S20 FE**
(`r8s`, SM-G780F). Other Exynos 990 devices and other SoCs later.

| OS | State on the S20 FE |
|---|---|
| Android | Runs natively (stock and custom ROMs) |
| Windows 11 ARM64 | Boots and is usable; drivers in progress |
| iOS 16.5 | Not booted on the S20 FE yet; ported from Jesvi-iOS |
| Linux | Soon |
| macOS | Planned |

Legend: ✅ works on the S20 FE · 🔧 in progress · 🧪 built, not yet tested on the S20 FE ·
⏳ expected to carry over, untested · ❌ not working yet

---

## Galaxy S20 FE (r8s) status

### Windows 11 ARM64

Source: [exynos990-windows](https://github.com/devdoingsomethingidkfr/exynos990-windows)
(branch `exynos990-s20`). Silicium UEFI (Mu-Silicium) plus our own drivers.

| Area | Status | Notes |
|---|---|---|
| Boot | ✅ | From internal UFS storage, test-signed drivers |
| CPU | ✅ | All 8 cores (4× Cortex-A55, 2× Cortex-A76, 2× Mongoose M5), with the right big/little scheduling. Windows is only told about CPU features every core has, so browsers (Edge, Brave) work |
| Storage | ✅ | UFS |
| Display | ✅ | 120 Hz |
| Touchscreen | ✅ | As a touchscreen; the on-screen keyboard pops up |
| Buttons | ✅ | Volume, power button |
| Battery | ✅ | Level and charging (MAX77705) |
| Restart | ✅ | |
| Shut down | 🧪 | |
| Dual boot | ✅ | Switch both ways: "Windows" app / quick settings tile in Android, "Restart to Android" on the Windows desktop |
| Wi-Fi | ✅ | Qualcomm QCA6390 on PCIe, with Qualcomm's ARM64 driver (patched locally for the Exynos's lack of MSI). Connects to WPA2 networks and runs at full speed. Needs the UEFI's Wi-Fi boot mode |
| USB host | ✅ | Keyboards and USB hubs work (USB 2.0 speed; USB 3 not yet). Hubs need the UEFI's always-on USB power setting |
| GPU acceleration | 🔧 | Our own Mali-G77 display driver: 120 Hz with vsync and a smooth desktop and animations. Direct3D/Vulkan rendering and video decoding not yet |
| Audio | ❌ | |
| Bluetooth | ❌ | Same chip as Wi-Fi |
| Cameras | 🔧 | All 4 cameras answer. The main camera (S5K2LD) takes real photos in a firmware test; front camera (IMX616) picture in progress. No Windows camera driver yet |
| Cellular, sensors, fingerprint | ❌ | |
| HDMI out (USB-C DisplayPort) | ❌ | After GPU acceleration |

### iOS 16.5

Base: [Jesvi-iOS](https://github.com/jesvi-eulah/Jesvi-iOS), which runs iOS 16.5 on the
Galaxy S20, S20+ and S20 Ultra. Jesvi-iOS lists the S20 FE as not booted yet, so nothing
below is confirmed on the S20 FE.

Listed here are only the parts of Jesvi-iOS that use hardware the S20 FE shares with the
S20 (the Exynos 990 chip and its companions). Those should carry over once iOS boots.

| Area | Status | From Jesvi-iOS (S20 LTE) |
|---|---|---|
| Boot | 🔧 | XNU loader and kernel; the S20 FE profile still has to be made |
| Graphics | ⏳ | Metal on Mali-G77, OpenGL ES through Mesa |
| Storage | ⏳ | UFS, microSD (exFAT) |
| USB | ⏳ | USB networking, serial console, Finder file access |
| Power | ⏳ | USB PD charging, thermal management |
| Cellular | ⏳ | LTE data, VoLTE, SMS (needs testing: modem setup may differ) |

Not listed because the S20 FE's hardware differs from the S20's, so these need their own
work: Wi-Fi and Bluetooth (the S20 FE has a Qualcomm QCA6390, not the S20's Broadcom chip),
touchscreen, display panel (FHD+ 120 Hz, no QHD), cameras, fingerprint sensor, audio and
sensors.

Limits that apply anyway (from Jesvi-iOS): App Store downloads don't work (FairPlay DRM),
iMessage and FaceTime are unavailable, Apple ID setup needs a companion Mac.

### Android

Runs natively: stock firmware and custom ROMs (for example ArtisanROM).

### Linux, macOS

Not started.

---

## Credits

- [Jesvi-iOS](https://github.com/jesvi-eulah/Jesvi-iOS) by Jesvi Jonathan and contributors: the iOS base
- [Project Silicium / Mu-Silicium](https://github.com/Project-Silicium/Mu-Silicium): the UEFI under Windows
- [exynos990-windows](https://github.com/devdoingsomethingidkfr/exynos990-windows): the Windows port
- [halal-beef](https://github.com/halal-beef): Mu-Silicium work on Exynos devices and [fixgpt](https://github.com/halal-beef/fixgpt) (the Samsung GPT header fix Windows needs), and the tip behind the 8-core fix

Independent of Apple, Microsoft and Samsung.
