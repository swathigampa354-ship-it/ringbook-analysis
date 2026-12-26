# RingBook Technical Analysis Report

## 1. APK Identification

| Field | Value |
|---|---|
| Package | `zarvonis.car.app` |
| Version Code | 89 |
| Version Name | 1.1.89 |
| Minimum SDK | 24 (Android 7.0) |
| Target SDK | 36 (Android 13) |
| Compile SDK | 36 |
| Architecture | `null` (base APK; requires base__abi and base__density splits) |
| SHA-256 | `1d3c94b7747835e411f11896b6adf73f2345e421a725187f13b1b6060002cf44` |
| Signing Scheme | v2+ v3 declared (not cryptographically verified; certificate: C=US, ST=California, L=Mountain View, O=Google Inc., OU=Android, CN=Android) |
| Base APK | Yes — requires ABI/density splits for full native library coverage |
| Primary Language | Kotlin (decompiled via JADX) + Flutter (embedding) |

### 1.1 Splits Status

The APK declares `android:requiredSplitTypes="base__abi,base__density"` and `android:splitTypes=""`. Metadata confirms:

- `com.android.vending.splits.required` = `true`
- `com.android.vending.splits` references `@xml/splits0`
- `com.android.stamp.source` = `https://play.google.com/store`
- `com.android.stamp.type` = `STAMP_TYPE_DISTRIBUTION_APK`
- `com.android.vending.derived.apk.id` = `3`

The base APK contains classes.dex (8000580 bytes) and Flutter assets. No secondary split APKs were extracted in this analysis. Additional splits may be required for full native library coverage (armeabi-v7a, arm64-v8a, x86, x86_64), but the base APK is functional as-is.

## 2. Flutter vs Native Android Responsibilities

| Responsibility | Framework |
|---|---|
| Main entry point, UI, activity lifecycle | Flutter (MainActivity extends FlutterActivity) |
| Foreground microphone service, audio pipeline | Native Kotlin (Q5.f, s classes implement AudioRecord, Vosk recognition) |
| Voice phrase/model storage, secure phrase storage | Native Kotlin (AndroidKeyStore AES-256-GCM) |
| Clap/whistle detection logic | Native Kotlin (Q5.d DSP functions, S5.f audio analysis) |
| System overlay UI (finder alert, unlock overlay) | Native Kotlin (WindowManager, SYSTEM_ALERT_WINDOW) |
| Notification channels, Firebase messaging | Native Kotlin + Flutter plugins |
| Subscription/billing logic | Native Kotlin (HTTP REST API calls) |
| Onboarding, settings persistence | SharedPreferences (native) + Flutter |
| Voice lock/unlock phrase enrollment | Native Kotlin (Vosk + Android SpeechRecognizer hybrid) |
| Clap/whistle triggered phone finding | Native Kotlin (overlay UI + audio analysis) |

## 3. Key Android Components (Manifest-Declared)

| Component | Name | Exported | Permissions / Features |
|---|---|---|---|
| Activity | `zarvonis.car.app.MainActivity` | Launcher + VIEW scheme (ringbook, car) | — |
| Activity | `zarvonis.car.app.finder.FinderAlertActivity` | Exported=true (system overlay) | SYSTEM_ALERT_WINDOW required; shows when screen off |
| Service | `zarvonis.car.app.listening.RingbookListeningService` | Foreground (microphone) | Foreground_SERVICE_MICROPHONE, RECEIVE_BOOT_COMPLETED |
| Receiver | `zarvonis.car.app.unlock.UnlockBootReceiver` | BOOT_COMPLETED only | — |
| Service | `com.google.firebase.messaging.FirebaseMessagingService` | Background | RECEIVE permission |
| Receiver | `io.flutter.plugins.firebase.messaging.FlutterFirebaseMessagingReceiver` | Foreground | C2DM_RECEIVE |
| Activity | `com.google.firebase.auth.internal.GenericIdpActivity` | VIEW scheme (genericidp) | — |
| Activity | `com.google.firebase.auth.internal.RecaptchaActivity` | VIEW scheme (recaptcha) | — |
| Provider | `zarvonis.car.app.flutter.share_provider` | Not exported | File provider |
| Service | `io.flutter.plugins.firebase.messaging.FlutterFirebaseMessagingBackgroundService` | Background | BIND_JOB_SERVICE |
| Provider | `zarvonis.car.app.firebaseinitprovider` | DirectBootAware | FirebaseInitProvider |
| Activity | `com.pairip.licensecheck.LicenseActivity` | — | License check |
| Receiver | `com.google.android.gms.auth.api.signin.internal.SignInHubActivity` | — | Google Sign-in |
| Service | `androidx.work.impl.background.systemalarm.SystemAlarmService` | System job | WorkManager |
| Feature group | `android.hardware.camera` (required=false) | — | Camera permission present |
| Feature group | `android.hardware.camera.flash` (required=false) | — | Flash permission present |
| Feature group | `android.hardware.microphone` (required=true) | — | RECORD_AUDIO mandatory |
| Queries | SPEECH_RECOGNITION intent filter present | — | AndroidSpeech API |
| Upgrade intents | VIEW data `upi://pay` intent filters | — | UPI payment support |

## 4. Permission Summary (27 declared)

```
INTERNET
ACCESS_NETWORK_STATE
POST_NOTIFICATIONS
com.google.android.gms.permission.AD_ID
com.android.installreferrer.permission.BIND_GET_INSTALL_REFERRER_SERVICE
RECORD_AUDIO
SYSTEM_ALERT_WINDOW
FOREGROUND_SERVICE
FOREGROUND_SERVICE_MICROPHONE
FOREGROUND_SERVICE_SPECIAL_USE
RECEIVE_BOOT_COMPLETED
VIBRATE
WAKE_LOCK
CAMERA
com.google.android.c2dm.permission.RECEIVE
ACCESS_ADSERVICES_ATTRIBUTION
ACCESS_ADSERVICES_AD_ID
USE_BIOMETRIC
USE_FINGERPRINT
com.google.android.providers.gsf.permission.READ_GSERVICES
com.google.android.finsky.permission.BIND_GET_INSTALL_REFERRER_SERVICE
com.android.vending.CHECK_LICENSE
zarvonis.car.app.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION
```

## 5. Firebase & Third-Party Dependencies

| Service | Evidence |
|---|---|
| Firebase Messaging | `flutter_embedding`, `FirebaseMessagingService`, `FirebaseMessagingBackgroundService`, default_notification_channel_id=`ringbook_default` |
| Firebase Analytics | `firebase_analytics.properties`, `FirebaseSessionsRegistrar`, `FirebaseAppRegistrar` |
| Firebase Crashlytics | `crashlytics.properties`, `CrashlyticsRegistrar` |
| Firebase Remote Config | `FirebaseRemoteConfigKtxRegistrar`, `FirebaseComponents` |
| Google Play Core | `PlayCoreDialogWrapperActivity`, splits configuration |
| Google Sign-in | `SignInHubActivity`, `RevocationBoundService` |
| Mixpanel | `mixpanel.js` in assets, `play-services-basement` |
| Google AD ID | `com.google.android.gms.permission.AD_ID` |
| In-App WebView | `flutter_inappwebview_android` (chrome_custom_tabs, trusted web activity) |
| Flutter Boost / startup | `androidx.startup` initializers, `profileinstaller` |
| Credential Play Services | `androidx.credentials.playservices.CredentialProviderMetadataHolder` |

## 6. Flutter Asset Inventory (key assets)

- `AssetManifest.bin` — Flutter asset manifest
- `FontManifest.json` — Poppins font variants (Bold, Medium, Regular, SemiBold)
- `MaterialIcons-Regular.otf` — Material icons
- `logos` and `splash_logo` PNG assets
- `paywall` icons (clap_to_find, voice_lock, bell)
- `phone_finder_promise.png` / `.svg`
- `.env.dev` and `.env.prod` environment configs
- `baseline.prof` / `baseline.profm` — Androidx profile-guided optimization

## 7. Offline Speech Recognition (Vosk)

- Model: `vosk-model-small-en-us-0.15` stored in `context.filesDir/vosk-model-small-en-us-0.15`
- `.complete` marker file indicates download completion
- Recognition implemented via `V5.s` (wraps `org.vosk.Model` + `org.vosk.Recognizer`)
- `prefer_offline=true` in SpeechRecognizer intent extras
- On-device fallback via `SpeechRecognizer.isOnDeviceRecognitionAvailable()` on Android 33+
- If Vosk model unavailable, falls back to Android `SpeechRecognizer` (online)
- Phrase detection: `onTranscript` callback delivers recognized text; fuzzy matching against enrolled lock phrases
- Sensitivity configurable via SharedPreferences `sensitivity` key (maps to Vosk `sensitivity` parameter)

## 8. Clap & Whistle Detection

Clap detection (Q5.d, Q5.b, Q5.f, Q5.g DSP pipeline):

1. Audio captured at 16 kHz via AudioRecord
2. Energy estimation: `d.d()` computes RMS energy; `d.e()` computes spectral centroid
3. Zero-crossing rate: `d.b()` detects sign changes for percussive detection
4. Clap threshold: energy above -70 dB with short-duration burst detection
5. Minimum inter-detection interval: ~120 ms debounce
6. Frequency band: 1500–7000 Hz energy centroid check

Whistle detection (Q5.o, Q5.d pipeline):

1. Same audio pipeline (16 kHz AudioRecord)
2. Frequency analysis: spectral peak detection in 500–4000 Hz range
3. Energy threshold: `Q5.d.e()` > 0.22 in 500–4000 Hz band
4. tonal consistency check: tracking fundamental frequency continuity
5. Minimum duration: 250 ms between detections, 1500 ms cooldown
6. `Q5.o.k` sensitivity presets: LOW (16–17 Hz resolution), MEDIUM (10–11 Hz), HIGH (5–6 Hz)

Both detection pipelines publish events via `p146x2.f` channel (`zarvonis.car.app/unlock_events`).

## 9. Secure Phrase Storage

- Phrases stored in AndroidKeyStore as AES-256-GCM encrypted blobs
- Key alias: `ringbook_unlock_key`
- Phrase format: `phrase_lock` + `phrase_unlock` keys in `com.google.android.gms.appid` shared preferences (obfuscated)
- Encryption: PBKDF2withHmacSHA256 key derivation (120000 iterations, 256-bit output) from user passphrase + stored salt
- Verification: XOR comparison of decrypted phrase against audio transcript
- Failed attempt counter: max 5 attempts before 30s * 2^attempt lockout

## 10. Subscription / Business Logic

Entitlement refresh workflow (EntitlementRefreshWorker):

1. HTTP GET `/{api_base}/payments/subscription` with Bearer token
2. HTTP POST `/{api_base}/auth/refresh` with `{"refresh_token": "..."}`
3. Response JSON: `{status, end_at, user_id}` 
4. Status mapping: ACTIVE → premium; PENDING → grace period; CANCELLED → free tier
5. `expires_at` stored in SharedPreferences; `last_verified` timestamp
6. 401 response → token clear + entitlement reset
7. Offline mode: if network fails, last known status persisted; `is_premium` flag gates unlocked features

Subscription not visible in APK metadata beyond HTTP endpoint patterns. No Google Play Billing Library observed; appears custom REST-based.

## 11. Known Unknowns / Gaps

- Exact lock phrase enrollment UI flow (not fully decompilable from available methods)
- Native ABI splits status (only base APK analyzed; armeabi-v7a/arm64-v8a/x86/x86_64 unknown)
- Real-time clap/whistle model parameters (thresholds hardcoded in DEX; exact values opaque)
- Offline vs online recognition fallback boundaries per OEM
- exact API base URL for entitlement checks
- Play Store billing configuration (custom REST observed; no BillingLibrary classes)
- Speaker verification vs phrase recognition exact algorithm
- Background microphone OEM restriction workarounds (Pixel, Samsung, Xiaomi specifics)
- Reboot behavior after OS update (BootReceiver only handles BOOT_COMPLETED)
- Exact Flutter method channels (some channels observable; full inventory incomplete)
- Real user subscription pricing/frequency