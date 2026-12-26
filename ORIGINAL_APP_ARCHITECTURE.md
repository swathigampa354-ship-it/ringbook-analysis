# Original App Architecture Recommendation

## 1. Architecture Style Recommendation

Based on the evidence from RingBook's decompiled code, manifest analysis, and dependency inventory, the recommended architecture is **Flutter (JetPack Compose alternative not applicable — RingBook uses Flutter) with clean architecture layers**, augmented by native Kotlin for audio-critical paths.

### 1.1 Rationale for Flutter

| Factor | RingBook Evidence | Recommendation |
|---|---|---|
| UI framework | Flutter (MainActivity extends FlutterActivity); `io.flutter.embedding.android`; WebView via `flutter_inappwebview`; `InAppBrowserActivity`; chrome_custom_tabs | **Use Flutter** for UI consistency and rapid development |
| Cross-platform future | Not a requirement stated; but Flutter enables iOS if needed later | Flutter provides path to iOS without re-architecting |
| Method channels | Several `zarvonis.car.app/` paths in DEX references (e.g., `p` classes with "zarvonis.car.app/finder", "zarvonis.car.app/unlock", "zarvonis.car.app/upi"); some channels observable; full inventory incomplete | Design platform channels with clear contracts; document in README |
| Audio pipeline | Native Kotlin (Q5.f, s, f classes) handles AudioRecord, Vosk, DSP — not Flutter; platform channel to native required | Keep audio in native Kotlin; Flutter only sends start/stop commands |
| Firebase & Google services | Full Flutter Firebase plugin suite available (`flutter_firebase_messaging`, `firebase_analytics`, etc.) | Flutter Firebase plugins match RingBook's GMS dependencies |
| Native features (SYSTEM_ALERT_WINDOW, Camera, AudioRecord) | Access via Flutter plugins (`flutter_background_service`, `permission_handler`, `camera`) or direct MethodChannel | Use proven plugins; fallback to platform channels for custom behavior |
| Performance (DSP, AudioRecord) | Native Kotlin already optimized; 16 kHz AudioRecord + Vosk + FFT | Keep audio pipeline in native; Flutter merely orchestrates |

### 1.2 Recommended Architecture Layers

```
┌─────────────────────────────────────────────────────────────────┐
│                    Presentation Layer (Flutter)                 │
│  ├─ onboarding_screen.dart                                    │
│  ├─ settings_screen.dart                                      │
│  ├─ lock_screen.dart                                          │
│  ├─ finder_alert_screen.dart                                  │
│  └─ subscription_screen.dart                                  │
└───────────────────────▲───────────────────────▲─────────────────┘
                      │                       │
                      │                       │
              ┌───────▼───────┐     ┌───────▼───────┐
              │   Application │     │   Domain      │
              │   Layer       │     │   Layer       │
              │               │     │               │
              └───────▲───────┘     └───────▲───────┘
                      │                   │
        ┌───────────┼─────────────┼─────────────┐
        │           │           │           │
┌────────▼─────┐ ┌───────▼────────┐ ┌────────▼──────┐
│  Data Layer  │ │  Repository │ │  Services   │
│ (shared_prefs│ │ (coordinates │ (native Kotlin)│
│  , firebase,  │ │   read/write) │ (AudioRecord,)│
│   vosk model)│ └───────────────┘ │ (Vosk, DSP)  │
│              │             │           │
└───────────────┘ └───────────────┘           └───────────────┘
```

### 1.3 Platform Channel Contract

| Channel Name | Direction | Payload | Purpose |
|---|---|---|---|
| `voice_lock/start` | Flutter → Native | `{}` | Start microphone service |
| `voice_lock/stop` | Flutter → Native | `{}` | Stop microphone service |
| `voice_lock/status` | Native → Flutter | `{isRunning: bool, error?: string}` | Query service state |
| `finder/launch` | Flutter → Native | `{}` | Launch finder alert overlay |
| `finder/stop` | Flutter → Native | `{}` | Stop finder alert |
| `finder/status` | Native → Flutter | `{isListening: bool, trigger?: "clap"|"whistle"|"speech"}` | Finder state |
| `speech/result` | Native → Flutter | `{text: string, isFinal: bool, language?: string}` | Speech recognition result |
| `entitlement/check` | Flutter → Native | `{}` | Check subscription status |
| `entitlement/result` | Native → Flutter | `{isPremium: bool, status: "active"|"pending"|"expired", expiresAt?: number}` | Entitlement response |
| `permissions/request` | Flutter → Native | `{permission: "RECORD_AUDIO"|"SYSTEM_ALERT_WINDOW"}` | Request runtime permission |
| `permissions/result` | Native → Flutter | `{granted: bool, status: "granted"|"denied"|"never_ask_again"}` | Permission result |

### 1.4 Native Kotlin Module Architecture

| Module | Responsibility | Key Classes (from RingBook) |
|---|---|---|
| `audio` | AudioRecord management, 16 kHz capture, PCM output | `Q5.f`, `Q5.s`, `V5.s`, `V5.r` |
| `speech` | Vosk initialization, offline/online fallback, phrase spotting | `V5.s`, `V5.i`, `V5.m`, `V5.n` |
| `dsp` | Clap detection (energy/spectral/zero-crossing), whistle detection (spectral peak/tonal tracking) | `Q5.d`, `Q5.b`, `Q5.g`, `Q5.o` |
| `secure_storage` | AndroidKeyStore AES-256-GCM phrase encryption, PIN storage | `D5.g` (phrase secure store) |
| `entitlement` | HTTP REST API (subscription/check), token refresh, locally cached status | `EntitlementRefreshWorker`, `V5.m` |
| `overlay` | SYSTEM_ALERT_WINDOW management, FinderAlertActivity-like UI | `FinderAlertActivity`, `V5.e` |
| `notification` | Foreground service channels, notification management | `U5.a`, `RingbookListeningService` |
| `permissions` | Runtime permission Request/result for RECORD_AUDIO, SYSTEM_ALERT_WINDOW | `y.a.checkSelfPermission` |

## 2. Module Dependencies

```mermaid
graph TD
    style RingBookCompators fill:#f9f6f2,stroke:#333,stroke-width:2px
    
    subgraph "Flutter App"
        A[Presentation] -->|channels| B[App Control]
        B -->|channels| C[Native Bridge]
    end
    
    subgraph "Kotlin Native Modules"
        C --> D[Audio Engine]
        C --> E[Speech Engine]
        C --> F[DSP Detection]
        C --> G[Secure Storage]
        C --> H[Entitlement Service]
        C --> I[Permission Handler]
        C --> J[Notification Manager]
    end
    
    D -->|PCM chunks| E
    E -->|transcripts| G
    F -->|detection events| C
    G -->|encrypted phrases| C
    H -->|HTTP calls| K[Backend/API]
    I -->|Android system| L[OS Permissions]
    J -->|notifications| M[Android Notif. Sys.]
    
    style D fill:#e1f5fe,stroke:#0b5394,stroke-width:2px
    style E fill:#e1f5fe,stroke:#0b5394,stroke-width:2px
    style F fill:#e1f5fe,stroke:#0b5394,stroke-width:2px
    style G fill:#e1f5fe,stroke:#0b5394,stroke-width:2px
    style H fill:#e1f5fe,stroke:#0b5394,stroke-width:2px
    style I fill:#e1f5fe,stroke:#0b5394,stroke-width:2px
    style J fill:#e1f5fe,stroke:#0b5394,stroke-width:2px
```

## 3. Key Design Decisions

| Decision | Rationale | Evidence from RingBook |
|---|---|---|
| **Audio in native Kotlin** | AudioRecord, Vosk, DSP already optimized in DEX; Flutter would add latency via method channel | Q5.f/s/v5 classes implement full audio pipeline; 16 kHz AudioRecord directly in Kotlin |
| **Flutter for UI** | Faster UI development; single codebase; WebView features (if needed) via InAppWebView | MainActivity extends FlutterActivity; assets/ Flutter assets present |
| **Native platform channels** | Clear contract between Flutter UI and native audio; avoids fighting Flutter's event loop for real-time audio | Observed `zarvonis.car.app/` paths in method names; some channel usage present |
| **Secure phrase storage in AndroidKeyStore** | Already implemented (AES-256-GCM, key alias `ringbook_unlock_key`); most secure on-device storage | `D5.g.k()`, `D5.g.n()`, `D5.g.b()`, `D5.g.j()` — AndroidKeyStore usage |
| **Two notification channels** | `ringbook_unlock_service` (importance 2) + `ringbook_unlock_alerts` (importance 3) — observed in `U5.a`; separates ongoing service status from alert events | `NotificationChannel("ringbook_unlock_service", ...)`, `NotificationChannel("ringbook_unlock_alerts", ...)` |
| **Foreground service with wake lock** | Keeps service running when screen off; `PowerManager.WakeLock "ringbook:finder"` (priority 1) | `RingbookListeningService.onCreate()` creates channels + wake lock concept |
| **SharedPreferences for settings** | 20+ keys observed; fast; persistent across reinstalls; encrypted phrases via KeyStore | `S5.l.i()` returns Map of all settings; `SharedPreferences` throughout |
| **WorkManager for background** | 27+ receivers for constraint tracking; `androidx.work.*` present | `SystemAlarmService`, `SystemJobService`, `ConstraintProxy` receivers |
| **Custom REST entitlement** | No Play Billing Library; HTTP GET/POST to `/{api_base}/payments/subscription` + `/{api_base}/auth/refresh` | `EntitlementRefreshWorker.doInBackground()` HTTP pattern |
| **Vosk model asset** | Stored in `files/vosk-model-small-en-us-0.15`; `.complete` marker | `VoskModelDownloadWorker` downloads + extracts; `.complete` file check |

## 4. Data Flow Examples

### 4.1 Voice Lock Flow

```
1. User taps "Lock" in Flutter UI
   │
   ▼
2. Flutter sends platform channel: voice_lock/start
   │
   ▼
3. Native Kotlin AudioPipeline.start()
   │
   ├─ AudioRecord.startRecording()
   ├─ VoskRecognizer.startListening(b())  // intent with PREFER_OFFLINE
   └─ Handler.postDelayed(clapWhistleWatcher, 100ms)
   │
   ▼
4. Audio chunks → Vosk + DSP → phrase matching → "locked" state
   │
   ▼
5. If phrase matches: toggle lock state; save to SharedPreferences "armed"=true
   │
   ▼
6. Notification: "Screen locked — say your unlock phrase" (channel ringbook_unlock_service)
```

### 4.2 Clap Finder Flow

```
1. User enables "Phone Finding" in settings
   │
   ▼
2. Flutter sends: finder/launch (or launches automatically when screen off + clap detected)
   │
   ▼
3. Native Kotlin: 
   ├─ if !serviceRunning → startForegroundService(with notification)
   ├─ PowerManager.WakeLock.acquire("ringbook:finder")
   └─ SystemBroadcastReceiver registered for SCREEN_OFF
   │
   ▼
4. Audio pipeline runs continuously (clap/whistle DSP in Q5.d/Q5.o/Q5.f)
   │
   ▼
5. Clap/whistle detected → publish event on zarvonis.car.app/unlock_events
   │
   ▼
6. FinderAlertActivity launched (system overlay, screen off, turn screen on)
   │
   ▼
7. UI: "Tap STOP to silence" + audio alarm (MediaPlayer finder_alarm) + vibration + flashlight
   │
   ▼
8. User taps STOP → send STOP intent → service resets; wake lock released
```

### 4.3 Speech Recognition Flow (Offline → Online Fallback)

```
1. User speaks unlock phrase
   │
   ▼
2. AudioRecord captures 16 kHz PCM → LinkedBlockingQueue
   │
   ▼
3. Vosk Recognizer.acceptWaveForm() → JSON text + isFinal
   │
   ├─ If model available → offline path (V5.s)
   │   └─ onTranscript(text, isFinal) → V5.m.phrase matching
   │
   └─ If model NOT available → online path
       │
       ▼
4. Android SpeechRecognizer.startListening() with online fallback
   │
   ▼
5. onResults() callback → Flutter via platform channel: speech/result
   │
   ▼
6. Phrase matched against enrolled lock phrases → unlock or "try again"
```

## 5. Testing Strategy by Module

| Module | Test Cases | Device Coverage |
|---|---|---|
| AudioEngine | - AudioRecord init at 16 kHz ✓<br>- Silence → no false positives<br>- Loud speech → recognized<br>- Model missing → graceful fallback<br>- Buffer underrun → recover | Pixel 8, Samsung S23, Xiaomi 13, Oppo Find N3 |
| DSP (Clap/Whistle) | - Clap in quiet room → detected ✓<br>- Clap with background TV → may or may not detect (threshold dependent)<br>- Whistle 500-4000 Hz → detected ✓<br>- Music false positives → filtered by continuity<br>- Debounce: <120 ms clap → ignored | Same as above + noise injection tests |
| Speech (Vosk) | - Clear English phrase → 90%+ accuracy ✓<br>- Mumbled phrase → lower accuracy<br>- Hindi/Telugu → model not found → fallback<br>- Noisy room → accuracy drops 20-30%<br>- Online fallback → Google STT accuracy | Same + language model tests |
| Entitlement | - Online check → 200 OK → isPremium=true ✓<br>- Offline → use last cached status ✓<br>- 401 → clear tokens → isPremium=false ✓<br>- Network offline → stale data within 7-day window ✓ | Network-dependent; test on WiFi/cellular |
| Permission Handling | - RECORD_AUDIO denied → voice features disabled; PIN only ✓<br>- SYSTEM_ALERT_WINDOW denied → finder disabled; graceful message ✓<br>- First-time grants → onboarding shows rationale ✓ | All Android 24+ versions; OEM variations |
| Battery / OEM | - Foreground service persists 2h+ on Pixel ✓<br>- On Samsung: may need "start at startup" permission<br>- On Xiaomi: battery optimiser may kill; persistent notification helps<br>- Wake lock released after 30s inactivity ✓ | All major OEMs; test each |

## 6. Build Configuration

```yaml
# build.gradle (module app level)
android {
    compileSdk 36
    defaultConfig {
        minSdk 24
        targetSdk 36
        versionCode 1
        versionName "1.0.0"
        // Enable Flutter Kotlin interop
        kotlinOptions {
            jvmTarget = "1.8"
        }
        // Audio/network permissions
        manifestPlaceholders = [
            permission_ RECORD_AUDIO: "android.permission.RECORD_AUDIO",
            permission_SYSTEM_ALERT_WINDOW: "android.permission.SYSTEM_ALERT_WINDOW"
        ]
    }
    
    compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }
    
    // splits for ABI (as RingBook declares requiredSplitTypes)
    splits {
        abi {
            enable true
            reset()
            include "armeabi-v7a", "arm64-v8a", "x86", "x86_64"
        }
    }
    
    buildTypes {
        release {
            signingConfig signingConfigs.release
            // ProGuard/R8 config to preserve native method names
            proguardFiles getDefaultProguardFile("proguard-android-optimize.txt"), 
                          "proguard-rules.pro"
        }
    }
}

dependencies {
    // Flutter
    implementation "com.google.android.gms:play-services-ads-identifier:20.1.0"
    implementation "com.google.firebase:firebase-messaging:33.0.0"
    implementation "com.google.firebase:firebase-analytics:21.3.0"
    implementation "com.google.firebase:firebase-crashlytics:18.4.0"
    implementation "com.google.firebase:firebase-config:21.3.0"
    implementation "androidx.work:work-runtime-ktx:2.9.0"
    implementation "com.singular:singular-sdk:5.5.0"
    implementation "com.mixpanel.android:mixpanel-android:5.6.1"
    
    // VOSK offline speech
    implementation "org.vosk:vosk:0.3"  // Java wrapper; native libs bundled
    
    // Permission runtime handling
    implementation "androidx.permission:permission:1.1.0"
    
    // Background service (alternative to raw foreground service)
    implementation "androidx.background:background:1.3.0"
}
```

## 7. Migration Path from RingBook Patterns

| RingBook Feature | New App Equivalent | Migration Effort |
|---|---|---|
| AudioRecord + Vosk | Keep native Kotlin; reuse DSP patterns from `SPEECH_AND_CLAP_DETECTION_RESEARCH.md` | Low (algorithmic reuse) |
| Finder overlay (SYSTEM_ALERT_WINDOW) | Reuse UI pattern from `FinderAlertActivity`; abstract into reusable Flutter widget + native surface | Medium (UI recreation + permission flow) |
| Phrase enrollment & matching | Reuse AndroidKeyStore AES-256-GCM pattern (`D5.g`); implement fuzzy token matching as described | Low (crypto pattern reuse) |
| Entitlement REST API | Keep custom HTTP pattern; add retry/backoff; consider adding Play Billing Library later | Low (same API structure) |
| Foreground service + notification channels | Reuse `U5.a` channel pattern (`ringbook_unlock_service` + `ringbook_unlock_alerts`); update for new app name | Low (channel names + IDs update) |
| Boot receiver (BOOT_COMPLETED) | Reuse `UnlockBootReceiver` pattern; adapt preference keys | Low (receiver + intent filter update) |
| Clap/whistle DSP | Reimplement from observed parameters (`-75.0f`, `0.3f`, `0.22f`, `120ms debounce`, `250ms gap`, `1500ms cooldown`) | Low (parameter reuse; algorithm reimplementation) |
| UI theming (Poppins font, logo, paywall colors) | Create original assets; do NOT reuse RingBook logos/artwork (prohibited) | Medium (design from scratch) |
| Firebase integration | Keep Firebase Messaging + Analytics + Crashlytics; update project numbers; do NOT reuse RingBook's Firebase config | Low (new Firebase project) |