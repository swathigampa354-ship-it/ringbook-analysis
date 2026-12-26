# Privacy and Security Review

## 1. Data Classification

| Data Type | Source | Storage Location | Sensitivity | Retention |
|---|---|---|---|---|
| Voice audio chunks | Microphone (AudioRecord) | In-memory LinkedBlockingQueue (max 50 frames) → processed then discarded | High (biometric-adjacent) | Real-time only; not persisted |
| Enrolled lock/unlock phrases | User input → AndroidKeyStore AES-256-GCM | `SharedPreferences` keys `phrase_lock`, `phrase_unlock` (obfuscated); encrypted blob in `com.google.android.gms.appid` prefs | Very High (biometric equivalent) | Until user deletes; persists across reinstalls |
| Vosk model file | Download / bundled | `files/vosk-model-small-en-us-0.15` + `.complete` marker | Medium (model binary) | Persistent; re-downloadable |
| Speech recognition transcripts | Vosk `getResult()` / Android API | Delivered via callback to `V5.m.i()` → phrase matching; not persisted unless user saves | High | Not persisted by default |
| Clap/whistle event timestamps | DSP detection events | `SharedPreferences` indirectly via `p146x2.f` event map; not directly stored | Medium | Not persisted |
| User settings (20+ prefs) | SharedPreferences | `sharedPreferences.getSharedPreferences("ringbook_*", 0)` files | Medium | Until user clears app data |
| Entitlement tokens (access/refresh) | Network response | `SharedPreferences` keys `access_token`, `refresh_token`, `api_base_url` | Very High (auth) | Until explicit clear; 7-day `last_verified` window |
| Diagnostic/analytics events | `p146x2.f` channel (`zarvonis.car.app/unlock_events`) | Sent to `h()` consumer (likely Firebase Analytics/metrics) | Medium | Aggregated; per Firebase privacy policy |
| Boot receiver state | `ringbook_unlock_state` SharedPreferences | Persistent file in app data | Low | Until app data cleared or `needs_rearm` flag changes |
| Camera access (torch) | `CameraManager.setTorchMode()` | No persistent storage; one-shot per alert | Low | Per-alert only |

## 2. Permission Analysis

| Permission | Required by Feature | Normal/Dangerous | User Grant Pattern | Privacy Impact |
|---|---|---|---|---|
| `RECORD_AUDIO` | Voice lock, clap/whistle, speech recognition | Dangerous (API 23) | Runtime prompt at first use; "Allow only while using app" or "Allow always" | Core to app functionality; cannot operate without; user must understand purpose |
| `SYSTEM_ALERT_WINDOW` | Phone-finder overlay (screen off) | Dangerous (API 21) | System settings intent; user explicitly grants | Enables overlay on top of lock screen; significant privacy surface; can be misused for UI overlays; RingBook's use is bounded (finder only) |
| `FOREGROUND_SERVICE` | Microphone service | Normal (auto-granted) | Always granted; no user prompt | Keeps service alive; visible in notification shade; minimally invasive |
| `FOREGROUND_SERVICE_MICROPHONE` | Mic-specific foreground (API 31+) | Normal (API 31+) | Auto-granted; may be auto-revoked by OEMs | More granular than FOREGROUND_SERVICE; OEMs may still kill |
| `CAMERA` | Flashlight alert | Dangerous (API 23) | Runtime prompt; only if flashalert enabled | Only used for torch mode; minimal privacy impact if user consents |
| `VIBRATE` | Alert feedback | Normal | Auto-granted | Low impact; tactile feedback only |
| `WAKE_LOCK` | Keep CPU when screen off | Normal | Auto-granted with FOREGROUND_SERVICE | Allows service to run when screen off; can impact battery if misused |
| `RECEIVE_BOOT_COMPLETED` | Recover state after reboot | Normal (in manifest only) | User sees in permission list during install; auto-granted | Allows app to run after reboot; minimal but noticeable |
| `INTERNET` | All network ops (Firebase, entitlement API) | Normal | Auto-granted | Required for app functionality; all traffic unencrypted unless TLS |
| `ACCESS_NETWORK_STATE` | Network quality checks | Normal | Auto-granted | Low; observes available networks |
| `POST_NOTIFICATIONS` | Notification permission (API 33+) | Dangerous (API 33) | Runtime prompt; separate from POST_NOTIFICATIONS legacy | Affects notification delivery; user controls |
| `AD_ID` | Attribution / analytics | Special (AD_ID) | User prompt in settings (Google settings) | Enables ad tracking; RingBook uses Singular SDK; opt-out possible |
| `USE_BIOMETRIC` / `USE_FINGERPRINT` | Not directly used (permissions declared but no biometric UI observed) | Dangerous | Runtime prompt | Present in manifest; may be collected but not used; surface reduction recommended |
| `com.google.android.c2dm.permission.RECEIVE` | Firebase messaging | Normal (enforced by C2DM permission) | Auto-granted with Firebase setup | Required for push; messages may contain notification payloads |
| `zarvonis.car.app.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` | Custom signature permission | Signature | Auto-granted by system; protects custom receivers | Limits receiver export; adds app security boundary |

## 3. Information Flow Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                        User Device                              │
│                                                                 │
│  ┌─────────────┐  RECORD_AUDIO  ┌────────────────────────┐      │
│  │ Microphone  │ ────────────→ │ AudioRecord (16 kHz)   │      │
│  └─────────────┘                └─────────────┬──────────┘      │
│                                              │                  │
│                                              │ CHUNKS           │
│                                              ▼                  │
│                           ┌─────────────────────┐              │
│                           │ Vosk Recognizer       │              │
│                           │ (offline model)      │              │
│                           └───────┬───────────────┘              │
│                                   │ detected text       │
│                                   ▼                     │
│                            ┌─────────────────┐              │
│                            │ Phrase Matcher  │              │
│                            │ (fuzzy token)   │              │
│                            └───────┬───────────┘              │
│                                  │ matched?          │
│                                  ▼                 │
│                            ┌─────────────────┐              │
│                            │ Unlock/Grant      │              │
│                            │ Decision        │              │
│                            └───────┬───────────┘              │
│                                  │ yes / no          │
│                                  ▼                 │
│                            ┌─────────────────┐              │
│                            │ System Overlay  │ <SYSTEM_ALERT   │
│                            │ (Finder)        │ WINDOW>         │
│                            └───────┬───────────┘              │
│                                  │                  │
│                                  ▼                  │
│                       ┌─────────────────┐              │
│                       │ Clap/Whistle DSP │ <AudioRecord>   │
│                       │ (energy/spectral)│                │
│                       └───────┬───────────┘              │
│                             │ detection event          │
│                             ▼                          │
│                      ┌─────────────────┐              │
│                      │ Finder Alert UI │ <Intent +       │
│                      │ (full-screen)   │ PendingIntent) │
│                      └───────┬───────────┘              │
│                            │                  │
│                            ▼                  │
│                     ┌─────────────────┐              │
│                     │ Vibration + LED │ <Vibrator>     │
│                     │ Flashlight      │ <CameraTorch>  │
│                     └───────┬───────────┘              │
│                           │                  │
│                           ▼                  │
│                  ┌─────────────────┐              │
│                  │ Notification    │ <NotificationM│
│                  │ (Foreground      │ anager)        │
│                  │ Service)        │                │
│                  └───────┬───────────┘              │
│                        │                  │
│                        ▼                  │
│               ┌─────────────────┐              │
│               │ SharedPreferences │ <files dir>   │
│               │ (20+ keys)       │                │
│               └───────┬───────────┘              │
│                       │                  │
│                       ▼                  │
│                ┌─────────────────┐              │
│                │ Entitlement API │ <HTTP GET/POST>│
│                │ (REST endpoint) │                │
│                └───────┬───────────┘              │
│                      │                  │
│                      ▼                  │
│               ┌─────────────────┐              │
│               │ Firebase Analytics│              │
│               │ (event pipeline) │              │
│               └─────────────────┘              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## 4. Privacy Risks Identified

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| **Continuous microphone capture** | High (service runs in foreground) | High (audio content sensitive) | 1. Only capture when service explicitly running<br>2. Transparent foreground notification<br>3. Provide "disable voice features" opt-out<br>4. Explain purpose in onboarding |
| **Overlay on lock screen** | Medium | Medium/Screen privacy | 1. Limit overlay to finder-alert use case<br>2. Clear visual indication (app icon, "Phone finding" text)<br>3. Allow user to dismiss immediately |
| **Phrase storage in SharedPreferences** | Low-Medium | High (biometric-equivalent) | 1. Use AndroidKeyStore AES-256-GCM (already done)<br>2. Offer "export/delete phrases" in settings<br>3. Never transmit phrases off-device |
| **Entitlement tokens stored locally** | Medium | Very High (auth bypass) | 1. Encrypt with key derivation (PBKDF2 120000 iter)<br>2. Short TTL; refresh frequently<br>3. Clear on app uninstall (no observed cleanup)<br>4. Rotate on each successful refresh |
| **Firebase event pipeline** | High (auto-enabled) | Medium (aggregated usage data) | 1. Honor user opt-out for analytics<br>2. Minimize PII in event payloads<br>3. Provide analytics opt-out toggle |
| **AD_ID usage** | Medium | Medium (ad profiling) | 1. Provide opt-out for attribution<br>2. Honor AD_ID reset<br>3. Do not tie AD_ID to voice patterns |
| **Boot receiver auto-start** | Medium | Low-Medium (privacy from unexpected start) | 1. Explain purpose in settings<br>2. Provide "disable auto-start" toggle<br>3. Show notification when service starts after reboot |
| **Custom permission export limitation** | Low | Low | Already present; no additional user action needed |

## 5. Security Hardening Recommendations

### 5.1 Authentication & Authorization

1. **Phrase encryption**: Already using AndroidKeyStore AES-256-GCM — maintain this; rotate key on user reset
2. **Failed attempt lockout**: Observe current 5-attempt → 30s*2^attempt pattern; consider exponential cap (e.g., max 5 minutes lockout)
3. **Token rotation**: Refresh access_token on each use; invalidate old tokens; observe 401 handling in EntitlementRefreshWorker
4. **Session binding**: Bind entitlement state to installation identifier; invalidate on package reinstall
5. **Emergency access**: Ensure standard OS emergency call functionality not blocked; test dialer intent interception

### 5.2 Data Protection

1. **Phrase deletion**: Provide explicit UI to delete enrolled phrases; ensure `.complete` model marker not left orphaned
2. **Secure shared preferences**: Use `MODE_PRIVATE`; never world-readable; observe RingBook uses 0 (default private)
3. **Model file permissions**: Ensure Vosk model file not readable by other apps; `context.filesDir` is app-private by default
4. **Clear on uninstall**: Add `Android android:installLocation="preferExternal"` considerations; ensure no sticky services

### 5.3 Network Security

1. **TLS everywhere**: All HTTP entitlement API calls must use HTTPS; observe `api_base_url` from prefs — validate scheme
2. **Certificate pinning**: Consider for entitlement API if hosted externally; prevent MITM
3. **Firebase messaging**: Ensure no sensitive data in notification payloads; opaque identifiers only
4. **Cleartext traffic**: `android:usesCleartextTraffic="true"` in manifest — restrict to debug only; use HTTPS for all traffic

### 5.4 Permission Minimization

1. **Remove unused permissions**: `USE_BIOMETRIC`, `USE_FINGERPRINT` declared but no biometric UI — remove from manifest
2. **Camera only when needed**: Flashlight alert optional; gate behind settings toggle; request at moment of use not manifest
3. **SYSTEM_ALERT_WINDOW rationale**: If phone-finder is core, keep but provide clear "why this permission" educational UI
4. **Add runtime rationale**: Show system permission screen with "RingBook needs this to find your phone when lost" style text

### 5.4 Testing Recommendations

1. **Permission revocation test**: Revoke RECORD_AUDIO → app should gracefully disable voice detection; fallback to PIN only; not crash
2. **Overlay permission test**: Revoke SYSTEM_ALERT_WINDOW → finder alert should not launch; show sensible "enable overlay" intent
3. **Network off test**: Disable/WiFi off → offline speech recognition (Vosk) should still work if model downloaded; otherwise fallback to "no speech available"
4. **Boot test**: After simulated reboot → service recovers state; `needs_rearm` flag behavior observed
5. **OEM battery optimization test**: On Samsung/Xiaomi/Pixel → verify foreground service persists; notification shown; wake lock retained or appropriately handled if killed

## 6. Compliance Summary

| Regulation | Status | Notes |
|---|---|---|
| **GDPR (EU)** | Partially compliant | Voice audio not persisted; but entitlement tokens + phrases stored locally; user rights: access/delete possible via UI; no explicit DPO indicated |
| **CCPA (California)** | Partially compliant | Similar to GDPR; "sale" of AD_ID possible but not clearly for ad targeting; provide opt-out |
| **Children's Online Privacy Protection** | Not applicable | No targeting of children; age gate not observed |
| **Android Safety Net** | Compliant | Uses standard Android APIs; no native code bypass; Play Protect compatible |
| **Device & Data Integrity** | Mostly compliant | Custom REST entitlement API — ensure backend integrity; no observed tampering of APK internals |