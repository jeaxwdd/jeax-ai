# Contributing to Jeax AI

Thanks for taking the time to contribute. This document explains how to propose a change, what the review looks for, and the conventions the codebase follows.

## Before you start

- Search existing issues and pull requests before opening a new one.
- For anything larger than a bug fix, open an issue first so the approach can be agreed on before you write code.
- Never include an API key, keystore, `keystore.properties`, or any personal data in an issue, commit, or pull request.

## Development setup

```bash
npm install
npm run dev          # web UI with hot reload
```

To run on a device:

```bash
npm run build
npx cap sync android
cd android && ./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

Requirements: Node.js 20+, JDK 17, Android SDK with API 36.

## What a good pull request looks like

1. **One concern per pull request.** A bug fix should not also reformat unrelated files.
2. **Explain the why.** The description should state the problem, the chosen approach, and what you verified.
3. **Verify on a device when the change touches native code.** A build that compiles is not proof that a permission flow, an audio path, or an intent works.
4. **Keep the diff readable.** Prefer small, focused commits over one large commit.
5. **Update documentation** when behaviour, permissions, or build steps change.

## Code conventions

- **JavaScript/React** — function components, hooks, no class components. Keep services in `src/services/` free of JSX. Run `npx oxlint src` before pushing.
- **Java** — one Capacitor plugin (`JeaxVoicePlugin`) owns the bridge. New native methods need a `@PluginMethod` annotation and a matching stub in `src/services/voice.js` for the web build.
- **Strings** — every user-facing string goes through `src/services/i18n.js` with both `tr` and `en` keys. A missing key falls back to Turkish, which is a bug.
- **ProGuard** — the `com.k2fsa.sherpa.onnx` keep rules in `android/app/proguard-rules.pro` are mandatory. Removing them causes a native crash in release builds only.
- **Permissions** — never add a permission without a feature that needs it, and never remove an existing capability to simplify a change.

## Commit messages

Use the imperative mood and a short scope:

```
voice: reuse the warmed AudioTrack to cut first-audio latency
permissions: report phone, contacts, location and notifications
whatsapp: lock read-aloud while notification sound is on
```

## Reporting a bug

Include:

- Device model and Android version
- App version (`versionName` / `versionCode`)
- Steps to reproduce
- Expected and actual behaviour
- Relevant `adb logcat` lines with any key or personal data removed

## Security issues

Do not open a public issue. Follow [`SECURITY.md`](SECURITY.md).

## License

By contributing you agree that your contribution is licensed under the [MIT License](LICENSE).
