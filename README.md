<div align="center">
  <img src="favicon.png" width="88" alt="Phantom icon">

# Phantom

**A layout mockup of a crypto-wallet landing page with a collectibles preview.**

[![Live demo](https://img.shields.io/badge/Live%20demo-open-111827?style=for-the-badge)](https://mea6ea6.github.io/crypto-phantom/)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![BEM](https://img.shields.io/badge/BEM-000000?style=flat)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

<img src="docs/screenshots/home-desktop.png" width="720" alt="Phantom home page, desktop">
</div>

## About

Phantom is a single-page front-end layout practice project (Yandex Practicum course) that reproduces a wallet-app landing page in the visual style of the Phantom wallet: a welcome hero, a phone preview with placeholder collectibles and a list of key features. All copy is neutral demo text. It is a static mockup built to practice responsive layout and BEM naming — there is no real wallet, no backend and it collects nothing.

## Screenshots

| Desktop | Mobile |
| --- | --- |
| <img src="docs/screenshots/home-desktop.png" width="360" alt="Home page desktop"> | <img src="docs/screenshots/home-mobile.png" width="180" alt="Home page mobile"> |

## Features

- Responsive layout with no horizontal scroll from 1440 px down to 320 px
- Welcome hero ("Your Wallet, Simplified") with a "Learn more" button
- "Key features of the app" list with icon cards and a phone mock-up of a collectibles gallery
- Custom self-hosted font (`CircularStd-Black`, preloaded)
- BEM class naming throughout the markup and styles

## Tech stack

- HTML5 (semantic markup)
- CSS3 (Flexbox, Grid, BEM methodology, custom `@font-face`)
- Git

## Project structure

```
crypto-phantom/
├── css/            # stylesheet (style.css)
├── fonts/          # CircularStd-Black.ttf
├── img/            # logo and icon illustrations (SVG)
├── favicon.png     # tab icon, cropped from the Phantom logo mark
└── index.html      # single-page markup
```

## Getting started

No build step is required — it is a static layout.

```bash
# open directly
open index.html

# or serve it locally
npx serve .
```

## Notes

Educational layout mockup; not affiliated with the brand; names/logos belong to their owners.

## Related projects

Part of a series of crypto/NFT landing-page layout mockups built while practicing HTML, CSS, JS, Git, Flexbox, Grid and BEM:

- [crypto-doge](https://github.com/Mea6ea6/crypto-doge)
- [crypto-terium](https://github.com/Mea6ea6/crypto-terium)
- [crypto-solscan-1](https://github.com/Mea6ea6/crypto-solscan-1)
- [crypto-solscan-2](https://github.com/Mea6ea6/crypto-solscan-2)
- [crypto-simple-swap](https://github.com/Mea6ea6/crypto-simple-swap)
- [crypto-shib](https://github.com/Mea6ea6/crypto-shib)
- [crypto-serum](https://github.com/Mea6ea6/crypto-serum)
- [crypto-magic-eden](https://github.com/Mea6ea6/crypto-magic-eden)
- [crypto-beastbot](https://github.com/Mea6ea6/crypto-beastbot)
- [crypto-aptos](https://github.com/Mea6ea6/crypto-aptos)
</content>
