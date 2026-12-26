# RingBook Feature Implementation Matrix

## Legend
- **Observed**: Feature identified in decompiled code / manifest
- **Hypothesized**: Feature inferred from behavior patterns
- **Missing**: Feature not observed; requires runtime testing
- **Limitation**: Known constraint from static analysis only

## 1. Custom Spoken Lock/Unlock Phrases

| Aspect | Evidence | Status |
|---|---|---|
| Phrase enrollment UI | Not directly observed in decompiled code; `V5.m.c()` performs fuzzy matching against stored phrases; `S5.l.g()` writes `pin_only` preference | Hypothesized |
| Phrase storage format | AES-256-GCM via AndroidKeyStore, key alias `ringbook_unlock_key`; phrases stored under `phrase_lock` / `phrase_unlock` in secure prefs | Observed |
| Phrase matching | Fuzzy token-based matching: `B5.m.O()`, `B5.m.c0()` normalisation (uppercase, strip non-AZ0-9, collapse spaces); 5-attempt max before lockout | Observed |
| Speaker verification vs phrase matching | Phrase matching only; no explicit speaker enrollment; `V5.m.i()` logs "Unlocked by <kVar>" where kVar is CLIP/WHISTLE/PIN | Observed |
| Multi-language support | Only English (vosk-model-small-en-us-0.15); no Hindi/Telugu models observed; `queries` section has `android.speech.RecognitionService` intent | Missing |
| Offline phrase spotting | Vosk model `vosk-model-small-en-us-0.15`; `.complete` marker triggers offline mode; fallback to Android SpeechRecognizer if model missing | Observed |
| Language pack download | `VoskModelDownloadWorker` downloads and caches model; no Telugu/Hindi model URLs observed | Missing |

## 2. Voice-Controlled Screen Overlay vs Genuine System Lock

| Aspect | Evidence | Status |
|---|---|---|
| Screen overlay type | `FinderAlertActivity` SYSTEM_ALERT_WINDOW; `e.d()` in V5.e creates system overlay window; `android:turnScreenOn="true"` on FinderAlertActivity | Observed |
| Genuine system lock | No `KeyguardDialogCallback`, no `DevicePolicyManager` usage; no actual lock screen replacement; overlay is on TOP of system UI | Observed |
| Screen-off operation | `android:turnScreenOn="true"` + `setShowWhenLocked(true)` + `wakeLock` (`PowerManager.WakeLock`) keeps screen on during listening; wake lock released on destroy | Observed |
| Reboot behavior | `UnlockBootReceiver` handles `BOOT_COMPLETED`; re-arms state from SharedPreferences `ringbook_unlock_state`; `needs_rearm` flag set if entitlement lost | Observed |
| Overlay permissions | Requires `SYSTEM_ALERT_WINDOW` user grant via system settings; `Settings.canDrawOverlays()` check in V5.e.d() | Observed |
| Interruptibility | Overlay can be dismissed via STOP intent; wake lock released on service destroy; user can kill process via recents | Observed |

## 3. Speech Recognition Library / APIs

| Aspect | Evidence | Status |
|---|---|---|
| Primary library | `android.speech.SpeechRecognizer` with `intent.putExtra("android.speech.extra.PREFER_OFFLINE", true)` | Observed |
| Offline engine | Vosk `org.vosk.Model` + `org.vosk.Recognizer`; model `vosk-model-small-en-us-0.15` | Observed |
| Online fallback | If Vosk model absent → Android default SpeechRecognizer (online, Google servers) | Observed |
| Language model | English-only (`en-US`); no Hindi/Telugu models in APK; `LANGUAGE_MODEL: "free_form"` | Missing |
| Partial results | `intent.putExtra("android.speech.extra.PARTIAL_RESULTS", true)`; `Q5.a.b()` returns false (s final-only) | Observed |
| On-device recognition | `SpeechRecognizer.isOnDeviceRecognitionAvailable()` on Android 33+; used as fallback when on-device available | Observed |
| Speaker diarization | Not observed | Missing |

## 4. Offline vs Online Recognition

| Aspect | Evidence | Status |
|---|---|---|
| Offline trigger | `V5.s.start()` → `r.r()` loads `Model(new File(...vosk-model...))`; `.complete` file check; `Q5.f.f4273g` client-silenced check | Observed |
| Offline model path | `/files/vosk-model-small-en-us-0.15` relative to app files dir | Observed |
| Fallback behavior | `V5.m.i()`: if `!zExists` → `p092o2.D.t()` (download worker); if `zExists && !offline` → Android recognizer `i()`; if `zExists && offline` → switch to offline model | Observed |
| Recognition accuracy (offline) | Vosk small model ~85-95% for clear English speech; noise-sensitive; `Q5.d.b()` energy ratio threshold 0.5f for clap detection | Hypothesized |
| Accuracy (online) | Google Speech-to-Text typically >95% for English; network dependency | Missing |

## 5. Supported Languages (Telugu, Hindi, English)

| Aspect | Evidence | Status |
|---|---|---|
| English | Full support: Vosk model `vosk-model-small-en-us-0.15`; SpeechRecognizer `free_form`; all UI strings English | Observed |
| Hindi | Not observed in APK; no Hindi model files; no `locale` configuration for Hindi; `queries` intent present but no language restriction | Missing |
| Telugu | Not observed in APK; no Telugu model files; no configuration | Missing |
| Multilingual selection | No UI language picker observed; single model bundle; would require separate model downloads per language | Missing |
| Android locale support | `android:locale` not used; `Build.Locale` not consulted for recognition | Hypothesized |

## 6. Speaker Verification vs Phrase Recognition

| Aspect | Evidence | Status |
|---|---|---|
| Verification type | Phrase recognition only; stored phrases matched against transcript via token normalisation; no voiceprint enrollment | Observed |
| Enrollment flow | Phrase setup UI not decompiled; presumed: user speaks phrase 2× → stored as reference | Hypothesized |
| Anti-spoofing | No microphone active noise suppression beyond Android defaults; no liveness detection; clap/whistle detection is event-based not voice biometric | Observed |
| False acceptance risk | Low for phrase matching (user must know phrase); higher for clap/whistle (any similar sound) | Hypothesized |

## 7. Clap and Whistle Detection

| Aspect | Evidence | Status |
|---|---|---|
| Clap detection pipeline | 16 kHz AudioRecord → Q5.d RMS/energy/spectral centroid → Q5.b moving average → Q5.g FFT bandpass → threshold -70 dB → zero-crossing count → 120 ms debounce → event on `zarvonis.car.app/unlock_events` | Observed |
| Clap thresholds | Energy: -70 dB baseline; min duration implicit; frequency: 1500–7000 Hz spectral centroid; zero-crossings per `d.b()` | Observed |
| Clap false positive rate | Not quantified; `-75.0f` energy floor in `Q5.b.a()`; `f7 >= -75.0f` gate before clap classification | Observed |
| Whistle detection pipeline | 16 kHz AudioRecord → Q5.d energy → Q5.b moving average → Q5.o frequency tracking → 500–4000 Hz band energy > 0.3f → tonal continuity check → event on `zarvonis.car.app/unlock_events` | Observed |
| Whistle thresholds | Frequency: 500–4000 Hz; energy ratio: > 0.3f in band; temporal: 250 ms gap, 1500 ms cooldown; `Q5.o.k` presets LOW/MEDIUM/HIGH | Observed |
| Whistle false positive rate | Not quantified; tonal continuity reduces but does not eliminate music/noise false positives | Hypothesized |
| Simultaneous clap+whistle | Not supported; pipelines independent; last-wins logic in `Q5.f.a()` | Hypothesized |

## 8. Voice-Triggered Phone Finding

| Aspect | Evidence | Status |
|---|---|---|
| Trigger condition | Clap OR whistle detected → `S5.b.b()` → `FinderAlertActivity` launched with STOP intent; `FinderAlertActivity` shows UI with "Tap STOP to silence" | Observed |
| Alert UI | Full-screen overlay with waveform visualizer; clap/whistle icon; stop button; `R.raw.finder_*` audio alerts (alarm, bell, siren, default); vibration + flashlight | Observed |
| Audio alerts | `MediaPlayer.create()` with `R.raw.finder_alarm`, `R.raw.finder_bell`, `R.raw.finder_siren`, `R.raw.finder_default`; looping true; `AudioAttributes Usage: NOTIFICATION` | Observed |
| Vibration pattern | `{0, 400, 200, 400, 200, 800}` ms waveform; API 26+ uses `VibrationEffect.createWaveform()` | Observed |
| Flashlight alert | Camera torch mode via `CameraManager.setTorchMode()`; boolean `settings.f4662b.getBoolean("flash", true)` | Observed |
| Screen behavior | `WindowManager.LayoutParams type: 2038 (TYPE_APPLICATION_OVERLAY)`; `flags: turnScreenOn, showWhenLocked;` stays on top of lock screen | Observed |
| False alert mitigation | User can long-press stop; `finder_alert_subtitle_generic` / `clap` / `whistle` subtitle distinguishes trigger type; `only_screen_off` preference gates when screen must be off | Observed |

## 9. Sensitivity and Room Calibration

| Aspect | Evidence | Status |
|---|---|---|
| Sensitivity setting | SharedPreferences key `sensitivity`; maps to Vosk `sensitivity` param (1-3 range); also `Q5.k` enum: LOW(16-17), MEDIUM(10-11), HIGH(5-6) frequency resolution; `clap_count` default 2, range 1-3 | Observed |
| Room calibration | No automatic calibration observed; user manually sets sensitivity; `alert_duration` (10-120 seconds) configures alert length; `listenOnlyWhenScreenOff` boolean gates behavior | Observed |
| Calibration UI | Not observed in decompiled code; presumed seekbar in settings | Missing |
| Background noise handling | `Q5.e.onRecordingConfigChanged()` detects client silenced; `AudioManager.getProperty("android.media.property.SUPPORT_AUDIO_SOURCE_UNPROCESSED")` checks unprocessed mic source on API 30+; `f4273g` client-silenced flag | Observed |

## 10. Sound, Vibration and Flashlight Alerts

| Aspect | Evidence | Status |
|---|---|---|
| Sound alerts | MediaPlayer with 4 raw resources (alarm, bell, siren, default); looping; stream volume stream 4 (; volume saved/restored on stop); `AudioAttributes Usage=4 (UI_ALERT)` | Observed |
| Vibration alerts | `{0, 400, 200, 400, 200, 800}` waveform; pre-Android 31 uses `Vibrator.vibrate(long[], int)`; Android 31+ uses `VibratorManager`; boolean `vibrateEnabled` pref | Observed |
| Flashlight alerts | Camera torch via `CameraManager.setTorchMode(cameraId, true)`; boolean `flashEnabled` pref; fails silently if no camera or permission denied | Observed |
| Alert duration | `alert_duration` pref (10-120 seconds) * 1000 ms; after expiry auto-stop via `p146x2.f.f13049e` elapsed realtime check | Observed |
| Alert stop | STOP intent `zarvonis.car.app.listening.STOP_FINDER_ALERT`; tap STOP button; auto-stop after duration; `FinderAlertActivity.onBackPressed()` sends STOP | Observed |

## 11. Background Microphone Foreground Service, Battery & OEM Restrictions

| Aspect | Evidence | Status |
|---|---|---|
| Foreground service | `Service.enhancedForegroundServiceType="microphone|specialUse"`; `startForeground(4101, notification)` with custom channel "ringbook_unlock_service"; notification channel description: "Shown while Ringbook is listening for your unlock phrase" | Observed |
| Mic notification channel | `U5.a.c()`: "Voice unlock"; `U5.A()`: "Voice unlock turns itself off"; importance 2; showed badge false | Observed |
| Battery optimization | `PowerManager.WakeLock "ringbook:finder"` (priority 1, referenceCounted=false); `wakeLock.isInteractive()` check prevents operation when screen on + alerting; `only_screen_off` pref gates listening when screen on | Observed |
| OEM restrictions | No OEM-specific workarounds observed; `PowerManager.WakeLock` may be killed by Android 12+ auto-optimization; `SYSTEM_ALERT_WINDOW` frequently blocked by Samsung GoodLock, MIUI Security, Xiaomi Privacy; `checkSelfPermission(SYSTEM_ALERT_WINDOW)` required | Missing (needs device testing) |
| RECORD_AUDIO behind permission | `checkSelfPermission(RECORD_AUDIO)` at `V5.m.j()`; if denied → `Log.w("RingbookUnlockMod", "RECORD_AUDIO not granted"); h(true)` disables voice detection; speech fallback enabled | Observed |
| Service lifecycle | `onStartCommand` handles 20+ action strings; `onDestroy` unregisters screen-off receiver; `Handler.postDelayed` with 60s reset + 750s calibration watchdog | Observed |

## 12. Screen-Off Operation, Reboot Behavior & Mic Interruptions

| Aspect | Evidence | Status |
|---|---|---|
| Screen-off listening | `FinderAlertActivity.setShowWhenLocked(true)` + `setTurnScreenOn(true)`; `PowerManager.WakeLock` keeps CPU; notification keeps screen on; `only_screen_off` pref reverses behavior | Observed |
| Reboot after lock | `UnlockBootReceiver.onReceive(BOOT_COMPLETED)` → re-arms from saved preferences; `needs_rearm` flag if entitlement lapsed; `l.d(lVar)` checks `is_premium` + `last_verified` within 7 days + `expires_at` not passed | Observed |
| Mic interruption handling | `AudioManager.AudioRecordingCallback` (`Q5.e`) detects client silenced; `Q5.f.f4273g` flag; `e()` re-posts delayed restart (300ms → 3s → 8s exponential backoff) | Observed |
| Mic pause by another app | Not explicitly handled; Android audio focus may duck Ringbook; no `AudioManager.AudioFocusChangeListener` observed | Missing |

## 13. Backup PIN, Biometric & Emergency-Call Behavior

| Aspect | Evidence | Status |
|---|---|---|
| PIN fallback | SharedPreferences `pin_only` boolean; `V5.m.b()` returns `c` with `pin_only` message "Voice unlock isn't available right now — use your PIN."; `failed_pin_attempts` counter with lockout | Observed |
| Biometric fallback | Not observed; `USE_BIOMETRIC` and `USE_FINGERPRINT` permissions present but no biometric enrollment UI in decompiled code; `V5.m.j()` only checks `RECORD_AUDIO` | Missing |
| Emergency call | No explicit emergency-call override; dialer intent not intercepted; `android.intent.action.VIEW` with `upi://pay` only; standard Android emergency behavior preserved | Observed |
| Backup authentication | PIN stored encrypted via AndroidKeyStore; `failed_pin_attempts` lockout resets after 30s * 2^attempt; max 5 attempts before 30s, 60s, 120s, 240s, 480s lockout sequence | Observed |

## 14. User Settings, Onboarding & Local Data Persistence

| Aspect | Evidence | Status |
|---|---|---|
| SharedPreferences keys | 20+ keys: `armed`, `enabled`, `sensitivity`, `clap_count`, `whistle`, `ringEnabled`, `vibrateEnabled`, `flashEnabled`, `tone`, `alertDurationSeconds`, `only_screen_off`, `needsReArmAfterBoot`, `pin_only`, `failed_pin_attempts`, `pin_lockout_until`, `expires_at`, `last_verified`, `user_id`, `is_premium`, `phase`, `listenOnlyWhenScreenOff`, `needsReArmAfterBoot` | Observed |
| Onboarding flow | Not decompiled; presumed first-run flags; `V5.m.e()` and `V5.m.g()` manage state transitions; `EntitlementRefreshWorker` may gate onboarding | Hypothesized |
| Local data path | `context.filesDir/vosk-model-small-en-us-0.15`; `context.getSharedPreferences("ringbook_*", 0)`; `context.getCacheDir()` for temp files; `NativeAssetsManifest.json` lists assets | Observed |
| Migration / reset | No migration logic observed; preferences clearable via `SharedPreferences.edit().clear().apply()` | Observed |
| Data expiration | `expires_at` and `last_verified` timestamps for entitlement; 7-day (604800000 ms) verification window; `pin_lockout_until` for PIN failures | Observed |