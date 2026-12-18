# GUser

**by MTH Studio**

Lend your Android phone to someone else with peace of mind. **GUser** lets you choose which apps and photos a guest can use—while keeping your normal Android home screen, your private apps, and your settings locked behind your Owner PIN or fingerprint.

---

## Table of Contents

- [Download](#download)
- [What Is GUser?](#what-is-guser)
- [Key Features](#key-features)
- [Getting Started](#getting-started)
- [Guest Modes & Default Templates](#guest-modes--default-templates)
- [Global Protected Apps](#global-protected-apps)
- [Sharing Specific Photos & Videos](#sharing-specific-photos--videos)
- [Themes & Appearance](#themes--appearance)
- [Privacy & Offline Design](#privacy--offline-design)
- [Checking for Updates](#checking-for-updates)
- [Standard Mode vs. Device Owner Mode](#standard-mode-vs-device-owner-mode)
- [Troubleshooting & Common Errors](#troubleshooting--common-errors)
- [How to Uninstall](#how-to-uninstall)

---

## Download

You can download the latest `GUser.apk` directly from the official **GUser Updates** Google Drive folder:

- **Download APK (Google Drive Folder):** [Download GUser.apk from Google Drive](https://drive.google.com/drive/folders/1ira_YXVka49ggCduenDgm2ZLPBtxEjMc?usp=drive_link)

**Requirements:** Android 8.0 (API 26) or newer.

---

## What Is GUser?

When you hand your phone to a friend, family member, or child, you usually only want them to use one or two apps—like a game, the camera, or the phone dialer.

GUser lets you turn on a **Guest Mode** in seconds:
- Your **normal Android home screen** stays intact (GUser does not replace your launcher).
- Only the apps you approve for that mode can be opened.
- **No automatic exit:** Guest Mode never times out or turns itself off—even if the screen locks or the phone restarts. Only you can exit it with your PIN or biometric unlock.

---

## Key Features

- **Customizable Guest Modes:** Create as many modes as you want, with custom names, icons, colors, and guest messages.
- **Global Protected Apps:** Lock sensitive apps (banking, messaging, password managers, private galleries) so they stay blocked in *every* mode.
- **Owner-Only Lock:** Starting, switching, editing, or exiting Guest Mode requires your Owner PIN/password (or fingerprint/face unlock). Failed attempts trigger temporary lockouts, and a one-time recovery code is provided when you set your PIN.
- **Selected-Media Viewer:** Pick specific photos or videos to share inside GUser without opening your entire gallery.
- **Activity & Security History:** See past guest sessions and blocked app attempts.
- **Offline by Default:** Works completely without internet access; no accounts, no cloud sync, and no tracking.

---

## Getting Started

1. **Install & Open GUser** from your app drawer.
2. **Set Your Owner PIN:** Go to **Settings → Set Owner PIN**, choose a PIN or password (at least 4 characters), and save your one-time recovery code somewhere safe.
3. **Grant Required Permissions:** Open **Settings → Enforcement & Permissions** and enable:
   - **Usage Access** (lets GUser detect when a blocked app is opened).
   - **Display Over Other Apps (Overlay)** (lets GUser show the restriction screen over blocked apps).
   - *(Optional)* **Accessibility Monitor** for faster window-change detection.
4. **Pick Apps for a Mode:** Go to the **Modes** tab, tap **Apps** on any mode, select the apps your guest may use, and tap **Save**.
5. **Start Guest Mode:** Tap any mode on the **Home** tab, verify your PIN, and hand over your phone.
6. **Exit Guest Mode:** Open **GUser**, tap **Exit Guest Mode**, and verify your PIN or biometric unlock.

---

## Guest Modes & Default Templates

GUser comes with **three editable starter templates** (no apps are pre-allowed—you choose what each mode permits):

- **Gamer Mode** — Allow only selected games.
- **Caller Mode** — Allow phone calls and selected communication apps.
- **Photographer Mode** — Allow the camera and selected media.

You can rename, duplicate, reorder, edit, or delete modes, and create unlimited custom modes from the **Modes** tab.

---

## Global Protected Apps

Go to **Settings → Global Protected Apps** to mark sensitive apps (such as banking apps, WhatsApp, or file managers) as **Protected**.

> **Priority Rule:** Globally protected apps are **always blocked** in Guest Mode, even if a specific mode has them selected.

---

## Sharing Specific Photos & Videos

Go to **Settings → Gallery & Selected Media** to choose specific photos and videos using Android's Photo Picker.
- Guests can view only the items you picked inside GUser's controlled viewer.
- *(Note: If you allow a third-party gallery app in a mode, GUser cannot hide individual albums inside that third-party app.)*

---

## Themes & Appearance

Customize how GUser looks in **Settings → Theme & Colors**:
- **Theme Mode:** Light, Dark, or Follow System.
- **7 Built-In Color Themes:** Ocean Blue, Midnight, Emerald, Violet, Rose, Amber, and Monochrome (plus optional Material You dynamic colors on Android 12+).

---

## Privacy & Offline Design

- **100% Local:** Your PIN hash, modes, protected apps, and activity history never leave your phone.
- **No Tracking or Ads:** No analytics, no telemetry, no accounts, and no background internet calls.
- **Manual Network Only:** GUser only uses the internet when you explicitly tap **Check for updates** or **Download update** inside **Settings → App Updates**.

---

## Checking for Updates

1. Open **Settings → App Updates**.
2. Tap **Check for updates** to check the public Google Drive folder.
3. If a newer version is available, tap **Download update** and confirm installation through Android's standard installer.

---

## Standard Mode vs. Device Owner Mode

- **Standard Mode (Default):** Works on any Android phone without special setup. It provides strong best-effort protection, though standard Android rules mean it cannot prevent someone from force-stopping or uninstalling the app if they reach system-level recovery/Safe Mode or manufacturer-specific overlays.
- **Device Owner Mode (Optional Advanced Setup):** For dedicated or freshly reset devices, GUser can be provisioned as Device Owner via ADB (`Settings → Device Owner Configuration`). In this mode, Android suspends unauthorized apps at the OS level (even across reboots) and blocks uninstalling GUser while active.

---

## Troubleshooting & Common Errors

| Issue / Error Message | Cause | Solution |
|---|---|---|
| **Blocked apps open normally without showing the restriction screen** | Missing **Usage Access** or **Display Over Other Apps (Overlay)** permission. | Open **Settings → Enforcement & Permissions**, tap **Usage Access** and **Overlay**, and allow both for GUser. |
| **Status shows `Degraded` or `Unprotected` after a phone restart** | Android restricts background services after reboot in Standard mode, or some system packages could not be suspended. | Open **GUser** once after reboot to restart monitoring, or enable the optional **Accessibility Monitor** in **Settings → Enforcement & Permissions**. |
| **A permitted app is still getting blocked** | The app is listed in **Global Protected Apps**, which always overrides mode permissions. | Go to **Settings → Global Protected Apps** and turn off protection for that app if you want guests to use it. |
| **"Set an Owner PIN to start Guest Mode"** | No Owner PIN has been configured yet. | Tap **Set PIN** on the Home screen (or **Settings → Set Owner PIN**) and save your one-time recovery code. |
| **"Too many failed attempts. Try again in ...s"** | Temporary lockout triggered after 3, 5, or 7+ wrong PIN/recovery attempts. | Wait for the countdown timer to finish (30s / 2m / 5m) and enter the correct PIN or use biometric unlock. |
| **Forgot Owner PIN** | PIN cannot be recalled. | Go to **Settings → Recover PIN** and enter your saved 12-character recovery code (`XXXX-XXXX-XXXX`) to set a new PIN. |
| **Cannot uninstall GUser** | GUser is currently active as **Device Owner**, which blocks uninstallation. | Exit Guest Mode, go to **Settings → Device Owner Configuration → Remove Device Owner (Allow Uninstall)**, verify your PIN, then uninstall normally. |
| **Device Owner setup (`dpm set-device-owner`) fails** | Android does not allow Device Owner provisioning if any Google or user accounts are signed in on the phone. | Remove all accounts in Android **Settings → Accounts** (or use a freshly reset device), run the ADB command again, then sign back in. |
| **Update fails with `Allow Install Permission` or `Network unavailable`** | No internet connection, or Android's "Install unknown apps" permission is off for GUser. | Connect to the internet, tap **Allow Install Permission** on the **App Updates** screen to enable it, and tap **Install update** again. |

---

## How to Uninstall

- **Standard Mode:** Exit Guest Mode, then uninstall GUser normally from Android Settings or your home screen.
- **Device Owner Mode:** Exit Guest Mode first, go to **Settings → Device Owner Configuration → Remove Device Owner (Allow Uninstall)**, verify your PIN, and then uninstall normally.
