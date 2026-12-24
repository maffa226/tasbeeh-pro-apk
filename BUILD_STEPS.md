# Tasbeeh Counter Pro v3.1 Beta — Android APK Build Guide

## What's New in v3.1 Beta
- **Real Background Adhan Alarm**: Embedded `resources/adhan.mp3` bundled directly into `android/app/src/main/res/raw/adhan.mp3` with a high-priority `tasbeeh-adhan-v31` Android NotificationChannel (`USAGE_ALARM`) so Adhan plays even when the app is closed or phone is locked.
- **Full Theme Sync**: Every card (`.tp-data-card`, `.tp-feature-card`, `.tp-about-card`, Feedback, Admin Chat, Notifications, Hijri Moon pill) now follows the active theme.
- **Quran Priority Order**: Page 1 (Al-Fatihah) → Yaseen → Ar-Rahman → Al-Waqiah → Al-Mulk → Al-Muzzammil → Al-Kafirun → Al-Ikhlas → Al-Falaq → An-Nas → remaining Surahs.
- **Ruku Count & Mushaf Ain (`ع`)**: Total Ruku count shown per Surah + circular `ع` marker at every Ruku end.
- **5 New 1-Tap Quick Cards**: Ayat-ul-Kursi, Surah Al-Baqarah Akhri 2 Ayats, Durood-e-Taj, Durood-e-Tunjina, Durood Sharif Qabristan (with Arabic, Urdu Translation & Fazeelat).

## Build APK on GitHub Actions (No PC needed)
1. Upload/extract this ZIP to your GitHub repo (`main` branch).
2. Open the **Actions** tab → select **Build Tasbeeh Pro v3.1 Beta Android APK**.
3. Wait ~3 minutes and download **`Tasbeeh-Pro-v3.1-Beta-APK`**.

## On Android Phone (For Reliable Background Adhan)
1. Allow **Notifications** permission when prompted.
2. Allow **Alarms & reminders** (`SCHEDULE_EXACT_ALARM`) in App Info.
3. Set Battery usage to **Unrestricted** so Android doesn't kill scheduled Adhan alarms.
