# Catan Score Tracker

A phone-friendly score tracker for Catan game nights, with optional Cities & Knights, Seafarers and Traders & Barbarians scoring. No install, no build step.

**[Open the live tracker](https://redherringbeeps.github.io/catan-score-tracker/)**

<img src="docs/screenshot.png" alt="The tracker on a phone, mid-game with Cities &amp; Knights on" width="320">

## What it handles
- 1 to 4 players with names and colours
- Settlements, cities, roads and victory point cards, plus islands (Seafarers) and gold and harbors (Traders & Barbarians)
- Longest Road (5+ roads) and Harbormaster (3+ harbors), where a tie keeps the current holder
- Gold ranking: a unique leader gains 1 point, a unique last place loses 2
- Cities & Knights metropolises and the Merchant, each held by one player at a time
- Reset scores, reset everything, or clear the save
- Saves the game in the browser, so a refresh never loses the score
- Fullscreen mode for the table

## How scoring works
Every rule and edge case is written up in [DESIGN_NOTES.md](DESIGN_NOTES.md).

## Built with
One HTML file: React and Babel from a CDN, Tailwind from its CDN, system fonts, hosted on GitHub Pages.

To run it locally, open `index.html`, or serve the folder:

```bash
python -m http.server 8080
# then open http://localhost:8080
```

---

Unofficial fan project, not affiliated with or endorsed by CATAN GmbH. CATAN is a trademark of CATAN GmbH.

MIT licence © 2025 Denis Polishuk, see [LICENSE](LICENSE).
