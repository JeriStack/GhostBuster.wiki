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

🏆 **Hacktoberfest Cebu 2026 — Third Place Most Funny / Easter Egg** · *VC Devs (Team VCDev's)*  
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

<table>
  <thead>
    <tr>
      <th align="center">Capability</th>
      <th align="justify">Highlights</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">🕶️<br /><strong>Stealth Blackout Mode</strong></td>
      <td align="justify">Pitch-black <code>#000000</code> OLED immersive screen with <code>FLAG_KEEP_SCREEN_ON</code>, auto-fading hint, covert <strong>double-tap to arm</strong>, <strong>long-press to cancel/exit</strong>, haptic confirmation, and full TalkBack/VoiceOver accessibility.</td>
    </tr>
    <tr>
      <td align="center">🎙️<br /><strong>On-Device Voice Script Manager</strong></td>
      <td align="justify">Record, preview, rename, delete, and assign custom AAC (<code>.m4a</code>) voice scripts stored strictly in app-private local storage—no cloud uploads, no external scripts required.</td>
    </tr>
    <tr>
      <td align="center">🔊<br /><strong>Audio &amp; Call Realism</strong></td>
      <td align="justify">5 licensed Pixabay ringtones with setup preview, <strong>earpiece-by-default</strong> voice routing, live <strong>Speaker</strong> &amp; <strong>Mute</strong> controls, synced haptic ring vibration, configurable ringing timeout (<code>Never</code>/<code>20s</code>/<code>35s</code>/<code>60s</code>), and optional auto-hang-up when the voice clip ends.</td>
    </tr>
    <tr>
      <td align="center">🌍<br /><strong>Trilingual &amp; Polished UX</strong></td>
      <td align="justify">Native <strong>English (<code>en</code>)</strong>, <strong>Tagalog (<code>tl</code>)</strong>, and <strong>Cebuano / Bisaya (<code>ceb</code>)</strong> UI (145 keys at 100% parity), Light &amp; Dark themes, persisted setup preferences, and offline emergency script templates.</td>
    </tr>
  </tbody>
</table>

---

## Core Principles

<div align="justify">

- **100% Offline-First & Zero Telemetry** — Core simulation, ringtones, preferences, and voice recordings stay strictly on-device with **no `INTERNET` permission** in the Android manifest.
- **Transparent & Ethical Simulation** — Renders its own in-app simulated call screens; never places real cellular calls, never spoofs carrier caller ID, and never impersonates emergency services or public officials.
- **Consensual Audio Only** — User recordings remain private on-device; any bundled tracks require documented licensing or explicit speaker consent.

</div>

---

## Explore the Wiki

<table>
  <thead>
    <tr>
      <th align="center">Section</th>
      <th align="justify">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">🚀 <a href="Getting-Started"><strong>Getting Started</strong></a></td>
      <td align="justify">Prerequisites, Android and Chrome run steps, direct APK install tip for the zero-network manifest, and local verification commands.</td>
    </tr>
    <tr>
      <td align="center">📱 <a href="User-Guide-and-Features"><strong>User Guide &amp; Features</strong></a></td>
      <td align="justify">Complete walkthrough of the setup screen, Stealth Blackout Mode, Call Realism controls, and the on-device Voice Script Manager.</td>
    </tr>
    <tr>
      <td align="center">🏗️ <a href="Architecture-and-State-Machine"><strong>Architecture &amp; State Machine</strong></a></td>
      <td align="justify">Layered Flutter design, call state-machine transition table and invariants, isolated audio player sequencing, and foreground lifecycle policies.</td>
    </tr>
    <tr>
      <td align="center">🎵 <a href="Localization-and-Audio-Assets"><strong>Localization &amp; Audio Assets</strong></a></td>
      <td align="justify">Trilingual <code>en</code>/<code>tl</code>/<code>ceb</code> translation workflow, bundled Pixabay ringtone licenses, <code>backend-tools</code> offline CLI, and consent governance.</td>
    </tr>
    <tr>
      <td align="center">✅ <a href="Testing-CI-and-Contributing"><strong>Testing, CI &amp; Contributing</strong></a></td>
      <td align="justify">Coverage across 308 Flutter and 43 Python tests, the 4-job Node 24 GitHub Actions CI pipeline, branch rulesets, and PR checklist.</td>
    </tr>
    <tr>
      <td align="center">🗺️ <a href="Roadmap-and-FAQ"><strong>Roadmap &amp; FAQ</strong></a></td>
      <td align="justify">Completed v2.0–v2.1 milestones, upcoming v2.2–v2.3 roadmap, honest platform limitations, and answers to common questions.</td>
    </tr>
  </tbody>
</table>

---

## 30-Second Quickstart

```bash
git clone https://github.com/JeriStack/GhostBuster.git
cd GhostBuster/frontend-client
flutter pub get
flutter run
```

<p align="justify"><em>Need help or spotted an issue? Browse the <a href="https://github.com/JeriStack/GhostBuster">Source Code</a>, check <a href="https://github.com/JeriStack/GhostBuster/actions">CI Status</a>, or open an <a href="https://github.com/JeriStack/GhostBuster/issues">Issue</a>.</em></p>
