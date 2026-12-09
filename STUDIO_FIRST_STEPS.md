# First Steps in HD Pose Studio (`v0.3.1-beta`)

Install into a new folder; no previous Studio is needed. **[LOD HD Player `v0.1.2-beta`](PLAYER_INSTALL.md)** is for playing. Studio is for inspecting actors, editing animations and, in v0.3, importing your own model for **Dart only**.

## Studio

1. Download `HD-Pose-Studio-v0.3.1-beta-win64.zip` from **[v0.3.1-beta](https://github.com/LOD-HD-Remaster/HD-Pose-Studio/releases/tag/v0.3.1-beta)** and `M3-4B1_STUDIO_STARTER_ASSETS.zip` from **[LOD-HD-Assets](https://github.com/LOD-HD-Remaster/LOD-HD-Assets/releases/tag/v0.1.0-beta)**.
2. Unzip Studio into a writable folder with a plain (ASCII) path, not over an older Studio, into Program Files or into a game folder.
3. Extract the Starter Assets into the folder that contains `HD Pose Studio.exe`.
4. Run `Launch Studio.cmd` and enter your extracted NTSC-U `files` folder (it contains `SCUS_944.91`). An empty answer opens Studio for offline editing only. Java is bundled; the app is unsigned.
5. Press **F1** for the Academy lesson on the current panel.

## Companion game (to play your changes)

You need `HD-Pose-Studio-v0.3.1-beta-live-engine-win64.zip`, Windows x64 Java 25, your extracted `files` folder or four disc images, the official Severed Chains 3.0.0 Windows x64 folder and, for HD, an installed **[LOD HD Player `v0.1.2-beta`](https://github.com/LOD-HD-Remaster/Severed-Chains-HD/releases/tag/v0.1.2-beta)**. You do not need an older Player.

1. Unzip and run `Setup.cmd`. If your Player is in its default folder (`%LOCALAPPDATA%\LOD HD Player Beta`), press Enter to use it; otherwise give the Player's `runtime` folder.
2. It installs to `%LOCALAPPDATA%\LOD HD Studio Companion 0.3.1`. Use `Play HD.cmd`, `Play Native.cmd` or `Live Game.cmd`.
3. In Studio's Package tab choose the companion's `state` folder when you activate a package.
4. Before exporting corrections, choose **File → Set Game Corrections Folder…** and select a `corrections` folder inside that `state` folder.

[Live Game](LIVE_GAME.md) · [Known Limitations](KNOWN_LIMITATIONS.md)

## Upgrading from v0.3-beta

1. Close both Studio versions and the game.
2. Unzip Studio v0.3.1 into a new folder and extract the Starter Assets into it.
3. Copy `state` and `library\pose-studio\outputs` (if present) from the old Studio folder into the same places in the new one.
4. Run the new companion's `Setup.cmd`. It copies your saves, packages, corrections and settings and only reads the old installation.
5. In Studio, choose **File → Set Game Corrections Folder…** and the Package tab's game environment again, now in the new companion's `state` folder.
6. For a project made with an imported character, open that character in Studio first, then the project. Opened the other way round, Studio may report that no compatible rig was found (v0.3-beta does the same).

Keep the old folders until the new ones open your projects.
