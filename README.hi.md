<div align="center">
  <img src="banner.svg" alt="Jeax AI — आपका AI, आपका डिवाइस, आपके नियम" width="100%" /> 

  > [!WARNING]
> **महत्वपूर्ण इंस्टॉलेशन सूचना:** इस एप्लिकेशन को इंस्टॉल करने के लिए, आपको अपने फ़ोन की सेटिंग्स में जाकर **Google Play Protect** को बंद (disable) करना होगा। क्योंकि हमारे ऐप में **WhatsApp मैसेज रीडर** फ़ीचर शामिल है, इसलिए Google Play Protect इसे गलत तरीके से हानिकारक सॉफ़्टवेयर मान लेता है।


  <h3>आपका AI। आपका डिवाइस। आपके नियम।</h3>

  <p><strong>एक मोबाइल AI सहायक जो बात करता है, बोलता है और आपके Android फ़ोन को सचमुच चलाता है।</strong><br/>
  अपनी Gemini API कुंजी लाएँ। बाकी सब कुछ डिवाइस पर चलता है।</p>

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
    <img alt="लाइसेंस" src="https://img.shields.io/badge/%E0%A4%B2%E0%A4%BE%E0%A4%87%E0%A4%B8%E0%A5%87%E0%A4%82%E0%A4%B8-MIT-22c55e" />
  </p>
</div>

<p align="center">
  <img src="demo.gif" alt="Jeax AI असली Android फ़ोन पर: चैट, वॉइस असिस्टेंट, क्षमताएँ और अनुमतियाँ" width="330" />
</p>

<p align="center"><em>असली Android डिवाइस पर रिकॉर्ड किया गया। इंटरफ़ेस अंग्रेज़ी में; तुर्की पूरी तरह समर्थित है।</em></p>

---

## Jeax AI क्या है?

Jeax AI एक **React + Capacitor आधारित Android ऐप** है जो फ़ोन को हैंड्स-फ़्री सहायक बनाता है। यह केवल चैट का लिफ़ाफ़ा नहीं है: मूल Java परत सहायक को डिवाइस की असली क्षमताएँ देती है, और पूरी तरह ऑफ़लाइन वॉइस इंजन जवाब बोलकर पढ़ता है — कोई ऑडियो बाहर नहीं जाता।

आप अपनी **Google Gemini API कुंजी** देते हैं। ऐप उसे स्थानीय रूप से रखता है, सबसे अधिक दैनिक कोटा वाला मॉडल चुनता है और कोटा खत्म होने पर अपने आप बदल जाता है।

> स्वतंत्र परियोजना। Google Gemini और Android का उल्लेख केवल इंटीग्रेशन बताने के लिए है। Google से कोई संबंध या समर्थन नहीं।

## मुख्य बातें

| | सुविधा | क्या करती है |
|---|---|---|
| 💬 | **मॉडल फ़ॉलबैक के साथ Gemini चैट** | सबसे अधिक दैनिक कोटा वाले मॉडल को प्राथमिकता, कोटा खत्म होने पर स्वतः बदलाव, हर दिन शीर्ष मॉडल पर वापसी। |
| 🗣️ | **डिवाइस पर वॉइस** | sherpa-onnx + Piper तुर्की और अंग्रेज़ी जवाब ऑफ़लाइन पढ़ता है। प्री-वार्म्ड मॉडल और ऑडियो ट्रैक से पहला ऑडियो **~0.5 सेकंड** में। |
| 🎙️ | **वॉइस बातचीत** | लाइव ट्रांसक्रिप्ट, कटे हुए कमांड से सुरक्षा, हैंड्स-फ़्री निरंतरता। |
| ⚡ | **22 Android क्रियाएँ** | ऐप खोलना, संपर्क पर कॉल, WhatsApp संदेश, अलार्म, टॉर्च, वॉल्यूम, मीडिया, कैमरा, QR/बारकोड, चेहरा विश्लेषण, नेविगेशन, मौसम। |
| 📖 | **WhatsApp पढ़कर सुनाना** | आने वाले WhatsApp संदेश स्थानीय आवाज़ में पढ़ता है। |
| 🔔 | **WhatsApp सूचना ध्वनि** | केवल बताता है कि सूचना आई है, सामग्री कभी नहीं पढ़ता। दो मिनट का कूलडाउन स्पैम रोकता है। |
| 🔒 | **WhatsApp मोड परस्पर अनन्य** | पढ़ना और सूचना ध्वनि कभी साथ नहीं चलते; UI दूसरा स्विच लॉक कर देता है। |
| 🌤️ | **लाइव मौसम** | शहर से हल किया गया Open-Meteo डेटा, डिवाइस लोकेशन और रिवर्स जियोकोडिंग के साथ। |
| 🖼️ | **छवि समझ** | फ़ोटो जोड़कर उसके बारे में पूछें (दृश्य इनपुट, जनरेशन नहीं)। |
| 🧠 | **वैयक्तिकरण** | संपादन योग्य पर्सोना, सहेजी गई मेमोरी, तुर्की/अंग्रेज़ी इंटरफ़ेस। |
| 🛡️ | **स्थानीय-प्रथम गोपनीयता** | कुंजी और इतिहास डिवाइस पर रहते हैं। कोई बैकएंड, एनालिटिक्स या खाता नहीं। |

## स्क्रीनशॉट

<p align="center">
  <img src="home-en.png" alt="Jeax AI होम स्क्रीन" width="24%" />
  <img src="voice-listening-en.png" alt="वॉइस असिस्टेंट सुन रहा है" width="24%" />
  <img src="capabilities-en.png" alt="क्षमताएँ स्क्रीन" width="24%" />
  <img src="permissions-en.png" alt="अनुमति ऑनबोर्डिंग" width="24%" />
</p>

<p align="center">
  <img src="settings-en.png" alt="Jeax AI सेटिंग्स" width="24%" />
</p>

## यह कैसे काम करता है

```
React 19 UI (Vite, Tailwind)
        │  Capacitor ब्रिज
        ▼
JeaxVoicePlugin.java  ──►  SpeechRecognizer / AudioTrack / Intents
        │                  sherpa-onnx Piper TTS (ऑफ़लाइन)
        │                  LocationManager, NotificationListenerService
        ▼
Gemini API  ◄── आपकी कुंजी, केवल डिवाइस के localStorage में
```

- **UI परत** — React कंपोनेंट, कोई सर्वर रेंडरिंग नहीं, APK के अंदर स्थिर संसाधन के रूप में पैक।
- **ब्रिज परत** — एक Capacitor प्लगइन JavaScript को ~40 मूल मेथड देता है।
- **मूल परत** — वाक् पहचान, PCM प्लेबैक, intents, अनुमतियाँ, सूचना श्रोता, लोकेशन।
- **वॉइस परत** — Piper मॉडल `tts/` में आते हैं; R8 keep नियम JNI सतह की रक्षा करते हैं।
- **डेटा परत** — इतिहास, मेमोरी और सेटिंग्स `localStorage` में; आपके द्वारा भेजे गए Gemini अनुरोध के अलावा कुछ बाहर नहीं जाता।

अधिक जानकारी: [`ARCHITECTURE.md`](ARCHITECTURE.md)।

## शुरुआत करें

### आवश्यकताएँ

- Node.js 20+
- JDK 17
- Android SDK (API 36 प्लेटफ़ॉर्म और build tools)
- [Google AI Studio](https://aistudio.google.com/app/apikey) से Gemini API कुंजी

### Clone

```bash
git clone https://github.com/jeaxwdd/jeax-ai.git
cd jeax-ai
```

### वेब UI चलाएँ

```bash
npm install
npm run dev
```

### Android ऐप बनाएँ

```bash
npm run build
npx cap sync android
cd android
./gradlew assembleRelease      # APK
./gradlew bundleRelease        # Play Store के लिए AAB
```

Windows पर यदि Gradle wrapper `JAVA_HOME` नहीं पढ़ पाए, तो सीधे चलाएँ:

```bash
cd android
java -Dorg.gradle.appname=gradlew -classpath gradle/wrapper/gradle-wrapper.jar \
  org.gradle.wrapper.GradleWrapperMain assembleRelease --no-daemon
```

आउटपुट:

- `android/app/build/outputs/apk/release/app-release.apk`
- `android/app/build/outputs/bundle/release/app-release.aab`

### डिवाइस पर इंस्टॉल करें

```bash
adb install -r android/app/build/outputs/apk/release/app-release.apk
adb shell am start -n com.jeax.yourownai/.MainActivity
```

## अनुमतियाँ

Jeax AI अनुमतियाँ केवल तब माँगता है जब संबंधित सुविधा को उनकी ज़रूरत हो। कोई भी अनुमति अस्वीकार की जा सकती है और बाकी ऐप चलता रहता है।

| अनुमति | किसके लिए |
|---|---|
| माइक्रोफ़ोन | वॉइस चैट, वेक वर्ड |
| कैमरा | कैमरा क्रिया, QR/बारकोड स्कैन, चेहरा विश्लेषण |
| फ़ोन | संपर्क नाम से कॉल शुरू करना |
| संपर्क | "मम्मी को कॉल करो" को नंबर में बदलना |
| लोकेशन | शहर-स्तरीय मौसम |
| सूचनाएँ | WhatsApp सूचना ध्वनि और फ़ोरग्राउंड सेवा |
| सूचना पहुँच | आने वाले WhatsApp संदेश पढ़ना (वैकल्पिक, डिफ़ॉल्ट बंद) |

कोई आवश्यक अनुमति छूटी हो तो ऑनबोर्डिंग स्क्रीन फिर दिखती है, इसलिए हटाई गई अनुमति चुपचाप नज़रअंदाज़ नहीं होती।

## गोपनीयता

- Gemini API कुंजी **केवल** डिवाइस के `localStorage` में रहती है। Google API एंडपॉइंट के अलावा कहीं नहीं भेजी जाती।
- चैट इतिहास और मेमोरी डिवाइस पर रहते हैं। `allowBackup` बंद है, इसलिए पुनः इंस्टॉल साफ़ शुरू होता है।
- वाक् पहचान Android सिस्टम रिकग्नाइज़र का उपयोग करती है; यह ऐप ऑडियो अपलोड नहीं करता।
- टेक्स्ट-टू-स्पीच पूरी तरह ऑफ़लाइन है — कोई ऑडियो फ़ोन से बाहर नहीं जाता।
- कोई एनालिटिक्स नहीं, कोई क्रैश रिपोर्टिंग नहीं, Capacitor प्लगइन के अलावा कोई तृतीय-पक्ष SDK नहीं।

नीति: [`SECURITY.md`](SECURITY.md)।

## परियोजना संरचना

```
src/                     React UI, सेवाएँ, i18n
  components/            स्क्रीन, मोडल, ओवरले
  services/              Gemini, वॉइस, लोकेशन, लाइव डेटा, क्षमताएँ
android/                 Capacitor Android प्रोजेक्ट
  app/src/main/java/com/jeax/yourownai/
                         JeaxVoicePlugin, WakeWordService, WhatsAppNotificationService
  app/src/main/tts/    Piper वॉइस मॉडल (tr, en)
  app/src/main/sounds/ WhatsApp सूचना ध्वनियाँ
  app/proguard-rules.pro R8 keep नियम (sherpa-onnx अनिवार्य)
docs/                    आर्किटेक्चर और रिलीज़ नोट्स
```

## रोडमैप

- [ ] मॉडल के जनरेट करते समय स्ट्रीमिंग TTS
- [ ] अतिरिक्त Piper आवाज़ें (स्पेनिश, जर्मन, फ़्रेंच)
- [ ] Wear OS साथी ऐप
- [ ] वैकल्पिक एन्क्रिप्टेड सेटिंग्स बैकअप

## योगदान

Issue और pull request का स्वागत है। कृपया पहले [`CONTRIBUTING.md`](CONTRIBUTING.md) पढ़ें।

- Issues: https://github.com/jeaxwdd/jeax-ai/issues
- Pull requests: https://github.com/jeaxwdd/jeax-ai/pulls
- Releases: https://github.com/jeaxwdd/jeax-ai/releases

## लाइसेंस

[MIT लाइसेंस](LICENSE) के अंतर्गत जारी।

## अस्वीकरण

Jeax AI एक स्वतंत्र परियोजना है और Google, Android, WhatsApp या Meta से संबद्ध, समर्थित या प्रायोजित नहीं है। Gemini, Android और WhatsApp उनके संबंधित स्वामियों के ट्रेडमार्क हैं। अपने Google खाते पर बिल होने वाले API उपयोग की ज़िम्मेदारी आपकी है।
