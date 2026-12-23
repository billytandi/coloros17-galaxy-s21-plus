<div align="center">

<img src="assets/banner.svg" alt="ColorOS 17.0.1 on Samsung Galaxy S21+ 5G (SM-G996B / Exynos 2100)" width="100%" />

# Custom ROM ColorOS 17 on Samsung Galaxy S21+ 5G (SM-G996B)

**A 2021 Exynos flagship running OnePlus 13's ColorOS 17.0.1 (Android 17) — with a clear look at what works, what needs a fix, and how to install or roll back safely.**

![Device](https://img.shields.io/badge/Device-Galaxy%20S21%2B%205G%20%2F%20Exynos%202100-1428A0?style=for-the-badge&logo=samsung&logoColor=white)
![ROM](https://img.shields.io/badge/ROM-ColorOS%2017.0.1%20%2F%20Android%2017-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Kernel](https://img.shields.io/badge/Kernel-FlopKernel%20%2B%20KernelSU%20Next-00C853?style=for-the-badge&logo=linux&logoColor=white)
![Companion Fixes](https://img.shields.io/badge/Companion%20Fixes-s21plus--coloros17--mods-60A5FA?style=for-the-badge&logo=github&logoColor=white)

**Companion fixes & technical deep-dives:** [`billytandi/s21plus-coloros17-mods`](https://github.com/billytandi/s21plus-coloros17-mods)

**Final docs & research:** [Research Index](https://github.com/billytandi/s21plus-coloros17-mods/blob/main/docs/RESEARCH_INDEX.md) · [Final Handover](https://github.com/billytandi/s21plus-coloros17-mods/blob/main/docs/HANDOVER_FINAL.md) · [Final Status](https://github.com/billytandi/s21plus-coloros17-mods/blob/main/docs/STATUS_FINAL.md) · [Original Bug Research Notes](https://github.com/billytandi/s21plus-coloros17-mods/tree/main/docs/research) · [Backup Manifest & Restore Guide](https://github.com/billytandi/s21plus-coloros17-mods/blob/main/backup-manifest/README.md) · [Raw Backup Archive (Release)](https://github.com/billytandi/s21plus-coloros17-mods/releases/tag/final-archive-2026-12-23)

</div>

---

## Why ColorOS 17 on a Galaxy S21+?

The Galaxy S21+ 5G (`SM-G996B`, Exynos 2100) still has flagship-grade hardware: a gorgeous 120 Hz AMOLED display, a capable triple camera, and enough horsepower for a modern, fluid UI — but Samsung stopped at One UI 6/7 while the hardware can comfortably run newer Android builds.

Porting **ColorOS 17.0.1 (Android 17)** from the OnePlus 13 gives this phone a second wind:

- **Liquid Glass aesthetics** — translucent, layered surfaces and modern typography that feel native to Android 17.
- **Buttery-smooth animations** — ColorOS's fluid motion system runs well on the 120 Hz panel (and gets even snappier with 0.5× animation scale tuning).
- **OnePlus 13 feature set on S21+ hardware** — a fresh camera app, Quick Settings, O+ Connect, and a full Android 17 base.
- **A real daily driver with the right fixes** — video audio, 4K60 recording, volume tuning, thermal efficiency, and torch brightness are all solvable with reversible KernelSU modules.

> **Heads-up:** this is a community port, not an official Samsung release. Some hardware-specific features (telephoto enumeration, video EIS, Quick Share ↔ AirDrop) hit hard HAL or server-side limits. Everything is documented honestly below.

---

## UI Showcase

Real screenshots captured on the Galaxy S21+ 5G running ColorOS 17.0.1 (Android 17) — no placeholders, no mockups.

| Home Screen | Quick Settings + SenterLevel | Camera UI (4K60 / 0.5×) | About Phone |
| :---: | :---: | :---: | :---: |
| <img src="assets/screenshots/01_homescreen.png" width="200" alt="ColorOS 17 home screen on Galaxy S21+" /> | <img src="assets/screenshots/02_quicksettings_torch.png" width="200" alt="Quick Settings with SenterLevel torch brightness slider" /> | <img src="assets/screenshots/03_camera_4k60.png" width="200" alt="OplusCamera video UI with 4K60 selected" /> | <img src="assets/screenshots/04_about_phone.png" width="200" alt="About phone showing ColorOS 17.0.1 on Samsung Galaxy S21+" /> |
| **Home Screen** | **Quick Settings + SenterLevel Liquid Glass slider** | **Camera UI — 4K60 & 0.5×** | **About Phone** |

---

## Feature Status Matrix — What Works vs. Known Limitations

### Working Out-of-the-Box

- **ColorOS 17.0.1 UI & animations** — full Android 17 base from the OnePlus 13 port, smoothly animated on the 120 Hz display (0.5× animation scale tuning applied for extra snappiness).
- **FlopKernel with built-in KernelSU support** — performance kernel included with the ROM; no separate kernel compilation required.
- **Basic telephony & connectivity** — calls, mobile data, and Wi-Fi work as a daily driver.
- **O+ Connect** — ColorOS cross-device file sharing works within the OPPO/OnePlus/ColorOS ecosystem.
- **Photos** — main (`rear_main`), ultrawide (`rear_wide`), and front cameras capture stills normally.

### Working After Applying Our Fixes

All fixes are reversible KernelSU Next modules from the companion repo **[billytandi/s21plus-coloros17-mods](https://github.com/billytandi/s21plus-coloros17-mods)**:

| Fix | Module / App | What it solves |
|---|---|---|
| **Camcorder Video Audio** | `coloros_camera_audio_fix` v1.1 | Fixes stock port silent/distorted video audio → clean **AAC 48 kHz stereo 256 kbps, 0% clipping** via a Thumb-16 patch on `audio.primary.exynos2100.so` + media stack bypasses. |
| **4K 60fps & 1080p 60fps Video** | `coloros_camera_60fps_fix` v1.1 | Unlocks 60 fps recording on **1× (`rear_main`) and 0.5× (`IMX563` ultrawide)** with a patched `libexynoscamera3.so` plus protobuf/config patchers. |
| **Linear One UI-style Volume Curve + Speaker Tuning** | `coloros_volume_curve_fix` v1.3 | 5-point linear-feel volume curve (`50% = -7.5 dB`, `1% = -36 dB`) and **+3 dB** CS35L41 speaker gain (`817 → 841`). |
| **Thermal & Idle Efficiency** | `coloros_thermal_uclamp_fix` v1.0 | Normalizes Exynos `uclamp` (`sched_util_clamp_min` `1024 → 0`): Cortex-X1 idle drops **2912 → 533 MHz**, MIF **1014 → 676 MHz**, SoC **−2–5 °C**, without touching kernel thermal trips. |
| **5-Level Torch Brightness Control** | `SenterLevel` v1.7 QS Tile | ColorOS-style **Liquid Glass slider** in Quick Settings driving 5 validated sysfs LED steps (**60–200 mA**) to bypass the 1-step HAL torch lock. |
| **USB-C DAC / AUX Audio Policy** | `coloros_usb_audio_fix` v1.0 | Restores missing USB `devicePort`, routes, and `xi:include` policies so Type-C DAC adapters are recognized. Module is ready and verified in policy dumps; physical DAC listening test pending. |
| **Screen Recording — Higher Frame Rate / VFR** | `coloros_screenrecord_fix` v1.0 | Switches ColorOS Screen Recorder from the 60 Hz Fixed pacer to Dynamic/VFR (`recording_settings_frame_rate=0`) and keeps `debug.sf.enable_hwc_vds=false`. Live-verified: average **61–62 → 78–83 fps**, scroll **95–119 fps**, **≈2× unique frames**. **Post-reboot verification pending.** **Limitation:** App Drawer blur (`backgroundBlurRadius=180`) still causes **35.4% duplicate frames** and a **1.04 s peak stall**. |
| **Debloat CN (ColorOS/Oplus/Heytap bloat)** | `debloat-cn` scripts (no module) | Disables 29 additional CN bloat packages via `pm disable-user --user 0`, taking the device from **30 → 59 disabled packages** (`lockassistant` rejected by system, `htms_sandboxed` not installed). Fully reversible with `pm enable --user 0`. |

### Not Working / Hardware & HAL Limitations

- **64 MP Telephoto Lens (`S5KGW2`) & native 8K video** — the sensor and driver exist, but the Samsung Exynos Camera HAL enumeration and OplusCamera SDK/config mapping have no `rear_tele` path; forcing Camera ID 5 destabilizes CameraService. Documented as a HAL/SDK gap.
- **Video EIS / VDIS Stabilization** — OplusCamera sends AOSP `CONTROL_VIDEO_STABILIZATION_MODE`, while the Exynos HAL expects Samsung vendor tags (`SWVDIS_MODE` / `SUPER_VDIS_MODE`). **OIS on the main camera still works**; video stabilization is a protocol mismatch, not a missing sensor.
- **Quick Share ↔ AirDrop** — Google's cross-platform Quick Share server-side feature is gated/unsupported on this port; ColorOS provides **O+ Connect** instead for ecosystem sharing.

---

## Do You Need to Worry About Root / Kernel?

**No manual kernel compilation or extra root setup is needed.**

- **FlopKernel**, the kernel bundled with this ColorOS 17 port, already ships with **KernelSU Next** support out of the box. Install the **KernelSU Next Manager** app, and root is ready.
- Every fix in the companion repo is a **reversible KernelSU module** (or a small optional QS tile app). Nothing modifies `/vendor`, `/odm`, `/system`, or `/product` permanently — files are bind-mounted at boot inside the global mount namespace (`su -mm`).
- **Toggle off + reboot = clean revert.** Each module includes a rollback script, and disabling the module in KernelSU Next Manager restores stock port behavior after a reboot.
- Binary camera patches (`libexynoscamera3.so`, `OplusCamera` configs) are **not redistributed**; the repo provides the scripts and guide so you generate payloads from your own device.

---

## Quick Roadmap to Try It Yourself

1. **Read the install guide** → [`docs/INSTALL_GUIDE.md`](docs/INSTALL_GUIDE.md) — prerequisites, backups, XDA download, flashing ROM + FlopKernel, KernelSU setup.
2. **Flash ColorOS 17.0.1 + FlopKernel** — follow the official XDA thread by **Ashlan.apk**: [XDA Thread 4812958](https://xdaforums.com/t/rom-17-sm-g996b-coloros-17-0-1-for-galaxy-s21-5g-exynos.4812958/).
3. **Apply post-install fixes** → [`billytandi/s21plus-coloros17-mods`](https://github.com/billytandi/s21plus-coloros17-mods) — start with plug-and-play modules (audio, volume, thermal, USB policy, SenterLevel), then generate camera 60fps payloads from your device if you want 4K60, and verify with `tools/verify_reboot.sh`.
4. **Know your safety net** → [`docs/ROLLBACK_TO_STOCK.md`](docs/ROLLBACK_TO_STOCK.md) — disable individual modules or fully restore stock One UI with Odin / `odin4` (`BL` + `AP` + `CP` + `CSC`).

---

## Legal, Credits & Disclaimer

- **ROM port credit:** ColorOS 17.0.1 port for Galaxy S21+ 5G (SM-G996B / Exynos 2100) by **Ashlan.apk** — original release thread: [XDA Thread 4812958](https://xdaforums.com/t/rom-17-sm-g996b-coloros-17-0-1-for-galaxy-s21-5g-exynos.4812958/).
- **Kernel credit:** **FlopKernel**, bundled with the ROM and providing KernelSU Next support.
- **Companion fixes & documentation:** **Billy Tandi** ([@billytandi](https://github.com/billytandi)) — [s21plus-coloros17-mods](https://github.com/billytandi/s21plus-coloros17-mods).
- **No ROM zips, firmware images, APKs, `.so` libraries, or other proprietary binaries are hosted in this repository.** Download the ROM from the official XDA thread and use your own device files for patching.
- This is **independent community documentation** and is not affiliated with or endorsed by Samsung, OPPO/ColorOS, OnePlus, Google, the XDA author, or the KernelSU project.
- Unlocking the bootloader, flashing custom ROMs, and rooting **void warranties and can brick your device**. Back up your data and EFS partitions first. **Proceed at your own risk.**
- Documentation and code in this repository are licensed under the [MIT License](LICENSE).
