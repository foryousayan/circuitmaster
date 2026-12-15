CIRCUIT MASTER — BUILD 0.4.0

This build expands the campaign and adds optional synthesized sound effects.

FILES
- index.html             Game interface, puzzle logic and offline sound effects
- manifest.webmanifest   Installable PWA metadata
- sw.js                  Offline app-shell caching
- icon.svg               Vector app icon
- icon-192.png           Android install icon
- icon-512.png           High-resolution install icon

DEPLOY TO GITHUB PAGES
1. Replace the existing project files in your GitHub repository root.
2. Open Settings > Pages and confirm deployment from the main branch / root.
3. Open the published HTTPS URL in Chrome on Android.
4. Refresh the app. If the old version remains, close all app tabs and reopen.
5. Open once while online so the service worker can cache the new build.

WHAT'S NEW IN 0.4.0
- Levels 6–9 added, with T-junctions and multiple destination bulbs.
- Campaign unlocking extended through level 9.
- Optional offline sound effects: tile click, electrical feedback, hint cue and completion melody.
- Sound preference is saved locally. Tap the small music-note control in the header to mute/unmute.
- Sound is synthesized locally with Web Audio; no audio files or internet connection are needed.
- Optimal rotation calculations corrected for straight wires, whose connection pattern repeats every two clockwise rotations.
- Campaign pill kept compact beside the sound toggle.

NOTES
- Audio starts only after a user gesture, as required by mobile browser audio policies.
- Levels 10–20 remain locked for the next campaign milestone work.
- Progress is stored on this device. Uninstalling or clearing site data removes it.
- No backend, accounts, ads, analytics or external dependencies.
