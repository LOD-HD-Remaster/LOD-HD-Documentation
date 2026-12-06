# LOD HD Player v0.1.2-beta (Player Update)

Supersedes `v0.1.0-beta` for the **Windows Player** runtime (`LOD-HD-Player-v0.1.2-beta-win64.zip`, [Severed-Chains-HD v0.1.2-beta](https://github.com/LOD-HD-Remaster/Severed-Chains-HD/releases/tag/v0.1.2-beta)). **HD Pose Studio** and **Academy v25** remain on `v0.1.0-beta`.

- **Installer & usability fixes:** Native **Windows PowerShell 5.1** support (no PowerShell 7 required), improved **Java 25** detection/reuse, four-disc `.bin` or verified version-5 `files` intake, **Unicode** path handling, `Repair`, `Uninstall`, and explicit `-Action ImportSave` / `-Action ExportSave` save transfer when installing alongside `v0.1.0-beta`.
- **Weapon manifest & metadata integrity fixes:** Repaired sibling `manifest.json` SHA-256 digests (`p197`, `p201`, `p205`, `p209`) in the packaged runtime catalog and sanitized distribution metadata.
- **Unchanged HD scope & disclosures:** Same **9 playable characters** as `v0.1.0-beta` (no new HD characters); standalone Player runtimes do not include Studio v0.2 features; clean-host testing remains a simulated local qualification pending broader community beta QA.

---

# First Community Beta (M3-4B.2)

Built from Engine `851583f4e2d08d0a77cba0e3882a326c2cca10f9` and HD Pose Studio `9d9d64af403623937cd6252d8c3b4f7b3d10ebc5`.

## Gameplay Demonstration

[![Watch the Legend of Dragoon HD Remaster Community Beta Demo](https://img.youtube.com/vi/5W-QCHCp_OE/maxresdefault.jpg)](https://youtu.be/5W-QCHCp_OE)

Watch on YouTube: https://youtu.be/5W-QCHCp_OE

## What's Included

- **Player HD Beta (`M3-4B2_FINAL_PLAYER_CANDIDATE.zip`):** All 9 playable characters in HD across supported overworld scenes and normal battles, ordinary **Play HD** user-correction loading (`state/corrections`), and one-click **Play Native** fallback. [Install Guide](PLAYER_INSTALL.md) · [Correction Activation](PLAYER_CORRECTION_ACTIVATION_GUIDE.md)
- **HD Pose Studio (`M3-4B2_FINAL_HD_POSE_STUDIO_WIN64.zip`):** Portable Windows x64 animation editor with embedded Java 25, Live Game observation/preview/export, contextual **Academy v25** lessons (85 files), and the bundled Live Game contributor companion (**F1** on the Live Game tab). [Studio First Steps](STUDIO_FIRST_STEPS.md)
- **Contributor Assets & Local Generation:** Kongol starter assets, 9-character authoring rigs/weapons, and local `ExportBattleAnimation` instructions for generating all 350 battle timelines from your own retail data. [LOD-HD-Assets](https://github.com/LOD-HD-Remaster/LOD-HD-Assets)

See [Known Limitations & Community Beta QA](KNOWN_LIMITATIONS.md) for current beta scope and how to report feedback.
