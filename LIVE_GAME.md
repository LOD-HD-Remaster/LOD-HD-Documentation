# Live Game authoring status

Live Game is a development workflow that pairs Studio with a running game on the same computer. The ordinary Player HD Beta launch keeps the bridge disabled. The contributor workflow is awaiting publication acceptance and currently requires a compatible development runtime.

The existing developer workflow uses an isolated Windows x64 game setup, Java 25, your own extracted original game data, and an HD V3 party character with the same rig, weapon and prepared clip loaded in Studio. Albert Harpoon is the verified example with the historical matching rollback setup. For current TD-86 assets, keep all rig, clip and weapon identities together and use a new project.

The contributor runtime must explicitly opt in to the existing loopback bridge. Point its `devbridge.sessionFile` property at a fresh writable session file outside game data and saves. Paste that path into Studio's **Advanced → Live Game** panel, connect and select the actor. The game creates the short-lived session credentials. Protect the file and allow the game to remove it on shutdown.

Existing Live Game controls can follow a matching loaded clip, step, capture the currently drawn pose, preview matching temporary correction keys on a supported V3 actor and restore its production pose. Save projects independently. Export requires a compatible rig and an exact baseline and weapon identity. Contributor runtime loading of a correction is a separate opt-in.

Automatic Addition naming and complete timeline import, including active corrections and weapon information, remain open. The accepted retail Dart V2 body supports prepared editing in Studio. Dart V2 Live Game preview and persistent game correction export remain open. The review build does not claim direct authoring from the ordinary Player package.
