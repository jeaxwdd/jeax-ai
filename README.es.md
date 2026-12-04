<div align="center">
  <img src="banner.svg" alt="Jeax AI — tu IA, tu dispositivo, tus reglas" width="100%" /> 

  > [!WARNING]
> **AVISO IMPORTANTE DE INSTALACIÓN:** Para instalar esta aplicación, debes desactivar **Google Play Protect** en los ajustes de tu teléfono. Debido a que nuestra aplicación incluye una función de **Lector de Mensajes de WhatsApp**, Google Play Protect la detecta erróneamente como software malicioso.


  <h3>Tu IA. Tu dispositivo. Tus reglas.</h3>

  <p><strong>Un asistente de IA móvil que conversa, habla y realmente controla tu teléfono Android.</strong><br/>
  Trae tu propia clave de API de Gemini. Todo lo demás se ejecuta en el dispositivo.</p>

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
    <img alt="Licencia" src="https://img.shields.io/badge/licencia-MIT-22c55e" />
  </p>
</div>

<p align="center">
  <img src="demo.gif" alt="Jeax AI en un teléfono Android real: chat, asistente de voz, capacidades y permisos" width="330" />
</p>

<p align="center"><em>Grabado en un dispositivo Android real. La interfaz se muestra en inglés; el turco es totalmente compatible.</em></p>

---

## ¿Qué es Jeax AI?

Jeax AI es una **aplicación Android construida con React + Capacitor** que convierte un teléfono en un asistente manos libres. No es un simple envoltorio de chat: una capa nativa en Java le da al asistente capacidades reales del dispositivo, y un motor de voz totalmente offline lee las respuestas en voz alta sin enviar audio a ninguna parte.

Tú aportas tu **clave de API de Google Gemini**. La app la guarda localmente, elige el modelo con mejor cuota diaria restante y cambia automáticamente cuando una cuota se agota.

> Proyecto independiente. Google Gemini y Android se mencionan solo para describir integraciones. No está afiliado ni respaldado por Google.

## Destacados

| | Función | Qué hace |
|---|---|---|
| 💬 | **Chat Gemini con respaldo de modelos** | Prioriza el modelo con mayor cuota diaria, cambia solo al agotarse y vuelve al primero cada día. |
| 🗣️ | **Voz en el dispositivo** | sherpa-onnx + Piper lee respuestas offline en turco e inglés. Primer audio en **~0,5 s** gracias al modelo y canal de audio precalentados. |
| 🎙️ | **Conversación por voz** | Transcripción en vivo, protección contra comandos truncados, seguimiento manos libres. |
| ⚡ | **22 acciones de Android** | Abrir apps, llamar a un contacto, redactar WhatsApp, alarmas, linterna, volumen, multimedia, cámara, QR/código de barras, análisis facial, navegación, clima. |
| 📖 | **Lectura de WhatsApp** | Lee en voz alta los mensajes entrantes de WhatsApp con la voz local. |
| 🔔 | **Sonido de notificación de WhatsApp** | Solo anuncia que llegó una notificación, nunca el contenido. Enfriamiento de dos minutos contra spam. |
| 🔒 | **Modos de WhatsApp mutuamente excluyentes** | Lectura y sonido de notificación nunca funcionan a la vez; la interfaz bloquea el otro interruptor. |
| 🌤️ | **Clima en vivo** | Datos de Open-Meteo resueltos desde tu ciudad, con ubicación del dispositivo y geocodificación inversa. |
| 🖼️ | **Comprensión de imágenes** | Adjunta una foto y pregunta sobre ella (entrada visual, no generación). |
| 🧠 | **Personalización** | Persona editable, memoria guardada, interfaz en turco e inglés. |
| 🛡️ | **Privacidad local primero** | La clave y el historial se quedan en el dispositivo. Sin backend, sin analítica, sin cuenta. |

## Capturas

<p align="center">
  <img src="home-en.png" alt="Pantalla principal de Jeax AI" width="24%" />
  <img src="voice-listening-en.png" alt="Asistente de voz escuchando" width="24%" />
  <img src="capabilities-en.png" alt="Pantalla de capacidades" width="24%" />
  <img src="permissions-en.png" alt="Pantalla de permisos" width="24%" />
</p>

<p align="center">
  <img src="settings-en.png" alt="Ajustes de Jeax AI" width="24%" />
</p>

## Cómo funciona

```
Interfaz React 19 (Vite, Tailwind)
        │  puente Capacitor
        ▼
JeaxVoicePlugin.java  ──►  SpeechRecognizer / AudioTrack / Intents
        │                  sherpa-onnx Piper TTS (offline)
        │                  LocationManager, NotificationListenerService
        ▼
API de Gemini  ◄── tu clave, solo en el localStorage del dispositivo
```

- **Capa de interfaz** — componentes React, sin renderizado en servidor, empaquetados como recursos estáticos dentro del APK.
- **Capa puente** — un único plugin de Capacitor expone ~40 métodos nativos a JavaScript.
- **Capa nativa** — reconocimiento de voz, reproducción PCM, intents, permisos, listener de notificaciones, ubicación.
- **Capa de voz** — los modelos Piper viajan dentro de `tts/`; las reglas keep de R8 protegen la superficie JNI.
- **Capa de datos** — historial, memoria y ajustes en `localStorage`; nada sale del teléfono salvo la petición a Gemini que tú provocas.

Más detalle: [`ARCHITECTURE.md`](ARCHITECTURE.md).

## Primeros pasos

### Requisitos

- Node.js 20+
- JDK 17
- Android SDK con plataforma API 36 y build tools
- Una clave de API de Gemini desde [Google AI Studio](https://aistudio.google.com/app/apikey)

### Clone

```bash
git clone https://github.com/jeaxwdd/jeax-ai.git
cd jeax-ai
```

### Ejecutar la interfaz web

```bash
npm install
npm run dev
```

### Compilar la app Android

```bash
npm run build
npx cap sync android
cd android
./gradlew assembleRelease      # APK
./gradlew bundleRelease        # AAB para Play Store
```

En Windows, si el wrapper de Gradle no resuelve `JAVA_HOME`, invócalo directamente:

```bash
cd android
java -Dorg.gradle.appname=gradlew -classpath gradle/wrapper/gradle-wrapper.jar \
  org.gradle.wrapper.GradleWrapperMain assembleRelease --no-daemon
```

Salidas:

- `android/app/build/outputs/apk/release/app-release.apk`
- `android/app/build/outputs/bundle/release/app-release.aab`

### Instalar en un dispositivo

```bash
adb install -r android/app/build/outputs/apk/release/app-release.apk
adb shell am start -n com.jeax.yourownai/.MainActivity
```

## Permisos

Jeax AI pide permisos solo porque la función correspondiente los necesita. Cada uno puede denegarse y el resto de la app sigue funcionando.

| Permiso | Para qué |
|---|---|
| Micrófono | Conversación por voz, palabra de activación |
| Cámara | Acción de cámara, escaneo QR/código de barras, análisis facial |
| Teléfono | Iniciar una llamada por nombre de contacto |
| Contactos | Resolver "llama a mamá" a un número |
| Ubicación | Clima a nivel de ciudad |
| Notificaciones | Sonido de notificación de WhatsApp y servicio en primer plano |
| Acceso a notificaciones | Leer mensajes entrantes de WhatsApp (opcional, desactivado por defecto) |

La pantalla de bienvenida reaparece cuando falta un permiso obligatorio, así que un permiso revocado nunca se ignora en silencio.

## Privacidad

- La clave de API de Gemini se guarda **solo** en el `localStorage` del dispositivo. Nunca se envía a otro sitio que no sea el endpoint de Google.
- El historial y la memoria se quedan en el dispositivo. `allowBackup` está desactivado, así que una reinstalación empieza limpia.
- El reconocimiento de voz usa el reconocedor del sistema Android; esta app no sube audio.
- La síntesis de voz es totalmente offline — ningún audio sale del teléfono.
- Sin analítica, sin informes de fallos, sin SDK de terceros más allá de los plugins de Capacitor.

Política de divulgación: [`SECURITY.md`](SECURITY.md).

## Estructura del proyecto

```
src/                     Interfaz React, servicios, i18n
  components/            Pantallas, modales, capas
  services/              Gemini, voz, ubicación, datos en vivo, capacidades
android/                 Proyecto Android de Capacitor
  app/src/main/java/com/jeax/yourownai/
                         JeaxVoicePlugin, WakeWordService, WhatsAppNotificationService
  app/src/main/tts/    Modelos de voz Piper (tr, en)
  app/src/main/sounds/ Sonidos de notificación de WhatsApp
  app/proguard-rules.pro Reglas keep de R8 (sherpa-onnx es obligatorio)
docs/                    Arquitectura y notas de versión
```

## Hoja de ruta

- [ ] TTS en streaming mientras el modelo aún genera
- [ ] Voces Piper adicionales (español, alemán, francés)
- [ ] Compañero para Wear OS
- [ ] Copia de seguridad cifrada opcional de los ajustes

## Contribuir

Issues y pull requests son bienvenidos. Lee primero [`CONTRIBUTING.md`](CONTRIBUTING.md).

- Issues: https://github.com/jeaxwdd/jeax-ai/issues
- Pull requests: https://github.com/jeaxwdd/jeax-ai/pulls
- Releases: https://github.com/jeaxwdd/jeax-ai/releases

## Licencia

Publicado bajo la [Licencia MIT](LICENSE).

## Aviso legal

Jeax AI es un proyecto independiente y no está afiliado, respaldado ni patrocinado por Google, Android, WhatsApp o Meta. Gemini, Android y WhatsApp son marcas de sus respectivos propietarios. Eres responsable del uso de la API facturado a tu propia cuenta de Google.
