<div align="center">

<img src="images/ghostbuster-mascot.jpg" alt="GhostBuster Mascot" width="200" />

# GhostBuster 👻

**Offline-first simulated tactical escape calls for Flutter — discreet, realistic, and unapologetically petty.**

[![CI](https://github.com/JeriStack/GhostBuster/actions/workflows/flutter-ci.yml/badge.svg)](https://github.com/JeriStack/GhostBuster/actions/workflows/flutter-ci.yml)
![Flutter](https://img.shields.io/badge/Flutter-3.47.7-02569B?logo=flutter&logoColor=white)
![Platforms](https://img.shields.io/badge/Target-Android%20%7C%20Web-3DDC84?logo=android&logoColor=white)
![Languages](https://img.shields.io/badge/Languages-EN%20%7C%20TL%20%7C%20CEB-8BC49A)
![Privacy](https://img.shields.io/badge/Network-100%25%20Offline%20%E2%80%A2%20Zero%20Telemetry-1B261F)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/JeriStack/GhostBuster/blob/main/LICENSE)

🏆 **Hacktoberfest Cebu 2026 Winner** — *Most Funny / Easter Egg · VC Devs (Team VCDev's)*  
*Cebu Tech Community · October 26, 2026*

</div>

---

## How GhostBuster Works

```mermaid
flowchart LR
    A["1. Configure<br/>Caller · Ringtone · Voice"] --> B["2. Stealth Blackout<br/>Double-tap #000000 screen"]
    B --> C["3. Silent Cooldown<br/>10s – 3m foreground timer"]
    C --> D["4. Incoming Call<br/>Ringtone + Haptic Pulse"]
    D --> E["5. Answer & Escape<br/>Earpiece Voice · Clean Reset"]
```

---

## What Makes v2.1 Stand Out

| Capability | Highlights |
| :--- | :--- |
| 🕶️ **Stealth Blackout Mode** | Pitch-black `#000000` OLED immersive screen with `FLAG_KEEP_SCREEN_ON`, auto-fading hint, covert **double-tap to arm**, **long-press to cancel/exit**, haptic confirmation, and full TalkBack/VoiceOver accessibility. |
| 🎙️ **On-Device Voice Script Manager** | Record, preview, rename, delete, and assign custom AAC (`.m4a`) voice scripts stored strictly in app-private local storage—no cloud uploads, no external scripts required. |
| 🔊 **Audio & Call Realism** | 5 licensed Pixabay ringtones with setup preview, **earpiece-by-default** voice routing, live **Speaker** & **Mute** controls, synced haptic ring vibration, configurable ringing timeout (`Never`/`20s`/`35s`/`60s`), and optional auto-hang-up when the voice clip ends. |
| 🌍 **Trilingual & Polished UX** | Native **English (`en`)**, **Tagalog (`tl`)**, and **Cebuano / Bisaya (`ceb`)** UI (145 keys at 100% parity), Light & Dark themes, persisted setup preferences, and offline emergency script templates. |

---

## Core Principles

- **100% Offline-First & Zero Telemetry** — Core simulation, ringtones, preferences, and voice recordings stay strictly on-device with **no `INTERNET` permission** in the Android manifest.
- **Transparent & Ethical Simulation** — Renders its own in-app simulated call screens; never places real cellular calls, never spoofs carrier caller ID, and never impersonates emergency services or public officials.
- **Consensual Audio Only** — User recordings remain private on-device; any bundled tracks require documented licensing or explicit speaker consent.

---

## Explore the Wiki

| Section | Description |
| :--- | :--- |
| 🚀 [**Getting Started**](Getting-Started) | Prerequisites, Android & Chrome run steps, direct APK install tip, and local checks |
| 📱 [**User Guide & Features**](User-Guide-and-Features) | Walkthrough of setup, Stealth Blackout Mode, Call Realism controls, and Voice Script Manager |
| 🏗️ [**Architecture & State Machine**](Architecture-and-State-Machine) | Layered Flutter design, state transition table, audio player sequencing, and lifecycle policy |
| 🎵 [**Localization & Audio Assets**](Localization-and-Audio-Assets) | `en`/`tl`/`ceb` workflow, Pixabay ringtone licenses, `backend-tools` CLI, and consent governance |
| ✅ [**Testing, CI & Contributing**](Testing-CI-and-Contributing) | 308 Flutter + 43 Python tests, 4-job Node 24 CI pipeline, branch rulesets, and PR checklist |
| 🗺️ [**Roadmap & FAQ**](Roadmap-and-FAQ) | Completed v2.0–v2.1 milestones, upcoming v2.2–v2.3 features, limitations, and FAQ |

---

## 30-Second Quickstart

```bash
git clone https://github.com/JeriStack/GhostBuster.git
cd GhostBuster/frontend-client
flutter pub get
flutter run
```

*Need help or spotted an issue? Browse the [Source Code](https://github.com/JeriStack/GhostBuster), check [CI Status](https://github.com/JeriStack/GhostBuster/actions), or open an [Issue](https://github.com/JeriStack/GhostBuster/issues).*
