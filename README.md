# The Legend of Dragoon HD Remaster (Community Beta)

> **Unofficial, noncommercial community project** built on [Severed Chains](https://github.com/Legend-of-Dragoon-Modding/Severed-Chains).  
> No original PS1 game assets are included—players and contributors supply their own original NTSC-U game media.

- **LOD HD Player `v0.1.2-beta`** is for **playing the existing HD remaster** on Windows x64 (9 playable characters across overworld and normal battles, user-correction loading via `state/corrections`, and one-click **Play Native** fallback).
- **HD Pose Studio `v0.3.1-beta`** is for **inspecting native actors**, **editing supported HD animations**, and **importing your own model for Dart** (custom character import and in-game replacement are Dart only).

## Demonstration Video

[![Watch the Legend of Dragoon HD Remaster Community Beta Demo](https://img.youtube.com/vi/5W-QCHCp_OE/maxresdefault.jpg)](https://youtu.be/5W-QCHCp_OE)

Watch on YouTube: https://youtu.be/5W-QCHCp_OE

---

## Choose Your Path

| If you want to… | Start here |
| --- | --- |
| **Play the HD Beta (Windows x64)** | [Install and Play Guide](PLAYER_INSTALL.md) · [Install Community Animation Fixes](PLAYER_CORRECTION_ACTIVATION_GUIDE.md) |
| **Edit Poses, Calibrate Models, or Run the Academy** | [Studio First Steps](STUDIO_FIRST_STEPS.md) · [Live Game Guide](LIVE_GAME.md) |
| **Download Models, Rigs & Starter Assets** | [LOD-HD-Assets v0.1.0-beta](https://github.com/LOD-HD-Remaster/LOD-HD-Assets/releases/tag/v0.1.0-beta) · [Local Battle-Clip Generation (Option A)](https://github.com/LOD-HD-Remaster/LOD-HD-Assets/blob/main/BATTLE_CLIP_LIBRARY_POLICY.md) |
| **Report a Bug, Share a Fix, or Develop** | [Contributing Guide](CONTRIBUTING.md) · [Known Limitations & Beta QA](KNOWN_LIMITATIONS.md) |

---

## Which Download Do I Need?

No previous Studio or Player installation is required to start fresh. Pick the archives for your goal:

| Who you are | Download | Size | Repository Releases |
| --- | --- | ---: | --- |
| **Player (just want to play HD)** | **LOD HD Player v0.1.2-beta** ([`LOD-HD-Player-v0.1.2-beta-win64.zip`](https://github.com/LOD-HD-Remaster/Severed-Chains-HD/releases/download/v0.1.2-beta/LOD-HD-Player-v0.1.2-beta-win64.zip)) | 438.3 MiB | [Severed-Chains-HD v0.1.2-beta](https://github.com/LOD-HD-Remaster/Severed-Chains-HD/releases/tag/v0.1.2-beta) |
| **Studio Author (standalone, Java bundled)** | **HD Pose Studio v0.3.1-beta** ([`HD-Pose-Studio-v0.3.1-beta-win64.zip`](https://github.com/LOD-HD-Remaster/HD-Pose-Studio/releases/download/v0.3.1-beta/HD-Pose-Studio-v0.3.1-beta-win64.zip)) + **Studio Starter Assets** ([`M3-4B1_STUDIO_STARTER_ASSETS.zip`](https://github.com/LOD-HD-Remaster/LOD-HD-Assets/releases/download/v0.1.0-beta/M3-4B1_STUDIO_STARTER_ASSETS.zip)) | 62.2 MiB + 43.7 MiB | [HD-Pose-Studio v0.3.1-beta](https://github.com/LOD-HD-Remaster/HD-Pose-Studio/releases/tag/v0.3.1-beta) & [LOD-HD-Assets v0.1.0-beta](https://github.com/LOD-HD-Remaster/LOD-HD-Assets/releases/tag/v0.1.0-beta) *(current Assets release)* |
| **Play your Studio changes / Live Game** | Add the **Companion runtime** ([`HD-Pose-Studio-v0.3.1-beta-live-engine-win64.zip`](https://github.com/LOD-HD-Remaster/HD-Pose-Studio/releases/download/v0.3.1-beta/HD-Pose-Studio-v0.3.1-beta-live-engine-win64.zip)); HD mode also requires **[Player v0.1.2-beta](https://github.com/LOD-HD-Remaster/Severed-Chains-HD/releases/tag/v0.1.2-beta)** | +109.6 MiB | [HD-Pose-Studio v0.3.1-beta](https://github.com/LOD-HD-Remaster/HD-Pose-Studio/releases/tag/v0.3.1-beta) |
| **Full 9-Character Animator** | Add **Authoring Assets Part 1 & 2** (`M3-4B1_AUTHORING_ASSETS_01.zip`, `M3-4B1_AUTHORING_ASSETS_02.zip`) and generate battle timelines locally from your retail data | 1.64 GiB + 288 MiB | [LOD-HD-Assets v0.1.0-beta](https://github.com/LOD-HD-Remaster/LOD-HD-Assets/releases/tag/v0.1.0-beta) |
| **Academy Only (offline lessons)** | **Academy v26.1 Learner** (`HD-Pose-Studio-v0.3.1-beta-academy-v26.1-learner.zip`, already bundled inside Studio) | 14.2 MiB | [HD-Pose-Studio v0.3.1-beta](https://github.com/LOD-HD-Remaster/HD-Pose-Studio/releases/tag/v0.3.1-beta) |
| **Developer / Maintainer** | **Player Source v0.1.2-beta** · **Studio Source v0.3.1-beta** · **Companion Engine Source v0.3.1-beta** · **Companion Third-Party Source** | 3.3 MiB / 2.6 MiB / 2.8 MiB / 74.6 MiB | [Severed-Chains-HD](https://github.com/LOD-HD-Remaster/Severed-Chains-HD/releases) & [HD-Pose-Studio v0.3.1-beta](https://github.com/LOD-HD-Remaster/HD-Pose-Studio/releases/tag/v0.3.1-beta) |

---

## Organization Repositories

- **[Severed-Chains-HD](https://github.com/LOD-HD-Remaster/Severed-Chains-HD)** — Modified Severed Chains engine, Windows Player Beta (`v0.1.2-beta`), and tagged Studio Companion Engine source (`studio-v0.3.1-beta-live-engine`).
- **[HD-Pose-Studio](https://github.com/LOD-HD-Remaster/HD-Pose-Studio)** — Portable Windows `v0.3.1-beta` editor, Companion runtime, Interactive Academy v26.1, and Studio source.
- **[LOD-HD-Assets](https://github.com/LOD-HD-Remaster/LOD-HD-Assets)** — Starter assets, 9-character authoring rigs/weapons, release payloads, and local battle-clip generation policy.
- **[LOD-HD-Documentation](https://github.com/LOD-HD-Remaster/LOD-HD-Documentation)** — Installation guides, Studio & Live Game walkthroughs, Academy setup, known limitations, and contributor onboarding.

[Release Notes](RELEASE_NOTES.md) · [Known Limitations](KNOWN_LIMITATIONS.md) · [Contributing](CONTRIBUTING.md)
