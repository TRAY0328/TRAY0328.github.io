# TRAY0328.github.io

[한국어 (README.ko.md)](README.ko.md) · **English**

The TRAY work hub — a single static page that lists **19 live products and demos** plus the video and social
channels around them.

- **Live**: <https://tray0328.github.io>
- **Flagship**: [TRAY Control Deck](https://tray-control-deck.pages.dev) — a Windows PC as an Android stream deck (MIT)
- **Releases**: <https://github.com/traydev0328/tray-control-deck/releases>
- **Video**: [YouTube @tray-t1j](https://www.youtube.com/@tray-t1j) · [@tray-u7e](https://www.youtube.com/@tray-u7e)

## Files

| File | Role |
|---|---|
| `index.html` | The hub page (4 showcase products, 20 cards — 19 live products and a GitHub card, 4 showcase videos, 6 channels) |
| `assets/site.css` | Page styles; colour, type and spacing tokens come from `assets/tokens.css` |
| `assets/tokens.css` | TRAY design-system tokens (the same file TRAY Office and TRAY Play use) |
| `assets/fonts/*.woff2` | Pretendard · Mona Sans · Sometype Mono, subset to the glyphs used and self-hosted |
| `assets/*.webp` | Showcase screenshots, 1280×800 |
| `TRAY_VOCAL_ZERO_OFFLINE_25MB.html` | Offline demo (TRAY VOCAL ZERO) |

The only outside request is the YouTube thumbnail host (`i.ytimg.com`); fonts are self-hosted, so there is no CDN
dependency. GitHub Pages serves the `main` branch root as-is — there is no build step.

## Keeping it accurate

Every product card links to a live deployment. Before changing a card, open the link and confirm it answers; the
product count in the page copy, the `<meta name="description">` and this README are updated together.

## License

MIT — Copyright (c) 2026 TRAY. See [`LICENSE`](LICENSE).
