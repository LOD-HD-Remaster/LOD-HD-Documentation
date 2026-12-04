# Known limitations and community beta QA

**Player HD Beta and HD Pose Studio both passed isolated local qualification on Windows x64.** Independent testing on other hardware and clean Windows systems remains unverified. The owner deferred those checks from publication gates to community beta QA. Please report your Windows build, CPU and graphics hardware, graphics driver, install path, tool versions and exact steps if you encounter a setup or startup issue.

## Player HD Beta

- Supported HD appearances cover the nine playable characters in the documented field and ordinary battle contexts. Dragoon forms, scripted native cinematics, experimental enemies and unsupported model variants remain outside that HD coverage.
- Some movements, props, low-frequency transitions and animation poses retain the documented beta limitations. The full story and every hardware combination were outside local qualification.
- The verified native-data profile is strict. Use the original NTSC-U disc inputs or an extraction that passes the same profile. Filesystem-link behavior that needs additional Windows privileges remains unverified on independent systems.

## HD Pose Studio and Academy

- Studio needs the separately supplied Kongol starter files on first launch. It uses a local browser for Academy Help and requires a writable extraction directory. The Windows app image is unsigned.
- Academy v25 opens and runs offline. Some lessons refer to historical fixtures, separate development tools, or original game data supplied by the contributor. [Exercise setup](ACADEMY_PRACTICE.md)
- Prepared rig and clip authoring was qualified locally. The separate library covers all 35 normal Additions by static mapping and prepared files. Native import and full live timeline handoff remain open. The ordinary Player launcher does not offer Live Game authoring. The existing supported V3 developer workflow can preview, restore and capture one pose. Dart V2 live preview/export and automatic full-timeline import require further work. The complete Addition and Live Game authoring workflows are publication acceptance gates.
- Native calibration and in-game imported-model checks require their own development prerequisites. The desktop test record includes five skips for filesystem-link privileges and optional historical export fixtures.
