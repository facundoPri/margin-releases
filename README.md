# Margin releases

Signed builds of Margin, a floating notes scratchpad for macOS with math results in the margin, and the feed its **Check for Updates…** menu item reads.

- `appcast.xml` is the [Sparkle](https://sparkle-project.org) update feed. It and every zip are signed with Margin's EdDSA key; Margin refuses an update that does not match it.
- Each release holds `Margin-<version>-macos-arm64.zip`. Versions ending in `-beta.N` are pre-releases.

## Install
1. Download the zip from [Releases](https://github.com/facundoPri/margin-releases/releases), unzip it and move `Margin.app` to `/Applications`.
2. The app is not notarized, so macOS blocks the first launch. Open Margin once, then go to **System Settings → Privacy & Security** and click **Open Anyway** next to the Margin message. Alternatively run `xattr -dr com.apple.quarantine /Applications/Margin.app`.
3. Later versions install from the menu bar menu with **Check for Updates…**. Margin never looks for updates on its own.
