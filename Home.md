<p align="center">
  <img src="https://raw.githubusercontent.com/JeriStack/GhostBuster/main/docs/assets/ghostbuster-mascot.jpg" alt="GhostBuster Mascot" width="220" />
</p>

# Welcome to the GhostBuster Wiki 👻

> **Hacktoberfest Cebu 2026 Winner — Most Funny / Easter Egg · VC Devs (Team VCDev's)** *(Cebu Tech Community · October 26, 2026)*

**GhostBuster** is an open-source, **offline-first Flutter application** that helps you step away from awkward conversations, meetings, or social encounters using realistic **simulated incoming calls**—complete with **Stealth Blackout Mode**, on-device voice script recording, earpiece/speakerphone audio routing, haptic ring vibration, and trilingual (**English**, **Tagalog**, **Cebuano / Bisaya**) support.

---

## Core Principles

- **100% Offline-First & Zero Telemetry** — Core call simulation, ringtones, settings, and voice recordings run locally on-device with no cloud backend and no `INTERNET` permission in the Android manifest.
- **Honest Simulation** — GhostBuster renders its own simulated call screens inside the app. It never places real cellular calls, never spoofs carrier caller ID, and never impersonates emergency services or public officials.
- **Explicit Consent & Privacy** — Voice recordings stay strictly in app-private local storage. Any bundled voice tracks require documented speaker authorization and licensing.
- **Accessible & Trilingual** — Built for **English (`en`)**, **Tagalog (`tl`)**, and **Cebuano / Bisaya (`ceb`)** with TalkBack/VoiceOver semantics, tap-to-answer alternatives, and keyboard support.

---

## Wiki Directory

| Page | What You'll Find |
| :--- | :--- |
| [**Getting Started**](Getting-Started) | Prerequisites, Flutter & Python setup, running on Android or Chrome |
| [**User Guide & Features**](User-Guide-and-Features) | Setup screen, Stealth Blackout Mode, Call Realism controls, Voice Script Manager |
| [**Architecture & State Machine**](Architecture-and-State-Machine) | Layered Flutter design, call state machine, audio sequencing, lifecycle policies |
| [**Localization & Audio Assets**](Localization-and-Audio-Assets) | `en`/`tl`/`ceb` translations, Pixabay ringtone licenses, `backend-tools` CLI & consent |
| [**Testing, CI & Contributing**](Testing-CI-and-Contributing) | 308 Flutter tests, 43 Python tests, GitHub Actions CI, PR & branch workflow |
| [**Roadmap & FAQ**](Roadmap-and-FAQ) | v2.0–v2.1 milestones, v2.2–v2.3 roadmap, platform limitations, and FAQ |

---

## Quick Links

- **Repository:** [JeriStack/GhostBuster](https://github.com/JeriStack/GhostBuster)
- **License:** [MIT License](https://github.com/JeriStack/GhostBuster/blob/main/LICENSE)
- **In-Repo Docs Hub:** [`docs/README.md`](https://github.com/JeriStack/GhostBuster/blob/main/docs/README.md)
