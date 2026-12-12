# Getting Started

This guide covers everything needed to build, run, and test **GhostBuster** locally.

---

## 1. Prerequisites

| Tool | Verified Version | Required For |
| :--- | :--- | :--- |
| **Flutter SDK** | `3.47.7` (Dart `3.13.5`) | Primary mobile/web client (`frontend-client/`) |
| **Java (Temurin)** | `17` | Android Gradle build (AGP `9.1.0`, Gradle `9.3.1`, Built-in Kotlin) |
| **Android SDK & ADB** | API 34+ | Running on Android emulator or physical Android device |
| **Python** | `3.10+` (CI uses `3.11`) | Local audio tooling (`backend-tools/`) & repo hygiene script |
| **Git** | `2.30+` | Version control |

---

## 2. Clone the Repository

```bash
git clone https://github.com/JeriStack/GhostBuster.git
cd GhostBuster
```

---

## 3. Run the Flutter App (`frontend-client/`)

### Option A — Android Phone or Emulator *(Recommended)*

Android gives you the full experience: earpiece/speakerphone routing, haptic ring vibration, `FLAG_KEEP_SCREEN_ON`, Stealth Blackout immersive mode, and AAC voice recording.

```bash
cd frontend-client
flutter pub get
flutter devices      # confirm your phone or emulator is detected
flutter run
```

> **Tip if `flutter run` fails to attach hot-reload on Android:**
> Because GhostBuster intentionally omits `android.permission.INTERNET` from `AndroidManifest.xml` (for strict zero-telemetry privacy), Flutter's debug VM service socket can sometimes fail to attach on Android. Install the debug APK directly instead:
> ```bash
> flutter build apk --debug
> adb install -r build/app/outputs/flutter-apk/app-debug.apk
> ```

### Option B — Chrome Web Preview *(Fast UI Inspection)*

```bash
cd frontend-client
flutter pub get
flutter run -d chrome
```

*(Best for previewing themes, layouts, ringtone previews, and trilingual translations; hardware audio routing, keep-screen-on, and native AAC recording should be verified on Android.)*

---

## 4. Run Automated Checks Locally

### Flutter Client (`frontend-client/`)

```bash
flutter pub get
flutter gen-l10n
dart format --output=none --set-exit-if-changed lib test
flutter analyze
flutter test
flutter build apk --debug
```

### Local Audio Tooling (`backend-tools/`)

```bash
cd backend-tools
python -m compileall scripts tests
python -m unittest discover -s tests -v
```

### Repository Hygiene & Docs Links *(from repo root)*

```bash
python .github/scripts/check_repo_hygiene.py
```

---

## 5. Optional Companion Server (`backend-server/`)

GhostBuster runs **100% offline** without `backend-server/`. The FastAPI + SQLite service in `backend-server/` is kept strictly as an optional experimental companion and is never called silently by the mobile UI. See [`backend-server/README.md`](https://github.com/JeriStack/GhostBuster/blob/main/backend-server/README.md) if you want to explore it independently.

---

Next: [**User Guide & Features**](User-Guide-and-Features)
