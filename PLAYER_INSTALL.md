# Install and play on Windows

> **Which ZIP do I download?** Go to **[Severed-Chains-HD Releases](https://github.com/LOD-HD-Remaster/Severed-Chains-HD/releases)** and download **Player HD Beta** (`M3-4B2_FINAL_PLAYER_CANDIDATE.zip`, 438 MB). You do **not** need the source ZIP or Studio ZIP just to play.  
> To install community battle animation fixes later, see [Player Correction Activation Guide](PLAYER_CORRECTION_ACTIVATION_GUIDE.md).

## Before setup

- Use Windows x64, PowerShell 7 x64 (`pwsh.exe`), and Windows x64 Java 25. Java and PowerShell are separate installations. [PowerShell installation](https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows) · [Java 25 downloads](https://docs.aws.amazon.com/corretto/latest/corretto-25-ug/downloads-list.html)
- Use the official Severed Chains **3.0.0** Windows x64 ZIP. Extract it separately and keep the two supplied support files at `gfx/intro.mp4` and `patches/replacements/chester.tim`. Setup verifies both. [Official 3.0.0 release](https://github.com/Legend-of-Dragoon-Modding/Severed-Chains/releases/tag/release-3.0.0)
- For fresh setup, supply your four original NTSC-U discs as four raw 2352-byte-sector `.bin` images. Setup reads them in place. An existing extracted `files` directory is an alternative only when its exact version-5 profile passes the installer. [Upstream media guidance](https://legendofdragoon.org/projects/severed-chains/)
- Use separate writable paths for the HD install and the new native extraction. Keep the official support folder, download ZIP, Java and disc images outside both. Budget at least 5 GiB at the fresh extraction destination and about 7.3 GiB when the Player ZIP, install and fresh extraction share one volume and you stream the ZIP from disk.

## Setup

Extract the Player HD Beta ZIP into its own download folder. Run `Setup.cmd` and choose the Java, support and original media paths when prompted. For a custom location or repeatable setup, open PowerShell 7 in the download folder and update the example paths.

```powershell
.\Release-Manager.ps1 -Action Setup `
  -InstallRoot 'D:\LOD HD Beta' -JavaHome 'D:\Java\jdk-25' `
  -LocalSupport 'D:\Severed Chains 3.0.0' -NativeDestination 'D:\LOD Retail Data' `
  -DiscImages @('D:\Discs\disc1.bin','D:\Discs\disc2.bin','D:\Discs\disc3.bin','D:\Discs\disc4.bin')
```

For the existing extracted-data route, supply `-RetailFiles 'D:\Existing Local Data\files'` in place of `-NativeDestination` and `-DiscImages`. To stream package objects, extract the command files and `Release-Manager.ps1`, then pass `-Archive 'D:\Downloads\M3-4B2_FINAL_PLAYER_CANDIDATE.zip'` to setup. Keep the original Player ZIP for repairs.

## Play, verify, repair and remove

| Action | Command |
| --- | --- |
| Play with HD models enabled | `Play HD.cmd` |
| Play with native models | `Play Native.cmd` |
| Verify the managed install and local data | `Repair or Verify.cmd` |
| Restore missing managed files | `Release-Manager.ps1 -Action Repair` with the same source media and install root |
| Remove unchanged managed files | `Uninstall.cmd` |

Pass the same `-InstallRoot` with each action if you changed the default. Back up your saves independently. Uninstall preserves saves, configuration, modifications, unknown files and the original media. To copy an individual save, use `-Action ImportSave` or `-Action ExportSave` with `-SaveSource` and `-SaveDestination`. Paths within a campaign are relative to the save root. Existing destination saves are preserved.

## Troubleshooting

- If `pwsh` cannot be found, install PowerShell 7, close and reopen your terminal, and run `Get-Command pwsh`. Alternatively, launch PowerShell 7 directly and run the script from the download folder. The Windows PowerShell 5.1 window is a separate application.
- Each launch verifies the full native profile before opening the game window. On the local qualification host the profile scan during fresh setup took about six minutes. Disk performance affects the wait. Keep the launcher open and check its output or the install logs for an error before retrying.
- A profile mismatch calls for the supported fresh four-disc setup or a separately profile-matched extraction. If setup stops partway, keep its diagnostic directory. Rerun against the same HD install and choose a new native destination for a new extraction if the previous destination is occupied.
- Repair preserves changed files. If repair names a changed managed file, review it and move a copy aside yourself before retrying. Leave stock setup and its saves in their own folders.

[Known limitations and community QA](KNOWN_LIMITATIONS.md)
