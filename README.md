# Bulldog releases

Installers and signed update files for **Bulldog**, a macOS menu bar app (macOS 15+) that enforces bedtime and shows daytime reminders.

**To install:** download `Bulldog-Installer.pkg` from the [latest release](https://github.com/donorservices/bulldog-releases/releases/latest) and open it. It needs an administrator's password. The installer isn't signed with an Apple Developer ID, so the first time macOS may ask you to allow it in System Settings → Privacy & Security → Open Anyway.

**Updates:** once it's installed, use **Check for Updates…** in Bulldog's menu bar menu. Bulldog installs only updates signed with its developer's key.

Each release has three files:
- `Bulldog-Installer.pkg`
- `bulldog-update.json` (the version, the installer's SHA-256 and the release notes)
- `bulldog-update.sig` (the Ed25519 signature that Bulldog checks)
