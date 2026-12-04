<div align="center">
  <img src="banner.svg" alt="Jeax AI — твой ИИ, твоё устройство, твои правила" width="100%" /> 

  > [!WARNING]
> **ВАЖНОЕ УВЕДОМЛЕНИЕ ОБ УСТАНОВКЕ:** Чтобы установить это приложение, необходимо отключить **Google Play Защиту (Google Play Protect)** в настройках телефона. Поскольку в приложении есть функция **чтения сообщений WhatsApp**, Google Play Защита ошибочно определяет его как вредоносное ПО.


  <h3>Твой ИИ. Твоё устройство. Твои правила.</h3>

  <p><strong>Мобильный ИИ-ассистент, который общается, говорит и действительно управляет твоим Android-телефоном.</strong><br/>
  Принеси свой ключ Gemini API. Всё остальное работает на устройстве.</p>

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
    <img alt="Лицензия" src="https://img.shields.io/badge/%D0%BB%D0%B8%D1%86%D0%B5%D0%BD%D0%B7%D0%B8%D1%8F-MIT-22c55e" />
  </p>
</div>

<p align="center">
  <img src="demo.gif" alt="Jeax AI на реальном Android-телефоне: чат, голосовой ассистент, возможности и разрешения" width="330" />
</p>

<p align="center"><em>Записано на реальном Android-устройстве. Интерфейс на английском; турецкий поддерживается полностью.</em></p>

---

## Что такое Jeax AI?

Jeax AI — это **Android-приложение на React + Capacitor**, превращающее телефон в ассистента для работы без рук. Это не обёртка над чатом: нативный слой на Java даёт ассистенту реальные возможности устройства, а полностью офлайн-движок речи читает ответы вслух, не отправляя аудио наружу.

Вы предоставляете свой **ключ Google Gemini API**. Приложение хранит его локально, выбирает модель с наибольшей оставшейся дневной квотой и автоматически переключается при её исчерпании.

> Независимый проект. Google Gemini и Android упомянуты только для описания интеграций. Нет связи с Google и одобрения с их стороны.

## Возможности

| | Функция | Что делает |
|---|---|---|
| 💬 | **Чат Gemini с резервными моделями** | Приоритет модели с наибольшей дневной квотой, автопереключение при исчерпании, ежедневный возврат к первой. |
| 🗣️ | **Речь на устройстве** | sherpa-onnx + Piper читает ответы офлайн на турецком и английском. Первый звук за **~0,5 с** благодаря прогреву модели и аудиотракта. |
| 🎙️ | **Голосовой диалог** | Живая расшифровка, защита от обрезанных команд, продолжение без рук. |
| ⚡ | **22 действия Android** | Открытие приложений, звонок контакту, сообщение WhatsApp, будильник, фонарик, громкость, медиа, камера, QR/штрихкод, анализ лица, навигация, погода. |
| 📖 | **Чтение WhatsApp** | Читает входящие сообщения WhatsApp локальным голосом. |
| 🔔 | **Звук уведомления WhatsApp** | Сообщает только о приходе уведомления, никогда не читает содержимое. Двухминутная пауза против спама. |
| 🔒 | **Взаимоисключающие режимы WhatsApp** | Чтение и звук уведомления никогда не работают одновременно; интерфейс блокирует второй переключатель. |
| 🌤️ | **Погода в реальном времени** | Данные Open-Meteo по вашему городу, с геолокацией устройства и обратным геокодированием. |
| 🖼️ | **Понимание изображений** | Прикрепите фото и спросите о нём (визуальный ввод, не генерация). |
| 🧠 | **Персонализация** | Редактируемая персона, сохранённая память, турецкий/английский интерфейс. |
| 🛡️ | **Приватность прежде всего** | Ключ и история остаются на устройстве. Без сервера, аналитики и аккаунта. |

## Скриншоты

<p align="center">
  <img src="home-en.png" alt="Главный экран Jeax AI" width="24%" />
  <img src="voice-listening-en.png" alt="Голосовой ассистент слушает" width="24%" />
  <img src="capabilities-en.png" alt="Экран возможностей" width="24%" />
  <img src="permissions-en.png" alt="Экран разрешений" width="24%" />
</p>

<p align="center">
  <img src="settings-en.png" alt="Настройки Jeax AI" width="24%" />
</p>

## Как это работает

```
Интерфейс React 19 (Vite, Tailwind)
        │  мост Capacitor
        ▼
JeaxVoicePlugin.java  ──►  SpeechRecognizer / AudioTrack / Intents
        │                  sherpa-onnx Piper TTS (офлайн)
        │                  LocationManager, NotificationListenerService
        ▼
Gemini API  ◄── ваш ключ, только в localStorage устройства
```

- **Слой интерфейса** — компоненты React, без серверного рендеринга, упакованы как статические ресурсы в APK.
- **Слой моста** — один плагин Capacitor открывает JavaScript около 40 нативных методов.
- **Нативный слой** — распознавание речи, воспроизведение PCM, intents, разрешения, слушатель уведомлений, геолокация.
- **Голосовой слой** — модели Piper поставляются в `tts/`; правила keep в R8 защищают JNI-поверхность.
- **Слой данных** — история, память и настройки в `localStorage`; ничего не покидает телефон, кроме запроса к Gemini, который вы запускаете.

Подробнее: [`ARCHITECTURE.md`](ARCHITECTURE.md).

## Начало работы

### Требования

- Node.js 20+
- JDK 17
- Android SDK с платформой API 36 и build tools
- Ключ Gemini API из [Google AI Studio](https://aistudio.google.com/app/apikey)

### Clone

```bash
git clone https://github.com/jeaxwdd/jeax-ai.git
cd jeax-ai
```

### Запуск веб-интерфейса

```bash
npm install
npm run dev
```

### Сборка Android-приложения

```bash
npm run build
npx cap sync android
cd android
./gradlew assembleRelease      # APK
./gradlew bundleRelease        # AAB для Play Store
```

В Windows, если Gradle wrapper не находит `JAVA_HOME`, вызовите напрямую:

```bash
cd android
java -Dorg.gradle.appname=gradlew -classpath gradle/wrapper/gradle-wrapper.jar \
  org.gradle.wrapper.GradleWrapperMain assembleRelease --no-daemon
```

Результаты:

- `android/app/build/outputs/apk/release/app-release.apk`
- `android/app/build/outputs/bundle/release/app-release.aab`

### Установка на устройство

```bash
adb install -r android/app/build/outputs/apk/release/app-release.apk
adb shell am start -n com.jeax.yourownai/.MainActivity
```

## Разрешения

Jeax AI запрашивает разрешения только потому, что они нужны соответствующей функции. Любое можно отклонить, остальное приложение продолжит работать.

| Разрешение | Для чего |
|---|---|
| Микрофон | Голосовой чат, слово активации |
| Камера | Действие камеры, сканирование QR/штрихкода, анализ лица |
| Телефон | Звонок по имени контакта |
| Контакты | Преобразование «позвони маме» в номер |
| Геолокация | Погода по городу |
| Уведомления | Звук уведомления WhatsApp и foreground-сервис |
| Доступ к уведомлениям | Чтение входящих сообщений WhatsApp (опционально, по умолчанию выключено) |

Экран онбординга появляется снова, если не хватает обязательного разрешения, поэтому отозванное разрешение не игнорируется молча.

## Приватность

- Ключ Gemini API хранится **только** в `localStorage` устройства и не отправляется никуда, кроме endpoint Google.
- История чата и память остаются на устройстве. `allowBackup` отключён, поэтому переустановка начинается с чистого листа.
- Распознавание речи использует системный распознаватель Android; приложение не загружает аудио.
- Синтез речи полностью офлайн — ни один звук не покидает телефон.
- Без аналитики, без отчётов о сбоях, без сторонних SDK кроме плагинов Capacitor.

Политика: [`SECURITY.md`](SECURITY.md).

## Структура проекта

```
src/                     Интерфейс React, сервисы, i18n
  components/            Экраны, модальные окна, оверлеи
  services/              Gemini, голос, геолокация, живые данные, возможности
android/                 Android-проект Capacitor
  app/src/main/java/com/jeax/yourownai/
                         JeaxVoicePlugin, WakeWordService, WhatsAppNotificationService
  app/src/main/tts/    Голосовые модели Piper (tr, en)
  app/src/main/sounds/ Звуки уведомлений WhatsApp
  app/proguard-rules.pro Правила keep R8 (sherpa-onnx обязательны)
docs/                    Архитектура и заметки о выпуске
```

## Планы

- [ ] Потоковый TTS во время генерации модели
- [ ] Дополнительные голоса Piper (испанский, немецкий, французский)
- [ ] Компаньон для Wear OS
- [ ] Опциональный зашифрованный бэкап настроек

## Участие

Issues и pull requests приветствуются. Сначала прочитайте [`CONTRIBUTING.md`](CONTRIBUTING.md).

- Issues: https://github.com/jeaxwdd/jeax-ai/issues
- Pull requests: https://github.com/jeaxwdd/jeax-ai/pulls
- Releases: https://github.com/jeaxwdd/jeax-ai/releases

## Лицензия

Распространяется по [лицензии MIT](LICENSE).

## Отказ от ответственности

Jeax AI — независимый проект, не связанный с Google, Android, WhatsApp или Meta и не поддерживаемый ими. Gemini, Android и WhatsApp — товарные знаки соответствующих владельцев. Вы отвечаете за использование API, оплачиваемое с вашего аккаунта Google.
