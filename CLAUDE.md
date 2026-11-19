# Portfolio — Project Guide

**Local path:** `C:\Users\adamb\OneDrive\Desktop\PM Projects\Portfolio Site\portfolio`
**GitHub repo:** https://github.com/adam-cott/portfolio
**Live site:** https://adam-cott.github.io/portfolio/ (GitHub Pages, auto-deploys on push to `main` via `.github/workflows/publish.yml`)

Note: this site deploys to GitHub Pages, not Vercel. "Pushed to `main` and the Action passed" = done.

---

## Tech Stack

| Layer | Choice |
|---|---|
| Framework | [Quarto](https://quarto.org/) 1.8 — markdown (`.qmd`) static site |
| Theme | Cosmo (Bootstrap) + `custom.scss` overrides |
| Fonts | Fraunces (headings), Work Sans (body), IBM Plex Mono (meta) — Google Fonts, loaded in `_quarto.yml` |
| Icons | Font Awesome 6.4.0 (CDN, loaded in `_quarto.yml`) |
| Deploy | GitHub Actions → GitHub Pages |

Build output goes to `_site/` (git-ignored, auto-generated). Never edit it by hand.

---

## File Structure

```
portfolio/
├── _quarto.yml         # Site config: navbar, theme, fonts/icons in header
├── custom.scss         # All custom styling (warm paper/clay theme)
├── index.qmd           # Home: hero, bio sections, Featured Projects cards
├── about.qmd           # About: same hero + longer bio
├── problems.qmd        # "Problems I'm Exploring" — HIDDEN from nav
├── images/             # profile.jpg, favicon.png
├── projects/
│   ├── project-1.qmd   # SpendTrackr          (live, in nav)
│   ├── project-2.qmd   # SSC Map              (live, in nav)
│   ├── project-3.qmd   # Home Weather Watch   (live, in nav)
│   ├── project-4.qmd   # NBA News Hub         (live, in nav)
│   ├── project-5.qmd   # placeholder template (commented out of nav)
│   └── project-6.qmd   # placeholder template (commented out of nav)
└── .github/workflows/publish.yml
```

---

## Design System (`custom.scss`)

Warm "paper and clay" theme. Colors are SCSS defaults plus CSS variables on `:root`:

| Variable | Hex | Use |
|---|---|---|
| `--ink` | `#2B2118` | Body text, headings, navbar background |
| `--ink-muted` | `#6B5D4C` | Secondary text, meta lines |
| `--clay` | `#B5541F` | Primary accent: links, buttons, card hover |
| `--clay-dark` | `#8F4118` | Hover states |
| `--page` | `#F3EDE3` | Page background |
| `--band` | `#EAE1D3` | Hero band, footer |
| `--card` | `#F9F5EC` | Card fill |
| `--hairline` | `#D6C7AF` | Borders |

Key classes:
- `.hero-banner` — full-width band with photo, name, LinkedIn/GitHub buttons (home + about). Hides the default Quarto title block on that page.
- `.g-col-12.g-col-md-6` (+ `.card`) — project card on the home page
- `.meta-line` — small uppercase mono line (tech stack on cards)
- `.problem-card` — used by `problems.qmd` but **no longer styled** in `custom.scss`; add styles back before un-hiding that page.

---

## Project Page Pattern

Every live project page follows the same structure — keep new ones consistent:

1. Front matter: `title`, `date`, `categories` (tech stack chips)
2. `## The Problem` → `## What I Built and Why` → `## How It Went` → `## What I'd Do Differently` → `## Tech Stack` → `## Live Product Demo`
3. Demo section: "Open App in New Tab" (`btn-primary`) + "View source on GitHub" (`btn-outline-dark`), then an `<iframe>` of the live app. Mobile-only apps use `width:390px; height:844px` (phone size); desktop apps use `width:100%`.

Live apps:
| Page | App | Repo |
|---|---|---|
| SpendTrackr | https://spendtrackr-five.vercel.app/ (demo PIN `0000`, sandbox account) | adam-cott/spendtrackr |
| SSC Map | https://sscmapapp.vercel.app/ | adam-cott/sscmapapp |
| Home Weather Watch | https://weather-watcher-theta.vercel.app/ | adam-cott/weather_watcher |
| NBA News Hub | https://nba7.vercel.app | adam-cott/nba7 |

### To add a project
1. Fill in `projects/project-5.qmd` using the pattern above
2. Uncomment its line under the Projects menu in `_quarto.yml` and set the menu text
3. Add a card to Featured Projects in `index.qmd`

### To restore "Problems I'm Exploring"
Uncomment the `problems.qmd` lines under `website.navbar.left` in `_quarto.yml` (and restyle `.problem-card` first).

---

## Commands

```bash
quarto preview   # local preview with live reload
quarto render    # build to _site/
```

Deploy = commit and push to `main`; the GitHub Action renders and publishes.

---

## Notes for AI Assistants

- Edit `.qmd` / `custom.scss` / `_quarto.yml`, never `_site/`
- Nav visibility is controlled by commenting/uncommenting in `_quarto.yml`; the `.qmd` files always exist
- Bio facts appear on both `index.qmd` and `about.qmd` — keep them in sync when editing either
- Project copy is written in first person, plain and specific (real numbers, honest "what I'd do differently"). Match that voice.
