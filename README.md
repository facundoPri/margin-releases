<p align="center">
  <img src="https://margin.apps.facundopri.com/apple-touch-icon.png" width="96" height="96" alt="">
</p>

<h1 align="center">Margin</h1>

<p align="center">
  A floating notes scratchpad for macOS that does the math in the margin.<br>
  <a href="https://github.com/facundoPri/margin-releases/releases/latest"><strong>Download the latest release</strong></a>
  ·
  <a href="https://margin.apps.facundopri.com">Website</a>
  ·
  <a href="https://github.com/facundoPri/margin">Source code</a>
</p>

Press ⌃⌘N anywhere, even over a full-screen app, and Margin appears. Write markdown notes; when a line is a calculation, its answer appears in the margin: `20% of 1,250`, `5 km in miles`, `100 USD in EUR`, `rent * 12`. Press Esc and Margin is gone.

Margin is free and open source under the MIT license; the code and the issue tracker are in [facundoPri/margin](https://github.com/facundoPri/margin). It needs an Apple Silicon Mac with macOS 13 or later.

## Install
1. Download `Margin-<version>-macos-arm64.zip` from the [latest release](https://github.com/facundoPri/margin-releases/releases/latest).
2. Unzip it and move `Margin.app` to `/Applications`.
3. Margin is not notarized, so macOS blocks the first launch. Open Margin once, then go to **System Settings → Privacy & Security** and click **Open Anyway**. Or run this in Terminal:
   ```sh
   xattr -dr com.apple.quarantine /Applications/Margin.app
   ```

## Updates
Choose **Check for Updates…** in Margin's menu bar menu. Margin never looks for updates on its own.

This repository holds the signed builds and `appcast.xml`, the [Sparkle](https://sparkle-project.org) update feed that menu item reads. The feed and every zip are signed with Margin's EdDSA key, and Margin refuses an update that does not match it. Versions that end in `-beta.N` are pre-releases.
