<div align="center">
  <img src="banner.svg" alt="Jeax AI — ton IA, ton appareil, tes règles" width="100%" /> 

  > [!WARNING]
> **AVIS D'INSTALLATION IMPORTANT :** Pour installer cette application, vous devez désactiver **Google Play Protect** dans les paramètres de votre téléphone. Comme notre application intègre une fonctionnalité de **lecteur de messages WhatsApp**, Google Play Protect la détecte par erreur comme un logiciel malveillant.


  <h3>Ton IA. Ton appareil. Tes règles.</h3>

  <p><strong>Un assistant IA mobile qui discute, parle et pilote réellement ton téléphone Android.</strong><br/>
  Apporte ta propre clé API Gemini. Tout le reste tourne sur l'appareil.</p>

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
    <img alt="Licence" src="https://img.shields.io/badge/licence-MIT-22c55e" />
  </p>
</div>

<p align="center">
  <img src="demo.gif" alt="Jeax AI sur un vrai téléphone Android : chat, assistant vocal, capacités et permissions" width="330" />
</p>

<p align="center"><em>Enregistré sur un appareil Android réel. Interface en anglais ; le turc est entièrement pris en charge.</em></p>

---

## Qu'est-ce que Jeax AI ?

Jeax AI est une **application Android construite avec React + Capacitor** qui transforme un téléphone en assistant mains libres. Ce n'est pas une simple enveloppe de chat : une couche native Java donne à l'assistant de vraies capacités de l'appareil, et un moteur vocal entièrement hors ligne lit les réponses à voix haute sans envoyer d'audio nulle part.

Tu fournis ta **clé API Google Gemini**. L'application la stocke localement, choisit le modèle avec le meilleur quota quotidien restant et bascule automatiquement quand un quota est épuisé.

> Projet indépendant. Google Gemini et Android sont mentionnés uniquement pour décrire les intégrations. Aucun lien ni approbation de Google.

## Points forts

| | Fonction | Ce qu'elle fait |
|---|---|---|
| 💬 | **Chat Gemini avec bascule de modèles** | Priorise le modèle au meilleur quota quotidien, bascule seul à l'épuisement, revient au premier chaque jour. |
| 🗣️ | **Voix sur l'appareil** | sherpa-onnx + Piper lit les réponses hors ligne en turc et en anglais. Premier son en **~0,5 s** grâce au modèle et à la piste audio préchauffés. |
| 🎙️ | **Conversation vocale** | Transcription en direct, protection contre les commandes tronquées, suite mains libres. |
| ⚡ | **22 actions Android** | Ouvrir des apps, appeler un contact, écrire sur WhatsApp, alarmes, lampe, volume, médias, caméra, QR/code-barres, analyse de visage, navigation, météo. |
| 📖 | **Lecture WhatsApp** | Lit à voix haute les messages WhatsApp entrants avec la voix locale. |
| 🔔 | **Son de notification WhatsApp** | Annonce seulement qu'une notification est arrivée, jamais le contenu. Délai de deux minutes contre le spam. |
| 🔒 | **Modes WhatsApp mutuellement exclusifs** | Lecture et son de notification ne tournent jamais ensemble ; l'interface verrouille l'autre interrupteur. |
| 🌤️ | **Météo en direct** | Données Open-Meteo résolues depuis ta ville, avec localisation de l'appareil et géocodage inverse. |
| 🖼️ | **Compréhension d'images** | Joins une photo et pose une question dessus (entrée visuelle, pas génération). |
| 🧠 | **Personnalisation** | Persona modifiable, mémoire enregistrée, interface turc/anglais. |
| 🛡️ | **Confidentialité locale d'abord** | Clé et historique restent sur l'appareil. Sans backend, sans analytics, sans compte. |

## Captures d'écran

<p align="center">
  <img src="home-en.png" alt="Écran d'accueil de Jeax AI" width="24%" />
  <img src="voice-listening-en.png" alt="Assistant vocal à l'écoute" width="24%" />
  <img src="capabilities-en.png" alt="Écran des capacités" width="24%" />
  <img src="permissions-en.png" alt="Écran des permissions" width="24%" />
</p>

<p align="center">
  <img src="settings-en.png" alt="Réglages de Jeax AI" width="24%" />
</p>

## Comment ça marche

```
Interface React 19 (Vite, Tailwind)
        │  pont Capacitor
        ▼
JeaxVoicePlugin.java  ──►  SpeechRecognizer / AudioTrack / Intents
        │                  sherpa-onnx Piper TTS (hors ligne)
        │                  LocationManager, NotificationListenerService
        ▼
API Gemini  ◄── ta clé, uniquement dans le localStorage de l'appareil
```

- **Couche interface** — composants React, sans rendu serveur, empaquetés comme ressources statiques dans l'APK.
- **Couche pont** — un seul plugin Capacitor expose ~40 méthodes natives à JavaScript.
- **Couche native** — reconnaissance vocale, lecture PCM, intents, permissions, écouteur de notifications, localisation.
- **Couche voix** — les modèles Piper sont livrés dans `tts/` ; les règles keep de R8 protègent la surface JNI.
- **Couche données** — historique, mémoire et réglages dans `localStorage` ; rien ne quitte le téléphone sauf la requête Gemini que tu déclenches.

Plus de détails : [`ARCHITECTURE.md`](ARCHITECTURE.md).

## Démarrage

### Prérequis

- Node.js 20+
- JDK 17
- Android SDK avec plateforme API 36 et build tools
- Une clé API Gemini depuis [Google AI Studio](https://aistudio.google.com/app/apikey)

### Clone

```bash
git clone https://github.com/jeaxwdd/jeax-ai.git
cd jeax-ai
```

### Lancer l'interface web

```bash
npm install
npm run dev
```

### Compiler l'application Android

```bash
npm run build
npx cap sync android
cd android
./gradlew assembleRelease      # APK
./gradlew bundleRelease        # AAB pour le Play Store
```

Sous Windows, si le wrapper Gradle ne résout pas `JAVA_HOME`, appelle-le directement :

```bash
cd android
java -Dorg.gradle.appname=gradlew -classpath gradle/wrapper/gradle-wrapper.jar \
  org.gradle.wrapper.GradleWrapperMain assembleRelease --no-daemon
```

Sorties :

- `android/app/build/outputs/apk/release/app-release.apk`
- `android/app/build/outputs/bundle/release/app-release.aab`

### Installer sur un appareil

```bash
adb install -r android/app/build/outputs/apk/release/app-release.apk
adb shell am start -n com.jeax.yourownai/.MainActivity
```

## Permissions

Jeax AI ne demande des permissions que parce que la fonction correspondante en a besoin. Chacune peut être refusée et le reste de l'application continue de fonctionner.

| Permission | Utilisée pour |
|---|---|
| Microphone | Conversation vocale, mot d'activation |
| Caméra | Action caméra, scan QR/code-barres, analyse de visage |
| Téléphone | Lancer un appel par nom de contact |
| Contacts | Résoudre « appelle maman » en un numéro |
| Localisation | Météo au niveau de la ville |
| Notifications | Son de notification WhatsApp et service de premier plan |
| Accès aux notifications | Lire les messages WhatsApp entrants (optionnel, désactivé par défaut) |

L'écran d'accueil réapparaît lorsqu'une permission obligatoire manque, donc une permission révoquée n'est jamais ignorée silencieusement.

## Confidentialité

- La clé API Gemini est stockée **uniquement** dans le `localStorage` de l'appareil. Elle n'est jamais envoyée ailleurs qu'au point de terminaison Google.
- L'historique et la mémoire restent sur l'appareil. `allowBackup` est désactivé, donc une réinstallation repart proprement.
- La reconnaissance vocale utilise le moteur système Android ; cette application n'envoie pas d'audio.
- La synthèse vocale est entièrement hors ligne — aucun audio ne quitte le téléphone.
- Sans analytics, sans rapports de crash, sans SDK tiers en dehors des plugins Capacitor.

Politique : [`SECURITY.md`](SECURITY.md).

## Structure du projet

```
src/                     Interface React, services, i18n
  components/            Écrans, modales, couches
  services/              Gemini, voix, localisation, données live, capacités
android/                 Projet Android Capacitor
  app/src/main/java/com/jeax/yourownai/
                         JeaxVoicePlugin, WakeWordService, WhatsAppNotificationService
  app/src/main/tts/    Modèles vocaux Piper (tr, en)
  app/src/main/sounds/ Sons de notification WhatsApp
  app/proguard-rules.pro Règles keep R8 (sherpa-onnx obligatoire)
docs/                    Architecture et notes de version
```

## Feuille de route

- [ ] TTS en streaming pendant la génération du modèle
- [ ] Voix Piper supplémentaires (espagnol, allemand, français)
- [ ] Compagnon Wear OS
- [ ] Sauvegarde chiffrée optionnelle des réglages

## Contribuer

Les issues et pull requests sont bienvenus. Lis d'abord [`CONTRIBUTING.md`](CONTRIBUTING.md).

- Issues: https://github.com/jeaxwdd/jeax-ai/issues
- Pull requests: https://github.com/jeaxwdd/jeax-ai/pulls
- Releases: https://github.com/jeaxwdd/jeax-ai/releases

## Licence

Publié sous [licence MIT](LICENSE).

## Avertissement

Jeax AI est un projet indépendant, non affilié, approuvé ou sponsorisé par Google, Android, WhatsApp ou Meta. Gemini, Android et WhatsApp sont des marques de leurs propriétaires respectifs. Tu es responsable de l'usage de l'API facturé sur ton propre compte Google.
