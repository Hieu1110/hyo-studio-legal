# Privacy Policy & Terms of Use — Screenling

**Effective Date:** December 10, 2026  
**Application:** Screenling — Interactive Live Wallpaper Pet (`com.screenling.app`)  
**Developer:** Hyo Studio  

---

## 1. Overview

**Screenling** is developed and published by **Hyo Studio**. We design our live wallpaper and companion app to respect your privacy, memory, and battery life.

## 2. Information We Do NOT Collect

- **Zero Sensitive Device Permissions:** Screenling does **not** request access to your Camera, Microphone, Location, Contacts, Call Logs, SMS, or general Storage.
- **Custom Background Photos:** When you select a personal wallpaper photo, Screenling uses the system **Android Photo Picker**, granting temporary/scoped read access strictly to the single image you select.
- **Motion Sensors:** The accelerometer is used locally on-device solely to detect shake gestures while the live wallpaper is visible on screen; no sensor data is stored or transmitted.

## 3. Data Stored & Optional Cloud Sync

- **Guest Mode (Local Storage & Android Auto Backup):** Your pet progress (Coins, Level, XP, unlocked pets/accessories/scenes, and daily streak) is stored locally in `screenling_progress.xml`, which may be backed up by your device's standard Android Auto Backup. Device preferences (FPS, size, language, theme) stay strictly on your device.
- **Optional Google Sign-In & Cloud Sync:** If you choose to sign in with Google (via Android Credential Manager and Firebase Authentication), your game progress (`coins`, `petLevel`, `petXp`, `unlockedItems`, equipped style, check-in streak) and Giftcode redemption receipts are stored in **Google Cloud Firestore** under your authenticated user ID (`users/{uid}`) so you can sync across devices.
- **Account & Data Deletion:** You can permanently delete your Cloud Account and all server-side progress at any time directly inside the app (**Settings → Cloud Sync → Delete Cloud Account**). Your local Guest mode data remains on your device unless you uninstall the app.

## 4. Third-Party Services

Screenling integrates the following official Google services in the Companion App (never inside the Live Wallpaper background service):
- **Google AdMob** (optional rewarded video ads in the Shop tab; subject to [Google Privacy Policy](https://policies.google.com/privacy)).
- **Google Play Billing** (optional consumable Coin Pack purchases processed securely by Google Play).
- **Firebase Authentication & Cloud Firestore** (optional Google Sign-In, cross-device progress sync, and Giftcode validation).

## 5. Terms of Use

- Virtual **Coins**, pets, accessories, color palettes, treats/toys, and scenes inside Screenling are digital entertainment items with **no real-world monetary value** and cannot be exchanged for cash.
- Optional in-app purchases are handled exclusively through **Google Play** and are subject to Google Play's payment and refund policies.

## 6. Contact Us

If you have questions about privacy, data deletion, or support for **Screenling**, please contact **Hyo Studio** via the developer contact email listed on the Google Play Store page for `com.screenling.app`.
