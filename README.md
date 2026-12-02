![ktalons.github.io: portfolio built with Hugo and Catppuccin Mocha](.github/readme/site-banner.png)

[![Deploy][deploy-badge]][deploy]
[![Hugo Extended][hugo-badge]][hugo]
[![Live site][live-badge]][live]

**Personal portfolio site for Kyle Versluis, Cybersecurity Engineer.**

Built with Hugo Extended and the hugo-coder theme in a Catppuccin Mocha palette, and deployed
to GitHub Pages by GitHub Actions on every push to `main`. Live at <https://ktalons.github.io>.

## Quick start

```bash
# Clone with submodules
git clone --recurse-submodules https://github.com/ktalons/ktalons.github.io.git
cd ktalons.github.io

# Run dev server
hugo server -D
# Visit http://localhost:1313
```

<details>
<summary>Hugo version, and adding a new blog post</summary>

CI builds with Hugo Extended 0.161.1 (`HUGO_VERSION` in `.github/workflows/hugo.yml`). Run the
same version locally so a page that builds here also builds in CI.

```bash
hugo new content blog/your-post-slug.md
```

</details>

## What it does

- **Projects, blog, about and contact pages**, with the top nav set in `hugo.toml`:
  About · Projects · Blog · Contact
- **Status pills** on the homepage hero and project cards, from the `pill` shortcode
- **Light and dark toggle**: Catppuccin Mocha (dark) and Catppuccin Latte (light), same accents
- **E@st3r Egg Cyb3r Ski11 G@m3** at `/h4ck-m3/`: six browser-side mini-games in three tiers,
  with no backend or telemetry
- **Hero fade-in** animation via `assets/js/hero-fade.js`

<details>
<summary>The six mini-games, and how the hidden page is reached</summary>

The page is intentionally hidden (`build.list = never`) and reachable at `/h4ck-m3/` through the
roaming Talons icon on the homepage, or by typing the URL. It has a 3-tier badge menu (Rookie ·
Cyber Student · Cyber Ninja):

- **Phishing or Legit** (Rookie)
- **Spot the Malicious URL** (Rookie)
- **Cipher Decoder** (Cyber Student)
- **MITRE ATT&CK Match** (Cyber Student)
- **Hash Identifier** (Cyber Ninja)
- **Find the IOC** (Cyber Ninja)

</details>

## Documentation

- [docs/CONTENT.md](docs/CONTENT.md): the content layout, project ordering and hidden pages
- [docs/THEME.md](docs/THEME.md): where each customization lives, and the Catppuccin palette
- [docs/README.md](docs/README.md): every page in this repository, in one index

## Contributing and security

Spotted something wrong on the site, including a security problem? Tell me through the
[contact page](https://ktalons.github.io/contact/).

## Follow along

<img src=".github/readme/site-mark-64.png" width="20" align="top" alt=""> Blog posts: <https://ktalons.github.io/blog/><br>
<img src=".github/readme/site-mark-64.png" width="20" align="top" alt=""> Projects: <https://ktalons.github.io/projects/><br>
<img src=".github/readme/site-mark-64.png" width="20" align="top" alt=""> GitHub: <https://github.com/ktalons><br>
<img src=".github/readme/site-mark-64.png" width="20" align="top" alt=""> LinkedIn: <https://www.linkedin.com/in/ta1ons/>

## License

Site content © Kyle Versluis. Site code (config, custom CSS, custom JS and custom shortcodes) is
MIT.

[deploy-badge]: https://github.com/ktalons/ktalons.github.io/actions/workflows/hugo.yml/badge.svg
[hugo-badge]: https://img.shields.io/badge/Hugo_Extended-0.161.1-FF4088?logo=hugo&logoColor=white
[live-badge]: https://img.shields.io/badge/live-ktalons.github.io-fab387
[deploy]: https://github.com/ktalons/ktalons.github.io/actions/workflows/hugo.yml
[hugo]: https://gohugo.io
[live]: https://ktalons.github.io
