# Architecture

Jeax AI is a single Android application composed of four layers. Each layer has one job, and the boundaries between them are deliberate.

```
┌──────────────────────────────────────────────────────────────┐
│  React 19 UI            src/                                 │
│  Vite + Tailwind, no server rendering                        │
└───────────────────────────┬──────────────────────────────────┘
                            │  Capacitor bridge (JSON)
┌───────────────────────────▼──────────────────────────────────┐
│  JeaxVoicePlugin.java   android/.../yourownai/               │
│  ~40 @PluginMethod endpoints                                 │
└───────┬───────────────┬───────────────┬──────────────────────┘
        │               │               │
┌───────▼──────┐ ┌──────▼───────┐ ┌─────▼────────────────────┐
│ Speech       │ │ sherpa-onnx  │ │ Android intents,         │
│ Recognizer   │ │ Piper TTS    │ │ permissions, location,   │
│ (system)     │ │ (offline)    │ │ notification listener    │
└──────────────┘ └──────────────┘ └──────────────────────────┘
                            │
┌───────────────────────────▼──────────────────────────────────┐
│  Gemini API             user-supplied key, device-local      │
└──────────────────────────────────────────────────────────────┘
```

## UI layer — `src/`

- **`App.jsx`** owns application state: sessions, settings, language, modal visibility, and the startup effects that resolve the user's city and re-check permissions.
- **`components/`** holds screens and overlays. Every modal returns `null` when closed, so a closed overlay never intercepts touches.
- **`services/`** holds side-effectful logic and is JSX-free:
  - `gemini.js` — request building, model ordering, quota fallback.
  - `voice.js` — thin wrapper over the native plugin, with web stubs so `npm run dev` works in a browser.
  - `localTts.js` — on-device speech, chunking, cancellation.
  - `location.js` — saved city, coordinates, reverse geocoding.
  - `liveData.js` — weather and other live answers.
  - `i18n.js` — every user-facing string, `tr` and `en`.
- **State** lives in `localStorage`. There is no global store and no server session.

## Bridge layer — `JeaxVoicePlugin.java`

A single Capacitor plugin is the only native surface. It is annotated with the permission aliases it may request:

```java
@Permission(alias = "microphone", strings = { RECORD_AUDIO })
@Permission(alias = "camera",     strings = { CAMERA })
@Permission(alias = "phone",      strings = { CALL_PHONE })
@Permission(alias = "contacts",   strings = { READ_CONTACTS })
@Permission(alias = "notifications", strings = { POST_NOTIFICATIONS })
@Permission(alias = "location",   strings = { ACCESS_FINE_LOCATION, ACCESS_COARSE_LOCATION })
```

Rules for this layer:

1. Every method returns a `JSObject` with an explicit success flag; never throw across the bridge.
2. Long work runs on a background thread and resolves the call when the first useful result exists.
3. `checkPermissions` must report the full set, not a subset — a partial answer silently disables the onboarding screen.
4. New methods need a matching stub in `src/services/voice.js` so the web build keeps working.

## Native services

- **`WakeWordService`** — foreground service running the wake-word model. All access to the recogniser is synchronised; unsynchronised start/stop caused a native crash in earlier versions.
- **`WhatsAppNotificationService`** — a `NotificationListenerService` with two mutually exclusive modes stored in `SharedPreferences` (`jeax_whatsapp_read`):
  - `enabled` — read the message aloud through the local voice.
  - `sound_enabled` — play a short notification sound only, with a two-minute cooldown.
  - Setting one clears the other, so the two can never run together.

## Voice pipeline

```
text ──► splitForSpeech() ──► OfflineTts.generate(chunk) ──► float[] ──► PCM16 ──► AudioTrack
```

- The model is warmed at startup (`warmUpLocalTts`) together with an `AudioTrack`, which is kept and reused by `takeWarmTrack(rate)`.
- The first chunk is deliberately short so audio starts before the rest is generated.
- "First audio" is logged at the first successful `track.write`, not after the whole chunk is written — the earlier measurement was misleading.
- Cancellation sets a flag checked between writes and between chunks.

Measured on a Samsung SM-A176B: first audio **~0.5 s**, generation ~0.5 s for a 40-character chunk.

## Data flow for a chat turn

1. The user submits text or a recognised utterance.
2. `gemini.js` builds the request with persona, memory, and recent history.
3. The model list is ordered by remaining daily quota; on a quota error the next model is tried.
4. The reply is rendered and, if voice is enabled, passed to the local TTS pipeline.
5. The turn is appended to the session in `localStorage`.

## Build and release

- `npm run build` produces `dist/`, which `npx cap sync android` copies into `android/app/src/main/assets/public/`.
- Release builds are minified by R8. The `com.k2fsa.sherpa.onnx` keep rules are mandatory: without them the JNI field names are renamed and `OfflineTts.newFromFile` aborts the process.
- Signing material lives outside version control (`keystore.properties`, `*.jks`).
- `allowBackup` is `false`, so a reinstall starts from a clean state and the API key must be re-entered.

## Deliberate non-goals

- No backend, no account system, no telemetry.
- No cloud text-to-speech; audio never leaves the device.
- No capability removal to simplify a change — permissions map to features the user asked for.
