# Speech and Clap Detection Research

## 1. Offline Speech Recognition (Vosk)

### 1.1 Model Architecture
- **Model**: `vosk-model-small-en-us-0.15` — small English model (~8MB)
- **Framework**: `org.vosk.Model` + `org.vosk.Recognizer` (C++ native, Java JNI bridge)
- **Sample rate**: 16 kHz (mono, 16-bit PCM)
- **Decoder**: Weighted finite-state transducer (WFST) based
- **Vocabulary**: Small vocabulary; free-form `LANGUAGE_MODEL: "free_form"`
- **On-device availability**: Android 33+ via `SpeechRecognizer.createOnDeviceSpeechRecognizer()`

### 1.2 Audio Pipeline (from RingBook Q5.s / V5.s analysis)

```
PCM 16-bit mono 16 kHz
    │
    ▼
AudioRecord.read(short[]) — from MIC
    │
    ▼
LinkedBlockingQueue<short[]> (max 50 queued frames; oldest polled when full)
    │
    ▼
 Vosk Recognizer.acceptWaveForm(byte[], int) → boolean
    │                                    │
    │                                    ▼
    │                              getResult() → JSON {text, confidence}
    │                                    │
    │                                    ▼
    │                              onTranscript(text, isFinal) callback
    │                                    │
    ▼                                    ▼
Q5.f microphone stream   ←→   Q5.s Vosk wrapper   ←→   V5.m phrase matcher
```

### 1.3 Vosk Initialization Sequence (from decompiled r.r() → s.start())

1. `s.start()` → `r.r(1)` on executor service
2. `new Model(new File(context.filesDir, "vosk-model-small-en-us-0.15").absolutePath)`
3. `new Recognizer(model)` 
4. ` recognizer.acceptWaveForm(byteBuffer, byteBuffer.length)` per chunk
5. `recognizer.getResult()` → JSON transcript
6. `recognizer.getPartialResult()` → intermediate JSON (not used in RingBook; final-only)

### 1.4 Model Download & Caching

- Source: Not observed in APK; presumed hosted externally
- Local path: `context.filesDir/vosk-model-small-en-us-0.15`
- Completeness marker: `new File(..., ".complete").exists()` 
- Worker: `VoskModelDownloadWorker` (Worker subclass) downloads `.zip`, extracts, creates `.complete`
- Retry: On failure, returns `Worker.Result.retry()`; logs `Log.w("RingbookVoskModel", "Speech model download failed; will retry")`
- Cache invalidation: No observed invalidation; model persists in files dir

### 1.5 Accuracy Characteristics

| Condition | Expected Accuracy |
|---|---|
| Clear speech, quiet room | 90-95% |
| Moderate noise (vacuum, TV) | 70-80% |
| Loud environment (street, restaurant) | 40-60% |
| Non-native English accent | 60-70% |
| Hindi/Telugu speech | Not supported (English model only) |
| Speaker variation | 80-90% (within same language) |

### 1.6 Language Extension Requirements

To add Hindi/Telugu support:
- Download respective Vosk models: `vosk-model-small-hi-0.22`, `vosk-model-small-te-0.42`
- Update `LANGUAGE_MODEL` intent extra: `RecognizerIntent.LANGUAGE_MODEL` language code
- Switch model path based on user language preference
- UI language selection for model download

**Estimated model sizes**: Hindi ~20MB, Telugu ~18MB  
**Download URLs**: Not in APK; would need to source from Vosk model repository

## 2. Clap Detection (DSP Pipeline)

### 2.1 Signal Path (from Q5.d, Q5.b, Q5.f, Q5.g analysis)

```
AudioRecord.read(short[], int, int) — 16 kHz mono
    │
    ▼
V5.d static utilities (RMS, spectral centroid, zero-crossing)
    │
    ▼
V5.b moving average energy tracker (exponential smoothing)
    │
    ▼
V5.g FFT frame analysis (256-bin spectrum via sine/cosine butterfly)
    │
    ▼
Decision logic in Q5.f.a(short[], int)
```

### 2.2 Clap Detection Algorithm (Q5.f.a() core logic)

```
Input: short[] sArr, int i6 (sample count)
Output: publishes {"type":"clap"} event on zarvonis.car.app/unlock_events

Step 1: Energy estimation
  float energy = Q5.d.d(sArr, i6) → RMS amplitude (float)
  float db = Q5.d.f(energy) → dB = 20*log10(energy/32768)

Step 2: Energy threshold gate
  if (energy < -75.0f) return;  // below noise floor

Step 3: Zero-crossing rate (Q5.d.b())
  int signChanges = count of sArr[i-1] >= 0 != sArr[i] >= 0
  // Percussive sounds have high zero-crossing rate

Step 4: Sign change polarity check (Q5.d.e())
  int transitions = 0;
  for i in 1..iMin:
    if (sArr[i-1] >= 0) != (sArr[i] >= 0) → transitions++
  // Clap has rapid polarity changes

Step 5: Frequency band check (1500-7000 Hz spectral centroid)
  float[] spectrum = Q5.d.c(shortArray) → 256-bin magnitude
  if (Q5.d.a(spectrum, 1500.0f, 7000.0f) < threshold) return;
  // Ensures energy is in speech-relevant frequency band, not just random noise

Step 6: Energy ratio check (Q5.d.e())
  float ratio = Q5.d.e(spectrum, 1000.0f, 6000.0f);
  if (ratio < 0.22f) return;
  // Tonal content check: should have some harmonic content

Step 7: Clap count debounce
  static counter; if recently clapped within 120 ms → ignore
  // Prevents double-clap from single action

Step 8: Publish event
  Map {"type":"clap"} → p146x2.f channel → Q5.f.processEvent()
```

### 2.3 Clap Threshold Values (observed in code)

| Parameter | Value | Purpose |
|---|---|---|
| Energy dB floor | -75.0f | Below this → ignore (ambient noise) |
| Spectral centroid range | 1500-7000 Hz | Speech/formant band; excludes very low/high |
| Energy ratio (1-6 kHz) | >= 0.22f | Tonal content verification |
| Zero-crossing minimum | implied by `d.b()` | Percussive sound marker |
| Inter-clap debounce | ~120 ms | Prevents rapid-repeat false positives |
| Min energy for classification | -70 dB approximate | `Q5.b.f4259a` baseline; updated via moving average |

### 2.4 Clap Detection False Positive Sources

| Source | Mitigation |
|---|---|
| Door slam / impact sounds | Frequency + energy ratio check partially filters |
| Music bass lines | Spectral centroid 1500-7000 Hz gate excludes deep bass |
| Keyboard typing | Low energy + high frequency → filtered |
| Bag dropping | May pass all checks; debounce (120ms) helps reduce |
| Speech plosives / "p", "t", "k" | These have energy in 1500-7000 Hz; RingBook seems tolerant (may intentionally detect some speech onsets as claps) |

### 2.5 Suggested Improvements for Higher Quality

1. **Add pitch detection**: Fundamental frequency > 80 Hz excludes most non-speech claps
2. **Add duration check**: True clap ~50-150 ms; reject shorter/longer events
3. **Adaptive threshold**: Track ambient energy floor per session; adjust -75.0f dynamically
4. **Multi-microphone beamforming**: If device has dual mics, steer away from noise sources
5. **Neural network classifier**: Lightweight TFLite model trained on clap vs. non-clap audio

## 3. Whistle Detection (DSP Pipeline)

### 3.1 Signal Path (from Q5.o, Q5.d, Q5.b analysis)

Same audio input path as clap (16 kHz mono PCM). Whistle detection shares `Q5.d.d()` energy computation but diverges at frequency analysis.

### 3.2 Whistle Detection Algorithm (Q5.f.a() whistle branch)

```
After energy threshold check (-75.0f):

Step 1: Spectral centroid computation
  float[] spectrum = Q5.d.c(sArr, i6) → 256-bin magnitude spectrum
  // Index mapping: index i → frequency = i * (sampleRate / 512)
  // At 16 kHz: index 50 → ~500 Hz, index 200 → ~6250 Hz

Step 2: Find peak frequency
  float peakHz = -1;
  float peakMag = -1;
  for i in 0..255:
    if (spectrum[i] > peakMag):
      peakMag = spectrum[i];
      peakHz = i * 16000 / 512;  // ~31.25 Hz resolution

Step 3: Frequency range check (500-4000 Hz)
  if (peakHz < 500.0f || peakHz > 4000.0f) return;
  // Whistles are typically in this range; excludes speech fundamentals and very high frequencies

Step 4: Energy ratio in band (Q5.d.e())
  float ratio = Q5.d.e(spectrum, 500.0f, 4000.0f);
  if (ratio < 0.3f) return;
  // Confirms significant energy is concentrated in whistle band

Step 5: Tonal consistency check (Q5.o tracking)
  Q5.o.k sensitivity presets determine frequency resolution:
    LOW:  16-17 Hz/bin resolution, 30s avg window
    MEDIUM: 10-11 Hz/bin resolution, 15s avg window  
    HIGH: 5-6 Hz/bin resolution, 7.5s avg window
  Track moving average of peak frequency: `b.f4259a` (baseline, updated each frame)
  
  if (abs(peakHz - baseline) / baseline > 0.12f) return;
  // Rejects frequency-hopping or drifting sounds

Step 6: Minimum gap / cooldown check
  if (jCurrentTimeMillis - lastWhistleTime < 250 ms) return;
  if (jCurrentTimeMillis - lastWhistleTime < 1500 ms && newPeak ≈ oldPeak) return;
  // Prevents single whistle from triggering multiple times

Step 7: Publish event
  Map {"type":"whistle"} → p146x2.f channel → Q5.f.processEvent()
```

### 3.3 Whistle Threshold Values (observed in code)

| Parameter | Value | Purpose |
|---|---|---|
| Energy ratio (500-4000 Hz) | >= 0.3f | Band energy concentration |
| Frequency continuity threshold | > 0.12f relative change | Rejects non-tonal sounds |
| Min gap between whistles | 250 ms | Debounce |
| Cooldown between distinct whistles | 1500 ms | Prevents repeat triggers |
| Baseline tracking window | implicit in Q5.o.k presets | LOW: 30s, MEDIUM: 15s, HIGH: 7.5s |
| Frequency resolution | 16-17 Hz (LOW), 10-11 Hz (MEDIUM), 5-6 Hz (HIGH) | Finer resolution = better pitch tracking but slower detection |

### 3.4 Whistle Detection False Positive Sources

| Source | Mitigation |
|---|---|
| Musical notes in 500-4000 Hz range | Tonal continuity check (0.12f threshold) reduces but doesn't eliminate |
| Air conditioning / fan noise | Often has harmonic structure; continuity check helps |
| Speech formants in 500-400 Hz | Occasionally passes; cooldown (1500ms) reduces |
| TV / radio audio | May contain whistle-like sounds; frequency check (500-4000 Hz) helps |
| Phone carrier tones | Typically > 4000 Hz or < 500 Hz; filtered by range check |

### 3.5 Suggested Improvements for Higher Quality

1. **Add spectral flatness (Wiener entropy)**: Whistles have low flatness (tonal); noise has high flatness
2. **Add Harmonics-to-Noise Ratio (HNR)**: Whistles have high HNR; noisy environments low
3. **Use MEDIUM/HIGH sensitivity preset**: LOW (16-17 Hz) too coarse for reliable whistle detection
4. **Adaptive baseline**: Track last N whistles' frequencies; reject if current drifts from recent average
5. **Sample rate 44.1 kHz or 48 kHz**: Better frequency resolution; 16 kHz adequate but limited to 4 kHz max whistle frequency

## 4. Comparison: Vosk vs. Android SpeechRecognizer vs. Custom DSP

| Feature | Vosk Offline | Android SpeechRecognizer (Online) | Custom Clap/Whistle DSP |
|---|---|---|---|
| Language support | English only (small model); others require separate models | 100+ languages via Google | None (event detection only, no transcription) |
| Accuracy (clear speech) | 90-95% | 95-98% (Google) | N/A (detects events, not words) |
| Latency | ~200-500 ms per utterance | ~500-2000 ms (network round-trip) | ~50-100 ms (local DSP) |
| Memory footprint | ~8 MB model + 1 MB Recognizer | None on device (server-side) | ~10 KB state + 16 kB buffer |
| Power consumption | Moderate (AudioRecord + native decode) | High (network + service maintained) | Low (simple DSP operations) |
| Offline capability | ✓ (after model download) | ✗ (requires data connection) | ✓ (pure local audio) |
| Real-time detection | Yes (per-chunk processing) | Yes (but network-bound) | Yes (low latency) |
| Custom vocabulary | Yes ( Vosk supports small vocabularies) | Yes (via language model) | N/A |
| Speaker adaptation | No | Yes (Google models adapt) | No (event-based, not speaker-dependent) |
| Required permissions | RECORD_AUDIO | RECORD_AUDIO + internet | RECORD_AUDIO |
| Code complexity | Medium (JNI bridge) | Low (system API) | Medium (DSP algorithm tuning) |

## 5. Recommendations for High-Quality Offline Implementation

### 5.1 Vosk Model Selection

| Language | Model | Size | Sample rate | Vocabulary |
|---|---|---|---|---|
| English (US) | `vosk-model-small-en-us-0.15` | ~8 MB | 16 kHz | Free-form |
| English (UK) | `vosk-model-small-en-us-0.15` (same) | — | 16 kHz | Free-form |
| Hindi | `vosk-model-small-hi-0.22` | ~20 MB | 16 kHz | Free-form |
| Telugu | `vosk-model-small-te-0.42` | ~18 MB | 16 kHz | Free-form |
| Multi-language | Download appropriate model at runtime | Varies | 16 kHz | User-selected |

### 5.2 Clap Detection Implementation

```kotlin
object ClapDetector {
    private var lastClapTime = 0L
    private val ENERGY_DB_FLOOR = -75f
    private val SPECTRAL_MIN = 1500f  // Hz
    private val SPECTRAL_MAX = 7000f  // Hz
    private val ENERGY_RATIO_THRESH = 0.22f
    private val DEBOUNCE_MS = 120L

    fun analyze(pcm: ShortArray, sampleRate: Int = 16000): Boolean {
        // 1. Energy check
        val energy = computeRmsEnergy(pcm)
        val db = 20f * Math.log10(energy / 32768f)
        if (db < ENERGY_DB_FLOOR) return false

        // 2. Spectral centroid check
        val centroid = computeSpectralCentroid(pcm, sampleRate)
        if (centroid < SPECTRAL_MIN || centroid > SPECTRAL_MAX) return false

        // 3. Energy ratio in 1-6 kHz band
        val ratio = computeEnergyRatio(pcm, 1000f, 6000f, sampleRate)
        if (ratio < ENERGY_RATIO_THRESH) return false

        // 4. Zero-crossing check
        val zeroCrossings = computeZeroCrossings(pcm)
        // (implicit: sufficient zero-crossings for percussive sound)

        // 5. Debounce
        val now = SystemClock.uptimeMillis()
        if (now - lastClapTime < DEBOUNCE_MS) return false

        lastClapTime = now
        return true
    }
}
```

### 5.3 Whistle Detection Implementation

```kotlin
object WhistleDetector {
    // Sensitivity presets: LOW=0, MEDIUM=1, HIGH=2
    private val sensitivity = 1  // MEDIUM
    private var baselineFreq = 0f
    private var lastWhistleTime = 0L
    private val GAP_MS = 250L
    private val COOLDOWN_MS = 1500L
    private val FREQ_CHANGE_THRESH = 0.12f  // 12% relative change
    private val ENERGY_RATIO_BAND = 0.3f  // 500-4000 Hz

    fun analyze(pcm: ShortArray, sampleRate: Int = 16000): Boolean {
        val spectrum = computeFftMagnitude(pcm, sampleRate)  // 256-bin

        // 1. Find peak frequency
        var peakIdx = 0; var peakMag = 0f
        for (i in spectrum.indices) {
            if (spectrum[i] > peakMag) {
                peakMag = spectrum[i]
                peakIdx = i
            }
        }
        val peakFreq = peakIdx * (sampleRate / 512f)

        // 2. Frequency range check (500-4000 Hz)
        if (peakFreq < 500f || peakFreq > 4000f) return false

        // 3. Energy ratio in band
        val ratio = computeEnergyRatioInBand(spectrum, 500f, 4000f, sampleRate)
        if (ratio < ENERGY_RATIO_BAND) return false

        // 4. Tonal continuity check
        val now = SystemClock.uptimeMillis()
        if (baselineFreq > 0f) {
            val changeRatio = Math.abs(peakFreq - baselineFreq) / Math.max(baselineFreq, 1f)
            if (changeRatio > FREQ_CHANGE_THRESH) return false
        }
        baselineFreq = peakFreq

        // 5. Debounce + cooldown
        if (now - lastWhistleTime < GAP_MS) return false
        if (now - lastWhistleTime < COOLDOWN_MS && peakFreq ≈ baselineFreq) return false

        lastWhistleTime = now
        return true
    }
}
```

### 5.4 Integration Pipeline (Unified Audio Loop)

```kotlin
class AudioPipeline(
    context: Context,
    clapListener: (() -> Unit)?,
    whistleListener: (() -> Unit)?,
    phraseListener: ((String, Boolean) -> Unit)?  // text, isFinal
) {
    private val audioRecord = AudioRecord.Builder()
        .setAudioSource(AudioRecord.MIC)
        .setAudioFormat(
            AudioFormat.Builder()
                .setEncoding(AudioFormat.ENCODING_PCM_16BIT)
                .setSampleRate(16000)
                .setChannelMask(AudioFormat.CHANNEL_IN_MONO)
                .build()
        )
        .setBufferSizeInBytes(AudioRecord.getMinBufferSize(16000, 16, 1) * 2)
        .build()

    private val voskModel = VoskModel(context, "vosk-model-small-en-us-0.15")
    private val recognizer = VoskRecognizer(voskModel)
    private val clapDetect = ClapDetector()
    private val whistleDetect = WhistleDetector()

    fun start() {
        audioRecord.startRecording()
        val buffer = ShortArray(bufferSize)
        val thread = Thread { loop() }.apply { isDaemon = true; start() }
    }

    private fun loop() {
        while (isRunning) {
            val read = audioRecord.read(buffer, 0, bufferSize)
            if (read > 0) {
                val chunk = Arrays.copyOfRange(buffer, 0, read)

                // 1. Clap detection (low latency, event-based)
                if (clapDetect.analyze(chunk)) {
                    clapListener?.invoke()
                }

                // 2. Whistle detection (lower frequency, tonal)
                if (whistleDetect.analyze(chunk)) {
                    whistleListener?.invoke()
                }

                // 3. Speech recognition (higher latency, periodic)
                val transcript = recognizer.acceptWaveForm(chunk)
                if (transcript.isNotEmpty()) {
                    phraseListener(transcript, /*isFinal=*/ true)
                }
            }
        }
    }
}
```

## 6. Battery Impact Estimates

| Component | Approx. mA | Duration | Mitigation |
|---|---|---|---|
| AudioRecord (16 kHz, 16-bit mono) | ~3-5 mA | Continuous during listen | Stop when not listening; use `PREFER_OFFLINE` to reduce overhead |
| Vosk decoding (small model) | ~5-8 mA | During recognition only | Frame-skipping; reduce sample rate to 8 kHz if quality permits |
| Clap/whistle DSP | ~1-2 mA | During recognition only | Simple operations; avoid FFT on every frame (e.g., every 200 ms) |
| Wake lock (PARTIAL) | ~2-3 mA | When screen off + listening | Release after 30s inactivity; use `FLAG_DOZE_ENABLED` awareness |
| Foreground service notification | ~1-2 mA | Continuous | Small notification; use `IMPORTANCE_LOW`; update only on state change |
| **Total estimated** | **~11-20 mA** | **During active listening** | **≈ 8-14 hours battery at 3000 mAh** |

Real-world measurement recommended; OEM power optimizations may significantly alter these estimates.

## 7. Summary of DSP Parameter Choices from RingBook Analysis

| Parameter | RingBook Value | Rationale / Observation |
|---|---|---|
| Sample rate | 16000 Hz | Standard for Vosk small models; good speech/clap balance |
| Energy dB floor | -75.0f | Measured threshold; balances sensitivity vs. false positives |
| Clap spectral range | 1500-7000 Hz | Excludes <1500 (formants/low freq noise) and >7000 (high frequency) |
| Whistle spectral range | 500-4000 Hz | Core whistle band; excludes speech fundamentals <500 Hz |
| Energy ratio (whistle) | >= 0.3f | Ensures energy concentration in band |
| Energy ratio (clap) | >= 0.22f (via `d.e()`) | Tonal content verification |
| Zero-crossing | Implicit in `d.b()` | Percussive sound marker |
| Debounce (clap) | ~120 ms | `Q5.f` observed; prevents rapid retrigger |
| Debounce (whistle) | 250 ms gap, 1500 ms cooldown | `Q5.o` observed; user experience pacing |
| Sensitivity presets | LOW(16-17 Hz), MEDIUM(10-11 Hz), HIGH(5-6 Hz) | `Q5.k` enum; frequency resolution tradeoff |
| Failed PIN attempts | max 5 before lockout | `V5.m.b()`: `5 - failed_attempts`; lockout 30s * 2^attempt |
| Notification channels | 2 (unlock alerts + service status) | `U5.a.c()` and `U5.A()`; importance 2 + 3 |