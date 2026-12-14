# Line Globe / 线条地球

A single-file, fully offline interactive globe with a country-finding quiz.
Everything — geometry, textures, flags, intro texts and three.js — is inlined into
one HTML file. It makes **zero external network requests** and works from both
`file://` and `https://`.

One optional exception: the **墨纸 (Ink)** interface theme lazily fetches a single
serif webfont (Noto Serif SC) when it is selected, and quietly falls back to the
system serif when offline. The other three themes request nothing at all.

## Deploy to GitHub Pages

1. Put `index.html` at the **repository root**.
2. Repo → **Settings → Pages → Build and deployment → Deploy from a branch** →
   select `main` and `/ (root)` → Save.
3. Open `https://<username>.github.io/<repo>/`.

That's it. No build step, no Actions workflow, no `npm install`, no CDN. GitHub
Pages serves the HTML as-is.

> **Important:** GitHub Pages looks for `index.html`. The one-click ZIP contains
> `globe.html` instead — do **not** use that as the Pages entry. This package
> already has the correct name.

## Run locally

Unzip, then open `index.html` in Chrome / Edge / Firefox / Safari. No server
needed. On phones, unzip first and share the HTML to a real browser — in-app
file previewers often disable scripts or WebGL and show a blank/black screen.

## Features

- **262 countries & territories** (193 UN members + 69 non-members), with
  high-precision 10m borders; clicking any of them highlights it and opens a
  three-paragraph encyclopedic intro.
- **67 quiz decks** in 8 groups: 6 continents, 9 organisations, UN membership,
  geographic subregions, landform types, territory categories, language/currency
  circles, plus cross-continent countries counted in both decks.
- **7 appearances**: perspective wireframe, opaque, pale ocean, satellite
  imagery, natural terrain, dark mode, and a flag map (each country's outline
  filled with its own flag).
- **236 embedded flags** with real shapes and transparency preserved (Nepal's
  pennant, 1:1 Swiss/Vatican flags).
- **4 interface themes** — 原版 / 墨纸 / 深空 / 图鉴 — picked from the 主题 button in
  the toolbar and remembered in `localStorage`. They restyle chrome, panels, HUD
  and dock only; quiz logic, decks and records are untouched.
- **Bilingual search** (Chinese / English / ISO codes / aliases) with flag,
  Chinese name and English name per row.
- **Dice button** for a random country, **skip** marking, **American male TTS**
  read-aloud, and a **cumulative progress tracker** toggle.
- **Adjustable line weight** (dark / light), default **no auto-rotation**,
  per-round green highlights cleared on finish/exit, mobile-responsive deck
  picker, and WebView black-screen hardening.
- Simplified/Traditional-neutral written in Chinese; UI text is Chinese.

## File notes for the uploading agent

- `index.html` is the built artifact, byte-identical to `线条地球.html`
  (~11.11 MB). GitHub's per-file limit is 100 MB, so this is fine.
- `.gitignore` covers Python caches and OS junk for the source tree.
- To also publish the source, unzip `线条地球_源码与依赖.zip` and commit its
  `globe_build/` contents under `source/`. It contains `build.py`, the texture
  generators, `README.md` (Chinese, full design notes), 14 regression suites,
  and 12 appearance concept samples. Rebuild with `python3 build.py`.
- Do not commit the one-click ZIP or the design-sample PNGs into the Pages root;
  they are distribution/reference artifacts, not part of the site.
