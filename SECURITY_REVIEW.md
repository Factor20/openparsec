# Security review of OpenParsec (upstream commit 666ed02)

Reviewed 2026-12-06 before forking. Upstream: https://github.com/NearFrame/OpenParsec (same releases as hugeBlack/OpenParsec).

## Verdict

No malware, tracking, or data leaks found. The app talks only to Parsec's own servers and to your own computers. Safe to install for personal use, with the notes below.

## What was checked

| Area | Finding |
| --- | --- |
| Network | App code calls only `kessel-api.parsec.app` (login, host list, profile, friends) and `parsecusercontent.com` (avatar images). The Parsec SDK adds `kessel-ws.parsecgaming.com` and local UPnP/peer-to-peer traffic to your hosts. No other hosts. |
| Login | Email, password and 2FA code are sent only to Parsec's login API over HTTPS. The password is never stored. The returned session token is stored in the iOS Keychain. |
| Analytics / telemetry | None. No Firebase, Sentry, Crashlytics or similar. Logs stay on the phone unless you press Share in Settings. |
| Clipboard | Clipboard sync with the host is off by default. When on, it sends text clipboard to your own host only while streaming. |
| Entitlements | The published IPA has no entitlements. Info.plist asks only for Local Network access and background audio. |
| Bundled binaries | `ParsecSDK.framework` (closed source, by Parsec). Its git blob `7793be4c…` matches Parsec's official SDK 6.0 release (2021-04-29) preserved in independent forks of `parsec-cloud/parsec-sdk`. SHA-256 of the full binary: `2ef504fa2aad5e23a615c5f0d2d440a3102fe5dd34b471c700e08acf492e4603`. Also Apple's standard `libswift_Concurrency.dylib`. |
| Obfuscation | None. Plain Swift and C. One UIKit private-property override borrowed from UTM (home indicator and pointer lock), which is harmless. |
| Prompt injection | Searched code, comments, docs, templates and workflows for text aimed at AI tools and for hidden Unicode characters. None found. CONTRIBUTING.md only asks contributors to check AI-written code. |
| Published nightly IPA | Built from commit 666ed02 (matches source HEAD). The embedded Parsec SDK arm64 code, strings and constants are byte-identical to the source framework. App binary contains only the classes in the source and only the Parsec URLs above. |

## Concerns (minor)

1. **Unofficial client.** Requests identify as the Parsec Windows app (`User-Agent: parsec/150-93b Windows/11`). Parsec's SDK terms forbid accessing the service with other software, so in theory Parsec could block or suspend accounts using it. Not a security risk to your phone.
2. **Third-party SDK host.** The SDK submodule points at a personal mirror (`MalfoyJW/parsec-sdk`) because Parsec removed its public repo. The pinned commit holds the genuine binary; this fork's CI refuses to build if the hash changes.
3. **Upstream CI supply chain.** Upstream workflows used unpinned third-party actions and downloaded the latest `ldid` at build time. This fork pins actions by SHA and downloads nothing.
4. **Session token backup.** Upstream allowed the session token to move with iCloud/iTunes backups. This fork keeps it on the device only.
5. **Shared logs.** The SDK builds a websocket URL with `session_id=` in it. It could not be confirmed that this never reaches the log, so this fork redacts the session token from every log line before the log can be shared.
