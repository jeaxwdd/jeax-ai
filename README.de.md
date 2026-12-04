<div align="center">
  <img src="banner.svg" alt="Jeax AI — deine KI, dein Gerät, deine Regeln" width="100%" /> 

  > [!WARNING]
> **WICHTIGER INSTALLATIONSHINWEIS:** Um diese Anwendung zu installieren, müssen Sie **Google Play Protect** in den Einstellungen Ihres Telefons deaktivieren. Da unsere App über eine **WhatsApp-Nachrichtenleser**-Funktion verfügt, stuft Google Play Protect sie fälschlicherweise als schädliche Software ein.


  <h3>Deine KI. Dein Gerät. Deine Regeln.</h3>

  <p><strong>Ein mobiler KI-Assistent, der chattet, spricht und dein Android-Telefon wirklich bedient.</strong><br/>
  Bring deinen eigenen Gemini-API-Schlüssel mit. Alles andere läuft auf dem Gerät.</p>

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
    <img alt="Lizenz" src="https://img.shields.io/badge/lizenz-MIT-22c55e" />
  </p>
</div>

<p align="center">
  <img src="demo.gif" alt="Jeax AI auf einem echten Android-Telefon: Chat, Sprachassistent, Fähigkeiten und Berechtigungen" width="330" />
</p>

<p align="center"><em>Auf einem echten Android-Gerät aufgenommen. Oberfläche auf Englisch; Türkisch wird vollständig unterstützt.</em></p>

---

## Was ist Jeax AI?

Jeax AI ist eine **Android-App auf Basis von React + Capacitor**, die ein Telefon in einen Freisprech-Assistenten verwandelt. Kein reiner Chat-Wrapper: Eine native Java-Schicht gibt dem Assistenten echte Gerätefähigkeiten, und eine vollständig offline arbeitende Sprach-Engine liest Antworten laut vor, ohne Audio irgendwohin zu senden.

Du stellst deinen **Google-Gemini-API-Schlüssel** bereit. Die App speichert ihn lokal, wählt das Modell mit dem höchsten verbleibenden Tageskontingent und wechselt automatisch, wenn ein Kontingent erschöpft ist.

> Unabhängiges Projekt. Google Gemini und Android werden nur zur Beschreibung der Integrationen genannt. Keine Verbindung zu Google, keine Billigung.

## Highlights

| | Funktion | Was sie tut |
|---|---|---|
| 💬 | **Gemini-Chat mit Modell-Fallback** | Bevorzugt das Modell mit dem höchsten Tageskontingent, wechselt bei Erschöpfung automatisch und kehrt täglich zum ersten zurück. |
| 🗣️ | **Sprache auf dem Gerät** | sherpa-onnx + Piper liest Antworten offline auf Türkisch und Englisch. Erstes Audio in **~0,5 s** dank vorgewärmtem Modell und Audiokanal. |
| 🎙️ | **Sprachdialog** | Live-Transkript, Schutz vor abgeschnittenen Befehlen, Freisprech-Fortsetzung. |
| ⚡ | **22 Android-Aktionen** | Apps öffnen, Kontakt anrufen, WhatsApp schreiben, Alarme, Taschenlampe, Lautstärke, Medien, Kamera, QR/Barcode, Gesichtsanalyse, Navigation, Wetter. |
| 📖 | **WhatsApp-Vorlesen** | Liest eingehende WhatsApp-Nachrichten mit der lokalen Stimme vor. |
| 🔔 | **WhatsApp-Benachrichtigungston** | Meldet nur, dass eine Benachrichtigung kam, nie den Inhalt. Zwei Minuten Abklingzeit gegen Spam. |
| 🔒 | **Sich ausschließende WhatsApp-Modi** | Vorlesen und Benachrichtigungston laufen nie gleichzeitig; die Oberfläche sperrt den anderen Schalter. |
| 🌤️ | **Live-Wetter** | Open-Meteo-Daten aus deiner Stadt, mit Gerätestandort und Reverse-Geocoding. |
| 🖼️ | **Bildverständnis** | Foto anhängen und dazu fragen (visuelle Eingabe, keine Generierung). |
| 🧠 | **Personalisierung** | Bearbeitbare Persona, gespeichertes Gedächtnis, türkische/englische Oberfläche. |
| 🛡️ | **Datenschutz zuerst lokal** | Schlüssel und Verlauf bleiben auf dem Gerät. Kein Backend, keine Analytics, kein Konto. |

## Screenshots

<p align="center">
  <img src="home-en.png" alt="Jeax AI Startbildschirm" width="24%" />
  <img src="voice-listening-en.png" alt="Sprachassistent hört zu" width="24%" />
  <img src="capabilities-en.png" alt="Fähigkeiten-Bildschirm" width="24%" />
  <img src="permissions-en.png" alt="Berechtigungs-Bildschirm" width="24%" />
</p>

<p align="center">
  <img src="settings-en.png" alt="Jeax AI Einstellungen" width="24%" />
</p>

## So funktioniert es

```
React-19-Oberfläche (Vite, Tailwind)
        │  Capacitor-Brücke
        ▼
JeaxVoicePlugin.java  ──►  SpeechRecognizer / AudioTrack / Intents
        │                  sherpa-onnx Piper TTS (offline)
        │                  LocationManager, NotificationListenerService
        ▼
Gemini API  ◄── dein Schlüssel, nur im localStorage des Geräts
```

- **Oberflächenschicht** — React-Komponenten, kein Server-Rendering, als statische Assets im APK verpackt.
- **Brückenschicht** — ein einziges Capacitor-Plugin stellt JavaScript rund 40 native Methoden bereit.
- **Native Schicht** — Spracherkennung, PCM-Wiedergabe, Intents, Berechtigungen, Benachrichtigungs-Listener, Standort.
- **Sprachschicht** — Piper-Modelle liegen in `tts/`; R8-Keep-Regeln schützen die JNI-Oberfläche.
- **Datenschicht** — Verlauf, Gedächtnis und Einstellungen in `localStorage`; nichts verlässt das Telefon außer der Gemini-Anfrage, die du auslöst.

Mehr Details: [`ARCHITECTURE.md`](ARCHITECTURE.md).

## Erste Schritte

### Voraussetzungen

- Node.js 20+
- JDK 17
- Android SDK mit API-36-Plattform und Build Tools
- Ein Gemini-API-Schlüssel aus [Google AI Studio](https://aistudio.google.com/app/apikey)

### Clone

```bash
git clone https://github.com/jeaxwdd/jeax-ai.git
cd jeax-ai
```

### Web-Oberfläche starten

```bash
npm install
npm run dev
```

### Android-App bauen

```bash
npm run build
npx cap sync android
cd android
./gradlew assembleRelease      # APK
./gradlew bundleRelease        # AAB für den Play Store
```

Unter Windows, wenn der Gradle-Wrapper `JAVA_HOME` nicht auflöst, direkt aufrufen:

```bash
cd android
java -Dorg.gradle.appname=gradlew -classpath gradle/wrapper/gradle-wrapper.jar \
  org.gradle.wrapper.GradleWrapperMain assembleRelease --no-daemon
```

Ausgaben:

- `android/app/build/outputs/apk/release/app-release.apk`
- `android/app/build/outputs/bundle/release/app-release.aab`

### Auf einem Gerät installieren

```bash
adb install -r android/app/build/outputs/apk/release/app-release.apk
adb shell am start -n com.jeax.yourownai/.MainActivity
```

## Berechtigungen

Jeax AI fragt Berechtigungen nur, weil die jeweilige Funktion sie braucht. Jede kann abgelehnt werden, der Rest der App funktioniert weiter.

| Berechtigung | Wofür |
|---|---|
| Mikrofon | Sprachchat, Aktivierungswort |
| Kamera | Kamera-Aktion, QR/Barcode-Scan, Gesichtsanalyse |
| Telefon | Anruf per Kontaktname starten |
| Kontakte | „Ruf Mama an" in eine Nummer auflösen |
| Standort | Wetter auf Stadtebene |
| Benachrichtigungen | WhatsApp-Benachrichtigungston und Vordergrunddienst |
| Benachrichtigungszugriff | Eingehende WhatsApp-Nachrichten lesen (optional, standardmäßig aus) |

Der Onboarding-Bildschirm erscheint erneut, wenn eine Pflichtberechtigung fehlt — eine entzogene Berechtigung wird nie still ignoriert.

## Datenschutz

- Der Gemini-API-Schlüssel wird **nur** im `localStorage` des Geräts gespeichert. Er geht nirgendwohin außer an den Google-Endpunkt.
- Chatverlauf und Gedächtnis bleiben auf dem Gerät. `allowBackup` ist deaktiviert, eine Neuinstallation startet also sauber.
- Die Spracherkennung nutzt den Android-System-Erkenner; diese App lädt kein Audio hoch.
- Die Sprachausgabe ist vollständig offline — kein Audio verlässt das Telefon.
- Keine Analytics, keine Crash-Berichte, keine Drittanbieter-SDKs außer Capacitor-Plugins.

Richtlinie: [`SECURITY.md`](SECURITY.md).

## Projektstruktur

```
src/                     React-Oberfläche, Dienste, i18n
  components/            Bildschirme, Modale, Overlays
  services/              Gemini, Sprache, Standort, Live-Daten, Fähigkeiten
android/                 Capacitor-Android-Projekt
  app/src/main/java/com/jeax/yourownai/
                         JeaxVoicePlugin, WakeWordService, WhatsAppNotificationService
  app/src/main/tts/    Piper-Sprachmodelle (tr, en)
  app/src/main/sounds/ WhatsApp-Benachrichtigungstöne
  app/proguard-rules.pro R8-Keep-Regeln (sherpa-onnx ist Pflicht)
docs/                    Architektur und Release-Notizen
```

## Roadmap

- [ ] Streaming-TTS während der Modellgenerierung
- [ ] Weitere Piper-Stimmen (Spanisch, Deutsch, Französisch)
- [ ] Wear-OS-Begleiter
- [ ] Optionales verschlüsseltes Einstellungs-Backup

## Mitwirken

Issues und Pull Requests sind willkommen. Bitte zuerst [`CONTRIBUTING.md`](CONTRIBUTING.md) lesen.

- Issues: https://github.com/jeaxwdd/jeax-ai/issues
- Pull requests: https://github.com/jeaxwdd/jeax-ai/pulls
- Releases: https://github.com/jeaxwdd/jeax-ai/releases

## Lizenz

Veröffentlicht unter der [MIT-Lizenz](LICENSE).

## Haftungsausschluss

Jeax AI ist ein unabhängiges Projekt und steht in keiner Verbindung zu Google, Android, WhatsApp oder Meta und wird von diesen nicht unterstützt oder gesponsert. Gemini, Android und WhatsApp sind Marken ihrer jeweiligen Inhaber. Du bist für die API-Nutzung verantwortlich, die über dein Google-Konto abgerechnet wird.
