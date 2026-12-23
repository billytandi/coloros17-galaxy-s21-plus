# Installation Guide — ColorOS 17.0.1 on Galaxy S21+ 5G (SM-G996B)

A step-by-step guide to installing the ColorOS 17.0.1 (Android 17) community port and FlopKernel on the **Samsung Galaxy S21+ 5G (`SM-G996B`, Exynos 2100)**, then applying the post-install fixes from **[billytandi/s21plus-coloros17-mods](https://github.com/billytandi/s21plus-coloros17-mods)**.

> **Read everything first.** Flashing a custom ROM wipes your data, trips Knox, and can brick the device if you flash the wrong model or firmware. You proceed at your own risk.

---

## Prerequisites

| Requirement | Details |
|---|---|
| **Model** | **SM-G996B only** (Galaxy S21+ 5G, Exynos 2100 / `t2s`). Do **not** flash on `G996B` carrier variants with locked bootloaders, Snapdragon S21+ models, or `G991B`/`G998B`. |
| **Bootloader** | Unlocked bootloader (`OEM unlock` enabled in Developer options). This wipes data and trips Knox. |
| **PC & tools** | Windows/Linux PC with USB cable, Samsung USB drivers, **Odin** (Windows) or **`odin4`** (Linux), and a working `adb`/fastboot-aware setup. |
| **Backups** | Full backup of your **stock firmware**, personal data, and **`efs` / `sec_efs`** partitions. Store EFS backups somewhere safe and offline — losing EFS can break IMEI/cellular connectivity permanently. |
| **Battery** | At least 60% charge before flashing. |
| **Stock firmware** | Download the matching SM-G996B stock firmware for your region before starting — you need it if you ever want to return to stock One UI. |
| **Time** | Set aside 1–2 hours for first install, setup, and verification. |

### Recommended backup commands (device rooted / adb shell with `su`)

Create an EFS backup and pull it to your PC before flashing anything:

```bash
# On the device (or via adb shell su -c)
tar -C / -cf /sdcard/efs_backup.tar efs sec_efs 2>/dev/null

# From your PC
adb pull /sdcard/efs_backup.tar ./efs_backup.tar
```

Also keep a copy of your current stock `BL`, `AP`, `CP`, and `CSC` firmware files, and export your contacts/photos/messages with Samsung Cloud or Smart Switch.

> **Never share your EFS backup or device serial numbers publicly.**

---

## Step 1 — Download ColorOS 17.0.1 ROM

1. Open the official XDA thread: **[ROM 17 SM-G996B ColorOS 17.0.1 for Galaxy S21 5G Exynos](https://xdaforums.com/t/rom-17-sm-g996b-coloros-17-0-1-for-galaxy-s21-5g-exynos.4812958/)** by **Ashlan.apk**.
2. Read the entire first post, including the latest release notes, known issues, and required files (ROM package, FlopKernel, Odin/`odin4` instructions, and any prerequisite firmware).
3. Download the files only from the links provided in that thread. **This repository does not host ROM zips, kernels, or firmware images.**
4. Verify file integrity (checksums, if provided) and extract archives only on your PC.

---

## Step 2 — Flash ROM + FlopKernel

Follow the XDA thread instructions exactly — they are the source of truth. The high-level flow on this device is:

1. **Back up** data and confirm your `efs_backup.tar` is safely on your PC.
2. **Unlock the bootloader** if not already unlocked (enable Developer options → OEM unlocking → fastboot/download mode unlock). This erases user data.
3. **Boot into Download Mode** (power off, then hold Volume Up + Volume Down and connect USB).
4. **Flash the ROM package and FlopKernel** using Odin (Windows) or `odin4` (Linux) according to the thread's slot/file mapping (typically `BL`, `AP`, `CP`, `CSC`). Use the exact files and options specified by the author — do not improvise with Home CSC unless the guide says so.
5. **First boot** can take several minutes (10–20+ min). Do not disconnect power or interrupt the process.
6. Complete the initial ColorOS setup wizard (Wi-Fi, Google account optional, skip restore).
7. **Confirm baseline functionality** before installing fixes:
   - calls, mobile data, and Wi-Fi work;
   - OplusCamera opens and takes photos;
   - Play/Google services behave as described in the XDA thread.

> **Troubleshooting boot loops:** if the device does not boot after flashing, re-check that you flashed SM-G996B files, boot to recovery, and factory reset; if needed, restore stock firmware with Odin (see [`ROLLBACK_TO_STOCK.md`](ROLLBACK_TO_STOCK.md)).

---

## Step 3 — Set Up KernelSU Next Manager

FlopKernel bundled with the ROM already includes **KernelSU Next** support — you do **not** need to compile or flash a separate kernel.

1. From the ROM / XDA thread resources, install **KernelSU Next Manager** (APK supplied by the ROM author or the official KernelSU Next release page).
2. Open the manager and confirm KernelSU status is active and working.
3. Grant superuser access when prompted for:
   - your file manager / terminal app (needed to copy modules into `/data/adb/modules/`),
   - **Senter Level** (`com.billy.torchlevel`) if you install the torch tile.
4. Verify root with a shell:

```bash
adb shell su -c 'id'   # expect uid=0(root)
```

> **Mount namespace tip:** for live bind-mount testing visible to system services (`audioserver`, `cameraserver`, `surfaceflinger`, etc.), always use `su -mm` (global mount namespace), not `su -c`.

---

## Step 4 — Apply Post-Install Fixes

Companion repository: **[billytandi/s21plus-coloros17-mods](https://github.com/billytandi/s21plus-coloros17-mods)**  
Full module list, engineering matrix, and deep-dive docs live there.

### 4A. Plug-and-play modules (text/XML/sysctl only)

These modules only need the scripts and config payloads documented in the repo — no binary patching by hand:

| Module | Directory in companion repo | Notes |
|---|---|---|
| Audio policy (USB-C DAC) | `modules/usb-audio-fix/` | Requires patched XML files generated/handled per module installer on your device. |
| Volume curve + speaker gain | `modules/volume-curve-fix/` | Requires `files/default_volume_tables.xml` and `files/mixer_gains.xml` payloads per module README. |
| Thermal uclamp fix | `modules/thermal-uclamp-fix/` | Pure sysctl scripts; no binary payloads. |
| SenterLevel QS tile | `apps/senter-level/` | Build the APK from source with `build.ps1` or use your own signed build; no APK is redistributed. |

**Typical module install flow:**

1. Copy the module folder (with its payload files) to the device, e.g. `/data/local/tmp/<module-id>/`.
2. As root, copy it to `/data/adb/modules/<module-id>/`, set ownership `0:0`, permissions (`644` for data, `755` for `.sh`), and SELinux contexts as listed in each module's directory / companion docs.
3. Reboot and verify mount counts with `tools/verify_reboot.sh` (see below).

### 4B. Patch-your-own-binary camera modules

These require **your own device files** and the Python tools in `tools/camera-protobuf-patcher/`:

- **`coloros_camera_audio_fix`** (video recording audio): needs a patched `audio.primary.exynos2100.so` (Thumb-16 patch at `get_rec_format` `0x27998` & `get_rec_multi_mic` `0x279ec`) plus the patched `OplusCamera_patched.apk` and `liboplusmediaplayerservice.so`. Binaries are not in the git repo; the pre-patched files are in the backup Release (see 4D).
- **`coloros_camera_60fps_fix`** (4K60 / 1080p60): requires patching your own `libexynoscamera3.so` (branch patch via `patch_4k60.py`) and generating patched `camera_unit_config` + `camera_unit_feature_config.protobuf` via `patch_60fps_cfg.py` / `pb_patch.py`, then installing the module with five payload files.

> **Shortcut:** for the exact Dec 2026 ROM build (SM-G996B / t2s), all seven modules plus patched payloads can be restored directly from the backup Release — see **4D**.

Detailed steps and offsets: see [`docs/AUDIO_HAL_PATCHING.md`](https://github.com/billytandi/s21plus-coloros17-mods/blob/main/docs/AUDIO_HAL_PATCHING.md) and [`docs/CAMERA_60FPS_PROTOBUF.md`](https://github.com/billytandi/s21plus-coloros17-mods/blob/main/docs/CAMERA_60FPS_PROTOBUF.md) in the companion repo.

### 4C. Verify after reboot

After rebooting, push and run the verification script inside the global mount namespace:

```bash
adb push tools/verify_reboot.sh /data/local/tmp/verify_reboot.sh
adb shell "su -mm -c 'sh /data/local/tmp/verify_reboot.sh'"
adb shell "rm -f /data/local/tmp/verify_reboot.sh"
```

Expected baseline with all modules active:

- `MOD60=5` (camera 60fps module), `AUDIO=3` (audio fix), `USB_M=2` (USB policy), `VOL_M=2` (volume/mixer)
- `sched_util_clamp_min=0`, `rt=128`, `max=1024`
- `debug.sf.enable_hwc_vds=false` and `recording_settings_frame_rate=0` (Screen Recorder Fix)
- USB audio ports present in `dumpsys media.audio_policy`
- Linear volume curve visible for `STREAM_MUSIC` speaker

If a module fails to apply, disable it (`touch /data/adb/modules/<module-id>/disable`), reboot, and re-check the module log in `/data/local/tmp/`.

### 4D. Fast path — restore the exact final setup from the backup Release

If you want the **same fully-fixed state** that was audited and backed up on 23 Dec 2026, skip manual patching and restore the raw archive from the companion repo's GitHub Release. This includes all 7 KernelSU modules with already-patched payloads:

1. Download the assets from [Release `final-archive-2026-12-23`](https://github.com/billytandi/s21plus-coloros17-mods/releases/tag/final-archive-2026-12-23):
   - `kernelsu_modules_final.tar.gz` (244,055,331 bytes, 7 modules)
   - `sdcard_backup_final.tar.gz` (34 files for `/sdcard/Documents/backup/`)
   - `disabled_packages_final.txt` (59 disabled packages)
2. Verify SHA-256 against [`release-assets.sha256.txt`](https://github.com/billytandi/s21plus-coloros17-mods/blob/main/backup-manifest/release-assets.sha256.txt).
3. Restore via ADB (global namespace):
   ```bash
   adb push kernelsu_modules_final.tar.gz /data/local/tmp/
   adb shell "su -mm -c 'tar -xzf /data/local/tmp/kernelsu_modules_final.tar.gz -C /data/adb'"
   adb shell "su -mm -c 'rm -f /data/local/tmp/kernelsu_modules_final.tar.gz'"
   tar -xzf sdcard_backup_final.tar.gz
   adb push sdcard_backup/. /sdcard/Documents/backup/
   adb reboot
   ```
4. Optionally re-apply the 59 disabled packages from `disabled_packages_final.txt` (`pm disable-user --user 0 <pkg>`), or use `debloat-cn/` in the companion repo.
5. Run `tools/verify_reboot.sh` and check the §8.2 checklist in [`HANDOVER_FINAL.md`](https://github.com/billytandi/s21plus-coloros17-mods/blob/main/docs/HANDOVER_FINAL.md).

**Compatibility note:** the pre-patched binaries in the Release are tied to the **ColorOS 17.0.1 (PJZ110-based) port build from Dec 2026** on SM-G996B / t2s. If the ROM has since been updated by the author, restore still gives you all scripts/configs, but binary patches (audio HAL, camera HAL, OplusCamera APK) may need to be re-applied with the companion repo's patchers. Full restore/test notes: [`backup-manifest/README.md`](https://github.com/billytandi/s21plus-coloros17-mods/blob/main/backup-manifest/README.md).

---

## First-Boot Tips for a Daily Driver

- Set Window/Transition/Animator animation scales to **0.5×** in Developer options for a snappy feel on 120 Hz.
- Use **HEVC (H.265)** for long 4K60 recordings to reduce encoder load and heat.
- Test the Vention/Type-C DAC **without** a PC cable attached if you use the USB audio policy module (the port role locks to device while ADB is connected).
- Keep stock firmware files and your EFS backup offline and verified.

---

## Need Help or Want to Roll Back?

- **Revert individual modules or return to stock One UI:** [`ROLLBACK_TO_STOCK.md`](ROLLBACK_TO_STOCK.md)
- **Technical deep-dives, metrics, and known HAL limits:** [`billytandi/s21plus-coloros17-mods`](https://github.com/billytandi/s21plus-coloros17-mods)
- **ROM thread & support:** [XDA Thread 4812958](https://xdaforums.com/t/rom-17-sm-g996b-coloros-17-0-1-for-galaxy-s21-5g-exynos.4812958/)
