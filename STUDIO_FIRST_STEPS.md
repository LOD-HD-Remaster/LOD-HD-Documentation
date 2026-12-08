# First Steps in HD Pose Studio (`v0.3-beta`)

Install into a new folder; no previous Studio is needed. **[LOD HD Player `v0.1.2-beta`](PLAYER_INSTALL.md)** is for playing. Studio is for inspecting actors, editing animations and, in v0.3, importing your own model for **Dart only**.

## Studio

1. Download `HD-Pose-Studio-v0.3-beta-win64.zip` from **[v0.3-beta](https://github.com/LOD-HD-Remaster/HD-Pose-Studio/releases/tag/v0.3-beta)** and `M3-4B1_STUDIO_STARTER_ASSETS.zip` from **[LOD-HD-Assets](https://github.com/LOD-HD-Remaster/LOD-HD-Assets/releases/tag/v0.1.0-beta)**.
2. Unzip Studio into a writable folder with a plain (ASCII) path, not over an older Studio, into Program Files or into a game folder.
3. Extract the Starter Assets into the folder that contains `HD Pose Studio.exe`.
4. Run `Launch Studio.cmd` and enter your extracted NTSC-U `files` folder (it contains `SCUS_944.91`). An empty answer opens Studio for offline editing only. Java is bundled; the app is unsigned.
5. Press **F1** for the Academy lesson on the current panel.

## Companion game (to play your changes)

You need `HD-Pose-Studio-v0.3-beta-live-engine-win64.zip`, Windows x64 Java 25, your extracted `files` folder or four disc images, the official Severed Chains 3.0.0 Windows x64 folder and, for HD, an installed **[LOD HD Player `v0.1.0-beta`](https://github.com/LOD-HD-Remaster/Severed-Chains-HD/releases/tag/v0.1.0-beta)** (later Player versions are not accepted; its installer needs PowerShell 7).

1. Unzip and run `Setup.cmd`. When asked for HD assets, give the `runtime` folder of the v0.1.0-beta Player (default `%LOCALAPPDATA%\Dart Remaster HD M3-2C\runtime`, with your real folder in place of `%LOCALAPPDATA%`).
2. It installs to `%LOCALAPPDATA%\LOD HD Studio Companion`. Use `Play HD.cmd`, `Play Native.cmd` or `Live Game.cmd`.
3. In Studio's Package tab choose the companion's `state` folder when you activate a package.
4. Before exporting corrections, choose **File → Set Game Corrections Folder…** and select a `corrections` folder inside that `state` folder.

[Live Game](LIVE_GAME.md) · [Known Limitations](KNOWN_LIMITATIONS.md)
