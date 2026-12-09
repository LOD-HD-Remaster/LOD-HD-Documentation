# Known Limitations & Community Beta QA

This is an initial **Community Beta** (Windows x64). **LOD HD Player `v0.1.2-beta`** passed simulated clean-host qualification and **HD Pose Studio `v0.3.1-beta`** was tested on one existing Windows x64 machine; neither was tested on an entirely fresh Windows installation. Testing across diverse Windows setups, CPUs, GPUs, and drivers is part of **Community Beta QA**.

If you hit a setup, startup, or rendering issue, please open a bug report with your Windows build, CPU/GPU, driver version, install path, and exact steps.

## LOD HD Player (`v0.1.2-beta`)

- **Native fallbacks by design:** HD models cover the **9 playable characters** in supported overworld scenes and normal battles. **Dragoon forms**, **scripted native battle cinematics**, **enemies**, and certain unsupported story/costume variants intentionally fall back to native PS1 models.
- **Rough animations & beta polish:** Some movements, transitions, and combat poses are still rough around the edges. You can fix and share individual battle animations using **HD Pose Studio** and install community `.animcorr.json` files directly into `state/corrections` (see [Player Correction Activation Guide](PLAYER_CORRECTION_ACTIVATION_GUIDE.md)).
- **Strict retail data verification:** Setup verifies an exact NTSC-U version-5 retail profile (114,307 files). Use your own 4 original NTSC-U `.bin` disc images or a separately verified version-5 extraction.
- **Native rollback:** Launching `Play Native.cmd` always restores unmodified native PS1 models and ignores all user animation corrections.

## HD Pose Studio (`v0.3.1-beta`)

- New character import and in-game replacement are for **Dart only**.
- HD in the companion needs **[Player v0.1.2-beta](https://github.com/LOD-HD-Remaster/Severed-Chains-HD/releases/tag/v0.1.2-beta)** assets.
- Studio does not find a running game by itself; connect [by hand](LIVE_GAME.md).
- Extract the Studio Starter Assets before the first launch. Install into a plain (ASCII) path.
- Native previews approximate PS1 rendering. Shana and Miranda support body-joint corrections only.
- Original-game-derived battle timelines are not hosted; generate them locally ([policy](https://github.com/LOD-HD-Remaster/LOD-HD-Assets/blob/main/BATTLE_CLIP_LIBRARY_POLICY.md)).

## What was and was not checked

Checked: the automated Studio and Engine tests and an independent review of the RC4 build; one packaged end-to-end run that imported a Dart field model, replaced Dart in the game, applied a correction and connected Live Game by hand.

Not checked:

- The packaged end-to-end run covered one Dart field form only, with no battle, no live preview editing and no visual assessment. Earlier gameplay checks covered one field package with standing and walking corrections on two of the nine field models.
- Battle gameplay was not rerun for this release.
- Visual quality of replacement models and corrections has not been formally accepted.
- No unaided run by a new user, covering import, battle and field, has been recorded.
- Academy v26.1 changes only the setup and version passages of v26. The v26 content was accepted at a provisional 94.75/100. Its offline browser checks were run only by the agent that built it; **no independent browser verification** was done. Some lessons show earlier screenshots, and the Albert Harpoon live-preview exercise was not repeated with this companion.
- The Academy names application build `f4ea92249`. The released Studio contains that same application JAR; only packaging, version number and documents changed afterwards.
- One Windows file-symlink protection case could not be exercised on the test machine.
- The app is not code-signed and was tested on one machine.

## Known issues

- The import wizard can stop responding for a few seconds while it prepares animations.
- A walk correction shows only while walking. Running is the default; on a keyboard, hold Shift.
- With no animation open, Studio restores the last pose at the next start even if you chose Discard when closing.
- Once, at 200% display scaling, the Pose inspector showed the previous joint's values. Switching tabs corrected it.
- Do not reopen a project that holds a view-only draft in an earlier v0.3 build.
