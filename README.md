# Path of Exile 2 — 1.0.0 patch notes

A searchable, filterable page with every change from the Path of Exile 2 1.0.0 patch notes:
skill gems, support gems, uniques, ascendancies, passive tree, mechanics and items, with
before → after values side by side. English text, with a Russian translation.

Hover (or tap) a name or a game term:
- **gems, uniques and passive / ascendancy nodes** show their in-game card, with values the patch
  changes shown as old → new and the 1.0.0 changes listed under it;
- **game terms** (Impale, Withered, Armour Break…) show their in-game description and, if the patch
  changes them, those changes.

In RU mode the cards and descriptions use the official Russian game text, and search also finds
rows by Russian names (e.g. «прокол», «извечные»).

## Run it

It is a static site (`index.html` + `data.json`, `kw.json`, `previews.json`), no build step.

- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / root. The site appears at
  `https://<user>.github.io/<repo>/`.
- **Locally:** `python3 -m http.server` in this folder, then open http://localhost:8000.
  Opening `index.html` directly from disk will not work (the browser blocks loading `data.json`).

## Sources

Patch note text: [poe2db.tw](https://poe2db.tw/us/Version_1.0.0), translated by poe2db from the Tencent
(China) notes, under CC BY-NC-SA 3.0. Names follow the official English names on poe2db
(e.g. Infiltrator, Master-at-Arms, The Leviathan, Engage), not the early translations from Chinese. Item, gem, passive cards and game-term descriptions: poe2db pages
(English and Russian) from before 1.0. The Russian translation and the buff/nerf verdicts are unofficial.
Fan project, not affiliated with Grinding Gear Games.
