# Rollback & Return to Stock Guide

Two levels of rollback are available on the Galaxy S21+ 5G (`SM-G996B`):

1. **Revert individual KernelSU modules** — disable or remove a single fix while keeping ColorOS 17 running.
2. **Return completely to stock One UI** — flash official Samsung stock firmware with Odin (Windows) or `odin4` (Linux), wiping the custom ROM and root.

> **Before you start:** confirm your `efs_backup.tar` and stock firmware files are safely stored on your PC. Never flash files intended for another model (`G991B`, `G998B`, Snapdragon variants).

---

## Part 1 — Revert Individual KernelSU Modules

All fixes from **[billytandi/s21plus-coloros17-mods](https://github.com/billytandi/s21plus-coloros17-mods)** are reversible: nothing permanently modifies `/vendor`, `/odm`, `/system`, or `/product`. Files are bind-mounted at boot from `/data/adb/modules/<module-id>/`.

### Option A — Run the module's rollback script (fastest, no reboot required for unmount)

Use the global mount namespace (`su -mm`) so services see the unmount:

```bash
# Example: camera 60fps module
adb shell "su -mm -c 'sh /data/adb/modules/coloros_camera_60fps_fix/rollback_camera_60fps_fix.sh'"

# Add --remove to delete the module directory as well
adb shell "su -mm -c 'sh /data/adb/modules/coloros_camera_60fps_fix/rollback_camera_60fps_fix.sh --remove'"
```

| Module | Rollback script | Affected targets |
|---|---|---|
| `coloros_camera_audio_fix` | Disable module → reboot (no standalone script in repo) | `audio.primary.exynos2100.so`, `liboplusmediaplayerservice.so`, `OplusCamera.apk` |
| `coloros_camera_60fps_fix` | `rollback_camera_60fps_fix.sh [--remove]` | `libexynoscamera3.so`, `camera_unit_config`, `camera_unit_feature_config.protobuf` (odm + product) |
| `coloros_usb_audio_fix` | `rollback_usb_audio_fix.sh [--remove]` | `audio_policy_configuration.xml`, `usb_audio_policy_configuration.xml` |
| `coloros_volume_curve_fix` | `rollback_volume_curve_fix.sh [--remove]` | `default_volume_tables.xml`, `mixer_gains.xml` |
| `coloros_thermal_uclamp_fix` | `rollback_thermal_uclamp_fix.sh [--remove]` | `sched_util_clamp_min`, `sched_util_clamp_min_rt_default` |

For **SenterLevel** (not a KernelSU module), uninstall the app and turn the torch off:

```bash
adb uninstall com.billy.torchlevel
adb shell "su -c 'echo 0 > /sys/class/camera/flash/rear_flash'"
```

### Option B — Disable via KernelSU Next Manager and reboot

1. Open **KernelSU Next Manager → Modules**.
2. Toggle **off** the module you want to disable (or create the `disable` file manually: `su -c 'touch /data/adb/modules/<module-id>/disable'`).
3. Reboot. The module's `post-fs-data.sh` / `service.sh` will not apply mounts or sysctls, and stock port files are used again.

### Verify the rollback

Check that no experiment mounts remain stacked:

```bash
adb shell "su -mm -c 'grep -E \"coloros_|camera_unit|mixer_gains|default_volume_tables|libexynoscamera3|audio_policy_configuration\" /proc/self/mountinfo | wc -l'"
```

A clean device with all modules disabled should report `0`. Also confirm the device boots normally, camera opens, and `sched_util_clamp_min` is back to its kernel default if you disabled the thermal module.

### Anti mount-stack reminder

If you re-enable a module or test live bind-mounts, unmount any existing mount on the same target first (`umount <target>`, or `umount -l <target>`). Module scripts already do this before binding, but manual experiments can leave stale entries.

---

## Part 2 — Return Completely to Stock One UI

Use this when you want a clean, unrooted Samsung firmware — for warranty/service, resale, or starting over.

### What you need

- **Stock SM-G996B firmware** matching your region/carrier (download from Samsung firmware sources; extract to get `.tar.md5` / `.tar` files for `BL`, `AP`, `CP`, `CSC`, and optionally `USERDATA`).
- **Odin** (Windows) or **`odin4`** (Linux).
- Samsung USB drivers (Windows) and a good USB cable.
- Your backup: personal data, photos/contacts (flashing wipes internal storage), and `efs_backup.tar` kept offline.
- Battery at least 60%.

### Steps

1. **Power off** the phone and boot into **Download Mode**:
   - Hold **Volume Down + Volume Up**, then connect the USB cable to the PC; press **Volume Up** to confirm.
   - (If the key combo differs on your firmware state, use `adb reboot download` while booted.)
2. **Open Odin / `odin4`** and confirm the device appears (Odin: blue COM box; `odin4`: `-l` lists the device).
3. **Load the four stock files** into their matching slots — do **not** mix files from different firmware builds:
   - `BL` → Bootloader
   - `AP` → PDA / AP
   - `CP` → Phone / Modem
   - `CSC` → CSC (using **CSC**, not `HOME_CSC`, performs a full wipe; use `HOME_CSC` only if you intentionally want to keep data and the guide allows it)
4. **Recommended Odin options:** `Auto Reboot` and `F. Reset Time` enabled; do **not** enable `Re-Partition` or `Nand Erase` unless a recovery guide specifically requires it.
5. **Flash** and wait for **PASS!** (Odin) or success output. Do not unplug until the device reboots.
6. **First boot to stock One UI** may take 5–15 minutes. Complete the setup wizard.
7. **Verify stock state:**
   - About phone shows official One UI build number and `SM-G996B`.
   - Root/KernelSU is gone (flashing stock firmware replaces boot/kernel).
   - Calls, IMEI, Wi-Fi, cameras, and sensors work.
   - If IMEI/cellular is missing, restore your `efs_backup.tar` only with a trusted EFS restore guide — do not improvise.

### Optional: relock the bootloader

Only after confirming stock firmware boots and everything works, you can relock the bootloader (`fastboot oem lock` / Download Mode long-press Volume Up per Samsung instructions). **Never relock while a custom ROM or modified boot image is installed** — it can hard-brick the device.

---

## Quick Reference

| Goal | Action |
|---|---|
| Undo one fix but keep ColorOS 17 | Disable module + reboot, or run its rollback script with `su -mm` |
| Remove SenterLevel tile | `adb uninstall com.billy.torchlevel` |
| Clean all module mounts | Disable all modules, reboot, verify `/proc/self/mountinfo` |
| Go back to official One UI | Flash stock SM-G996B `BL` + `AP` + `CP` + `CSC` with Odin / `odin4` |
| Undo root / KernelSU | Flashing stock firmware replaces the boot image and removes KernelSU Next |

For module details, rollback scripts, and verification tools, see the companion repository: **[billytandi/s21plus-coloros17-mods](https://github.com/billytandi/s21plus-coloros17-mods)**.

> Flashing stock firmware wipes all data and voids nothing that wasn't already voided by unlocking the bootloader. Back up first and use files built specifically for **SM-G996B**.
