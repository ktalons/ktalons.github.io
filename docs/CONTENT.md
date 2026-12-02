# Content

Where each page lives under `content/`, how projects are ordered, and which pages are hidden.

## Layout

```
content/
├── _index.md                       # Home (hero only; body intentionally empty, `description` drives meta tags)
├── about.md
├── contact.md
├── blog/
│   ├── _index.md                   # cascade: posts get type "posts" (date, reading time, tags)
│   ├── welcome.md                  # "What's brewing?"
│   ├── talonsoclab-booting.md      # TalonSocLab kickoff (aliases cover two retired URLs)
│   ├── phase-0-off-the-dongle.md
│   ├── phase-a-active-is-not-proof.md
│   ├── complyroll-a-rollup-is-not-a-report.md
│   ├── still-searching-still-building.md
│   ├── complyroll-sarif-joins-in.md
│   ├── bashedlogs-dont-trust-the-tag.md
│   ├── casa-v5-rebuilt-around-the-core.md
│   ├── casa-v5-1-phase-b-in-motion.md  # "CASA v5.1.0 | Phase B in Motion"
│   ├── phase-b-a-miss-needs-a-cause.md # "Phase B: A Miss Needs a Cause"
│   └── portfolio-refresh.md        # "What's brewing? A portfolio refresh"
├── projects/                       # listed by `weight` (1 = first), one page (pagerSize 20)
│   ├── _index.md
│   ├── talonsoclab.md              # 1  Personal SOC built in public
│   ├── casa.md                     # 2  AI-assisted security triage
│   ├── complyroll.md               # 3  FedRAMP 20x vulnerability reports
│   ├── financial-security-incident-lab.md  # 4  Synthetic incident investigation
│   ├── bashedlogs.md               # 5  Bash log triage CLI
│   ├── home-vpn-lab.md             # 6  Sanitized WireGuard reference build
│   └── cybersec-discord-bot.md     # 7  Discord bot for Cyber Saguaros
└── h4ck-m3/
    └── _index.md                   # Easter-egg mini-game menu (hidden from nav)
```

## Hidden pages

The E@st3r Egg Cyb3r Ski11 G@m3 page is intentionally hidden (`build.list = never`) and reachable
at `/h4ck-m3/` via the roaming Talons icon on the homepage, or by typing the URL.

Older project pages with `build.list = never` remain available at their direct URLs:
`casa-capstone.md`, `iaessoc-elk-snapshot.md`, `osticket-soc.md`, `pcappuller.md`, `stigroll.md`
and `violent-python.md`.

## Adding a new blog post

```bash
hugo new content blog/your-post-slug.md
```

[Back to the documentation index](README.md)
