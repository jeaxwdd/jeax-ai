<div align="center">
  <img src="banner.svg" alt="Jeax AI — your AI, your device, your rules" width="100%" /> 

  > [!WARNING]
> **IMPORTANT INSTALLATION NOTICE:** To install this application, you must disable **Google Play Protect** in your phone's settings. Because our app includes a **WhatsApp Message Reader** feature, Google Play Protect falsely flags it as harmful software.


  <h3>Your AI. Your device. Your rules.</h3>

  <p><strong>A mobile-first AI assistant that chats, speaks, and actually operates your Android phone.</strong><br/>
  Bring your own Gemini API key. Everything else runs on the device.</p>

  <p>
    <a href="README.md"><img alt="English" src="https://img.shields.io/badge/English-0f172a?style=for-the-badge"></a>
    <a href="README.tr.md"><img alt="Türkçe" src="https://img.shields.io/badge/T%C3%BCrk%C3%A7e-0f172a?style=for-the-badge"></a>
    <a href="README.es.md"><img alt="Español" src="https://img.shields.io/badge/Espa%C3%B1ol-0f172a?style=for-the-badge"></a>
    <a href="README.zh.md"><img alt="中文" src="https://img.shields.io/badge/%E4%B8%AD%E6%96%87-0f172a?style=for-the-badge"></a>
    <a href="README.hi.md"><img alt="हिन्दी" src="https://img.shields.io/badge/%E0%A4%B9%E0%A4%BF%E0%A4%A8%E0%A5%8D%E0%A4%A6%E0%A5%80-0f172a?style=for-the-badge"></a>
    <a href="README.ar.md"><img alt="العربية" src="https://img.shields.io/badge/%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-0f172a?style=for-the-badge"></a>
    <a href="README.pt.md"><img alt="Português" src="https://img.shields.io/badge/Portugu%C3%AAs-0f172a?style=for-the-badge"></a>
    <a href="README.ru.md"><img alt="Русский" src="https://img.shields.io/badge/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-0f172a?style=for-the-badge"></a>
    <a href="README.fr.md"><img alt="Français" src="https://img.shields.io/badge/Fran%C3%A7ais-0f172a?style=for-the-badge"></a>
    <a href="README.de.md"><img alt="Deutsch" src="https://img.shields.io/badge/Deutsch-0f172a?style=for-the-badge"></a>
  </p>

  <p>
    <img alt="React" src="https://img.shields.io/badge/React-19-149eca?logo=react&logoColor=white" />
    <img alt="Vite" src="https://img.shields.io/badge/Vite-8-646cff?logo=vite&logoColor=white" />
    <img alt="Capacitor" src="https://img.shields.io/badge/Capacitor-8-119eff?logo=capacitor&logoColor=white" />
    <img alt="Android" src="https://img.shields.io/badge/Android-API%2024%2B-3ddc84?logo=android&logoColor=white" />
    <img alt="License" src="https://img.shields.io/badge/license-MIT-22c55e" />
  </p>
</div>

<p align="center">
  <img src="demo.gif" alt="Jeax AI running on an Android phone: chat home, voice assistant, capabilities and permissions" width="330" />
</p>

<p align="center"><em>Recorded on a real Android device. Interface shown in English; Turkish is fully supported.</em></p>

---

## What is Jeax AI?

Jeax AI is a **React + Capacitor Android application** that turns a phone into a hands-free assistant. It is not a thin chat wrapper: a native Java layer gives the assistant real device abilities, and a fully offline text-to-speech engine reads answers aloud without sending audio anywhere.

You supply your own **Google Gemini API key**. The app stores it locally, picks the model with the best remaining daily quota, and falls back automatically when a quota runs out.

> Independent project. Google Gemini and Android are referenced only to describe integrations. Not affiliated with or endorsed by Google.

## Highlights

| | Feature | What it does |
|---|---|---|
| 💬 | **Gemini chat with model fallback** | Prioritises the model with the highest daily quota, switches automatically on exhaustion, resets to the top model each day. |
| 🗣️ | **On-device voice** | sherpa-onnx + Piper reads replies offline in Turkish and English. First audio in **~0.5 s** thanks to a pre-warmed model and audio track. |
| 🎙️ | **Voice conversation** | Live transcript, partial-result guard against truncated commands, hands-free follow-up. |
| ⚡ | **22 Android actions** | Open apps, call a contact, compose WhatsApp, set alarms, torch, volume, media, camera, QR/barcode, face analysis, navigation, weather. |
| 📖 | **WhatsApp read-aloud** | Reads incoming WhatsApp messages with the local voice. |
| 🔔 | **WhatsApp notification sound** | Announces only that a notification arrived — never the content. Two-minute cooldown prevents spam. |
| 🔒 | **Mutually exclusive WhatsApp modes** | Read-aloud and notification sound can never run at the same time; the UI locks the other switch. |
| 🌤️ | **Live weather** | Open-Meteo data resolved from your city, with device location and reverse geocoding. |
| 🖼️ | **Image understanding** | Attach a photo and ask about it (vision input, not generation). |
| 🧠 | **Personalisation** | Editable persona, saved memory, Turkish/English interface. |
| 🛡️ | **Local-first privacy** | API key and history stay on the device. No backend, no analytics, no account. |

## Screenshots

<p align="center">
  <img src="home-en.png" alt="Jeax AI home screen" width="24%" />
  <img src="voice-listening-en.png" alt="Jeax AI voice assistant listening" width="24%" />
  <img src="capabilities-en.png" alt="Jeax AI capabilities screen" width="24%" />
  <img src="permissions-en.png" alt="Jeax AI permissions onboarding" width="24%" />
</p>

<p align="center">
  <img src="settings-en.png" alt="Jeax AI settings" width="24%" />
</p>

## How it works

```
React 19 UI (Vite, Tailwind)
        │  Capacitor bridge
        ▼
JeaxVoicePlugin.java  ──►  SpeechRecognizer / AudioTrack / Intents
        │                  sherpa-onnx Piper TTS (offline)
        │                  LocationManager, NotificationListenerService
        ▼
Gemini API  ◄── your key, stored in localStorage on the device only
```

- **UI layer** — React components, no server rendering, packaged as static assets inside the APK.
- **Bridge layer** — a single Capacitor plugin exposes ~40 native methods to JavaScript.
- **Native layer** — speech recognition, PCM playback, intents, permissions, notification listener, location.
- **Voice layer** — Piper voice models ship inside `tts/`; R8 keep rules protect the JNI surface.
- **Data layer** — chat history, memory and settings in `localStorage`; nothing leaves the phone except the Gemini request you trigger.

More detail: [`ARCHITECTURE.md`](ARCHITECTURE.md).

## Getting started

### Requirements

- Node.js 20+
- JDK 17
- Android SDK with API 36 platform and build tools
- A Gemini API key from [Google AI Studio](https://aistudio.google.com/app/apikey)

### Clone

```bash
git clone https://github.com/jeaxwdd/jeax-ai.git
cd jeax-ai
```

### Run the web UI

```bash
npm install
npm run dev
```

### Build the Android app

```bash
npm run build
npx cap sync android
cd android
./gradlew assembleRelease      # APK
./gradlew bundleRelease        # AAB for Play Store
```

On Windows, if the Gradle wrapper cannot resolve `JAVA_HOME`, invoke it directly:

```bash
cd android
java -Dorg.gradle.appname=gradlew -classpath gradle/wrapper/gradle-wrapper.jar \
  org.gradle.wrapper.GradleWrapperMain assembleRelease --no-daemon
```

Outputs:

- `android/app/build/outputs/apk/release/app-release.apk`
- `android/app/build/outputs/bundle/release/app-release.aab`

### Install on a device

```bash
adb install -r android/app/build/outputs/apk/release/app-release.apk
adb shell am start -n com.jeax.yourownai/.MainActivity
```

## Permissions

Jeax AI asks for permissions only because the corresponding feature needs them. Each one can be denied and the rest of the app keeps working.

| Permission | Used for |
|---|---|
| Microphone | Voice chat, wake word |
| Camera | Camera action, QR/barcode scanning, face analysis |
| Phone | Starting a call by contact name |
| Contacts | Resolving "call mom" to a number |
| Location | City-level weather |
| Notifications | WhatsApp notification sound and foreground service |
| Notification access | Reading incoming WhatsApp messages (optional, off by default) |

The onboarding screen re-appears whenever a required permission is missing, so a revoked permission is never silently ignored.

## Privacy

- The Gemini API key is stored **only** in the device's `localStorage`. It is never sent anywhere except Google's API endpoint.
- Chat history and memory stay on the device. `allowBackup` is disabled, so a reinstall starts clean.
- Speech recognition uses the Android system recogniser; audio is not uploaded by this app.
- Text-to-speech is fully offline — no audio leaves the phone.
- No analytics, no crash reporting, no third-party SDKs beyond Capacitor plugins.

See [`SECURITY.md`](SECURITY.md) for the disclosure policy.

## Project structure

```
src/                     React UI, services, i18n
  components/            Screens, modals, overlays
  services/              Gemini, voice, location, live data, capabilities
android/                 Capacitor Android project
  app/src/main/java/com/jeax/yourownai/
                         JeaxVoicePlugin, WakeWordService, WhatsAppNotificationService
  app/src/main/tts/    Piper voice models (tr, en)
  app/src/main/sounds/ WhatsApp notification sounds
  app/proguard-rules.pro R8 keep rules (sherpa-onnx is mandatory)
docs/                    Architecture and release notes
```

## Roadmap

- [ ] Streaming TTS while the model is still generating
- [ ] Additional Piper voices (Spanish, German, French)
- [ ] Wear OS companion
- [ ] Optional encrypted backup of settings

## Contributing

Issues and pull requests are welcome. Please read [`CONTRIBUTING.md`](CONTRIBUTING.md) first.

- Issues: https://github.com/jeaxwdd/jeax-ai/issues
- Pull requests: https://github.com/jeaxwdd/jeax-ai/pulls
- Releases: https://github.com/jeaxwdd/jeax-ai/releases

## License

Released under the [MIT License](LICENSE).

## Disclaimer

Jeax AI is an independent project and is not affiliated with, endorsed by, or sponsored by Google, Android, WhatsApp, or Meta. Gemini, Android and WhatsApp are trademarks of their respective owners. You are responsible for the API usage billed to your own Google account.
