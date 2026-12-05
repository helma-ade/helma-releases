# Helma Releases

Official macOS (Apple Silicon / arm64) DMG releases and Sparkle auto-update feed for **Helma**.

## Download

Get the latest `Helma-arm64.dmg` from [Releases](https://github.com/helma-ade/helma-releases/releases).

## First-Time Install (macOS)

1. Open `Helma-arm64.dmg` and drag **Helma.app** to **Applications**.
2. Because early builds are ad-hoc signed, run this once in Terminal before first launch:

   ```bash
   xattr -cr /Applications/Helma.app
   ```

3. Open **Helma** from Applications. Future updates install automatically in-app via **Helma → Check for Updates…** (verified with Sparkle EdDSA).
