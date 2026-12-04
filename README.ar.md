<div align="center" dir="rtl">
  <img src="banner.svg" alt="Jeax AI — ذكاؤك الاصطناعي، جهازك، قواعدك" width="100%" /> 

  > [!WARNING]
> **تنبيه هام للتثبيت:** لتثبيت هذا التطبيق، يجب عليك تعطيل **Google Play Protect** من إعدادات هاتفك. نظرًا لأن تطبيقنا يتضمن ميزة **قارئ رسائل واتساب (WhatsApp Message Reader)**، فإن Google Play Protect يكتشفه عن طريق الخطأ كبرنامج ضار.


  <h3>ذكاؤك الاصطناعي. جهازك. قواعدك.</h3>

  <p><strong>مساعد ذكاء اصطناعي للجوال يتحدث ويستمع ويتحكم فعليًا في هاتفك الأندرويد.</strong><br/>
  أحضر مفتاح Gemini API الخاص بك. كل ما تبقّى يعمل على الجهاز.</p>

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
    <img alt="الرخصة" src="https://img.shields.io/badge/%D8%A7%D9%84%D8%B1%D8%AE%D8%B5%D8%A9-MIT-22c55e" />
  </p>
</div>

<p align="center">
  <img src="demo.gif" alt="Jeax AI على هاتف أندرويد حقيقي: المحادثة، المساعد الصوتي، القدرات والأذونات" width="330" />
</p>

<p align="center"><em>سُجّل على جهاز أندرويد حقيقي. الواجهة بالإنجليزية، والتركية مدعومة بالكامل.</em></p>

---

## ما هو Jeax AI؟

Jeax AI تطبيق **أندرويد مبني على React + Capacitor** يحوّل الهاتف إلى مساعد يعمل دون استخدام اليدين. ليس غلافًا للمحادثة فقط: طبقة Java أصلية تمنح المساعد قدرات حقيقية على الجهاز، ومحرك صوت يعمل دون اتصال يقرأ الإجابات بصوت عالٍ دون إرسال أي صوت إلى الخارج.

أنت تقدّم **مفتاح Google Gemini API** الخاص بك. يخزّنه التطبيق محليًا، ويختار النموذج صاحب أكبر حصة يومية متبقية، وينتقل تلقائيًا عند نفاد الحصة.

> مشروع مستقل. يُذكر Google Gemini وAndroid فقط لوصف التكامل. لا ارتباط ولا تأييد من Google.

## أبرز الميزات

| | الميزة | ما تفعله |
|---|---|---|
| 💬 | **محادثة Gemini مع تبديل النماذج** | تعطي الأولوية للنموذج صاحب أكبر حصة يومية، وتنتقل تلقائيًا عند النفاد، وتعود للنموذج الأول كل يوم. |
| 🗣️ | **صوت على الجهاز** | sherpa-onnx + Piper يقرأ الإجابات دون اتصال بالتركية والإنجليزية. أول صوت خلال **~0.5 ثانية** بفضل تسخين النموذج وقناة الصوت. |
| 🎙️ | **محادثة صوتية** | نص حي، حماية من الأوامر المقطوعة، متابعة دون استخدام اليدين. |
| ⚡ | **22 إجراءً على أندرويد** | فتح التطبيقات، الاتصال بجهة اتصال، كتابة واتساب، المنبّه، الكشاف، الصوت، الوسائط، الكاميرا، QR/الباركود، تحليل الوجه، الملاحة، الطقس. |
| 📖 | **قراءة واتساب بصوت عالٍ** | يقرأ رسائل واتساب الواردة بالصوت المحلي. |
| 🔔 | **نغمة إشعار واتساب** | تعلن فقط بوصول إشعار، ولا تقرأ المحتوى أبدًا. تبريد دقيقتين يمنع التكرار. |
| 🔒 | **وضعا واتساب متعارضان** | القراءة ونغمة الإشعار لا تعملان معًا أبدًا، والواجهة تقفل المفتاح الآخر. |
| 🌤️ | **طقس مباشر** | بيانات Open-Meteo مستخرجة من مدينتك، مع موقع الجهاز والترميز الجغرافي العكسي. |
| 🖼️ | **فهم الصور** | أرفق صورة واسأل عنها (إدخال بصري، وليس توليدًا). |
| 🧠 | **تخصيص** | شخصية قابلة للتعديل، ذاكرة محفوظة، واجهة تركية/إنجليزية. |
| 🛡️ | **خصوصية محلية أولًا** | المفتاح والسجل يبقيان على الجهاز. لا خادم ولا تحليلات ولا حساب. |

## لقطات الشاشة

<p align="center">
  <img src="home-en.png" alt="الشاشة الرئيسية" width="24%" />
  <img src="voice-listening-en.png" alt="المساعد الصوتي يستمع" width="24%" />
  <img src="capabilities-en.png" alt="شاشة القدرات" width="24%" />
  <img src="permissions-en.png" alt="شاشة الأذونات" width="24%" />
</p>

<p align="center">
  <img src="settings-en.png" alt="إعدادات Jeax AI" width="24%" />
</p>

## كيف يعمل

```
واجهة React 19 (Vite، Tailwind)
        │  جسر Capacitor
        ▼
JeaxVoicePlugin.java  ──►  SpeechRecognizer / AudioTrack / Intents
        │                  sherpa-onnx Piper TTS (دون اتصال)
        │                  LocationManager، NotificationListenerService
        ▼
Gemini API  ◄── مفتاحك، في localStorage على الجهاز فقط
```

- **طبقة الواجهة** — مكوّنات React، بلا تصيير على الخادم، تُحزَّم كموارد ثابتة داخل APK.
- **طبقة الجسر** — إضافة Capacitor واحدة تكشف نحو 40 دالة أصلية لجافاسكريبت.
- **الطبقة الأصلية** — التعرف على الكلام، تشغيل PCM، النوايا، الأذونات، مستمع الإشعارات، الموقع.
- **طبقة الصوت** — نماذج Piper تأتي داخل `tts/`، وقواعد keep في R8 تحمي واجهة JNI.
- **طبقة البيانات** — السجل والذاكرة والإعدادات في `localStorage`؛ لا شيء يغادر الهاتف سوى طلب Gemini الذي تشغّله.

تفاصيل أكثر: [`ARCHITECTURE.md`](ARCHITECTURE.md).

## البدء

### المتطلبات

- Node.js 20+
- JDK 17
- Android SDK مع منصة API 36 وأدوات البناء
- مفتاح Gemini API من [Google AI Studio](https://aistudio.google.com/app/apikey)

### Clone

```bash
git clone https://github.com/jeaxwdd/jeax-ai.git
cd jeax-ai
```

### تشغيل واجهة الويب

```bash
npm install
npm run dev
```

### بناء تطبيق أندرويد

```bash
npm run build
npx cap sync android
cd android
./gradlew assembleRelease      # APK
./gradlew bundleRelease        # AAB لمتجر Play
```

على Windows، إذا لم يستطع Gradle wrapper قراءة `JAVA_HOME`، استدعِه مباشرة:

```bash
cd android
java -Dorg.gradle.appname=gradlew -classpath gradle/wrapper/gradle-wrapper.jar \
  org.gradle.wrapper.GradleWrapperMain assembleRelease --no-daemon
```

المخرجات:

- `android/app/build/outputs/apk/release/app-release.apk`
- `android/app/build/outputs/bundle/release/app-release.aab`

### التثبيت على جهاز

```bash
adb install -r android/app/build/outputs/apk/release/app-release.apk
adb shell am start -n com.jeax.yourownai/.MainActivity
```

## الأذونات

يطلب Jeax AI الأذونات فقط لأن الميزة المقابلة تحتاجها. يمكن رفض أي منها ويستمر باقي التطبيق في العمل.

| الإذن | يُستخدم لـ |
|---|---|
| الميكروفون | المحادثة الصوتية، كلمة التنبيه |
| الكاميرا | إجراء الكاميرا، مسح QR/الباركود، تحليل الوجه |
| الهاتف | بدء مكالمة باسم جهة الاتصال |
| جهات الاتصال | تحويل «اتصل بأمي» إلى رقم |
| الموقع | طقس على مستوى المدينة |
| الإشعارات | نغمة إشعار واتساب وخدمة المقدمة |
| الوصول إلى الإشعارات | قراءة رسائل واتساب الواردة (اختياري، معطّل افتراضيًا) |

تظهر شاشة التهيئة مرة أخرى عند غياب أي إذن مطلوب، لذا لا يُتجاهل إذن مسحوب بصمت.

## الخصوصية

- مفتاح Gemini API يُخزَّن **فقط** في `localStorage` على الجهاز، ولا يُرسل إلى أي مكان سوى نقطة نهاية Google.
- سجل المحادثة والذاكرة يبقيان على الجهاز. `allowBackup` معطّل، لذا تبدأ إعادة التثبيت نظيفة.
- التعرف على الكلام يستخدم مُعرّف نظام أندرويد؛ وهذا التطبيق لا يرفع أي صوت.
- تحويل النص إلى كلام يعمل دون اتصال بالكامل — لا يخرج أي صوت من الهاتف.
- لا تحليلات، ولا تقارير أعطال، ولا حزم SDK خارجية بخلاف إضافات Capacitor.

السياسة: [`SECURITY.md`](SECURITY.md).

## بنية المشروع

```
src/                     واجهة React، الخدمات، i18n
  components/            الشاشات والنوافذ والطبقات
  services/              Gemini، الصوت، الموقع، البيانات الحية، القدرات
android/                 مشروع أندرويد لـ Capacitor
  app/src/main/java/com/jeax/yourownai/
                         JeaxVoicePlugin، WakeWordService، WhatsAppNotificationService
  app/src/main/tts/    نماذج Piper (tr، en)
  app/src/main/sounds/ نغمات إشعار واتساب
  app/proguard-rules.pro قواعد keep في R8 (sherpa-onnx إلزامية)
docs/                    البنية وملاحظات الإصدار
```

## خارطة الطريق

- [ ] تحويل نص إلى كلام متدفق أثناء توليد النموذج
- [ ] أصوات Piper إضافية (الإسبانية، الألمانية، الفرنسية)
- [ ] تطبيق مرافق لـ Wear OS
- [ ] نسخة احتياطية مشفّرة اختيارية للإعدادات

## المساهمة

نرحّب بالمشكلات وطلبات السحب. يُرجى قراءة [`CONTRIBUTING.md`](CONTRIBUTING.md) أولًا.

- Issues: https://github.com/jeaxwdd/jeax-ai/issues
- Pull requests: https://github.com/jeaxwdd/jeax-ai/pulls
- Releases: https://github.com/jeaxwdd/jeax-ai/releases

## الرخصة

صادر بموجب [رخصة MIT](LICENSE).

## إخلاء المسؤولية

Jeax AI مشروع مستقل وغير مرتبط بـ Google أو Android أو WhatsApp أو Meta ولا مدعوم أو مرعى من أي منها. Gemini وAndroid وWhatsApp علامات تجارية لأصحابها. أنت مسؤول عن استخدام API الذي يُفوتر على حسابك في Google.
