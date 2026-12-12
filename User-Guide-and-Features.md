# User Guide & Features

GhostBuster is built around a discreet, repeatable escape-call workflow: **Configure → Arm (or Stealth Blackout) → Ring → Answer → Escape → Clean Reset**.

---

## 1. Setup Screen (`StealthTriggerScreen`)

All setup preferences persist automatically across app restarts via `SetupPreferencesStore` (`SharedPreferences`).

- **Caller Persona Picker:** Tap the caller card to choose from built-in personas (`Riley Morgan`, `Landlord (Maintenance)`, `Office Dispatch`), complete with phone numbers.
- **Ring Delay:** Choose quick presets (`10s`, `30s`, `1m`, `3m`) or enter a custom delay (`10..180` seconds).
- **Ringtone Picker + Live Preview:** Pick from **5 bundled licensed Pixabay ringtones** (`Telephone`, `Classic Ring`, `Classic Phone`, `Modern 1`, `Modern 2`) and tap the **Play/Stop** icon to preview before arming. Previews automatically stop when changing ringtones, arming, entering blackout, or leaving the screen.
- **Voice Scripts:** Open the in-app **Voice Script Manager** to record and assign a custom peer voice track. If a persona's optional bundled MP3 isn't staged, a non-blocking audio readiness banner provides a direct **Record voice** button.
- **Emergency Script & Offline Generator:** Pick a script language (`English`, `Tagalog`, `Cebuano`) and tap the offline generator button to insert a realistic localized emergency script template—zero network calls required.
- **Call Realism Card:**
  - **Ringing timeout:** `Never`, `20s`, `35s`, or `60s` — prevents a forgotten phone from ringing indefinitely.
  - **Auto-hang-up when voice ends:** Automatically ends the simulated active call when the voice clip finishes, or leave it off to keep the active call open while you talk.
- **In-App Language & Theme Pickers:** Switch between **English**, **Tagalog**, **Cebuano**, or system default, and toggle **Light / Dark** themes from the app bar.

---

## 2. Stealth Blackout Mode (`StealthBlackoutScreen`)

Designed for under-the-table or on-the-table triggers where an obvious countdown screen would blow your cover:

1. Tap **Stealth Blackout** on the setup screen.
2. The screen switches to pure **`#000000` OLED black** with system bars hidden (`immersiveSticky`) while holding `FLAG_KEEP_SCREEN_ON` so the foreground timer stays alive.
3. A subtle low-contrast hint fades to `0%` opacity after 3 seconds so the phone looks turned off.
4. **Double-tap** anywhere to arm the countdown silently (confirmed by a single subtle haptic pulse; repeated double-taps are ignored while armed).
5. **Long-press** anywhere (or press Back) to cancel any active countdown and exit back to setup (confirmed by haptic feedback).
6. When the timer reaches zero, GhostBuster automatically exits blackout and launches the ringing incoming-call screen.

> **Accessibility:** Screen-reader (`TalkBack` / `VoiceOver`) users and keyboard users have dedicated semantic actions (`Arm simulated call` / `Exit stealth mode`) and keyboard shortcuts (`Enter`/`Space` to arm, `Escape` to exit) so nobody is ever trapped on a black screen.

---

## 3. Incoming & Active Simulated Call

- **Incoming Call (`IncomingCallScreen`):**
  - Displays caller name and phone number over a dark call-screen UI.
  - Loops the selected ringtone over the **loudspeaker** alongside a periodic **haptic vibration pulse**.
  - Answer via the **slide-to-answer** gesture or the accessible **TAP TO ANSWER** button, or tap **Decline**.
- **Active Call (`ActiveCallScreen`):**
  - Immediately stops the ringtone and vibration **before** playing your selected voice clip (zero audio overlap).
  - Routes voice playback to the **earpiece by default** so holding the phone to your ear sounds authentic.
  - **Speaker** toggles live between earpiece and loudspeaker; **Mute** mutes/unmutes voice playback live; **Script** shows/hides the on-screen emergency script card before showing your screen to someone.
  - Displays a live simulated call duration counter (`00:00`).
- **Call Ended (`CallEndedScreen`):**
  - Shows caller and simulated duration, stops all media/timers idempotently, and returns cleanly to setup with all your preferences intact.

---

## 4. In-App Voice Script Manager (`VoiceScriptManagerScreen`)

Record your own consensual escape scenarios right on-device—no desktop scripts or cloud uploads needed:

1. Tap **Voice scripts** on setup (or **Record voice** on the audio warning card).
2. Tap **Create Recording** and grant `RECORD_AUDIO` permission when prompted.
3. Use **Pause / Resume**, **Stop**, or **Cancel** with a live timer and mic amplitude indicator.
4. **Preview**, **Retake**, or **Save** with a title and optional notes.
5. From the saved list, **Preview**, tap **Use for call**, **Rename**, or **Delete** (which deletes both metadata and the `.m4a` file).

Recordings are stored strictly in app-private storage (`voice_scenarios/`), never leave the device, and are blocked from recording while a call is ringing or active.

---

Next: [**Architecture & State Machine**](Architecture-and-State-Machine)
