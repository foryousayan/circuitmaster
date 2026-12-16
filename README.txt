CIRCUIT MASTER — BUILD 0.6.0

FILES
- index.html             Game interface, campaign puzzles, logic and synthesized audio
- manifest.webmanifest   Installable PWA metadata
- sw.js                  Offline app-shell caching
- icon.svg               Vector app icon
- icon-192.png           Android install icon
- icon-512.png           High-resolution install icon

DEPLOY TO GITHUB PAGES
1. Replace the existing project files in your GitHub repository root.
2. Confirm GitHub Pages deploys from the main branch / root.
3. Open the published HTTPS URL in Chrome on Android and refresh.
4. If the old version remains, close all app tabs and reopen the installed app.

WHAT'S NEW IN 0.6.0
- Campaign Levels 11–15 added.
- Level 10 hex-direction mapping corrected. Axial coordinates are now translated to the rendered six-direction grid consistently.
- Ambient electrical hum rebuilt to resume safely after Android browser audio suspension, use phone-speaker-friendly frequencies, and increase to a more audible but restrained level.
- Hum volume follows circuit power flow, fades in/out, and respects the sound toggle.
- Testing mode added to the campaign map. Turn it ON to select any currently built level (1–15) without completing earlier levels. Turn it OFF to restore normal sequential campaign restrictions.
- Testing mode does not grant stars, coins, or campaign unlocks by itself. Only completing a level changes normal progression.
- Existing campaign saves, stars, best rotations and coins are preserved.

TEST MODE
Open the campaign map and tap "Testing mode: OFF" to turn it ON. Select any available built level. Turn it OFF whenever you want to resume normal campaign progression. The setting is stored locally on this device.

NOTES
- Audio begins after a user gesture, as required by mobile browser policies.
- Levels 16–20 are not yet built.
- Progress is stored locally on this device. Uninstalling or clearing site data removes it.
- No backend, accounts, ads, analytics, external dependencies or network calls are used by the game.
