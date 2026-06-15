# Cheeeeeers Boys — World Cup 2026 Sweepstakes ⚽🍻

A little sweepstakes tracker for a group of mates following the 2026 World Cup.

**Live:** https://cian-lawlor.github.io/wc26-sweepstakes/

## What it is
13 players, each drawn one Strong, one Mid and one Weak team. Furthest tournament run wins, with a handful of fun bonus prizes along the way. The site shows the draw, a live tracker (standings, goals for/against, bonus leaders) and a guide to the 16 host stadiums.

## How it's built
A single self-contained static page — vanilla HTML/CSS/JS, no build step or dependencies.

- `index.html` — the whole app (markup, styles, logic, and the match data).
- `welcome.mp4` — background clip for the welcome screen.
- `logo.png` — club crest.

Match results live in a small data block (`TOURNAMENT`) inside `index.html` and are updated by hand as games are played. Hosted on GitHub Pages — pushing to `main` redeploys automatically.

## Notes
Made for fun among friends. Not affiliated with FIFA or any broadcaster.
