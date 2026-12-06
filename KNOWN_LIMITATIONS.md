# Known Limitations & Community Beta QA

This is an initial **Community Beta** (Windows x64). Both **LOD HD Player `v0.1.2-beta`** and **HD Pose Studio `v0.2-beta`** passed simulated clean-host qualification on the existing local Windows x64 qualification host rather than an entirely fresh Windows installation. Testing across diverse Windows setups, CPUs, GPUs, and drivers is part of **Community Beta QA**.

If you hit a setup, startup, or rendering issue, please open a bug report with your Windows build, CPU/GPU, driver version, install path, and exact steps.

## LOD HD Player (`v0.1.2-beta`)

- **Native fallbacks by design:** HD models cover the **9 playable characters** in supported overworld scenes and normal battles. **Dragoon forms**, **scripted native battle cinematics**, **enemies**, and certain unsupported story/costume variants intentionally fall back to native PS1 models.
- **Rough animations & beta polish:** Some movements, transitions, and combat poses are still rough around the edges. You can fix and share individual battle animations using **HD Pose Studio** and install community `.animcorr.json` files directly into `state/corrections` (see [Player Correction Activation Guide](PLAYER_CORRECTION_ACTIVATION_GUIDE.md)).
- **Strict retail data verification:** Setup verifies an exact NTSC-U version-5 retail profile (114,307 files). Use your own 4 original NTSC-U `.bin` disc images or a separately verified version-5 extraction.
- **Native rollback:** Launching `Play Native.cmd` always restores unmodified native PS1 models and ignores all user animation corrections.

## HD Pose Studio (`v0.2-beta`) & Native Actor Explorer

- **Starter assets required on first run:** Extract `M3-4B1_STUDIO_STARTER_ASSETS.zip` into the `HD Pose Studio` folder before first launch (`Launch Studio.cmd` / `HD Pose Studio.exe`). The Windows app image is unsigned.
- **ASCII vs. Unicode paths:** Bundled Java 25 is supported when Studio is installed in an ASCII folder. Installing Studio in a folder containing Unicode characters requires an explicit external **Windows x64 Java 25** installation (`-JavaHome`) and a writable ASCII `TEMP` directory for JavaFX native libraries.
- **Companion Engine & HD asset prerequisites:** Live Game requires the matching `HD-Pose-Studio-v0.2-beta-live-engine-win64.zip` companion Engine (`4ce74ecaf83ee7ff4cd1ce3cd144a8ef147dfd5f`), which is distinct from standalone `LOD HD Player v0.1.2-beta`. Supported HD Live Game editing requires `-HdAssets` pointing to a separately installed **`LOD HD Player v0.1.0-beta`** `runtime` folder (do not assume Player `v0.1.2-beta` assets are interchangeable without separate verification).
- **Native inspection scope (no NPC/enemy replacement):** Native Actor Explorer provides read-only live discovery, party/NPC/enemy inspection, individual actor instance identification, textured native preview, skeleton hierarchy, native animation playback, bookmarks, and local reference exports. Arbitrary NPC or enemy HD replacement is outside `v0.2-beta` scope.
- **Viewport & playback approximations:** Textured previews approximate PS1 rendering in JavaFX; runtime palette/texture animation, mod PNG overrides, field overlay textures, scripted deformation, and special animation formats may differ or be unavailable. Catalog entries represent appearance associations and can share underlying models; `Battle -1` indicates an unavailable legacy encounter number on registry-started encounters.
- **Reopened inspector highlight quirk:** A reopened inspector can retain the previous row highlight after clearing the preview; select another actor and return to the highlighted row to reload it.
- **Local battle-clip generation (Option A):** Original-game-derived battle animation timelines (`.anim.json`) are not hosted as public downloads. Contributors generate prepared timelines locally from their own retail data using `ExportBattleAnimation` (see [Battle Clip Library Policy](https://github.com/LOD-HD-Remaster/LOD-HD-Assets/blob/main/BATTLE_CLIP_LIBRARY_POLICY.md)).
- **Incomplete production-reference coverage:** Only three animations (Albert battle idle and Harpoon phases 1 & 2) have verified engine draw captures (`.production.anim.json`). All other animations use verified **Native references**; Native references can show a different initial weapon orientation than in-game carry.
- **Live Observation vs. in-game overlays:** Studio's **Live Observation** viewport plays the prepared reference animation and intentionally excludes installed persistent corrections and temporary previews—always verify active corrections and previews in the game window.
- **Dart V2 & bow characters (Shana / Miranda):**
  - Dart uses a V2 battle rig; prepared editing, preview, and Play HD replay work, though whole-key production sword capture is unavailable.
  - Shana and Miranda support **body-joint corrections only**; their native bow placement and bowstring deformation are preserved automatically by the engine.
- **Academy v25 + Live Game companion:** Academy v25 runs offline in your default browser; pressing **F1** on the Live Game tab opens the bundled Live Game contributor lesson.
