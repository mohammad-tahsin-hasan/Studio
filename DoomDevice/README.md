# DoomDevice Launcher

A minimalist, privacy-first Android launcher designed to reduce screen time, eliminate visual noise, and help you stay intentional with your phone.

---

## Features

### Minimalist Home Screen
- **Distraction-free layout** with customizable clock (size, font style, alignment, 12h/24h), date, battery, and storage indicators.
- **Pinned shortcuts** (up to 8 essential apps) with clean text-only styling.
- **Swipe-up App Drawer** with mandatory A–Z sorting, instant search, and custom categories.
- **Themes & Wallpapers** — Choose from 6 minimalist color presets (*Warm Beige*, *Midnight Charcoal*, *Sage Olive*, *Muted Blue*, *Dusty Rose*, *Neutral*), or set a custom **gallery wallpaper image** (with automatic contrast scrim) or system wallpaper via **Settings → Appearance** or by long-pressing the home screen.
- **Smooth navigation** with configurable transition speeds (*Instant*, *Fast*, *Balanced*, *Smooth*).

### Digital Wellbeing & App Control
- **Screen Time Tracking** — Daily screen time summary bar on the home screen and detailed per-app breakdown in the Dashboard (using Android's `UsageStatsManager`).
- **Daily Goals & App Limits** — Set a daily screen-time target and per-app time limits with configurable reminders and cooldown interstitials.
- **Focus Mode & Profiles** — Start timed focus sessions with built-in or custom profiles, break durations, and exit verification to prevent impulsive quitting.
- **Scheduled Restrictions** — Block distracting apps automatically during specific hours and days of the week.
- **App Opening Prompts** — Optional mindful pause before launching selected apps.

### Local-First Weather
- Displays temperature, condition, and city on the home screen with automatic **day/night** icons (`☀` / `🌙`).
- Supports **Open-Meteo** (no API key required) or **AccuWeather** (bring your own API key).
- City-based lookup only — **no GPS or background location permission** is requested.

### Built-In Updates
- Checks for updates automatically via **Settings → General → Software Updates** (with SHA-256 and signing-certificate verification before installation).

---

## Privacy & Permissions

DoomDevice is built **offline-first** with zero tracking:
- **No analytics, no telemetry, no ads, no cloud accounts.**
- **No GPS / location access** (weather uses manual city search only).
- **No root required.**
- **Usage Access (`PACKAGE_USAGE_STATS`)** is optional and used strictly on-device to estimate foreground app screen time.
- Export or wipe your local data anytime in **Settings → Privacy & Permissions**.

---

## Requirements

- **Android 10 or higher** (`minSdk 29`)

---

## Getting Started

1. Download the latest APK from the **Download** link below and install it on your Android device (enable *Install unknown apps* if prompted).
2. Open **DoomDevice** and set it as your default Home app under **Settings → Default Launcher** (or in Android system settings).
3. *(Optional)* Grant **Usage Access** in **Settings → Privacy & Permissions** to enable screen time tracking and app limits.
4. Long-press the home screen or tap **settings** in the bottom-right corner to customize your theme, wallpaper, weather city, pinned apps, and focus rules.

---

## Download

Download the latest APK release from Google Drive:

**[Download DoomDevice APK (Google Drive Folder)](https://drive.google.com/drive/folders/1xiICFWEkc7tykD3A5AnAuMq33w8nrL-p?usp=drive_link)**
