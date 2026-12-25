# Tasbeeh Counter Pro v3.1.2 Beta — Android APK Build Steps (GitHub Actions)

## What's Inside
- Latest fixed `www/index.html` (Waveform Voice Notes, Image Preview + Caption + Download, Red Backup Placeholders, Secret User Delete, 1-Click Version, 3 Backup Buttons saving to `Documents/Tasbeeh Backups/`, Duplicate Adhan Fix, Strict Notification Privacy, Support Chat crash fix)
- Official new **Tasbeeh Pro App Icon** in all Android densities (`mdpi` to `xxxhdpi`)
- Bundled `resources/adhan.mp3` background Adhan alarm
- Android permissions: `RECORD_AUDIO`, `MODIFY_AUDIO_SETTINGS`, `READ_MEDIA_IMAGES`, plus `@capacitor/filesystem` & `@capacitor/local-notifications`

## 5-Minute GitHub Actions Build Steps
1. Open GitHub and create a new repository (e.g. `tasbeeh-pro-apk`).
2. Extract this ZIP completely on your PC/mobile.
3. Upload **all extracted files and folders** (make sure `.github/workflows/build-apk.yml` is included!) to the root of your repo and commit to `main`.
4. Go to the **Actions** tab in your GitHub repo — the workflow **Build Tasbeeh Pro v3.1.2 Beta Android APK** will start automatically (takes ~3–5 minutes).
5. Once you see the green tick (`✓`), click the workflow run, scroll down to **Artifacts**, and download your signed/debug **APK**!
6. Install the APK on your Android phone (allow *Install from unknown sources* if prompted).
