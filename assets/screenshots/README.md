# Screenshot Drop-In Instructions

This folder holds the UI showcase images for the project README. Four SVG placeholders are included so the gallery renders cleanly right now without broken image links.

## Exact filenames to drop in

Save your screenshots into this folder (`assets/screenshots/`) using these names:

| Filename | What to capture | Suggested content |
|---|---|---|
| `01_homescreen.png` | ColorOS 17 home screen | Clean home screen with wallpaper, icons/widgets and the 120 Hz display look |
| `02_quicksettings_torch.png` | Quick Settings + SenterLevel | Pull down Quick Settings, open the **Senter Level** tile and show the Liquid Glass torch brightness slider |
| `03_camera_4k60.png` | OplusCamera video UI | Video mode with **4K** and **60fps** selected (and 0.5× ultrawide zoom control visible if possible) |
| `04_about_phone.png` | Settings → About Phone | Showing **ColorOS 17.0.1**, **Android 17**, and device model (`SM-G996B` / Galaxy S21+ 5G) |

JPEG files also work (`.jpg`) — just keep the same base names.

## How to add them

1. Copy the four PNG files into `assets/screenshots/`.
2. Open the root `README.md` and find the `UI Showcase` section.
3. Replace the placeholder table (the one referencing `placeholder-*.svg`) with the ready-made 4-column table inside the HTML comment labeled `SCREENSHOT SWAP TEMPLATE` right below it.
4. Commit and push.

## Tips

- **Portrait orientation**, ideally 1080×2400 or scaled proportionally; GitHub renders table cells at `width="200"`.
- Keep file sizes reasonable (compress to PNG-8/JPG around 200–400 KB each).
- **Scrub personal info** before uploading: hide phone numbers, real names, notification contents, IMEI/serial numbers, Wi-Fi SSIDs, or location data. Never include your ADB serial number in screenshots.
- Do **not** upload APKs, firmware files, or screenshots containing proprietary login/account data.
