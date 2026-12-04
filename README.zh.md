<div align="center">
  <img src="banner.svg" alt="Jeax AI — 你的 AI，你的设备，你的规则" width="100%" /> 

  > [!WARNING]
> **重要安装提示：** 要安装此应用程序，您必须在手机设置中禁用 **Google Play 保护机制 (Google Play Protect)**。由于我们的应用包含 **WhatsApp 消息阅读器** 功能，Google Play 保护机制会误将其识别为有害软件。


  <h3>你的 AI。你的设备。你的规则。</h3>

  <p><strong>一个能聊天、能说话、并且真正操作你的 Android 手机的移动 AI 助手。</strong><br/>
  自带 Gemini API 密钥，其余一切都在设备上运行。</p>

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
    <img alt="许可证" src="https://img.shields.io/badge/%E8%AE%B8%E5%8F%AF%E8%AF%81-MIT-22c55e" />
  </p>
</div>

<p align="center">
  <img src="demo.gif" alt="Jeax AI 在真实 Android 手机上：聊天、语音助手、能力与权限" width="330" />
</p>

<p align="center"><em>在真实 Android 设备上录制。界面为英文，完整支持土耳其语。</em></p>

---

## Jeax AI 是什么？

Jeax AI 是一个 **基于 React + Capacitor 的 Android 应用**，把手机变成免提助手。它不是一个简单的聊天外壳：原生 Java 层让助手真正具备设备能力，完全离线的语音引擎朗读回答，音频不会离开手机。

你提供自己的 **Google Gemini API 密钥**。应用把它保存在本地，优先选择当日剩余额度最高的模型，额度用尽时自动切换。

> 独立项目。提及 Google Gemini 与 Android 仅用于说明集成关系，与 Google 无隶属或背书关系。

## 亮点

| | 功能 | 说明 |
|---|---|---|
| 💬 | **带模型回退的 Gemini 聊天** | 优先使用当日额度最高的模型，额度耗尽自动切换，每天重置回首选模型。 |
| 🗣️ | **设备端语音** | sherpa-onnx + Piper 离线朗读土耳其语和英语回答。模型与音频通道预热后，首个声音约 **0.5 秒**。 |
| 🎙️ | **语音对话** | 实时转写、防止截断命令的保护、免提续聊。 |
| ⚡ | **22 项 Android 操作** | 打开应用、按联系人拨号、写 WhatsApp、闹钟、手电筒、音量、媒体、相机、二维码/条码、人脸分析、导航、天气。 |
| 📖 | **WhatsApp 朗读** | 用本地语音朗读收到的 WhatsApp 消息。 |
| 🔔 | **WhatsApp 通知音** | 只提示收到通知，绝不朗读内容。两分钟冷却防止刷屏。 |
| 🔒 | **WhatsApp 模式互斥** | 朗读与通知音不能同时运行，界面会锁定另一个开关。 |
| 🌤️ | **实时天气** | 由城市解析的 Open-Meteo 数据，支持设备定位与反向地理编码。 |
| 🖼️ | **图像理解** | 附加照片并就其提问（视觉输入，不是生成）。 |
| 🧠 | **个性化** | 可编辑人设、保存记忆、土耳其语/英语界面。 |
| 🛡️ | **本地优先隐私** | 密钥与历史留在设备上。无后端、无分析、无账号。 |

## 截图

<p align="center">
  <img src="home-en.png" alt="Jeax AI 主界面" width="24%" />
  <img src="voice-listening-en.png" alt="语音助手正在聆听" width="24%" />
  <img src="capabilities-en.png" alt="能力界面" width="24%" />
  <img src="permissions-en.png" alt="权限引导界面" width="24%" />
</p>

<p align="center">
  <img src="settings-en.png" alt="Jeax AI 设置" width="24%" />
</p>

## 工作原理

```
React 19 界面（Vite、Tailwind）
        │  Capacitor 桥接
        ▼
JeaxVoicePlugin.java  ──►  SpeechRecognizer / AudioTrack / Intents
        │                  sherpa-onnx Piper TTS（离线）
        │                  LocationManager、NotificationListenerService
        ▼
Gemini API  ◄── 你的密钥，仅存于设备 localStorage
```

- **界面层** — React 组件，无服务端渲染，作为静态资源打包进 APK。
- **桥接层** — 单个 Capacitor 插件向 JavaScript 暴露约 40 个原生方法。
- **原生层** — 语音识别、PCM 播放、Intent、权限、通知监听、定位。
- **语音层** — Piper 模型随 `tts/` 一起发布；R8 keep 规则保护 JNI 接口。
- **数据层** — 历史、记忆与设置存于 `localStorage`；除你触发的 Gemini 请求外，数据不离开手机。

更多细节：[`ARCHITECTURE.md`](ARCHITECTURE.md)。

## 快速开始

### 环境要求

- Node.js 20+
- JDK 17
- Android SDK（API 36 平台与 build tools）
- 来自 [Google AI Studio](https://aistudio.google.com/app/apikey) 的 Gemini API 密钥

### Clone

```bash
git clone https://github.com/jeaxwdd/jeax-ai.git
cd jeax-ai
```

### 运行 Web 界面

```bash
npm install
npm run dev
```

### 构建 Android 应用

```bash
npm run build
npx cap sync android
cd android
./gradlew assembleRelease      # APK
./gradlew bundleRelease        # Play Store 用 AAB
```

在 Windows 上如果 Gradle wrapper 无法解析 `JAVA_HOME`，可直接调用：

```bash
cd android
java -Dorg.gradle.appname=gradlew -classpath gradle/wrapper/gradle-wrapper.jar \
  org.gradle.wrapper.GradleWrapperMain assembleRelease --no-daemon
```

输出：

- `android/app/build/outputs/apk/release/app-release.apk`
- `android/app/build/outputs/bundle/release/app-release.aab`

### 安装到设备

```bash
adb install -r android/app/build/outputs/apk/release/app-release.apk
adb shell am start -n com.jeax.yourownai/.MainActivity
```

## 权限

Jeax AI 只在对应功能需要时请求权限。任何一项都可以拒绝，应用其余部分仍可正常工作。

| 权限 | 用途 |
|---|---|
| 麦克风 | 语音对话、唤醒词 |
| 相机 | 相机操作、二维码/条码扫描、人脸分析 |
| 电话 | 按联系人姓名拨号 |
| 联系人 | 把“给妈妈打电话”解析为号码 |
| 位置 | 城市级天气 |
| 通知 | WhatsApp 通知音与前台服务 |
| 通知访问 | 读取收到的 WhatsApp 消息（可选，默认关闭） |

缺少必需权限时引导界面会再次出现，被撤销的权限不会被静默忽略。

## 隐私

- Gemini API 密钥**仅**保存在设备的 `localStorage` 中，除 Google API 端点外不会发送到任何地方。
- 聊天历史与记忆留在设备上。`allowBackup` 已关闭，重装即为全新状态。
- 语音识别使用 Android 系统识别器；本应用不上传音频。
- 语音合成完全离线——没有任何音频离开手机。
- 无分析、无崩溃上报，除 Capacitor 插件外无第三方 SDK。

披露政策：[`SECURITY.md`](SECURITY.md)。

## 项目结构

```
src/                     React 界面、服务、i18n
  components/            页面、弹窗、覆盖层
  services/              Gemini、语音、定位、实时数据、能力
android/                 Capacitor Android 工程
  app/src/main/java/com/jeax/yourownai/
                         JeaxVoicePlugin、WakeWordService、WhatsAppNotificationService
  app/src/main/tts/    Piper 语音模型（tr、en）
  app/src/main/sounds/ WhatsApp 通知音
  app/proguard-rules.pro R8 keep 规则（sherpa-onnx 为必需）
docs/                    架构与发布说明
```

## 路线图

- [ ] 模型生成时流式朗读
- [ ] 更多 Piper 语音（西班牙语、德语、法语）
- [ ] Wear OS 配套应用
- [ ] 可选的加密设置备份

## 贡献

欢迎提交 issue 与 pull request。请先阅读 [`CONTRIBUTING.md`](CONTRIBUTING.md)。

- Issues: https://github.com/jeaxwdd/jeax-ai/issues
- Pull requests: https://github.com/jeaxwdd/jeax-ai/pulls
- Releases: https://github.com/jeaxwdd/jeax-ai/releases

## 许可证

基于 [MIT 许可证](LICENSE) 发布。

## 免责声明

Jeax AI 是独立项目，与 Google、Android、WhatsApp 或 Meta 无隶属、背书或赞助关系。Gemini、Android 与 WhatsApp 是各自所有者的商标。你需对自己 Google 账户产生的 API 费用负责。
