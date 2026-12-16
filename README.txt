CIRCUIT MASTER — BUILD 0.7.0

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

WHAT'S NEW IN 0.7.0
- Campaign Levels 16–19 added, introducing four-way cross-junctions and increasingly complex multi-branch networks.
- Level 20 added as the campaign's final hexagonal challenge, with four destinations and six-direction tile rotation.
- Hexagonal finale uses a dedicated three-arm junction geometry while preserving the already-tested Level 10 component geometry.
- Corrected optimal-move calculations for square cross tiles (they do not rotate into a different connection pattern).
- Campaign unlock progression now extends through Level 20.
- Campaign completion is recorded after Level 20. The next release will add Endless Circuit.
- Testing mode remains available and now supports all built levels through Level 20. Test-mode completions do not grant coins, stars, best scores or campaign unlocks.
- Existing campaign saves, coins, stars, best rotations, sound preference and testing-mode preference are preserved. If Level 15 was already cleared normally, Level 16 is automatically unlocked.

TEST MODE
Open the campaign map and turn Testing mode ON. Any currently built level (1–20) can then be selected. Turn it OFF to return to normal sequential campaign restrictions.

NOTES
- Sound effects and the ambient electrical hum are generated locally. Audio starts after a user gesture, as required by mobile browser policies.
- Progress is stored locally on this device. Uninstalling or clearing site data removes it.
- No backend, accounts, ads, analytics, external dependencies or network calls are used by the game.
