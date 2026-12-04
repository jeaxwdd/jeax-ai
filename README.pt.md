<div align="center">
  <img src="banner.svg" alt="Jeax AI — sua IA, seu dispositivo, suas regras" width="100%" /> 

  > [!WARNING]
> **AVISO IMPORTANTE DE INSTALAÇÃO:** Para instalar este aplicativo, você deve desativar o **Google Play Protect** nas configurações do seu telefone. Como nosso aplicativo possui o recurso de **Leitor de Mensagens do WhatsApp**, o Google Play Protect o identifica incorretamente como um software nocivo.


  <h3>Sua IA. Seu dispositivo. Suas regras.</h3>

  <p><strong>Um assistente de IA móvel que conversa, fala e realmente opera seu telefone Android.</strong><br/>
  Traga sua própria chave da API Gemini. Todo o resto roda no dispositivo.</p>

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
    <img alt="Licença" src="https://img.shields.io/badge/licen%C3%A7a-MIT-22c55e" />
  </p>
</div>

<p align="center">
  <img src="demo.gif" alt="Jeax AI em um telefone Android real: chat, assistente de voz, capacidades e permissões" width="330" />
</p>

<p align="center"><em>Gravado em um dispositivo Android real. Interface em inglês; o turco é totalmente suportado.</em></p>

---

## O que é o Jeax AI?

Jeax AI é um **aplicativo Android construído com React + Capacitor** que transforma o telefone em um assistente mãos livres. Não é um invólucro de chat: uma camada nativa em Java dá ao assistente capacidades reais do dispositivo, e um motor de voz totalmente offline lê as respostas em voz alta sem enviar áudio para lugar nenhum.

Você fornece sua **chave da API Google Gemini**. O app a guarda localmente, escolhe o modelo com maior cota diária restante e troca automaticamente quando uma cota se esgota.

> Projeto independente. Google Gemini e Android são mencionados apenas para descrever integrações. Sem vínculo ou endosso do Google.

## Destaques

| | Recurso | O que faz |
|---|---|---|
| 💬 | **Chat Gemini com fallback de modelos** | Prioriza o modelo com maior cota diária, troca sozinho ao esgotar e volta ao primeiro todos os dias. |
| 🗣️ | **Voz no dispositivo** | sherpa-onnx + Piper lê respostas offline em turco e inglês. Primeiro áudio em **~0,5 s** graças ao modelo e à trilha de áudio pré-aquecidos. |
| 🎙️ | **Conversa por voz** | Transcrição ao vivo, proteção contra comandos truncados, continuidade mãos livres. |
| ⚡ | **22 ações do Android** | Abrir apps, ligar para um contato, escrever no WhatsApp, alarmes, lanterna, volume, mídia, câmera, QR/código de barras, análise facial, navegação, clima. |
| 📖 | **Leitura do WhatsApp** | Lê em voz alta as mensagens recebidas do WhatsApp com a voz local. |
| 🔔 | **Som de notificação do WhatsApp** | Avisa apenas que chegou uma notificação, nunca o conteúdo. Cooldown de dois minutos contra spam. |
| 🔒 | **Modos de WhatsApp mutuamente exclusivos** | Leitura e som de notificação nunca rodam juntos; a interface bloqueia o outro interruptor. |
| 🌤️ | **Clima ao vivo** | Dados do Open-Meteo resolvidos pela sua cidade, com localização do dispositivo e geocodificação reversa. |
| 🖼️ | **Compreensão de imagens** | Anexe uma foto e pergunte sobre ela (entrada visual, não geração). |
| 🧠 | **Personalização** | Persona editável, memória salva, interface em turco e inglês. |
| 🛡️ | **Privacidade local primeiro** | Chave e histórico ficam no dispositivo. Sem backend, sem analytics, sem conta. |

## Capturas de tela

<p align="center">
  <img src="home-en.png" alt="Tela inicial do Jeax AI" width="24%" />
  <img src="voice-listening-en.png" alt="Assistente de voz ouvindo" width="24%" />
  <img src="capabilities-en.png" alt="Tela de capacidades" width="24%" />
  <img src="permissions-en.png" alt="Tela de permissões" width="24%" />
</p>

<p align="center">
  <img src="settings-en.png" alt="Configurações do Jeax AI" width="24%" />
</p>

## Como funciona

```
Interface React 19 (Vite, Tailwind)
        │  ponte Capacitor
        ▼
JeaxVoicePlugin.java  ──►  SpeechRecognizer / AudioTrack / Intents
        │                  sherpa-onnx Piper TTS (offline)
        │                  LocationManager, NotificationListenerService
        ▼
API Gemini  ◄── sua chave, apenas no localStorage do dispositivo
```

- **Camada de interface** — componentes React, sem renderização no servidor, empacotados como recursos estáticos dentro do APK.
- **Camada de ponte** — um único plugin Capacitor expõe ~40 métodos nativos ao JavaScript.
- **Camada nativa** — reconhecimento de fala, reprodução PCM, intents, permissões, listener de notificações, localização.
- **Camada de voz** — modelos Piper vêm em `tts/`; regras keep do R8 protegem a superfície JNI.
- **Camada de dados** — histórico, memória e ajustes em `localStorage`; nada sai do telefone além da requisição Gemini que você dispara.

Mais detalhes: [`ARCHITECTURE.md`](ARCHITECTURE.md).

## Primeiros passos

### Requisitos

- Node.js 20+
- JDK 17
- Android SDK com plataforma API 36 e build tools
- Uma chave da API Gemini do [Google AI Studio](https://aistudio.google.com/app/apikey)

### Clone

```bash
git clone https://github.com/jeaxwdd/jeax-ai.git
cd jeax-ai
```

### Rodar a interface web

```bash
npm install
npm run dev
```

### Compilar o app Android

```bash
npm run build
npx cap sync android
cd android
./gradlew assembleRelease      # APK
./gradlew bundleRelease        # AAB para a Play Store
```

No Windows, se o wrapper do Gradle não resolver `JAVA_HOME`, invoque diretamente:

```bash
cd android
java -Dorg.gradle.appname=gradlew -classpath gradle/wrapper/gradle-wrapper.jar \
  org.gradle.wrapper.GradleWrapperMain assembleRelease --no-daemon
```

Saídas:

- `android/app/build/outputs/apk/release/app-release.apk`
- `android/app/build/outputs/bundle/release/app-release.aab`

### Instalar em um dispositivo

```bash
adb install -r android/app/build/outputs/apk/release/app-release.apk
adb shell am start -n com.jeax.yourownai/.MainActivity
```

## Permissões

O Jeax AI pede permissões apenas porque o recurso correspondente precisa delas. Qualquer uma pode ser negada e o resto do app continua funcionando.

| Permissão | Usada para |
|---|---|
| Microfone | Conversa por voz, palavra de ativação |
| Câmera | Ação de câmera, leitura de QR/código de barras, análise facial |
| Telefone | Iniciar chamada pelo nome do contato |
| Contatos | Resolver "ligue para a mamãe" em um número |
| Localização | Clima por cidade |
| Notificações | Som de notificação do WhatsApp e serviço em primeiro plano |
| Acesso a notificações | Ler mensagens recebidas do WhatsApp (opcional, desativado por padrão) |

A tela de boas-vindas reaparece quando falta uma permissão obrigatória, então uma permissão revogada nunca é ignorada em silêncio.

## Privacidade

- A chave da API Gemini é guardada **apenas** no `localStorage` do dispositivo. Nunca é enviada a outro lugar além do endpoint do Google.
- Histórico e memória ficam no dispositivo. `allowBackup` está desativado, então uma reinstalação começa limpa.
- O reconhecimento de fala usa o reconhecedor do sistema Android; este app não envia áudio.
- A síntese de voz é totalmente offline — nenhum áudio sai do telefone.
- Sem analytics, sem relatórios de falhas, sem SDKs de terceiros além dos plugins Capacitor.

Política: [`SECURITY.md`](SECURITY.md).

## Estrutura do projeto

```
src/                     Interface React, serviços, i18n
  components/            Telas, modais, camadas
  services/              Gemini, voz, localização, dados ao vivo, capacidades
android/                 Projeto Android do Capacitor
  app/src/main/java/com/jeax/yourownai/
                         JeaxVoicePlugin, WakeWordService, WhatsAppNotificationService
  app/src/main/tts/    Modelos de voz Piper (tr, en)
  app/src/main/sounds/ Sons de notificação do WhatsApp
  app/proguard-rules.pro Regras keep do R8 (sherpa-onnx é obrigatório)
docs/                    Arquitetura e notas de versão
```

## Roadmap

- [ ] TTS em streaming enquanto o modelo ainda gera
- [ ] Vozes Piper adicionais (espanhol, alemão, francês)
- [ ] Companheiro para Wear OS
- [ ] Backup criptografado opcional das configurações

## Contribuindo

Issues e pull requests são bem-vindos. Leia primeiro o [`CONTRIBUTING.md`](CONTRIBUTING.md).

- Issues: https://github.com/jeaxwdd/jeax-ai/issues
- Pull requests: https://github.com/jeaxwdd/jeax-ai/pulls
- Releases: https://github.com/jeaxwdd/jeax-ai/releases

## Licença

Publicado sob a [Licença MIT](LICENSE).

## Aviso legal

Jeax AI é um projeto independente e não é afiliado, endossado ou patrocinado pelo Google, Android, WhatsApp ou Meta. Gemini, Android e WhatsApp são marcas de seus respectivos proprietários. Você é responsável pelo uso da API cobrado na sua própria conta Google.
