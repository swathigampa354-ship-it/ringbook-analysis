# Android API Requirements for Privacy-First Competitor

## 1. Minimum SDK & Target SDK Recommendations

| Recommendation | Rationale |
|---|---|
| `minSdkVersion 24` (Android 7.0) | RingBook targets SDK 24; `SYSTEM_ALERT_WINDOW` has been available since API 21; `FOREGROUND_SERVICE_MICROPHONE` since API 31; `AudioRecord` since API 1; `SpeechRecognizer` since API 8 |
| `targetSdkVersion 33` or `36` | Targeting SDK 36 aligns with current Google Play requirements; needed for `SpeechRecognizer.isOnDeviceRecognitionAvailable()`, `AudioManager.getProperty("android.media.property.SUPPORT_AUDIO_SOURCE_UNPROCESSED")`, Notification channel importance 4+ |
| `targetSdkVersion 31` minimum | Below 31: `VibratorManager` not available; `AudioRecord` unprocessed source property absent; background service restrictions tighter |

## 2. Critical Permissions & Runtime Requests

| Permission | Protection Level | API Level | Runtime Request Pattern |
|---|---|---|---|
| `RECORD_AUDIO` | dangerous | 23 (Marshmallow) | Request in `onRequestPermissionsResult`; if denied → disable voice detection; fallback to online SpeechRecognizer; show rationale dialog linking to system settings |
| `SYSTEM_ALERT_WINDOW` | systemAlertWindow | 21 | Request via `ACTION_MANAGE_OVERLAY_PERMISSION` intent; use `Settings.canDrawOverlays(context)` check; explain "phone finding requires screen overlay to work when locked" |
| `FOREGROUND_SERVICE` | normal | 1 | Auto-granted; still need `startForegroundService()` wrapper with notification |
| `FOREGROUND_SERVICE_MICROPHONE` | normal | 31 | Auto-granted on API 31+; but OEMs (Samsung, Xiaomi) may auto-kill; have fallback to legacy `FOREGROUND_SERVICE` |
| `CAMERA` | dangerous | 23 | Only needed if flashlight alert required; request with `RECORD_AUDIO` together for efficiency |
| `ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION` | not required | Not used by RingBook; omit to reduce privacy surface |
| `READ_PHONE_STATE` | not required | Not used; omit |

## 3. Minimum Android APIs Required

| API Category | Specific APIs | Reason |
|---|---|---|
| Audio capture | `AudioRecord`, `AudioManager.getMinBufferSize()`, `AudioManager.getMode()`, `AudioManager.AudioRecordingCallback`, `AudioManager.setStreamVolume()`, `AudioManager.getStreamMaxVolume()` | 16 kHz capture for Vosk/clap/whistle; energy analysis |
| Speech recognition | `RecognizerIntent`, `SpeechRecognizer`, `SpeechRecognizer.OnRecognitionListener`, `SpeechRecognizer.createSpeechRecognizer()`, `SpeechRecognizer.createOnDeviceSpeechRecognizer()`, `RecognizerIntent.EXTRA_PREFER_OFFLINE`, `RecognizerIntent.EXTRA_LANGUAGE_MODEL`, `RecognizerIntent.EXTRA_MAX_RESULTS`, `RecognizerIntent.EXTRA_PARTIAL_RESULTS` | Offline Vosk + online fallback |
| System overlay | `WindowManager`, `WindowManager.LayoutParams` (type=2038 TYPE_APPLICATION_OVERLAY, flags=turnScreenOn=16777216, showWhenLocked=1), `Settings.canDrawOverlays()` | Phone-finder overlay when screen off |
| Power management | `PowerManager`, `PowerManager.newWakeLock(1, "tag")`, `wakeLock.isHeld()`, `wakeLock.release()`, `wakeLock.isInteractive()` | Keep service alive when screen off; prevent doze |
| Notifications | `NotificationManager`, `NotificationChannel` (importance, description, showBadge), `Notification.Builder`, `notification.channel.defaultSound`, `notification.channel.setVibrationPattern()` | Foreground service notification (2+ channels: unlock alerts + service status) |
| Biometric/auth backup | Not required for core MVP; optional: `BiometricPrompt`, `AuthenticationCallback` | PIN fallback only |
| Camera (flashlight) | `CameraManager`, `CameraCharacteristics.FLASH_INFO_AVAILABLE`, `CameraManager.setTorchMode()`, `CameraAccessException` | Flashlight alert when phone found |
| Vibration | `Vibrator`, `Vibrator.vibrate(long[], int)`, `VibrationEffect.createWaveform(long[], int)`, `AudioAttributes` | Alert feedback |
| Storage | `SharedPreferences`, `Context.getSharedPreferences()`, `Context.getFilesDir()`, `Context.getCacheDir()`, `MediaStore` (Downloads) | Phrase storage, Vosk model, app state |
| Boot receiver | `BroadcastReceiver`, `android.intent.action.BOOT_COMPLETED`, `AndroidManifest.permission.RECEIVE_BOOT_COMPLETED` | Recover state after reboot |
| File provider | `FragmentFileProvider`, `androidx.core.content.FileProvider`, `res/xml/file_paths.xml`, `provider_paths.xml` (observed: `flutter_share_file_paths`) | File sharing between components |

## 4. Flutter-Specific API Requirements

| Requirement | Evidence from RingBook | Implementation Note |
|---|---|---|
| Flutter embedding | `io.flutter.embedding.android.NormalTheme`; `io.flutter.embedding.android.EnableImpeller` = `false` | Use `FlutterActivity` or `FlutterFragment`; NormalTheme compatible with API 21+ |
| Platform channels | Unknown exact channel names; observed `zarvonis.car.app/` paths in method calls; recommend registering channels in `MainActivity` | Design channels for: audio status, phrase enrollment, entitlement check, notification forwarding |
| Firebase Messaging | `FlutterFirebaseMessagingService`; `FlutterFirebaseMessagingBackgroundService`; `default_notification_channel_id=ringbook_default` | Required for push notifications; ensure background handling |
| In-App WebView | `flutter_inappwebview_android`; `chrome_custom_tabs`; `TrustedWebActivity` | Only needed if WebView features required; otherwise omit |
| Permission channels | Flutter `permission_handler` plugin recommended for runtime permission flows | Abstraction over Android runtime permits |

## 5. Native Kotlin API Surface (MVP minimum)

```kotlin
// Audio capture
val audioRecord = AudioRecord.Builder()
    .setAudioSource(AudioRecord.MIC)
    .setAudioFormat(AudioFormat.Builder()
        .setEncoding(AudioFormat.ENCODING_PCM_16BIT)
        .setSampleRate(16000)
        .setChannelMask(AudioFormat.CHANNEL_IN_MONO)
        .build())
    .setBufferSizeInBytes(minBufferSize)
    .build()

// Speech recognition intent
val intent = Intent(RecognizerIntent.ACTION_RECOGNIZE_SPEech).apply {
    putExtra(RecognizerIntent.EXTRA_LANGUAGE_MODEL, RecognizerIntent.LANGUAGE_MODEL_FREE_FORM)
    putExtra(RecognizerIntent.EXTRA_PREFER_OFFLINE, true)
    putExtra(RecognizerIntent.EXTRA_MAX_RESULTS, 3)
}

// Notification channels
val channel = NotificationChannel(
    "ringbook_unlock_service",
    "Voice unlock",
    NotificationCompat.IMPORTANCE_LOW
).apply {
    description = "Shown while Ringbook is listening for your unlock phrase"
    setShowBadge(false)
}
val alertChannel = NotificationChannel(
    "ringbook_unlock_alerts",
    "Voice unlock alerts",
    NotificationCompat.IMPORTANCE_3
).apply {
    description = "Voice unlock alerts"
}

// Wake lock
val wakeLock = powerManager.newWakeLock(
    PowerManager.PARTIAL_WAKE_LOCK,
    "ringbook:locker"
)
wakeLock.isHeld // check
wakeLock.release() // cleanup

// System overlay
if (ContextCompat.checkSelfPermission(context, 
    android.Manifest.permission.SYSTEM_ALERT_WINDOW) == PackageManager.PERMISSION_GRANTED) {
    val params = WindowManager.LayoutParams(
        WindowManager.LayoutParams.MATCH_PARENT,
        WindowManager.LayoutParams.MATCH_PARENT,
        WindowManager.LayoutParams.TYPE_APPLICATION_OVERLAY,
        WindowManager.LayoutParams.FLAG_SHOW_WHEN_LOCKED or WindowManager.LayoutParams.FLAG_TURN_SCREEN_ON,
        PixelFormat.TRANSLUCENT
    )
    windowManager.addView(view, params)
}

// Clap/whistle energy check (16 kHz PCM short[])
fun detectClap(pcm: ShortArray, sampleRate: Int = 16000): Boolean {
    // RMS energy, zero-crossing, spectral centroid in 1500-7000 Hz
    // Threshold: -70 dB approximate; debounce 120 ms
}

// Whistle detection
fun detectWhistle(pcm: ShortArray, sampleRate: Int = 16000): Boolean {
    // Spectral peak 500-4000 Hz; energy ratio > 0.3f; tonal continuity
    // Debounce: 250 ms gap, 1500 ms cooldown
}
```

## 6. OEM-Specific Considerations

| Device Family | Known Issue | Workaround |
|---|---|---|
| **Samsung (One UI)** | `SYSTEM_ALERT_WINDOW` frequently blocked; `PowerManager.WakeLock` auto-released; `FOREGROUND_SERVICE_MICROPHONE` may be killed by Battery Optimizer | Request overlay permission at first use; use `PowerManager.WakeLock with setReferenceCounted(false)`; show "Open Settings" intent if wake lock fails; use `ForegroundService` as fallback |
| **Xiaomi (MIUI)** | Aggressive background restriction; `SYSTEM_ALERT_WINDOW` requires explicit permission in MIUI Security app; mic may be suspended when app in recents | Use `androidx.work.impl.background.systemalarm.SystemAlarmService` for reliable scheduling; request overlay permission with intent filter; keep a foreground notification with high priority |
| **OnePlus (OxygenOS)** | Similar to Samsung; "Start at startup" permission needed for service; mic may be paused when screen off | Use `PROCESS_OUTGOING_CALLS` not needed; request `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` if targeting Doze; keep service in foreground with persistent notification |
| **Pixel (Vanilla Android)** | Best compatibility; wake locks work as expected; overlay permission granted sensibly | No special workarounds needed; standard implementation sufficient |
| **Oppo ColorOS** | May restrict microphone for background apps; overlay may require "Permission manager" approval | Same as Samsung/Xiaomi approach: persistent foreground notification + explicit permission request UI |

## 7. Permission Flow (MVP)

```text
1. App launch → check RECORD_AUDIO permission
   │
   ├─ granted → proceed to audio pipeline init
   │   └─ additionally check SYSTEM_ALERT_WINDOW (needed for finder)
   │       ├─ granted → proceed
   │       └─ not granted → show system overlay explain; 
   │            user grants via intent → Settings.ACTION_MANAGE_OVERLAY_PERMISSION
   │
   └─ denied → disable voice lock/unlock; 
        offer "Enable voice features" → Settings.asks for RECORD_AUDIO
            └─ if user grants → resume pipeline
                └─ if user denies → graceful degradation: 
                     text-entry PIN only; no voice detection
```

## 8. API Level Feature Matrix

| Feature | API 24 | API 31 | API 33 | API 36 |
|---|---|---|---|---|
| AudioRecord with 16 kHz | ✓ | ✓ | ✓ | ✓ |
| `AudioManager.getProperty("android.media.property.SUPPORT_AUDIO_SOURCE_UNPROCESSED")` | ✗ | ✓ | ✓ | ✓ |
| `SpeechRecognizer.createOnDeviceSpeechRecognizer()` | ✗ | ✗ | ✓ | ✓ |
| `ForefrontServiceForegroundService.MICROPHONE` | ✗ | ✓ | ✓ | ✓ |
| `PowerManager.WakeLock` with `PARTIAL_WAKE_LOCK` | ✓ | ✓ | ✓ | ✓ |
| `PowerManager.WakeLock` with `LOW_POWER` | ✗ | ✗ | ✓ | ✓ |
| `NotificationChannel importance 4` | ✓ | ✓ | ✓ | ✓ |
| `NotificationChannel importance 5` | ✗ | ✗ | ✓ | ✓ |
| `VibratorEffect.createWaveform()` | ✗ | ✓ | ✓ | ✓ |
| `Vibrator.vibrate(long[], int)` | ✓ | ✓ | ✓ | ✓ |
| `Settings.canDrawOverlays()` | ✓ | ✓ | ✓ | ✓ |
| `WindowManager.LayoutParams TYPE_APPLICATION_OVERLAY` | ✓ | ✓ | ✓ | ✓ |
| `WindowManager.LayoutParams FLAG_SHOW_WHEN_LOCKED` | ✓ | ✓ | ✓ | ✓ |
| `WindowManager.LayoutParams FLAG_TURN_SCREEN_ON` | ✓ | ✓ | ✓ | ✓ |
| `WorkManager SystemAlarmService` | ✓ | ✓ | ✓ | ✓ |
| `WorkManager Constrained` | ✓ | ✓ | ✓ | ✓ |

## 9. Build Configuration Requirements

```groovy
android {
    compileSdk 36
    defaultConfig {
        minSdk 24
        targetSdk 36
        // Required for split APKs on Play Store
        splits {
            abi {
                enable true
                reset()
                include "armeabi-v7a", "arm64-v8a", "x86", "x86_64"
            }
        }
    }
    
    // Enable Java 8 language features for Kotlin interop
    compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }
    
    // Kotlin version
    kotlinOptions {
        jvmTarget = "1.8"
    }
}
```

## 10. Gradle Dependencies (authorized, no bypass)

```groovy
dependencies {
    // AndroidX core
    implementation "androidx.core:core:1.13.0"
    implementation "androidx.lifecycle:lifecycle-runtime-ktx:2.8.0"
    implementation "androidx.activity:activity:1.9.0"
    
    // WorkManager for background tasks
    implementation "androidx.work:work-runtime-ktx:2.9.0"
    
    // Firebase (authorized analytics/messaging)
    implementation "com.google.firebase:firebase-messaging:33.0.0"
    implementation "com.google.firebase:firebase-analytics:21.3.0"
    implementation "com.google.firebase:firebase-crashlytics:18.4.0"
    implementation "com.google.firebase:firebase-config:21.3.0"
    
    // Play Core (for splits)
    implementation "com.google.android.play:core:1.11.0"
    
    // Google AD ID
    implementation "com.google.android.gms:play-services-ads-identifier:20.1.0"
    
    // Credentials (Play Services)
    implementation "androidx.credentials:credentials-playservices:1.1.0"
    
    // Mixpanel (analytics - authorized third-party)
    implementation "com.mixpanel.android:mixpanel-android:5.6.1"
    
    // Singular SDK (attribution - authorized)
    implementation "com.singular:singular-sdk:5.5.0"
    
    // VOSK offline speech (Apache 2.0)
    implementation "org.vosk:vosk:0.3"
    
    // In-App WebView (if needed)
    implementation "com.pichillilorenzo.inappwebview:flavor:6.2.0"
}
```

## 11. Testing Minimum API Coverage

| Test Case | API Level | Expected |
|---|---|---|
| AudioRecord initialization at 16 kHz | 24 | ✓ |
| SpeechRecognizer intent with PREFER_OFFLINE | 24 | ✓ (online fallback) |
| On-device speech recognition availability | 33 | ✓ check |
| Wake lock acquire + retain across screen off | 24 | ✓ (may be killed by Doze) |
| Foreground service with microphone notification | 31 | ✓ |
| SYSTEM_ALERT_WINDOW permission request | 21 | ✓ (user intent) |
| Vibration with createWaveform | 26 | ✓ |
| Vibration legacy API {0,400,200,400,200,800} | 1 | ✓ |
| Notification channel creation with description | 26 | ✓ |
| Read from filesDir / shared prefs | 4 | ✓ |
| Boot receiver registration | 24 | ✓ (manifest declared) |
| Camera manager torch mode | 23 | ✓ (if camera present) |
| Audio unprocessed source check | 30 | ✓ |

## 12. Unknowns / Blockers from Static Analysis

- Exact Flutter method channel names and payload schemas (some observed in DEX references to `zarvonis.car.app/` paths; full inventory incomplete)
- Precise Vosk model sensitivity parameter mapping (observed `Q5.k` enum but exact thresholds opaque)
- Clap/whistle DSP coefficient values (`-70.0f`, `0.5f`, `0.22f`, `0.08f` observed; source of these values unknown)
- Exact entitlement API base URL and auth flow (HTTP patterns observed `/payments/subscription`, `/auth/refresh`; full spec unknown)
- OEM-specific battery optimisation bypass patterns (not deducible from static analysis; requires device testing)
- Flutter platform channel contract for "arm/finder/entitlement" events
- Real minimum SDK for `FOREGROUND_SERVICE_MICROPHONE` without OEM interference (observed at API 31 but may vary)
- Whether `enableImpeller=false` is a performance constraint or deliberate choice
- Exact phrase enrollment and verification flow (some code present but not fully decompiled)