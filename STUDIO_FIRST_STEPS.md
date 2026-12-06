# First Steps in HD Pose Studio (`v0.2-beta`)

> **No previous Studio version is required.** Install `HD Pose Studio v0.2-beta` fresh into its own writable folder.  
> **Player vs. Studio:** Use **[LOD HD Player `v0.1.2-beta`](PLAYER_INSTALL.md)** to play the remaster. Use **HD Pose Studio `v0.2-beta`** for **native actor inspection** (party members, NPCs, enemies, individual actor instances, textured previews, skeleton hierarchies, native animation playback, bookmarks, local reference exports) and **supported HD animation authoring** (correction tools, Live Game preview, and baseline restoration). Arbitrary NPC/enemy replacement is not part of `v0.2-beta`.

---

## Path & Java Requirements (Read First)

- **Windows:** Windows 11 or Windows 10 (version 1903 or later), x64, with a JavaFX-compatible graphics driver. Uses built-in **Windows PowerShell 5.1**.
- **ASCII path (recommended for first-time setup):** Extracting `HD-Pose-Studio-v0.2-beta-win64.zip` to an ASCII folder such as `D:\Tools\HD Pose Studio` lets `Launch Studio.cmd` and `HD Pose Studio.exe` use the **bundled Java 25** runtime automatically.
- **Unicode path (non-ASCII characters in folder path):** Bundled Java 25 is only supported on ASCII Studio paths. On a Unicode path, `Launch Studio.cmd` prompts for an external **Windows x64 Java 25** folder (`-JavaHome`) and requires a writable ASCII `TEMP` directory for the JavaFX native library cache (`-Djavafx.cachedir`).
- **Side-by-side Live Game folders:** When pairing Studio with the companion Live Game runtime, extract `HD-Pose-Studio-v0.2-beta-win64.zip` (`HD Pose Studio`) and `HD-Pose-Studio-v0.2-beta-live-engine-win64.zip` (`Studio Live Game`) **side by side** in the same parent folder and keep their folder names (`HD Pose Studio` and `Studio Live Game`).

---

## Workflow 1: Supported Offline HD Animation Authoring

**Required downloads & local prerequisites:**
- `HD-Pose-Studio-v0.2-beta-win64.zip` from **[HD-Pose-Studio v0.2-beta](https://github.com/LOD-HD-Remaster/HD-Pose-Studio/releases/tag/v0.2-beta)**
- `M3-4B1_STUDIO_STARTER_ASSETS.zip` from **[LOD-HD-Assets v0.1.0-beta](https://github.com/LOD-HD-Remaster/LOD-HD-Assets/releases/tag/v0.1.0-beta)**
- *(Optional for all 9 characters / 35 normal Additions)* `M3-4B1_AUTHORING_ASSETS_01.zip` and `M3-4B1_AUTHORING_ASSETS_02.zip`, plus battle timelines generated locally from your retail data (see [Battle Clip Library Policy](https://github.com/LOD-HD-Remaster/LOD-HD-Assets/blob/main/BATTLE_CLIP_LIBRARY_POLICY.md)).

**Steps:**
1. Extract `HD-Pose-Studio-v0.2-beta-win64.zip` into a writable ASCII folder (e.g., `D:\Tools\HD Pose Studio`). Keep `Launch Studio.cmd`, `HD Pose Studio.exe`, `app`, `runtime`, and `academy` together.
2. Extract `M3-4B1_STUDIO_STARTER_ASSETS.zip` into that same `HD Pose Studio` folder so `library\AI_Models\Kongol\Field\Derivatives\runtime-rig-v3\` sits beside `Launch Studio.cmd`.
3. Double-click **`Launch Studio.cmd`** (or `HD Pose Studio.exe`) and press **Enter** at the optional retail-files and Live Game prompts for offline editing.
4. Click a joint to pose the field rig, or switch to **Intermediate** / **Advanced** in **Character Library**, select Kongol and the prepared **Battle idle** clip, rotate a joint, press **K** to add a correction key, and save a new `.animproj.json` under `state` or another writable folder outside `library`.
5. Press **F1** for the active topic in **Academy v25** (or open `academy\index.html` directly).

---

## Workflow 2: Native Actor Inspection (Party, NPCs, and Enemies)

**Required downloads & local prerequisites:**
- `HD-Pose-Studio-v0.2-beta-win64.zip` + `M3-4B1_STUDIO_STARTER_ASSETS.zip`
- `HD-Pose-Studio-v0.2-beta-live-engine-win64.zip` (**matching companion Engine `4ce74ecaf83ee7ff4cd1ce3cd144a8ef147dfd5f`**, distinct from standalone LOD HD Player `v0.1.2-beta`) from **[HD-Pose-Studio v0.2-beta](https://github.com/LOD-HD-Remaster/HD-Pose-Studio/releases/tag/v0.2-beta)**
- External **Windows x64 Java 25** installation (e.g., [Amazon Corretto 25](https://docs.aws.amazon.com/corretto/latest/corretto-25-ug/downloads-list.html))
- Your extracted **NTSC-U version-5 retail `files`** folder (`SCUS_944.91`, read-only)
- Separately extracted **official Severed Chains `3.0.0` Windows x64** folder (for verified `gfx\intro.mp4` and `patches\replacements\chester.tim`)

**Steps:**
1. Extract `HD-Pose-Studio-v0.2-beta-win64.zip` (with `M3-4B1_STUDIO_STARTER_ASSETS.zip` inside `HD Pose Studio`) and `HD-Pose-Studio-v0.2-beta-live-engine-win64.zip` (`Studio Live Game`) **side by side** in a writable ASCII parent folder, outside your retail `files` and any Player install.
2. Start **`Studio Live Game\Launch Live Game.cmd`** and enter your Windows x64 Java 25 folder, extracted NTSC-U `files` folder, and official Severed Chains `3.0.0` folder when prompted.
3. Start **`HD Pose Studio\Launch Studio.cmd`**, enter the same extracted `files` folder and the `Studio Live Game` folder when prompted.
4. In Studio, open the **Live Game** tab and click **Connect**, then open **Native Actor Explorer**:
   - Inspect live discovered party members, NPCs, and enemies with individual actor instance identification.
   - View the **textured native model preview**, inspect the **skeleton hierarchy**, and browse/play **native animations**.
   - Use **Bookmarks** to reopen inspected actors offline later, and **Export** supported geometry/textures/animations locally (OBJ, MTL, PNG, and supported decoded sequences). Keep retail exports private.

*(Offline catalog inspection without Live Game: supply your `files` folder at the first `Launch Studio.cmd` prompt and press Enter at the Live Game prompt to browse the local appearance catalog and saved bookmarks.)*

---

## Workflow 3: Supported HD Live Game Editing (Preview & Baseline Restoration)

**Additional prerequisite beyond Workflow 2:**
- A separately installed **`LOD HD Player v0.1.0-beta`** `runtime` folder (exact HD asset prerequisite qualified for Studio `v0.2-beta` Live Game; do not assume standalone Player `v0.1.2-beta` assets are interchangeable without separate verification).
- Matching prepared rigs, weapons, and timelines loaded in Studio (e.g., `M3-4B1_AUTHORING_ASSETS_01.zip` / `02.zip` + locally generated `.anim.json` timelines).

See **[Live Game Authoring & Preview Guide](LIVE_GAME.md)** for the exact launch command, correction preview, and **Restore Game Baseline** steps.

---

## Advanced CLI Commands

After confirming first-time setup above, you can pass parameters directly in Windows PowerShell 5.1:

```powershell
# Launch Studio for Unicode path with external Java 25, retail files, and Live Game
.\Launch Studio.ps1 `
  -JavaHome 'D:\Java\jdk25' `
  -RetailFiles 'D:\Retail\files' `
  -LiveGame '..\Studio Live Game'

# Preflight verification without launching windows
.\Launch Studio.ps1 -VerifyOnly
```

[Live Game Guide](LIVE_GAME.md) · [Academy Practice](ACADEMY_PRACTICE.md) · [Known Limitations](KNOWN_LIMITATIONS.md)
