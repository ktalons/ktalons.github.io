# Theme

Where each customization lives, and the palette the site uses.

## Files

- `hugo.toml`: site config, top nav, social icons, FontAwesome, custom JS bundle
- `assets/css/custom.css`: Catppuccin Mocha overrides, status pills and hover polish
  - Swap the primary and secondary accent by flipping `--accent-primary` and
    `--accent-secondary` in `:root`
- `assets/js/`: `hero-fade.js` and the 8 easter-egg game scripts (`hackme.js`, `hackme-menu.js`,
  `phishing-game.js`, `malicious-url-game.js`, `cipher-decoder-game.js`, `mitre-match-game.js`,
  `hash-id-game.js`, `find-ioc-game.js`)
- `layouts/shortcodes/`: `pill.html` (status badges; variants `indev`, `live` and others),
  `hackme-menu.html`, `gif.html` (CSP-safe inline GIFs), `agensi.html` (the Agensi skills card
  with the affiliate line under it) and `agensi-badge.html` (one skill badge inside that card)
- `layouts/_partials/`: `head/extensions.html` (extra `<head>` content), `body/extensions.html`
  (the background video), `list.html` (list page override) and `home/extensions.html` (the
  "Latest:" line under the hero, newest blog post)
- `themes/hugo-coder/`: the [hugo-coder](https://github.com/luizdepra/hugo-coder) theme, vendored
  as a git submodule

## Catppuccin reference

The site uses the [Catppuccin Mocha](https://catppuccin.com/palette/) (dark) palette:

| Slot | Hex |
|---|---|
| Base (background) | `#1e1e2e` |
| Text | `#cdd6f4` |
| **Peach (primary accent)** | `#fab387` |
| **Mauve (secondary accent)** | `#cba6f7` |

The light-mode toggle uses [Catppuccin Latte](https://catppuccin.com/palette/) variants of the
same accents.

[Back to the documentation index](README.md)
