# Roadmap & FAQ

---

## 1. Release Roadmap

### Completed Milestones
- **v1.x (Hacktoberfest Cebu 2026 MVP):** Core simulated call state machine, `AudioService`, trilingual `en`/`tl`/`ceb` UI, Light/Dark themes, 5 Pixabay ringtones, in-app Voice Script Manager, Android `FLAG_KEEP_SCREEN_ON`.
- **v2.0 — Clean Baseline & Phase 11:** Categorized `docs/`, upgraded 4-job Node 24 CI pipeline with Gradle caching & repo hygiene guard, AGP 9 Built-in Kotlin migration, persisted setup preferences (`SetupPreferencesStore`), ringtone preview, actionable missing-voice onboarding, strict offline-first zero-telemetry mobile flow, and mascot showcase.
- **v2.1 — Stealth & Audio Realism:** Pitch-black OLED **Stealth Blackout Mode** (double-tap arm, long-press cancel/exit, haptics, full accessibility), earpiece-by-default vs. loudspeaker audio routing, live Mute/Speaker controls, haptic ring vibration, configurable ringing timeout (`Never`/`20s`/`35s`/`60s`), and optional auto-hang-up on voice completion.

### Upcoming Milestones
- **v2.2 — Customization & Fun:**
  - Custom caller profile CRUD (name, number, local avatar photo, linked ringtone & voice clip)
  - Selectable OS-style simulated call skins (GhostBuster / Android / iOS)
  - Working active-call dial-pad DTMF tones
  - Opt-in Hacktoberfest Cebu Easter Egg / comedy persona pack
  - Native `tl`/`ceb` copy QA, localized remaining `Semantics` labels, and `≥ 1.75×` large-text layout fixes
- **v2.3 — Hardware & Release Readiness:**
  - Full physical Android device verification matrix (earpiece/speaker volume, real GSM call audio-focus interruption, repeated cycles)
  - Proximity sensor screen dimming during active calls
  - App launcher icon & splash screen branding alignment
  - Signed APK/AAB tag-triggered release workflow
  - Optional native Android background trigger (`AlarmManager` + full-screen intent)

---

## 2. Known Platform Limitations

- **Foreground-Only Timers:** A foreground Dart timer stops if the app is backgrounded or the phone is locked. Use **Stealth Blackout Mode** to make an OLED screen look turned off while keeping the foreground countdown active.
- **iOS & Web Verification:** Android is the primary verified target. iOS keep-screen-on (`isIdleTimerDisabled`), `NSMicrophoneUsageDescription`, Xcode builds, and Web recording behavior remain to be verified on target devices.
- **Large System Text:** All screens fit `320×568` cleanly up to `1.5×` text scale across `en`, `tl`, and `ceb`; `≥ 1.75×` text scaling is tracked for v2.2.

---

## 3. Frequently Asked Questions

**Does GhostBuster place a real phone call or spoof caller ID?**
No. GhostBuster is strictly a local, offline UI and audio simulator. It never connects to cellular networks or telephony services.

**Does the app send my voice recordings or call history to a server?**
No. Recordings stay strictly in app-private local storage on your device, and the Android app declares zero `INTERNET` permission.

**Why is `backend-server/` in the repository if the app is offline-first?**
`backend-server/` is an optional, standalone FastAPI + SQLite companion from the original hackathon build. The mobile client does not require it and makes zero background network calls.

**Why did my first simulated call have a ringtone but no voice?**
Bundled persona voice tracks (`peer_mom.mp3`, `peer_landlord.mp3`) are intentionally omitted from Git unless explicitly licensed. Tap **Record voice** on the setup warning card (or **Voice scripts**) to record a custom voice clip in seconds.
