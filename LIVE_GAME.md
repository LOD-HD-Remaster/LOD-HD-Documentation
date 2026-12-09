# Live Game (`v0.3.1-beta`)

Live Game connects Studio to the **v0.3.1 companion game runtime** on this computer only. The standalone Player does not offer this. Set the companion up first: [First Steps](STUDIO_FIRST_STEPS.md#companion-game-to-play-your-changes).

## Connect (by hand)

Studio v0.3.1-beta does not find a running game by itself.

1. Start `Live Game.cmd` in the companion. With a v0.1.2-beta Player configured it runs in HD; without one it runs Native.
2. In Studio set View to **Advanced**, open the **Live Game** tab and expand **Live Game diagnostics**.
3. Paste the full path of this file into **Session file (optional)**, press Enter, then choose **Connect**:

```
%LOCALAPPDATA%\LOD HD Studio Companion 0.3.1\state\.launch\live-session.json
```

Type your real folder in place of `%LOCALAPPDATA%`. The file holds a short-lived credential; keep it private.

## What it is for

- Native actor inspection: live party, NPC and enemy instances, textured preview, skeleton and native animations.
- Previewing supported HD animation corrections and restoring the game baseline.

Release `v0.3-beta` was checked for connecting by hand; live preview editing was not repeated with this companion. Arbitrary NPC or enemy replacement is not supported. Instructions for the previous release are with [v0.2-beta](https://github.com/LOD-HD-Remaster/HD-Pose-Studio/releases/tag/v0.2-beta).
