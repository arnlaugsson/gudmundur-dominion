<div align="center">

<img src="docs/screenshot.png" alt="The kingdom suggester: pick a style and expansions, and get a kingdom to play" width="880">

# Dominionklúbburinn Guðmundur

**Every game our Dominion club has played, turned into statistics.**

Tölfræði og gagnvirk úrvinnsla fyrir Dominionklúbbinn Guðmund. A dashboard for our
[Dominion](https://boardgamegeek.com/boardgame/36218/dominion) board game club: who wins,
which cards turn up, and what to play next. The app itself is in Icelandic.

![React](https://img.shields.io/badge/React-18-3fbf86?style=flat-square)
![Firebase](https://img.shields.io/badge/hosted%20on-Firebase-6e8ff0?style=flat-square)
![Icelandic](https://img.shields.io/badge/language-Icelandic-9c82e6?style=flat-square)

### [See the stats →](https://dominion.arnlaugsson.info)

</div>

---

## What's in it

| | Section | What it shows |
| --- | --- | --- |
| 📊 | **Yfirlit** (Dashboard) | Club stats, the latest game and a random card |
| 📖 | **Spilasaga** (Games) | The full history, with kingdoms and results |
| 🎁 | **Árið** (Year in review) | The club's year as a story, and one for each player |
| 🏆 | **Leikmenn** (Players) | Win rates, head-to-head records and score trends |
| ♣ | **Spil** (Cards) | Every card, with how often it has been played |
| 📦 | **Viðbætur** (Expansions) | Every Dominion expansion on a timeline |
| 🌟 | **Fróðleikur** (Fun facts) | Win streaks, highest scores and rivalries |
| 🎖️ | **Afrek** (Achievements) | Achievements the players have earned |
| 🎲 | **Ríkistillögur** (Kingdom suggester) | A kingdom to play: random, forgotten, favourite or balanced |

## Where the data comes from

Game data lives in a [Google Spreadsheet](https://docs.google.com/spreadsheets/d/14f5TW05_jpnWGf6d3cAO7ChSrHPZl0dIbxyIO3qqe2A) maintained by the club. A GitHub Actions workflow syncs it automatically:

1. Downloads the spreadsheet as XLSX every 2 hours
2. Parses all games with `openpyxl` (`scripts/sync_spreadsheet.py` + `scripts/sheet_sync/`), normalizing player, card, expansion and location names
3. Writes `data/dominion_data.json`, only when the data actually changed
4. Commits changes and deploys to Firebase Hosting

The JSON is served as `/data/dominion_data.json` (not bundled into the JS), so a data sync doesn't invalidate the browser's cached app code.

### Teams

When 2+ people play as one seat, write them on the same row of the **Sæti** scores block (partner in the column next to the name, shared score in the score column), or as `Mummi & Halla` in one cell. Each game in the JSON has a `seats` array (one entry per seat, solo players included) and team members get `teammates` in `results`.

### Card images

Card scans live in Firebase Storage (`cards/{Name}.jpg`, ~700 KB). Grids use small WebP thumbnails (`cards-thumb/{Name}.webp`, ~35 KB) and fall back to the original if a thumbnail is missing. After adding new card scans, regenerate thumbnails with `scripts/make_card_thumbs.py` (see the usage notes at the top of the script).

Code changes pushed to `main` also trigger a build and deploy.

## How it's built

- **Frontend**: React 18, Vite 8, Chart.js
- **Tests**: Vitest + Testing Library (`npm test`), Python unittest for the sync
- **Hosting**: Firebase Hosting
- **Data sync**: Python 3 + openpyxl, GitHub Actions
- **CI/CD**: GitHub Actions (cron sync + push deploy)

## Browser support

The app uses top-level `await` to load its data (ES2022), so it needs Safari/iOS 15+, Chrome/Edge 89+ or Firefox 89+.

## Development

```sh
npm install
npm run dev
```

Run the tests:

```sh
npm test                                                   # frontend
for f in scripts/test_sync_*.py; do python3 "$f"; done     # sync script
```

To sync data locally from the spreadsheet:

```sh
pip install openpyxl
python3 scripts/sync_spreadsheet.py
```

## License

A private project for the Guðmundur Dominion club.
