# Implementation Roadmap

## 1. Project Setup (Week 1)

| Task | Description | Owner | Dependencies |
|---|---|---|---|
| Create Flutter project | `flutter create --org car.app --name ringbook_competitor` | Lead Dev | Flutter SDK 3.+ |
| Add authorized dependencies | Firebase Messaging, Analytics, Crashlytics; Singular SDK; Mixpanel; VOSK; Play Services AD ID | Lead Dev | `flutter pub get` |
| Configure min/target SDK | `minSdk 24`, `targetSdk 36` in `android/app/build.gradle` | Lead Dev | — |
| Set up Gradle splits | ABI splits: armeabi-v7a, arm64-v8a, x86, x86_64 (as RingBook requires) | Lead Dev | — |
| Initialize Git repo | Initial commit with baseline structure; `.gitignore` for generated files | Lead Dev | — |
| Set up CI (GitHub Actions) | Basic build + test pipeline; optional device farm integration | Lead Dev | GitHub repo |

**Deliverable end of Week 1**: Flutter project compiles on emulator; authorized dependencies resolved; project structure ready.

## 2. Core Audio Pipeline (Weeks 2-3)

| Task | Description | Owner | Dependencies |
|---|---|---|---|
| Implement AudioRecord pipeline | 16 kHz mono PCM capture; `AudioRecord.Builder()` with `ENCODING_PCM_16BIT`; buffer management | Native Dev | Android SDK; `vosk` native libs |
| Integrate Vosk offline ASR | `vosk-android-service` or direct `org.vosk.Model` + `org.vosk.Recognizer`; model asset extraction; `.complete` marker pattern | Native Dev | `alphacep/vosk-android-service` repo; model files download |
| Implement Clap detection DSP | Energy threshold (-75 dB), spectral centroid (1500-7000 Hz), zero-crossing rate, 120 ms debounce; `Q5.d`/`Q5.b`/`Q5.g` patterns | Native Dev | DSP algorithm from analysis; audio chunks from AudioRecord |
| Implement Whistle detection DSP | Spectral peak (500-4000 Hz), energy ratio > 0.3f, tonal continuity check (0.12f threshold), 250 ms gap + 1500 ms cooldown; `Q5.o`/`Q5.d` patterns | Native Dev | DSP algorithm from analysis |
| Unified audio loop | Threaded recorder → split chunks to Vosk + DSP → publish events via platform channel | Native Dev | AudioRecord, Vosk, clap/whistle detectors |
| Platform channels (Flutter ⇄ Native) | Channel list: `voice_lock/start/stop`, `finder/launch/stop`, `speech/result`, `entitlement/check/result`, `permissions/request/result` | Lead Dev + Native Dev | Channel contracts from `ANDROID_API_REQUIREMENTS.md` |

**Deliverable end of Week 3**: Audio pipeline captures 16 kHz PCM; Vosk offline recognition works (English); clap detection triggers event; whistle detection triggers event; platform channels functional.

## 3. Secure Phrase & Entitlement System (Weeks 4-5)

| Task | Description | Owner | Dependencies |
|---|---|---|---|
| AndroidKeyStore AES-256-GCM phrase storage | Key alias `ringbook_unlock_key`; `D5.g` pattern: `m()`, `k()`, `n()`, `j()`; encrypt enrolled lock/unlock phrases; 48-byte blob; PBKDF2 key derivation (120000 iter) | Native Dev | AndroidKeyStore; `Cipher.getInstance("AES/GCM/NoPadding")` |
| Phrase enrollment UI | Flutter screen: user speaks phrase 2× → store as reference; fuzzy token matching (uppercase, strip non-AZ0-9, collapse spaces) | Lead Dev + Designer | Secure storage above; `S5.l.g()` fuzzy matching logic |
| PIN fallback mechanism | `pin_only` boolean SharedPreferences; `failed_pin_attempts` counter (0-5); lockout 30s * 2^attempt; message "Voice unlock isn't available right now — use your PIN." | Lead Dev | SharedPreferences; `S5.l.b()` logic |
| Entitlement HTTP API | GET `/{api_base}/payments/subscription` with Bearer token; POST `/{api_base}/auth/refresh` with `{"refresh_token":"..."}`; JSON response `{status, end_at, user_id}`; 401 → clear tokens; store `is_premium`, `expires_at`, `last_verified` (7-day window) | Backend Dev + Lead Dev | Backend endpoint; `EntitlementRefreshWorker` pattern from analysis |
| Offline/online entitlement fallback | If network fails → use last cached `is_premium` + `expires_at` (valid within 7 days); display "Checking subscription..." UI state | Lead Dev | Entitlement API above; `S5.l.i()` state map |
| Subscription UI | Flutter screen: show Active/Pending/Expired; "Restore Purchase" (if using Play Billing later); upgrade CTA | Lead Dev + Designer | Entitlement above; optional Play Billing Library |

**Deliverable end of Week 5**: Phrases enrolled and encrypted; PIN fallback works; entitlement checks API integrated; subscription UI functional; offline fallback behavior tested.

## 4. Overlay & Finder Alert (Weeks 6-7)

| Task | Description | Owner | Dependencies |
|---|---|---|---|
| SYSTEM_ALERT_WINDOW permission flow | Request via `Intent(ACTION_MANAGE_OVERLAY_PERMISSION)`; `Settings.canDrawOverlays(context)`; show educational rationale UI ("RingBook needs this to show phone-finder alerts when screen is off") | Lead Dev | Android API 21+ |
| FinderAlertActivity replication | Flutter widget + native surface: full-screen overlay when screen off; waveform visualizer; clap/whistle icon; "Tap STOP to silence" button; background audio (MediaPlayer finder_alarm/bell/siren/default); vibration ({0,400,200,400,200,800}); flashlight (CameraManager setTorchMode) | Lead Dev + Native Dev | `WindowManager.LayoutParams` (type=2038, flags=showWhenLocked+turnScreenOn); `Vibrator`/`VibrationEffect`; `CameraManager` |
| Wake lock management | `PowerManager.newWakeLock(PARTIAL_WAKE_LOCK, "ringbook:finder")`; `setReferenceCounted(false)`; acquire on service start; release on STOP or 30s inactivity; `wakeLock.isInteractive()` check to avoid CPU waste when screen on + alerting | Native Dev | PowerManager; observed RingBook pattern |
| Screen-off detection | BroadcastReceiver for `android.intent.action.SCREEN_OFF` + `SCREEN_ON`; register in service `onCreate()`; unregister in `onDestroy()`; toggle `only_screen_off` preference gate | Native Dev | `IntentFilter` for screen actions; `S5.l` observed pattern |
| Finder alert state persistence | SharedPreferences `finder_state` + `needs_rearm` after boot; `UnlockBootReceiver` pattern: `BOOT_COMPLETED` → re-arm from saved prefs; `l.d(lVar)` checks `is_premium` + `last_verified` within 7d + `expires_at` not passed | Lead Dev + Native Dev | `SharedPreferences`; `BroadcastReceiver`; entitlement state |

**Deliverable end of Week 7**: SYSTEM_ALERT_WINDOW permission requested and handled; finder overlay launches on clap/whistle when screen off; audio alarms + vibration + flashlight all trigger; wake lock keeps service alive; boot receiver restores state.

## 5. Settings, Onboarding & Local Persistence (Weeks 8-9)

| Task | Description | Owner | Dependencies |
|---|---|---|---|
| Onboarding flow | First-run: explain voice lock/finder permissions; toggle switches for clap/whistle/ring/vibrate/flash; sensitivity seekbar (LOW/MEDIUM/HIGH → map to `Q5.k` enum); tone selection; alert duration (10-120s); "Only listen when screen off" checkbox; skip/continue | Lead Dev + Designer | Permission rationale UI; SharedPreferences keys from analysis |
| Settings screen | Persistent SharedPreferences (20+ keys observed): `armed`, `enabled`, `sensitivity`, `clap_count` (1-3), `whistle` (true/false), `ringEnabled`, `vibrateEnabled`, `flashEnabled`, `tone` (default), `alertDurationSeconds` (10-120), `only_screen_off`, `needsReArmAfterBoot`, `pin_only`, `failed_pin_attempts`, `pin_lockout_until`, `expires_at`, `last_verified`, `user_id`, `is_premium`, `phase`, `listenOnlyWhenScreenOff`, `needsReArmAfterBoot` | Lead Dev | `S5.l.i()` map; `SharedPreferences` API |
| Local data persistence | `context.filesDir/vosk-model-small-en-us-0.15` + `.complete`; `context.getSharedPreferences("ringbook_*", 0)`; `context.cacheDir` for temp downloads; model download via `VoskModelDownloadWorker` pattern; clear on app uninstall consideration | Lead Dev | File I/O; download worker pattern |
| Analytics event pipeline | FireBase Analytics events for: voice_lock_start, voice_lock_success, voice_lock_failed, finder_trigger, finder_stop, clap_detected, whistle_detected, entitlement_check, subscription_active, subscription_expired; minimize PII in event payloads | Lead Dev + Analytics | Firebase Analytics; event naming from `p146x2.f` channel observation |
| Crash reporting | Firebase Crashlytics integration; custom breadcrumbs for audio pipeline crashes; ANR tracking; ProGuard/R8 mapping preservation | Lead Dev | `firebase-crashlytics` plugin |

**Deliverable end of Week 9**: Onboarding screens complete; all 20+ SharedPreferences keys functional; local data persistence (Vosk model, settings); analytics events flowing; crash reporting active.

## 6. Testing & OEM Compatibility (Weeks 10-12)

| Task | Description | Owner | Device Coverage |
|---|---|---|---|
| Unit tests | Audio pipeline: silence detection threshold; DSP: clap/whistle with synthetic PCM; Secure storage: encrypt/decrypt roundtrip; Entitlement: HTTP request/response parsing; SharedPreferences read/write | QA Engineer | Emulator + physical devices |
| Integration tests | End-to-end: lock → phrase enrollment → unlock; finder: clap → overlay → stop; entitlement: online/offline/401 flows; permissions: grant/deny pathways | QA Engineer | — |
| OEM battery optimization test | Pixel 8 (stock Android): baseline; Samsung S23 (One UI): test "start at startup" permission; "battery optimization" override; verify foreground service persists 2h+; wake lock behavior; notify user if disabled. Xiaomi 13 (MIUI): same + MIUI Security overlay permission; background restrictor whitelist; Oppo Find N3: same pattern | QA Engineer | Pixel, Samsung, Xiaomi, Oppo |
| Permission revocation test | Revoke RECORD_AUDIO → voice features disabled; PIN only fallback; graceful UI; no crash; show "enable voice features" CTA. Revoke SYSTEM_ALERT_WINDOW → finder disabled; overlay request intent; no crash; show "enable overlay" CTA | QA Engineer | All versions |
| Audio quality test | Quiet room Vosk accuracy > 90%; moderate noise (TV) ~70-80%; loud environment ~50-60%; non-native accent degradation; speech-to-noise ratio measurements; clap false positive rate with TV/music/bag drop; whistle false positives with music/formants | QA Engineer + Audio Eng | Lab + real-world |
| Battery drain test | Foreground service 1h drain: mAh measured; compare with screen off vs on; wake lock released after 30s inactivity; impact of Vosk decoding vs DSP only; profile with Android Battery Historian | QA Engineer | All devices |
| Release signing & Play Store prep | SHA-256 fingerprint; `stamp-cert-sha256` pattern; `META-INF/versions/9`; `com.android.vending.splits.required=true`; ensure splits APKs; update `android:requiredSplitTypes`; generate `app-metadata.properties`; prepare Play Console upload | Lead Dev | — |

**Deliverable end of Week 12**: All unit/integration tests passing; OEM compatibility verified on Pixel/Samsung/Xiaomi/Oppo; permission revocation flows graceful; audio quality within targets; battery drain acceptable (< 20 mA during active listening); release candidate ready.

## 7. Post-Launch (Weeks 13+)

| Task | Description | Owner |
|---|---|---|
| User feedback loop | In-app feedback for false clap/whistle triggers; accuracy slider (sensitivity); phrase re-enrollment; analytics-driven threshold tuning | Product Team |
| Model language expansion | Download Vosk models for Hindi (`vosk-model-small-hi-0.22`) and Telugu (`vosk-model-small-te-0.42`); add language selection in settings; update `LANGUAGE_MODEL` intent extra | ML Engineer |
| Play Billing Library evaluation | If subscription monetization needed; evaluate Google Play Billing vs custom REST; migrate if fees acceptable; update entitlement flow | Backend Dev |
| Privacy policy update | Publish privacy policy covering: audio recording duration; phrase storage (encrypted); entitlement token handling; analytics; AD_ID opt-out; permissions | Legal/Product |
| Feature iterations | A/B test sensitivity levels; clap/whistle threshold tuning; new alert sounds; vibration patterns; flashlight timing; "find my phone" widget | Product Team |

## 8. Milestone Summary

| Milestone | Target Week | Key Deliverable |
|---|---|---|
| M1: Project setup | 1 | Flutter project; authorized deps; splits configured |
| M2: Audio pipeline | 3 | PCM capture; Vosk offline; clap/whistle DSP; platform channels |
| M3: Secure storage & entitlement | 5 | AES-256-GCM phrases; PIN fallback; REST entitlement API; subscription UI |
| M4: Overlay & finder | 7 | SYSTEM_ALERT_WINDOW flow; finder alert; wake lock; boot receiver |
| M5: Settings & persistence | 9 | Onboarding; 20+ prefs; local data; analytics; crash reporting |
| M6: Testing & OEM compat | 12 | Unit/integration tests; Pixel/Samsung/Xiaomi/Oppo verified; permission revocation; audio quality; battery drain |
| M7: Post-launch | 13+ | Feedback loop; language expansion; Billing evaluation; privacy policy; feature iterations |

## 9. Risk Mitigation

| Risk | Mitigation |
|---|---|
| **OEM kills foreground service** | - Use `setReferenceCounted(false)` wake lock pattern; - Persistent high-priority notification; - "Start at startup" permission request; - Fallback to legacy `FOREGROUND_SERVICE` if MICROPHONE denied; - WorkManager PeriodicRequest as last resort (15 min min delay) |
| **SYSTEM_ALERT_WINDOW constantly blocked** | - Educational rationale UI at first launch; - "Open Settings" direct intent; - Fallback: finder only works when app is foreground + foreground service; - Optional: reduce finder reliance on overlay; use lock screen widgets instead |
| **Vosk model download fails** | - Retry with exponential backoff (30s → 3min → 30min); - Show "offline mode: limited functionality" UI; - Fallback to Android SpeechRecognizer (online only); - Cache `.complete` marker; - Provide manual model download link in settings |
| **Clap/whistle false positives** | - Adaptive thresholds based on ambient energy floor; - User-adjustable sensitivity (LOW/MEDIUM/HIGH); - Debounce & cooldown already in DSP; - Post-detection user review: "Was that a clap?" Yes/No feedback to tune model; - Music detection: spectral flatness or HNR as future enhancement |
| **Entitlement API downtime** | - Cache last successful response (7-day TTL as RingBook uses); - Display "Checking subscription..." with retry button; - Offline mode: use last known status; - Graceful degradation: premium features disabled, core lock/finder still works |
| **Permission user fatigue** | - Runtime requests only at first use; - Never combine RECORD_AUDIO + SYSTEM_ALERT_WINDOW in same dialog; - Each has its own rationale screen; - "Don't ask again" respected; - Clear "why this permission" text linked to core feature benefit |

## 10. Success Criteria

| Metric | Target |
|---|---|
| **Audio accuracy** | Vosk offline: >90% English phrase accuracy in quiet room; clap detection: >80% in quiet, >50% with moderate TV; whistle: >70% in 500-4000 Hz range |
| **Performance** | App launches < 2s; foreground service starts < 1s; notification appears within 500ms of service start; wake lock retains for ≥ 30s inactive; app < 20 mA drain during 1h active listening |
| **Permission success rate** | >80% of users grant RECORD_AUDIO on first prompt; >70% grant SYSTEM_ALERT_WINDOW after rationale UI; <10% revoke after granting |
| **OEM compatibility** | Pixel: full features; Samsung: finder + lock works with "start at startup" enabled; Xiaomi: finder works with battery optimisation whitelist; Oppo: comparable to Samsung |
| **Crash-free users** | >99.5% crash-free users (Crashlytics); ANR rate < 0.1% |
| **User retention** | >60% of users complete onboarding; >40% enable voice features after onboarding |