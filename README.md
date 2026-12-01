# MichaelGon98.github.io

Root GitHub Pages site. It exists for two things:

- `.well-known/assetlinks.json`: Android Digital Asset Links for the Kuro Watchlist Android app, so AniList sign-in can return to the app. Android only reads this file from the root of the domain, which the project site `/kuro-watchlist/` cannot serve.
- `index.html`: sends visitors to [Kuro Watchlist](https://michaelgon98.github.io/kuro-watchlist/).

`.nojekyll` stops GitHub Pages from hiding the `.well-known` folder.
