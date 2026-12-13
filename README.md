# أعمال رجب — PWA

Static offline web app. No backend; progress is saved on the device (localStorage).

## Host on GitHub Pages
1. Create a new public repo (e.g. `rajab`).
2. Upload everything in this folder (keep the `pages/` folder).
3. Settings → Pages → Source: *Deploy from a branch* → `main` / root → Save.
4. Open `https://<username>.github.io/rajab/` in Safari on iPhone.
5. Share → Add to Home Screen.

Open it once while online so every page is cached; after that it works offline.

## Files
- `index.html` — the whole app (UI + logic)
- `data.json` — all أعمال, schedule rules and dua texts
- `pages/` — scanned pages from the book, shown in "صفحات الكتاب"
- `sw.js` — offline cache · `manifest.json` + icons — Home Screen install
