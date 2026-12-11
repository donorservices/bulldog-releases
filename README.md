# Bulldog releases

Installers and signed update files for **Bulldog**, a macOS menu bar app (macOS 15+, Apple silicon) that enforces bedtime and shows daytime reminders.

**To install:** download `Bulldog-Installer.pkg` from the [latest release](https://github.com/donorservices/bulldog-releases/releases/latest) and open it. It needs an administrator's password. The installer and app are signed with a Developer ID and notarized by Apple, so macOS opens them without warnings.

**Updates:** Bulldog checks for updates once a day (you can turn this off), or use **About Bulldog… → Check for Updates** in its menu bar menu. Bulldog installs only updates signed with its developer's key.

Each release has three files:
- `Bulldog-Installer.pkg`
- `bulldog-update.json` (the version, the installer's SHA-256 and the release notes)
- `bulldog-update.sig` (the Ed25519 signature that Bulldog checks)

The "Source code" links GitHub adds to each release contain only this README.
