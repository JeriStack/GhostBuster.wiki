# Testing, CI & Contributing

---

## 1. Automated Test Suite

GhostBuster maintains **308 Flutter tests** and **43 Python tests** covering both happy paths and negative/race conditions:

### Flutter Tests (`frontend-client/test/`)
- **State machine & fake-clock timing:** `call_state_machine_test.dart`, `call_provider_timing_test.dart`
- **Audio ordering, routing & vibration:** `audio_service_test.dart`, `audio_service_ordering_test.dart`, `v21_audio_realism_test.dart`
- **Stealth Blackout & v2.1 integration:** `stealth_blackout_widget_test.dart`, `v21_integration_test.dart`
- **Persisted setup preferences:** `setup_preferences_test.dart`
- **Ringtone preview, actionable warning & zero-network UI:** `v2_ux_offline_test.dart`
- **Voice Script Manager:** `voice_scenario_store_test.dart`, `voice_script_manager_controller_test.dart`, `call_provider_recorded_voice_test.dart`, `voice_script_manager_widget_test.dart`
- **End-to-end UI, localization & `320×568 @ 1.5×` layout safety:** `call_flow_widget_test.dart`, `feature_audit_test.dart`, `localization_and_assets_test.dart`, `ui_integration_test.dart`, `widget_test.dart` (using vendored Roboto metrics)
- **Optional companion API client:** `api_client_test.dart`

### Python Tests (`backend-tools/tests/`)
- `test_cli.py`, `test_tools.py` — Offline consent enforcement, audio validation, TTS failure/atomicity handling, and staging refusals (1 optional Windows SAPI test skipped unless `GHOSTBUSTER_RUN_SAPI_TESTS=1`).

---

## 2. GitHub Actions CI Pipeline

Defined in [`.github/workflows/flutter-ci.yml`](https://github.com/JeriStack/GhostBuster/blob/main/.github/workflows/flutter-ci.yml) using Node 24-native actions (`actions/checkout@v6`, `actions/setup-java@v5`, `gradle/actions/setup-gradle@v6`, `actions/setup-python@v6`, `subosito/flutter-action@v2.23.0`), least-privilege `contents: read`, concurrency cancellation, and per-job timeouts:

| Job | Working Directory | Timeout | Checks |
| :--- | :--- | :--- | :--- |
| **`Flutter format, analyze, test`** | `frontend-client/` | 15m | `flutter pub get`, `dart format --output=none --set-exit-if-changed lib test`, `flutter analyze`, `flutter test --reporter expanded` |
| **`Android debug build`** | `frontend-client/` | 25m | Cached Gradle build (`flutter build apk --debug`, gated on `flutter-verify`, with 3× retry backoff for transient Maven 429s) |
| **`Python backend-tools check`** | `backend-tools/` | 10m | `python -m compileall scripts tests`, `python -m unittest discover -s tests -v` |
| **`Repo hygiene & docs check`** | repo root | 5m | `python .github/scripts/check_repo_hygiene.py` (Markdown links, forbidden secrets/artifacts, conflict markers) |

Dependabot ([`.github/dependabot.yml`](https://github.com/JeriStack/GhostBuster/blob/main/.github/dependabot.yml)) submits weekly grouped security updates for GitHub Actions.

---

## 3. Branching & Contribution Workflow

```text
feature/<name>  ──(PR + 4 green CI checks)──▶  develop  ──(Merge PR + 4 green CI checks)──▶  main
```

- **Branch naming:** `feature/<name>`, `fix/<name>`, `docs/<name>`, `ci/<name>`, `test/<name>`, `refactor/<name>`.
- **Commit format (Conventional Commits):** `type(scope): summary` (e.g., `feat(mobile): ...`, `fix(audio): ...`, `build(android): ...`, `ci(github): ...`).
- **Required local checks before opening a PR:**
  ```bash
  # From frontend-client/
  flutter pub get
  dart format --output=none --set-exit-if-changed lib test
  flutter analyze
  flutter test
  flutter build apk --debug   # when changing Android/Gradle or dependencies

  # From repo root
  python .github/scripts/check_repo_hygiene.py
  ```
- **Never commit** `.env` files, signing keys/keystores, raw voice samples, model weights, or build logs.
- **Docs-as-code:** Update relevant files in `docs/` and `README.md` in the same PR.

---

Next: [**Roadmap & FAQ**](Roadmap-and-FAQ)
