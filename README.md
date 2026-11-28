# BerryTimer public pages

GitHub Pages serves this repository's `main` branch root at `https://diva9238134-ux.github.io/pomodoro-privacy/`.

| Page | Path |
|---|---|
| Privacy policy (en, ru, uk) | `privacy/`, `privacy/ru/`, `privacy/uk/` |
| Terms of use (en, ru, uk) | `terms/`, `terms/ru/`, `terms/uk/` |
| Support | `support/` |

Every HTML file here is generated. The app's repository builds them with `npm run site:build` from the same text the app shows on its PRIVACY screen; a pull request then replaces everything except this README and `.nojekyll` with the new `dist/site/`. Do not edit the pages by hand: the next build overwrites the edit, and until then the page disagrees with the app.
