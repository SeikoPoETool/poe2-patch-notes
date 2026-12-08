# Path of Exile 2 — 1.0.0 patch notes

A searchable, filterable page with every change from the official Path of Exile 2 1.0.0 patch notes
(including the 8 December update): new classes, skill gems, support gems, uniques, ascendancies,
passive tree, mechanics, items and bug fixes, with before → after values side by side.
English text, with a Russian translation.

Hover (or tap) a name or a game term:
- **gems, uniques, items and passive / ascendancy nodes** show their in-game card, with values the patch
  changes shown as old → new and the 1.0.0 changes listed under it;
- **game terms** (Impale, Withered, Armour Break…) show their in-game description and, if the patch
  changes them, those changes.

In RU mode the cards and descriptions use the official Russian game text, and search also finds
rows by Russian names (e.g. «прокол», «искра»).

## Run it

It is a static site (`index.html` + `data.json`, `kw.json`, `previews.json`), no build step.

- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / root. The site appears at
  `https://<user>.github.io/<repo>/`.
- **Locally:** `python3 -m http.server` in this folder, then open http://localhost:8000.
  Opening `index.html` directly from disk will not work (the browser blocks loading `data.json`).

## Sources

Patch note text: the official [Path of Exile 2 patch notes](https://pathofexile2.com/community/patch-notes)
© Grinding Gear Games. Item, gem and passive cards and game-term descriptions: [poe2db.tw](https://poe2db.tw/us/)
pages (English and Russian, data from before 1.0), CC BY-NC-SA 3.0. The Russian translation of the notes
and the buff/nerf verdicts are unofficial. Fan project, not affiliated with Grinding Gear Games.
