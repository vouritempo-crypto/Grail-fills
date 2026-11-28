# The Night the Grail Fills (성배가 차는 밤)

An unofficial, fan-made **Holy Grail War life simulator** (Fate universe). You are born at random, live one person's whole life in a city where a Grail War takes place, and may become a Master. Play it at <https://holygrailwargame.cupnight.workers.dev/>.

This is a **reorganized copy** of the original repository. Behaviour is unchanged (see "What changed" below); only the layout, documentation and comments were rewritten to make the project readable.

## Layout

```
.
├── wrangler.jsonc                  Cloudflare Workers config (static assets + /api/ worker + D1 + rate limit)
├── src/
│   ├── worker.js                   Server: handles only /api/* (anonymous stats, "ghost" parties, device sync)
│   └── known.js                    Server allow-list (servants, achievements, origins, cities) — generated
├── public/                         Everything the browser loads (served as-is by Cloudflare)
│   ├── index.html                  Page shell: markup + <link>/<script> tags (no big inline code any more)
│   ├── css/                        main.css (all styles) · patches.css (small late additions)
│   ├── js/
│   │   ├── boot/                   migrate-from-github-pages.js · boot.js (language loader + loading animation)
│   │   ├── data/                   22 big data tables (servant sheets, dialogue, events …) — see docs/DATA_CATALOG.md
│   │   ├── engine/sim.js           The simulation engine `Sim` (pure logic, no DOM)
│   │   ├── sync/sync-merge.js      Pure functions that merge save bundles between devices
│   │   └── ui/                     lobby.js (lobby background) · game-ui.js (all screens) · settings-switch-labels.js
│   ├── assets/                     i18n/ (dictionaries) · js/ (html2canvas) · lobby/ · portraits/ · sprites/ · sound/
│   ├── sw.js · manifest.webmanifest · _headers · robots.txt · sitemap.xml · stats.html · icons
├── tools/
│   ├── known.js                    Regenerates src/known.js from the game data (needs Playwright)
│   └── sprite_check.py             Sprite sanity check
├── legacy-github-pages/            Redirect page + service worker for the old GitHub Pages address
└── docs/
    ├── ARCHITECTURE.md             How the pieces fit together
    ├── DATA_CATALOG.md             What each data table contains
    ├── HOW_SERVANTS_ARE_IDENTIFIED.md   Worked examples: `bb` and `ozymandias`
    └── english-data/               English reading copies of the data tables (generated, not used by the game)
```

## Run locally

```
npx wrangler dev        # serves public/ and the /api/ worker (D1 features need a D1 binding)
```
For the game alone, any static server pointed at `public/` works; `/api/` calls will simply fail.

## Media assets

`public/assets/{sprites,portraits,sound,lobby}` are large binary folders. If your copy of this repo does not contain them, copy them unchanged from the original repository.

## Languages

The game's **source language is Korean**. English, Japanese, Chinese and Russian are produced at runtime from dictionaries in `public/assets/i18n/`. Use `?lang=en` (or `ja`, `zhs`, `zht`, `ru`, `ko`) in the URL to switch. See `docs/ARCHITECTURE.md`.

## What changed compared with the original repo

- `public/index.html` (3.3 MB, everything inline) was split into `css/`, `js/` and a small HTML shell. Script order is unchanged.
- 22 pure-literal data tables (≈0.8 MB) were moved out of the engine into `js/data/`; the engine reads them as `GW_DATA.<NAME>`. The moved text is byte-identical.
- Verified: the original and the new engine produce **identical logs** for the same seeds (25 full simulated lives compared).
- `dev/` (about 530 build/patch/translation scripts) is **not included**; it is not needed to run the game.
- `tools/known.js` was updated to read the new file layout.
- Comments translated to English: the whole server (`src/worker.js`), boot/loading code, lobby, sync, service workers, tools, all CSS and HTML comments, and all section-level comments of `engine/sim.js` and `ui/game-ui.js`. About 1,300 short inline comments inside those two files are still Korean.
- The original root `README.md` was in Korean; this one replaces it.
