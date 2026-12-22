# Screenshot Showcase

This folder holds the real-device UI showcase screenshots for the project README, captured on the Galaxy S21+ 5G running ColorOS 17.0.1. The gallery is live in the root `README.md` and the images are the source of truth used there.

| Filename | What it shows |
|---|---|
| `01_homescreen.png` | ColorOS 17 home screen with wallpaper and the 120 Hz display look |
| `02_quicksettings_torch.png` | Quick Settings with the **Senter Level** Liquid Glass torch brightness slider open |
| `03_camera_4k60.png` | OplusCamera **VIDEO** mode with **4K · 60 fps** selected and the 0.5× / 1× / 2× zoom control |
| `04_about_phone.png` | Settings → About device showing **ColorOS 17.0.1**, Exynos 2100 and Samsung Galaxy S21+ |

## Privacy notes

- All screenshots are portrait, 1080×2400, and captured via `adb exec-out screencap -p`.
- `04_about_phone.png` was verified against its `uiautomator` dump: no IMEI, serial number, phone number, or personal email is present.
- Home screen and Quick Settings shots contain no private notification text.
- Never include your ADB serial number in screenshots or repository files.

## Updating the gallery

1. Replace or add PNG files in `assets/screenshots/` using the same base names.
2. Update the 4-column `UI Showcase` table in the root `README.md`.
3. Commit and push.
