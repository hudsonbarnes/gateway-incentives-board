# Gateway Incentives Board

Static copy of the Gateway Fleets Incentives Board, taken from the live board on Dec 28, 2026 (program data refreshed Dec 28, 2026; 360 programs).

Files: `index.html` (the page), `programs.json`, `places.json`, `states.json` (data the page loads). Keep all four in the same folder.

## Publish with GitHub Pages
1. Create a repository and upload these files to the main branch.
2. Settings > Pages > Deploy from a branch > main > / (root).
3. The page is served at `https://<account>.github.io/<repo>/`.

## What does not work here
The Tracker, Scorecard, and hide or move controls save to the Claude-hosted board's database. In this copy they show a "Saving is not available" message. Everything else (board, Schedule, Map, Markets, search, filters) works.

## Updating
This copy does not refresh itself. Replace `programs.json` (and `index.html` if the page changes) with the latest from the live board.

## Contents to know about
This copy includes the Gateway operating site locations, the team's tracker odds, and notes from the Texas government relations consultant. A public repository or a Pages site makes these visible to anyone with the link.
