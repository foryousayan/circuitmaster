CIRCUIT MASTER — BUILD 0.3.1

This is the first campaign-progression build for the offline Android PWA.

FILES
- index.html             Game interface and prototype logic
- manifest.webmanifest   Installable PWA metadata
- sw.js                  Offline app-shell caching
- icon.svg               Vector app icon
- icon-192.png           Android install icon
- icon-512.png           High-resolution install icon

DEPLOY TO GITHUB PAGES
1. Create a public GitHub repository, for example: circuit-master
2. Upload all six project files to the repository root.
3. Open Settings > Pages.
4. Under Build and deployment, choose Deploy from a branch.
5. Select the main branch and / (root), then Save.
6. Open the published HTTPS URL in Chrome on Android.
7. Use Chrome's menu > Install app (or Add to Home screen).
8. Open the installed app once while online so the service worker can cache it.
   It can then launch offline.

UPDATING
- Replace the project files in the repository.
- When changing app-shell files in a later release, increment CACHE_NAME in sw.js.
- Keep the same Local Storage key unless a deliberate save migration is implemented.

BUILD NOTES
- This build demonstrates the visual direction, tap-to-rotate interaction,
  live electrical connection feedback, restart, a basic hint placeholder,
  a completion screen, local coin persistence and PWA installation plumbing.
- It is not the finished campaign. The full circuit validator, optimal-move
  solver, proper hint stages, coin ledger, handcrafted levels, hex grid,
  Endless generator, achievements and final audio/animation system are still
  planned for subsequent builds.


V0.2.0 UI refinement: gameplay-first compact HUD, larger visual emphasis on the circuit board, reduced decorative information, compact bulb progress, and equal-sized grid cells. Core puzzle interactions remain unchanged.
\n\nV0.3.0 CAMPAIGN: levels 1–5 are playable. Complete a level and tap Next level. Tap the campaign pill at the top to open the map. Progress and rewards are stored locally.\n

V0.3.1 UI FIX: Reduced the campaign level pill typography and constrained its width so it stays compact on mobile. No gameplay or save-data changes.
