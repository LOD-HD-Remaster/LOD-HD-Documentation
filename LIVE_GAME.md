# Live Game Inspection & Supported HD Editing (`v0.2-beta`)

Live Game pairs **HD Pose Studio `v0.2-beta`** with the matching companion **Studio Live Engine (`HD-Pose-Studio-v0.2-beta-live-engine-win64.zip`, Engine `4ce74ecaf83ee7ff4cd1ce3cd144a8ef147dfd5f`)** over loopback (`devbridge.enable=true`).

> **Distinct from standalone Player:** Standalone **[LOD HD Player `v0.1.2-beta`](PLAYER_INSTALL.md)** keeps the bridge disabled and is **not** the Studio `v0.2-beta` companion runtime. Always use `HD-Pose-Studio-v0.2-beta-live-engine-win64.zip` with Studio `v0.2-beta`.

---

## 1. Native Actor Inspection (Default Live Game Mode)

By default, `Studio Live Game\Launch Live Game.cmd` starts in **Native** mode for inspecting party members, NPCs, and enemies.

**Required downloads & local prerequisites:**
1. `HD-Pose-Studio-v0.2-beta-win64.zip` + `M3-4B1_STUDIO_STARTER_ASSETS.zip`
2. `HD-Pose-Studio-v0.2-beta-live-engine-win64.zip`
3. Windows x64 **Java 25** installation
4. Extracted **NTSC-U version-5 retail `files`** folder (`SCUS_944.91`)
5. Extracted official **Severed Chains `3.0.0`** Windows x64 folder (`gfx\intro.mp4`, `patches\replacements\chester.tim`)

**Steps:**
1. Extract `HD Pose Studio` and `Studio Live Game` side by side in a writable ASCII parent directory (or keep both folder names ASCII and supply an external Java 25 + ASCII `TEMP` when the parent path contains Unicode characters).
2. Run `Studio Live Game\Launch Live Game.cmd` and provide your Java 25, retail `files`, and Severed Chains `3.0.0` folders.
3. Once the game opens, run `HD Pose Studio\Launch Studio.cmd` and provide your retail `files` and `Studio Live Game` folders.
4. In Studio, open **Live Game → Connect**, then open **Native Actor Explorer** to inspect live actor instances, textured native previews, skeleton hierarchies, and native animations, or save offline bookmarks and local reference exports.

---

## 2. Supported HD Live Game Editing (Preview & Baseline Restoration)

To preview existing HD animation corrections in-game and test **Restore Game Baseline**, launch the companion Engine with `-HdAssets` pointing to the **`runtime` folder of a separately installed `LOD HD Player v0.1.0-beta`** package (the exact HD asset prerequisite qualified for Studio `v0.2-beta` Live Game; do not assume Player `v0.1.2-beta` assets are interchangeable without separate verification).

1. Make sure you have extracted the matching 9-character authoring assets (`M3-4B1_AUTHORING_ASSETS_01.zip` / `02.zip`) and locally generated `.anim.json` timelines into your Studio `library` (see [Battle Clip Library Policy](https://github.com/LOD-HD-Remaster/LOD-HD-Assets/blob/main/BATTLE_CLIP_LIBRARY_POLICY.md)).
2. Launch `Studio Live Game\Launch Live Game.ps1` with `-HdAssets` pointing to your `v0.1.0-beta` `runtime` folder (see Advanced Commands below).
3. Launch Studio (`Launch Studio.cmd`), connect on the **Live Game** tab, select a supported V3 battle character with the matching prepared rig, weapon, and clip loaded, edit a key, click **Commit and Preview** / **Preview in Game**, and confirm **Restore Game Baseline** restores the production pose.
4. Export compatible `.animcorr.json` corrections with **Export for the Game** and verify them in ordinary **Play HD** (`state\corrections`).

---

## 3. Advanced CLI Commands & Limitations

```powershell
# Start Studio Live Game in Native mode (from Studio Live Game folder)
.\Launch Live Game.ps1 `
  -JavaHome 'D:\Java\jdk25' `
  -RetailFiles 'D:\Retail\files' `
  -LocalSupport 'D:\Official\Severed_Chains_3.0.0'

# Start Studio Live Game with qualified v0.1.0-beta HD runtime assets
.\Launch Live Game.ps1 `
  -JavaHome 'D:\Java\jdk25' `
  -RetailFiles 'D:\Retail\files' `
  -LocalSupport 'D:\Official\Severed_Chains_3.0.0' `
  -HdAssets 'D:\LOD_Player_v0.1.0_beta\runtime'

# Verify companion launcher prerequisites without starting the game
.\Launch Live Game.ps1 `
  -JavaHome 'D:\Java\jdk25' `
  -RetailFiles 'D:\Retail\files' `
  -LocalSupport 'D:\Official\Severed_Chains_3.0.0' `
  -VerifyOnly
```

- **Bridge security:** `Launch Live Game.ps1` binds the bridge to loopback only and stores short-lived session credentials in `Studio Live Game\state\.launch\live-session.json` (removed on clean shutdown). Keep that file private.
- **Scope boundaries:** Arbitrary NPC or enemy HD replacement is not supported in `v0.2-beta`. Shana and Miranda support body-joint corrections only (bow/bowstring deformation is preserved by the engine). Dart V2 supports prepared editing, preview, and Play HD replay without whole-key production sword capture.
