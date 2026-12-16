CIRCUIT MASTER — BUILD 0.5.1

This build introduces the first hexagonal campaign milestone and a continuous ambient electrical hum.

WHAT'S NEW
- Level 10: first hexagonal circuit board, with six connection directions and 60-degree clockwise rotation.
- Hexagonal tile silhouettes and six-direction wire artwork.
- Ambient low electrical hum begins after the first gameplay interaction. It subtly increases when power is flowing and fades when the app is backgrounded or sound is muted.
- Existing sound toggle controls both effects and ambient hum.
- Levels 1–9 remain square and retain 90-degree rotation.
- Campaign unlock now reaches Level 10.

DEPLOY
1. Replace the existing project files in your GitHub repository root.
2. Open the HTTPS GitHub Pages URL in Chrome and refresh.
3. If the old version remains cached, close the app and reopen it after a short wait.
4. Open once online to cache the new app shell; then test offline.

NOTES
- Sound is generated locally using Web Audio; no audio assets or network requests are used.
- Mobile browsers require a user gesture before audio can start.
- Progress remains local to this device.


V0.5.1 HOTFIX
- Fixed the missing hint-row element ID that caused puzzle initialization to stop before drawing the board.
- Added a defensive null check around the hint instruction update.
- Bumped the service-worker cache name to v0.5.1 so devices replace the previous cached app shell.
- No puzzle data, coins, campaign progress, or gameplay rules were changed.
