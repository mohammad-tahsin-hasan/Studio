# LocKMe

**Take control. Protect your time.**

LocKMe is a **100% free, offline-first Android focus and app-blocking app**. It helps you stay focused by locking distracting apps during timed sessions—without accounts, subscriptions, ads, cloud sync, or internet access.

---

## Table of Contents

- [Why LocKMe?](#why-lockme)
- [Download](#download)
- [Core Features](#core-features)
- [Permissions Explained](#permissions-explained)
- [Honest Android Limitations](#honest-android-limitations)
- [Troubleshooting & Fixing Common Issues](#troubleshooting--fixing-common-issues)

---

## Why LocKMe?

- **Completely Free Forever:** No subscriptions, no paid tiers, no ads, no in-app purchases.
- **100% Private & Offline:** LocKMe declares **no `INTERNET` permission**. Your focus history, Suitcases, routines, and backups never leave your device.
- **Zero Accounts:** Open the app and start focusing immediately—no sign-in required.

---

## Download

Download the latest LocKMe APK from the Google Drive folder below:

- **[Download LocKMe APK (Google Drive Folder)](https://drive.google.com/drive/folders/YOUR_GOOGLE_DRIVE_FOLDER_ID)** *(replace `YOUR_GOOGLE_DRIVE_FOLDER_ID` with your actual Google Drive folder link)*

> **Note:** When installing an APK directly on Android 13–15, if Android blocks Accessibility permission as a "Restricted Setting", see [Troubleshooting #2](#2-android-says-restricted-setting-when-enabling-accessibility).

---

## Core Features

### 1. Focus Sessions (Single-Screen Timer)
- Tap **START FOCUS SESSION** on the Home dashboard to open the compact, single-screen timer.
- Choose a quick preset (**25m** or **50m**), cycle **2h / 4h / 8h**, or tap **+** / **-** to adjust your duration (from 1 minute up to 12 hours).
- Tap **LOCK IN** to start immediately—no multi-page wizard or scrolling required.
- Optional **Suitcase**, **Ambient Sound**, **Strict Mode**, and **Do Not Disturb** settings are available right on the screen via the tune icon.

### 2. Strict Mode & Locked Focus Experience
- During an active Strict Mode session, LocKMe switches to a distraction-free **black countdown screen** and locks all internal navigation (Dashboard, Settings, Suitcases, Routines, and Progress).
- **No pausing or shortening** is allowed once a Strict Mode session starts.
- **Home Launcher Protection:** Pressing Home or opening the app drawer during Strict Mode redirects back to the locked Focus screen so the launcher cannot be used as a backdoor to open blocked apps.
- **Allowed Apps Dock:** Apps inside your active **Suitcase** and the **Emergency Dialer** remain directly accessible from the bottom dock.
- **Reboot & Process-Death Safe:** Active sessions use monotonic elapsed time and persisted anchors to recover cleanly if the app is killed or the phone reboots.

### 3. Suitcases (Allowed Apps)
- A **Suitcase** is the list of apps you *allow* during a focus session (for example: *Essential*, *Study*, *Work*).
- Search your installed apps, pick what you need, duplicate or customize Suitcases, and assign different Suitcases to different routines.
- Essential system UI and emergency calling always remain accessible.

### 4. Parachute Reward System (Emergency Exits)
Need to end a Strict Mode session early in a genuine emergency? You can use a **Parachute**:
- **Starting balance:** `0`
- **How to earn:** Accumulate **8 hours** of active focus time within a single local calendar day (across one or multiple sessions).
- **Daily limit:** At most **1** Parachute reward opportunity per local calendar day.
- **Inventory cap:** Maximum **3** Parachutes. If your inventory is already at `3/3` when you reach 8 hours, that day's reward is forfeited (no overflow or pending rewards).
- **No expiration:** Earned Parachutes never expire.
- Using a Parachute consumes `1` Parachute, ends the active session, restores DND, and preserves all focus time earned so far.

### 5. Automatic Routines
- Schedule recurring focus blocks (e.g., *Study* on weekdays at 8:00 AM, *Sleep* every day at 10:00 PM).
- **Conflict Protection:** A newly triggered routine will **never** cancel or weaken an active focus session; conflicts are logged safely instead.

### 6. Focus Tower, Calendar & Statistics
- **LocKMe Tower:** Builds **1 lit floor** for every 8-hour qualifying focus day.
- **Calendar & Streaks:** Track your current streak, best streak, lifetime hours, and a 35-day activity heatmap.
- **Analytics:** View totals, completed vs. parachute-exited sessions, average duration, and daily charts across **Today**, **This Week**, **This Month**, **This Year**, and **Lifetime**.

### 7. Offline Ambient Sounds & Do Not Disturb
- **Built-in Ambient Sounds:** *Steady Rain*, *Ocean Waves*, *White Noise*, and *Distant City*—generated offline with seamless looping and volume control.
- **Automatic Do Not Disturb (Optional):** Silences interruptions when a session starts and restores your prior state when it ends (never turning off DND if you already had it enabled before the session).

### 8. Encrypted Local Backup & Restore
- Export your Suitcases, Routines, Settings, Focus History, Tower Progress, and Parachute History to an **AES-256-GCM passphrase-encrypted** `.lockme` file saved wherever you choose via Android's Storage Access Framework.
- Restore requires your passphrase and cannot run while a focus session is active.

---

## Permissions Explained

LocKMe only asks for permissions needed for local focus features:

| Permission | Why It Is Needed | What Happens If Disabled |
| --- | --- | --- |
| **Accessibility Shield** | Detects when a blocked app or launcher opens during a session. *Never reads screen content, passwords, or messages.* | Falls back to Usage Access (if enabled) or timer-only mode. |
| **Usage Access** | Optional fallback to detect foreground apps if Accessibility Shield is off. | Timer runs without foreground-app blocking. |
| **Notifications** | Shows the ongoing countdown timer in your notification shade. | Android may hide the ongoing timer notification. |
| **Exact Alarms** | Triggers scheduled Automatic Routines on time. | Routines use standard inexact alarms. |
| **Do Not Disturb Access** | Optional automatic DND during focus sessions. | Sessions run normally without changing DND. |
| **Battery Unrestricted** | Prevents aggressive OEM battery savers from stopping the timer. | Some manufacturers may kill background timers. |

---

## Honest Android Limitations

- On standard (non-Device-Owner) Android devices, no third-party app can prevent you from force-stopping the app, uninstalling it, booting into Safe Mode, or revoking permissions in Android Settings.
- Kiosk-level system lockdown requires **Device Owner** provisioning with **Lock Task Mode**, which is an enterprise/ADB setup rather than an ordinary runtime permission.
- If a permission is revoked during a session, LocKMe preserves your focus time and honestly reports degraded enforcement.

---


## Troubleshooting & Fixing Common Issues

If you run into permission or blocking issues on your phone, use the steps below:

### 1. Apps Are Not Being Blocked During a Session
- **Cause:** **Accessibility Shield** (or **Usage Access**) is disabled or was turned off by Android.
- **Fix:**
  1. Open **LocKMe → Settings → Permissions & Enforcement**.
  2. Tap **Enable** next to **Accessibility Shield**.
  3. Find **LocKMe Focus Shield** in Android Accessibility Settings and toggle it **On**.
  4. If Accessibility is unavailable, enable **Usage Access** as a fallback.

### 2. Android Says "Restricted Setting" When Enabling Accessibility
- **Cause:** On Android 13, 14, and 15, Android blocks Accessibility access for apps installed directly from an APK file by default.
- **Fix:**
  1. Open your phone's **Settings → Apps → See all apps → LocKMe**.
  2. Tap the **three-dot menu (`⋮`)** in the top-right corner.
  3. Tap **Allow restricted settings** and confirm with your PIN/fingerprint.
  4. Return to **LocKMe → Settings** and enable **Accessibility Shield**.

### 3. Focus Timer Stops or Closes When the Screen Is Off
- **Cause:** Your phone's battery saver or OEM power manager (Xiaomi MIUI, Samsung, Oppo, Vivo, Huawei) killed LocKMe in the background.
- **Fix:**
  1. Open **LocKMe → Settings → Permissions & Enforcement → Battery Unrestricted** and allow unrestricted battery usage.
  2. On Xiaomi/Oppo/Vivo/Samsung devices, also lock LocKMe in Recents or disable "Put app to sleep" for LocKMe in device battery settings.

### 4. Scheduled Routines Trigger Late or Don't Start
- **Cause:** **Exact Alarms** permission is disabled, or a focus session is already active (LocKMe never cancels an active session for a routine).
- **Fix:**
  1. Open **LocKMe → Settings → Permissions & Enforcement → Exact Alarms** and allow alarms & reminders.
  2. Check **Routines** for the **Recent Routine Conflict Log** to see if an active session was already running at that time.

### 5. Do Not Disturb (DND) Does Not Turn On
- **Cause:** **Do Not Disturb Access** is not granted.
- **Fix:** Open **LocKMe → Settings → Permissions & Enforcement → Do Not Disturb Access** and grant permission to LocKMe.

### 6. Timer Notification Is Hidden
- **Cause:** **Notifications** permission is denied.
- **Fix:** Open **LocKMe → Settings → Permissions & Enforcement → Notifications** and turn notifications **On**.

### 7. Cannot Restore a Backup
- **Cause:** Either a focus session is currently active, or the passphrase is incorrect.
- **Fix:** Wait until the active session ends (or exit with a Parachute), then enter the exact passphrase used when exporting the `.lockme` file.
