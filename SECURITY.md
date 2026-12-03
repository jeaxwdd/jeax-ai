# Security Policy

## Supported versions

| Version | Supported |
|---|---|
| 1.3.x | Yes |
| < 1.3 | No |

## Reporting a vulnerability

Please **do not** open a public issue for a security problem.

Report it privately through GitHub's *Security → Report a vulnerability* advisory form on this repository. Include:

- A description of the issue and its impact
- Steps to reproduce, or a proof of concept
- The affected version (`versionName` / `versionCode`)
- Device model and Android version, if relevant

You can expect an initial response within a few days. Please allow reasonable time for a fix before any public disclosure.

## Scope

In scope:

- The Android application and its native plugin layer
- The React web layer and its services
- The Capacitor bridge and permission handling
- Build and release configuration that could leak secrets

Out of scope:

- Vulnerabilities in Google Gemini, Android, WhatsApp, or third-party libraries — report those upstream
- Issues that require a rooted device or physical access to an unlocked phone
- Denial of service through unrealistic input sizes

## Handling of secrets

This project never ships credentials.

- The Gemini API key is entered by the user and stored only in the device's `localStorage`.
- Signing material (`*.jks`, `keystore.properties`) is excluded by `.gitignore` and must never be committed.
- No backend, no analytics endpoint, and no telemetry are used, so there is no server-side secret to leak.

If you find a committed key or keystore in the repository history, report it privately and rotate the credential immediately.

## Permissions

The app requests microphone, camera, phone, contacts, location, notifications, and optionally notification access. Each is tied to a visible feature and can be denied. A change that adds a permission without a corresponding feature, or that silently widens an existing one, will be rejected in review.
