<div align="center">
  <img src="banner.svg" alt="Jeax AI — senin yapay zekân, senin cihazın" width="100%" /> 

  > [!WARNING]
> **ÖNEMLİ KURULUM UYARISI:** Bu uygulamayı kurabilmeniz için telefon ayarlarından **Google Play Protect**'i devre dışı bırakmalısınız. Uygulamamızda **WhatsApp Mesaj Okuyucu** özelliği bulunduğu için Google Play Protect bunu yanlışlıkla zararlı yazılım olarak algılamaktadır.


  <h3>Senin yapay zekân. Senin cihazın. Senin kuralların.</h3>

  <p><strong>Sohbet eden, konuşan ve Android telefonunu gerçekten kullanan mobil yapay zekâ asistanı.</strong><br/>
  Kendi Gemini API anahtarını getir. Geri kalan her şey cihazda çalışır.</p>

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
    <img alt="Lisans" src="https://img.shields.io/badge/lisans-MIT-22c55e" />
  </p>
</div>

<p align="center">
  <img src="demo.gif" alt="Jeax AI gerçek bir Android telefonda: sohbet, sesli asistan, yetenekler ve izinler" width="330" />
</p>

<p align="center"><em>Gerçek bir Android cihazda kaydedildi. Arayüz İngilizce; Türkçe tamamen destekleniyor.</em></p>

---

## Jeax AI nedir?

Jeax AI, bir telefonu eller serbest asistana dönüştüren **React + Capacitor tabanlı bir Android uygulamasıdır**. Sadece bir sohbet arayüzü değildir: yerel Java katmanı asistanın cihazı gerçekten kullanmasını sağlar, tamamen çevrimdışı ses motoru yanıtları sesli okur ve hiçbir ses dosyası dışarı çıkmaz.

**Google Gemini API anahtarını** sen sağlarsın. Uygulama anahtarı cihazda saklar, günlük kotası en yüksek modeli seçer ve kota bittiğinde otomatik olarak yedek modele geçer.

> Bağımsız bir projedir. Google Gemini ve Android yalnızca entegrasyonu tanımlamak için anılır. Google ile bağlantılı değildir.

## Öne çıkanlar

| | Özellik | Ne yapar |
|---|---|---|
| 💬 | **Model yedeklemeli Gemini sohbeti** | Günlük kotası en yüksek modeli önceliklendirir, kota bitince otomatik geçer, her gün en baştaki modele döner. |
| 🗣️ | **Cihaz içi ses** | sherpa-onnx + Piper, Türkçe ve İngilizce yanıtları çevrimdışı okur. Isıtılmış model ve ses kanalı sayesinde ilk ses **~0,5 s**. |
| 🎙️ | **Sesli sohbet** | Canlı metin, kesik komutlara karşı koruma, eller serbest devam. |
| ⚡ | **22 Android eylemi** | Uygulama açma, kişi arama, WhatsApp mesajı, alarm, el feneri, ses, medya, kamera, QR/barkod, yüz analizi, navigasyon, hava durumu. |
| 📖 | **WhatsApp sesli okuma** | Gelen WhatsApp mesajlarını yerel sesle okur. |
| 🔔 | **WhatsApp bildirim sesi** | Yalnızca bildirim geldiğini söyler, içeriği asla okumaz. İki dakikalık bekleme spam'i engeller. |
| 🔒 | **Birbirini dışlayan WhatsApp modları** | Sesli okuma ve bildirim sesi aynı anda çalışamaz; arayüz diğer anahtarı kilitler. |
| 🌤️ | **Canlı hava durumu** | Şehirden çözülen Open-Meteo verisi; cihaz konumu ve ters geokodlama. |
| 🖼️ | **Görsel anlama** | Fotoğraf ekleyip hakkında soru sorabilirsin (görsel girişi, üretim değil). |
| 🧠 | **Kişiselleştirme** | Düzenlenebilir persona, kayıtlı hafıza, Türkçe/İngilizce arayüz. |
| 🛡️ | **Yerel öncelikli gizlilik** | API anahtarı ve geçmiş cihazda kalır. Sunucu yok, analitik yok, hesap yok. |

## Ekran görüntüleri

<p align="center">
  <img src="home-en.png" alt="Jeax AI ana ekran" width="24%" />
  <img src="voice-listening-en.png" alt="Jeax AI sesli asistan dinliyor" width="24%" />
  <img src="capabilities-en.png" alt="Jeax AI yetenekler ekranı" width="24%" />
  <img src="permissions-en.png" alt="Jeax AI izin ekranı" width="24%" />
</p>

<p align="center">
  <img src="settings-en.png" alt="Jeax AI ayarlar" width="24%" />
</p>

## Nasıl çalışır?

```
React 19 arayüzü (Vite, Tailwind)
        │  Capacitor köprüsü
        ▼
JeaxVoicePlugin.java  ──►  SpeechRecognizer / AudioTrack / Intent'ler
        │                  sherpa-onnx Piper TTS (çevrimdışı)
        │                  LocationManager, NotificationListenerService
        ▼
Gemini API  ◄── senin anahtarın, yalnızca cihazdaki localStorage'da
```

- **Arayüz katmanı** — React bileşenleri, sunucu tarafı render yok, APK içinde statik varlık olarak paketlenir.
- **Köprü katmanı** — tek bir Capacitor eklentisi JavaScript'e ~40 yerel metot açar.
- **Yerel katman** — ses tanıma, PCM oynatma, intent'ler, izinler, bildirim dinleyici, konum.
- **Ses katmanı** — Piper ses modelleri `tts/` içinde gelir; R8 keep kuralları JNI yüzeyini korur.
- **Veri katmanı** — sohbet geçmişi, hafıza ve ayarlar `localStorage`'da; senin tetiklediğin Gemini isteği dışında hiçbir şey telefondan çıkmaz.

Ayrıntı: [`ARCHITECTURE.md`](ARCHITECTURE.md).

## Başlarken

### Gereksinimler

- Node.js 20+
- JDK 17
- Android SDK (API 36 platformu ve build tools)
- [Google AI Studio](https://aistudio.google.com/app/apikey) üzerinden alınmış Gemini API anahtarı

### Clone

```bash
git clone https://github.com/jeaxwdd/jeax-ai.git
cd jeax-ai
```

### Web arayüzünü çalıştır

```bash
npm install
npm run dev
```

### Android uygulamasını derle

```bash
npm run build
npx cap sync android
cd android
./gradlew assembleRelease      # APK
./gradlew bundleRelease        # Play Store için AAB
```

Windows'ta Gradle wrapper `JAVA_HOME` çözemezse doğrudan çağır:

```bash
cd android
java -Dorg.gradle.appname=gradlew -classpath gradle/wrapper/gradle-wrapper.jar \
  org.gradle.wrapper.GradleWrapperMain assembleRelease --no-daemon
```

Çıktılar:

- `android/app/build/outputs/apk/release/app-release.apk`
- `android/app/build/outputs/bundle/release/app-release.aab`

### Cihaza kur

```bash
adb install -r android/app/build/outputs/apk/release/app-release.apk
adb shell am start -n com.jeax.yourownai/.MainActivity
```

## İzinler

Jeax AI izinleri yalnızca ilgili özellik gerektirdiği için ister. Her izin reddedilebilir, uygulamanın kalanı çalışmaya devam eder.

| İzin | Ne için |
|---|---|
| Mikrofon | Sesli sohbet, uyandırma kelimesi |
| Kamera | Kamera eylemi, QR/barkod tarama, yüz analizi |
| Telefon | Kişi adıyla arama başlatma |
| Rehber | "Annemi ara" komutunu numaraya çevirme |
| Konum | Şehir bazlı hava durumu |
| Bildirimler | WhatsApp bildirim sesi ve ön plan servisi |
| Bildirim erişimi | Gelen WhatsApp mesajlarını okuma (isteğe bağlı, varsayılan kapalı) |

Gerekli bir izin eksikse açılış ekranı yeniden görünür; kaldırılan izin sessizce yok sayılmaz.

## Gizlilik

- Gemini API anahtarı **yalnızca** cihazdaki `localStorage`'da saklanır. Google API uç noktası dışında hiçbir yere gönderilmez.
- Sohbet geçmişi ve hafıza cihazda kalır. `allowBackup` kapalıdır; yeniden kurulum temiz başlar.
- Ses tanıma Android sistem tanıyıcısını kullanır; bu uygulama ses yüklemez.
- Seslendirme tamamen çevrimdışıdır — hiçbir ses telefondan çıkmaz.
- Analitik yok, çökme raporu yok, Capacitor eklentileri dışında üçüncü taraf SDK yok.

Bildirim politikası: [`SECURITY.md`](SECURITY.md).

## Proje yapısı

```
src/                     React arayüzü, servisler, i18n
  components/            Ekranlar, modallar, katmanlar
  services/              Gemini, ses, konum, canlı veri, yetenekler
android/                 Capacitor Android projesi
  app/src/main/java/com/jeax/yourownai/
                         JeaxVoicePlugin, WakeWordService, WhatsAppNotificationService
  app/src/main/tts/    Piper ses modelleri (tr, en)
  app/src/main/sounds/ WhatsApp bildirim sesleri
  app/proguard-rules.pro R8 keep kuralları (sherpa-onnx zorunlu)
docs/                    Mimari ve sürüm notları
```

## Yol haritası

- [ ] Model üretirken akışlı seslendirme
- [ ] Ek Piper dilleri (İspanyolca, Almanca, Fransızca)
- [ ] Wear OS eşlik uygulaması
- [ ] İsteğe bağlı şifreli ayar yedeği

## Katkı

Issue ve pull request'ler memnuniyetle karşılanır. Lütfen önce [`CONTRIBUTING.md`](CONTRIBUTING.md) dosyasını oku.

- Issues: https://github.com/jeaxwdd/jeax-ai/issues
- Pull requests: https://github.com/jeaxwdd/jeax-ai/pulls
- Releases: https://github.com/jeaxwdd/jeax-ai/releases

## Lisans

[MIT Lisansı](LICENSE) ile yayınlanmıştır.

## Yasal not

Jeax AI bağımsız bir projedir; Google, Android, WhatsApp veya Meta ile bağlantılı, onlar tarafından desteklenen ya da sponsor olunan bir proje değildir. Gemini, Android ve WhatsApp ilgili sahiplerinin ticari markalarıdır. Kendi Google hesabına faturalanan API kullanımından sen sorumlusun.
