# Localization & Audio Assets

---

## 1. Trilingual Localization (`en`, `tl`, `ceb`)

GhostBuster ships full native localization for:
- **English (`en`)** — default fallback
- **Tagalog (`tl`)** — Filipino
- **Cebuano / Bisaya (`ceb`)** — Visayas & Mindanao

All translations live in `frontend-client/lib/l10n/`:
- `app_en.arb`, `app_tl.arb`, `app_ceb.arb` (**145 keys** each, enforced at 100% key parity by `localization_and_assets_test.dart`)
- Generated Dart delegates (`app_localizations*.dart`) produced by `flutter gen-l10n` (also automatic on build via `generate: true` in `pubspec.yaml`).

### Adding a New Language
1. Create `frontend-client/lib/l10n/app_<locale>.arb` matching every key and placeholder in `app_en.arb`.
2. Run `flutter gen-l10n` from `frontend-client/`.
3. Run `flutter test test/localization_and_assets_test.dart` and verify `320×568 @ 1.5×` text-scale layouts pass with zero overflow.

---

## 2. Bundled Audio Assets & Licensing

### Ringtones (Bundled in `frontend-client/assets/audio/`)

| Filename | Option ID | Display Label | Source & License |
| :--- | :--- | :--- | :--- |
| `ringtone_telephone.mp3` | `telephone` *(default)* | Telephone | Pixabay (`soundreality` #324474) |
| `ringtone_ringing.mp3` | `ringing` | Classic Ring | Pixabay (`dragon-studio` #382734) |
| `ringtone_classic.mp3` | `classic` | Classic Phone | Pixabay (`soynoviembre` #439034) |
| `ringtone_modern1.mp3` | `modern1` | Modern 1 | Pixabay (`universfield` #496414) |
| `ringtone_modern2.mp3` | `modern2` | Modern 2 | Pixabay (`universfield` #496417) |

All five ringtones are distributed under the [Pixabay Content License](https://pixabay.com/service/license-summary/).

### Optional Persona Voice Clips & Fonts
- Default persona fallback paths (`peer_mom.mp3`, `peer_landlord.mp3`) are intentionally **not bundled** unless explicitly licensed and staged; users can record custom clips directly in-app via the **Voice Script Manager**.
- Custom fonts (`frontend-client/assets/fonts/`) are optional; the app cleanly uses platform system typography by default without redistributing proprietary fonts (such as Apple SF Pro).
- `.gitignore` ignores `frontend-client/assets/audio/*.mp3` and `*.wav` by default; approved assets must be explicitly whitelisted with `!` rules.

---

## 3. Local Python Audio Tooling (`backend-tools/`)

`backend-tools/` is a **developer-only offline CLI** (not a runtime server) for preparing, validating, and staging approved audio assets:

| Script | Purpose |
| :--- | :--- |
| `scripts/text_to_speech.py` | Offline Windows SAPI5 TTS (`.wav` output, requires `--authorized-voice`, refuses writing into `frontend-client/assets/`) |
| `scripts/audio_validation.py` | Objective `.wav` analysis (duration, silence, clipping, sample rate) and `.mp3` header checks |
| `scripts/stage_asset.py` | Only sanctioned path to copy a human-reviewed file into `frontend-client/assets/audio/` (`--approved-by`, `--license-note`, `--confirm-listened` required) |
| `scripts/clone_peer.py` | Consent/path validation scaffold only (voice cloning is intentionally not implemented) |

### Consent & Data Separation Rules
- **Private inputs (`backend-tools/voice_samples/`):** Git-ignored; never staged or committed.
- **Unreviewed outputs (`backend-tools/output_assets/`):** Git-ignored; listen and validate before staging.
- **Never** clone or redistribute a recognizable person's voice without explicit, informed written permission covering use, storage, audience, and deletion.

---

Next: [**Testing, CI & Contributing**](Testing-CI-and-Contributing)
