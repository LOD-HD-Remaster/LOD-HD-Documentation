# First session in HD Pose Studio

1. Extract the Windows x64 Studio ZIP into a writable folder. Keep `HD Pose Studio.exe`, `app`, `runtime`, and `academy` together. Studio includes its Java runtime. Use Windows 11 or Windows 10 version 1903 or later and a JavaFX-compatible graphics driver.
2. Extract the **Kongol starter asset ZIP** into the folder containing `HD Pose Studio.exe`. It adds `library/AI_Models/Kongol/Field/Derivatives/runtime-rig-v3/` and the prepared battle exercise. The four startup files are `bind.json`, `native-weights.bin`, `mesh.trls`, and `basecolor.png`.
3. Run `HD Pose Studio.exe`. Click a joint to pose the field rig. Save a copy under `state` or a separate writable project directory.
4. For an animation exercise, switch to Intermediate or Advanced. Select Kongol and the prepared **Battle idle** clip in Character Library. Rotate one joint, press **K** to add the correction, and save a new animation project. Reopen that project to check the saved change.
5. Use **F1** or **Help for where I am working** for the active editor topic. **Open the full user manual** opens the Academy landing page. Open `academy/index.html` directly if your browser association needs attention. The standalone Academy learner ZIP contains the same 85 files.

Keep `library` inputs intact. Layer the authoring archives into the same Studio root if you need more prepared inputs. The two authoring parts share a directory layout. Store the separate player-payload ZIP with release build inputs.

For full battle-animation authoring across all 35 normal Additions and standard clips, generate prepared `.anim.json` timelines locally from your own extracted retail data using `ExportBattleAnimation` in `Severed-Chains-HD` (see [Battle Clip Library Policy & Local Generation](https://github.com/LOD-HD-Remaster/LOD-HD-Assets/blob/main/BATTLE_CLIP_LIBRARY_POLICY.md)).

[Asset downloads and inventory](https://github.com/LOD-HD-Remaster/LOD-HD-Assets) · [Studio source](https://github.com/LOD-HD-Remaster/HD-Pose-Studio) · [Academy exercises](ACADEMY_PRACTICE.md)
