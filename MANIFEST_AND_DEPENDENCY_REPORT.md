# Manifest and Dependency Report

## 1. AndroidManifest.xml Summary

| Attribute | Value |
|---|---|
| Package | `zarvonis.car.app` |
| Version Code | 89 |
| Version Name | 1.1.89 |
| compileSdkVersion | 36 (16) |
| targetSdkVersion | 36 |
| minSdkVersion | 24 |
| requiredSplitTypes | `base__abi,base__density` |
| splitTypes | `` (empty) |
| multiDexEnabled | Implicit (8 MB classes.dex; no manifest flag) |
| extractNativeLibs | `false` (native libs not included; DSP code in classes.dex) |
| uiOptions | `none` (default) |
| branding | `application-label:'Ringbook'`; `@string/app_name` resource |

## 2. Declared Permissions (27 total)

```
android.permission.INTERNET
android.permission.ACCESS_NETWORK_STATE
android.permission.POST_NOTIFICATIONS
com.google.android.gms.permission.AD_ID
com.android.installreferrer.permission.BIND_GET_INSTALL_REFERRER_SERVICE
android.permission.RECORD_AUDIO
android.permission.SYSTEM_ALERT_WINDOW
android.permission.FOREGROUND_SERVICE
android.permission.FOREGROUND_SERVICE_MICROPHONE
android.permission.FOREGROUND_SERVICE_SPECIAL_USE
android.permission.RECEIVE_BOOT_COMPLETED
android.permission.VIBRATE
android.permission.WAKE_LOCK
android.permission.CAMERA
com.google.android.c2dm.permission.RECEIVE
com.android.installreferrer.permission.BIND_GET_INSTALL_REFERRER_SERVICE (duplicate in uses-permission list)
com.google.android.providers.gsf.permission.READ_GSERVICES
com.google.android.finsky.permission.BIND_GET_INSTALL_REFERRER_SERVICE (duplicate)
com.android.vending.CHECK_LICENSE
zarvonis.car.app.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION (custom, protectionLevel=signature)
```

Note: `com.android.installreferrer.permission.BIND_GET_INSTALL_REFERRER_SERVICE` and `com.google.android.finsky.permission.BIND_GET_INSTALL_REFERRER_SERVICE` are referrer-protection permissions; `CHECK_LICENSE` is Play Store licensing.

## 3. Uses-Feature Declarations

| Feature | Required | Reason |
|---|---|---|
| `android.hardware.camera` | `false` | Camera permission present but not required; torch used as alert |
| `android.hardware.camera.flash` | `false` | Flash optional for alerts |
| `android.hardware.microphone` | `true` | Core feature; RECORD_AUDIO mandatory |
| `android.hardware.screen.landscape` | not declared | Auto-rotate not restricted |

## 4. Intent Filters & Queries

| Filter | Data | Purpose |
|---|---|---|
| MAIN+LAUNCHER | — | Home screen entry point |
| VIEW + DEFAULT + BROWSABLE | `scheme=ringbook` + `scheme=car` | Deep link / app launch |
| VIEW + DEFAULT + BROWSABLE | `host=ringbook.app` schemes `https/http` | Web link handling |
| VIEW + DEFAULT + BROWSABLE | `host=zarvonis.sng.link` schemes `https` | Preinstall / singular link |
| Custom actions | `zarvonis.car.app.finder.STOP_ALERT` | Finder alert dismissal |
| VIEW data `upi://pay` | UPI payment picker | Payment integration |

## 5. Permission Groups & Protection Levels

| Permission | Protection Level | Normalized Meaning |
|---|---|---|
| `RECORD_AUDIO` | dangerous | User grant required at runtime; pivotal for voice features |
| `SYSTEM_ALERT_WINDOW` | dangerous | System overlay; user must explicitly grant via settings |
| `FOREGROUND_SERVICE` | normal | Automatically granted; used for microphone service |
| `FOREGROUND_SERVICE_MICROPHONE` | normal (since API 31) | Mic-specific foreground; may be restricted by OEM |
| `WRITE_EXTERNAL_STORAGE` | not declared | App uses MediaStore/Downloads rather than direct external storage |
| `CAMERA` | dangerous | Present for flashlight alert; not core to voice lock |

## 6. Firebase Dependencies (from metadata)

| Firebase Product | Evidence in APK |
|---|---|
| Firebase Messaging | `FirebaseMessagingService`, `FirebaseMessagingBackgroundService`; `default_notification_channel_id=ringbook_default`; `FirebaseComponents: AppRegistrar, CrashlyticsRegistrar, AbtRegistrar` |
| Firebase Analytics | `FirebaseSessionsRegistrar`, `FirebaseAppRegistrar`, `FirebaseCommonKtxRegistrar`, `FirebaseCommonLegacyRegistrar`; `firebase-analytics.properties` |
| Firebase Crashlytics | `crashlytics.properties`; `CrashlyticsRegistrar` |
| Firebase Remote Config | `FirebaseRemoteConfigKtxRegistrar`, `FirebaseRemoteConfigRegistrar`, `FirebaseComponents` |
| Firebase Installations | `FirebaseInstallationsKtxRegistrar`, `FirebaseInstallationsRegistrar` |
| Firebase Cloud Messaging (implicit) | Background message handling via `FlutterFirebaseMessagingBackgroundService` |

## 7. Google Play Services Dependencies

| Dependency | Evidence |
|---|---|
| Google Play Core (splits) | `com.android.vending.splits.required=true`; `com.android.vending.splits` xml resource; `PlayCoreDialogWrapperActivity`; `com.android.vending.derived.apk.id=3` |
| Google Sign-in | `com.google.android.gms.auth.api.signin.internal.SignInHubActivity`; `com.google.android.gms.auth.api.signin.RevocationBoundService`; `com.google.android.gms.version` meta-data |
| Google AD ID | `com.google.android.gms.permission.AD_ID`; `AD_ID` used for attribution |
| Google Cloud Messaging (legacy) | `com.google.android.c2dm.permission.RECEIVE`; `FirebaseMessagingService` supersedes GCM |
| Google Location/Place | Not directly observed; `com.google.android.providers.gsf.permission.READ_GSERVICES` present |
| Android Auto | Not observed |

## 8. Third-Party Libraries (from classes.dex / asset metadata)

| Library | Evidence |
|---|---|
| Singular SDK | `com.singular.sdk.Singular` import in MainActivity; `Singular.init()` call; `singular.properties` / `singular-sdk` references in META-INF |
| Mixpanel | `mixpanel.js` in `assets/flutter_assets/packages/mixpanel_flutter/`; `play-services-basement` dependency |
| Flutter InAppWebView | `com.pichillilorenzo.flutter_inappwebview_android` activities; chrome_custom_tabs, trusted web activity; `io.flutter.plugins.inappwebview` |
| Flutter Firebase Plugins | `io.flutter.plugins.firebase.*` (analytics, messaging, crashlytics, remote config, auth, firestore, sessions, installments,abt) |
| WorkManager | `androidx.work.*` (SystemAlarmService, SystemJobService, SystemForegroundService); 27+ receivers for constraint tracking |
| AndroidX Credentials | `androidx.credentials.playservices.CredentialProviderMetadataHolder`; `CredentialProviderPlayServicesImpl` |
| Google Protocol Buffers | `google/protobuf/` in assets; `play-services-basement` provides runtime |
| Google FIDO | `com.google.android.gms.fido.fido2.api.common.UserVerificationMethods` import in FinderAlertActivity |
| Apache HTTP | `DefaultHttpClient` not observed; `HttpURLConnection` used in EntitlementRefreshWorker |
| Hawk/Moshi/Gson | Not directly observed; JSON handled via `org.json` |
| VOSK | `org.vosk.Model`, `org.vosk.Recognizer` native; `vosk-model-small-en-us-0.15` asset |
|vosk-android-service | Integration via `V5.s` wrapper; no separate bound service observed |

## 9. Noted Absences (from manifest/DEX)

| Expected library / API | Observed? | Notes |
|---|---|---|
| Androidx Lifecycle | Present (ViewModel not directly used; WorkManager handles lifecycle) |
| Androidx Room | Present (`androidx.room.MultiInstanceInvalidationService`, `Room` references in metadata) |
| Androidx Navigation | Not observed; explicit intents used for navigation |
| Play Billing Library | Not observed; custom REST entitlement API instead |
| CameraX | Not observed; direct CameraManager usage only |
| Coroutines | `kotlinx-coroutines` version strings in META-INF; usage observed in MainActivity (async pattern) |
| Prototyping/Feature flags | No remote config feature-flag usage observed beyond entitlement |
| Auto-update check | No `android.app UpdateReceiver` observed |
| Permission mapping to UI | No explicit permission→UI mapping in manifest; runtime checks in code |

## 10. Split / Configuration Metadata

| File | Content |
|---|---|
| `META-INF/com/android/build/gradle/app-metadata.properties` | `appMetadataVersion=1.1`, `androidGradlePluginVersion=8.9.1`, Gradle module metadata |
| `res/xml/splits0.xml` | Split configuration (ABI + density); references `com.android.vending.splits.required` |
| `stamp-cert-sha256` | 32-byte stamp file (Play Store signing metadata) |
| `META-INF/versions/9/OSGI-INF/MANIFEST.MF` | OSGi metadata for Java 9+ compatibility |

## 11. Dependency Visualization (high-level)

```
RingBook APK
├── Kotlin source (classes.dex) ← audio pipeline, speech, UI logic
├── Flutter engine (assets/) ← main UI, WebView, platform channels
├── Google services (Firebase, Play Core, GMS) ← messaging, analytics, splits, sign-in
├── Singular SDK ← attribution
├── Mixpanel ← analytics
├── VOSK → offline speech model
├── Android System APIs ← AudioRecord, SpeechRecognizer, WindowManager, Camera, PowerManager
└── AndroidX WorkManager ← battery-optimized background tasks
```

## 12. Known Dependency Issues / Blockers

- **No signature verification**: REA analysis states "No signature is verified: signer, rotation-lineage and source-stamp signatures are NOT cryptographically checked"
- **Flutter version lock**: `io.flutter.embedding.android.EnableImpeller` = `false`; Impeller not used; older Flutter rendering pipeline
- **Split dependency**: `requiredSplitTypes="base__abi,base__density"` but no secondary APKs extracted; may cause installation failures on devices requiring specific ABI splits
- **Play Store licensing**: `com.android.vending.CHECK_LICENSE` present but no `LicenseActivity` class directly referenced in decompiled code (separate `LicenseActivity` exists with different package)
- **Custom billing**: No Google Play Billing Library; custom HTTP entitlement API; risk of endpoint rot or change
- **OEM compatibility**: No documented workarounds for Samsung Knox, Xiaomi MIUI, or OnePlus oxygenOS microphone/overlay restrictions