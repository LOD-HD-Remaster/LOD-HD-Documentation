# Known Limitations & Community Beta QA

This is an initial **Community Beta** (Windows x64). Both **Player HD Beta** and **HD Pose Studio** passed isolated local qualification on Windows x64, while testing across diverse Windows setups, CPUs, GPUs, and drivers is intentionally part of **Community Beta QA**.

If you hit a setup, startup, or rendering issue, please open a bug report with your Windows build, CPU/GPU, driver version, install path, and exact steps.

## Player HD Beta

- **Native fallbacks by design:** HD models cover the **9 playable characters** in supported overworld scenes and normal battles. **Dragoon forms**, **scripted native battle cinematics**, **enemies**, and certain unsupported story/costume variants intentionally fall back to native PS1 models.
- **Rough animations & beta polish:** Some movements, transitions, and combat poses are still rough around the edges. You can fix and share individual battle animations using **HD Pose Studio** and install community `.animcorr.json` files directly into `state/corrections` (see [Player Correction Activation Guide](PLAYER_CORRECTION_ACTIVATION_GUIDE.md)).
- **Strict retail data verification:** Setup verifies an exact NTSC-U version-5 retail profile (114,307 files). Use your own 4 original NTSC-U `.bin` disc images or a separately verified version-5 extraction.
- **Native rollback:** Launching `Play Native.cmd` always restores unmodified native PS1 models and ignores all user animation corrections.

## HD Pose Studio & Live Game Authoring

- **Starter assets required on first run:** Extract `M3-4B1_STUDIO_STARTER_ASSETS.zip` into the `HD Pose Studio.exe` folder before first launch. The Windows app image is unsigned.
- **Local battle-clip generation (Option A):** Original-game-derived battle animation timelines (`.anim.json`) are not hosted as public downloads. Contributors generate all 350 prepared timelines locally from their own retail data using `ExportBattleAnimation` (see [Battle Clip Library Policy](https://github.com/LOD-HD-Remaster/LOD-HD-Assets/blob/main/BATTLE_CLIP_LIBRARY_POLICY.md)).
- **Incomplete production-reference coverage:** Only three animations (Albert battle idle and Harpoon phases 1 & 2) have verified engine draw captures (`.production.anim.json`), which require an engine draw-capture session to reproduce. All other animations use verified **Native references**—Studio labels `Production capture` vs `Native reference` explicitly, and Native references can show a different initial weapon orientation than in-game carry.
- **Live Observation vs. in-game overlays:** Studio's **Live Observation** viewport plays the prepared reference animation and intentionally excludes installed persistent corrections and temporary previews—always verify active corrections and previews in the game window.
- **Dart V2 & bow characters (Shana / Miranda):**
  - Dart uses a V2 battle rig; live sword/body editing, preview, and Play HD replay all work, though whole-key production sword capture is unavailable.
  - Shana and Miranda support **body-joint corrections only**; their native bow placement and bowstring deformation are preserved automatically by the engine.
- **Academy v25 + Live Game companion:** Academy v25 runs offline in your default browser; pressing **F1** on the Live Game tab opens the bundled M3-4B.2 Live Game contributor companion lesson.
