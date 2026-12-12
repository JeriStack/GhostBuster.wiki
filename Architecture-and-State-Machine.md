# Architecture & State Machine

GhostBuster uses a clean, layered, offline-first Flutter architecture centered on a single-owner state machine (`CallProvider`) and an isolated, generation-guarded `AudioService`.

---

## 1. Repository Structure

```text
GhostBuster/
├── .github/
│   ├── scripts/check_repo_hygiene.py   # Docs links, secrets & conflict-marker guard
│   ├── workflows/flutter-ci.yml        # 4-job GitHub Actions CI pipeline
│   ├── dependabot.yml                  # Weekly grouped GitHub Actions updates
│   └── pull_request_template.md        # PR checklist
├── docs/                               # Categorized in-repo technical docs
├── frontend-client/                    # Primary Flutter application
├── backend-tools/                      # Local Python CLI (offline TTS, validation, staging)
└── backend-server/                     # Optional FastAPI + SQLite companion (unused offline)
```

---

## 2. Frontend Layers (`frontend-client/lib/`)

| Layer | Key Files | Responsibility |
| :--- | :--- | :--- |
| **Entry & Theme** | `main.dart`, `theme/app_theme.dart` | Startup hydration (`loadPreferences()`), `GhostPalette` light/dark theme extension, locale delegates |
| **Models** | `models/call_state.dart`, `models/voice_scenario.dart` | `CallLifecycleState`, `CallerPersona`, `RingtoneOption`, `CallSession`, `VoiceScenario` |
| **Controllers** | `providers/call_provider.dart`, `providers/voice_script_manager_controller.dart` | Single-owner call state machine, countdown/active/ringing-timeout timers, blackout state, wake-lock, recording controller |
| **Services** | `services/audio_service.dart`, `services/device_services.dart`, `services/setup_preferences_store.dart`, `services/voice_recorder.dart`, `services/voice_scenario_store.dart` | Dual-player + preview audio sequencing, Android keep-screen-on channel, haptic ring vibration, asset probe, persisted preferences, AAC recording & local storage |
| **Screens** | `screen_preview_host.dart`, `stealth_trigger.dart`, `stealth_blackout_screen.dart`, `countdown_screen.dart`, `incoming_call_ui.dart`, `active_call_ui.dart`, `call_ended_screen.dart`, `voice_script_manager_screen.dart` | Pure presentation & user intent forwarding (no independent call timers in screens) |
| **Widgets** | `slide_button.dart`, `dial_pad_button.dart`, `call_screen_components.dart`, `ghost_logo.dart` | Reusable call UI primitives and accessible controls |

---

## 3. Call State Machine (`CallLifecycleState`)

```mermaid
stateDiagram-v2
    [*] --> configuration
    configuration --> countdown: startCountdown (valid delay)
    countdown --> configuration: cancelCountdown / app paused
    countdown --> ringing: timer reaches 0
    ringing --> active: answerCall (stop ringtone -> play voice)
    ringing --> ended: declineCall / ringing timeout
    active --> ended: endCall / auto-end on voice complete
    ended --> configuration: returnToSetup (keeps setup)
    ringing --> configuration: app paused / reset
    active --> configuration: app paused / reset
```

### Transition Contract

| Current State | Event / Guard | Action | Next State |
| :--- | :--- | :--- | :--- |
| `configuration` | `startCountdown()` with valid delay (`10..180`s) | Hold `FLAG_KEEP_SCREEN_ON`, start single silent periodic countdown timer | `countdown` |
| `configuration` | Invalid delay or duplicate trigger | Safely reject; no timer or audio started | `configuration` |
| `countdown` | Timer reaches `0` | Cancel countdown timer, exit Stealth Blackout if active, start looping loudspeaker ringtone + haptic vibration + optional ringing timeout timer | `ringing` |
| `countdown` | `cancelCountdown()` | Cancel timer, preserve setup, update wake-lock | `configuration` |
| `ringing` | `answerCall()` | Cancel timeout timer, stop vibration, stop ringtone **before** starting voice via earpiece (selected recording or persona fallback), start duration timer | `active` |
| `ringing` | `declineCall()` / ringing timeout | Stop vibration & audio, record `00:00` duration | `ended` |
| `active` | `endCall()` or `onVoiceComplete` *(if auto-end enabled)* | Stop voice & duration timer, reset speaker/mute audio state, freeze duration | `ended` |
| `ended` | `returnToSetup()` | Idempotent `stopAll()`, release wake-lock, preserve user setup | `configuration` |
| Any active state | App `paused`/`hidden`/`detached` or `reset()` | Cancel all timers, stop vibration & audio, exit blackout, release wake-lock | `configuration` |

### Core Invariants
- Only **one** call simulation and countdown timer can be active at a time.
- Ringtone loops **only** in `ringing` and is always stopped before voice playback starts; if stopping the ringtone throws, voice playback is skipped to prevent overlap.
- Generation tokens discard stale async audio completions/callbacks after hang-up, reset, or disposal.
- `stopAll()`, `vibrationController.stop()`, and `dispose()` are strictly idempotent and error-contained.

---

## 4. Audio Pipeline & Routing (`AudioService`)

`AudioService` maintains **three isolated players** (`_ringtonePlayer`, `_voicePlayer`, `_previewPlayer`):

- **Ringtone (`playRingtone`):** Loudspeaker `AudioContext` (`notificationRingtone` / `sonification` / `gainTransient`) in `ReleaseMode.loop`.
- **Voice (`playVoiceFile` / `playPeerAudio`):** Earpiece-by-default `AudioContext` (`voiceCommunication` / `inCommunication`, `isSpeakerphoneOn: false`, `gainTransient`) in `ReleaseMode.stop`. Live toggling via `setSpeakerEnabled(bool)` switches earpiece ↔ loudspeaker; `setVoiceMuted(bool)` sets volume `0.0` ↔ `1.0`.
- **Preview (`playPreviewAsset` / `playPreviewFile`):** Isolated player used on setup and Voice Script Manager; blocked while a call is ringing or active.
- **Voice Precedence:** Selected on-device recording (`DeviceFileSource`) → bundled persona asset fallback → safe silent degradation without crashing.

---

## 5. Lifecycle & Keep-Screen-On Policy

- **Foreground-Only Timers:** Dart `Timer.periodic` runs while the app is foregrounded. Leaving the app (`paused`, `hidden`, `detached`) cleanly aborts active simulations. Brief `inactive` overlays (such as pulling down the notification shade) do not cancel a countdown.
- **Android `FLAG_KEEP_SCREEN_ON`:** Managed via the `ghostbuster/screen` method channel in `MainActivity.kt` during Stealth Blackout, `countdown`, `ringing`, and `active`, and cleared immediately on return, cancel, abort, or dispose.

---

Next: [**Localization & Audio Assets**](Localization-and-Audio-Assets)
