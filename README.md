# Harsh Pandey — Portfolio Website

A single-page, animated portfolio site for **Harsh Pandey** (Data Analyst / AI Analyst / BI), styled as a live analytics dashboard — dark navy theme, monospace data labels, amber/teal/coral accent system, and Chart.js visualizations of the project portfolio itself.

Live reference build: `index.html` (open directly in any browser — no build step, no server required).

---

## ✨ What's animated

| Feature | Where | Behavior |
|---|---|---|
| **Boot sequence intro** | Full-screen overlay on load | Terminal-style lines type in (`importing pandas...`, `loading 14 projects...`) with a progress bar, then fades into the site. Click **SKIP ↷** to bypass instantly. |
| **Animated KPI counters** | Hero section | `14+`, `4`, `3` count up from 0 when scrolled into view. |
| **Cursor glow** | Hero background | A soft amber radial glow follows the mouse across the hero. |
| **Scrollspy navigation** | Top nav | The active section's nav link underlines automatically as you scroll. |
| **Scroll reveal** | Every section | Sections fade + slide up into place the first time they enter the viewport. |
| **Staggered skill chips** | Skills Matrix | Chips in each skill group fade in with a slight stagger when the group scrolls into view. |
| **Live project filter** | Projects section | Clicking a category chip smoothly fades/scales out non-matching project cards (mimics a SQL `WHERE` filter — the query bar text updates too). |
| **Animated charts** | Skills Matrix | Chart.js doughnut (project category breakdown) and horizontal bar (tech stack usage) animate in on load. |
| **Hover micro-interactions** | Cards, buttons, links | Subtle lift/translate on hover across KPI cards, project cards, and contact links. |

All motion respects `prefers-reduced-motion`: with it enabled, the boot sequence is skipped entirely and reveal/chip animations render in their final state immediately.

---

## 🗂 Structure

The page is organized as five numbered dashboard panels, matching the nav:

1. **Hero** — name, role, elevator pitch, and a KPI row (projects shipped, AI/LLM systems, APIs integrated, grad year)
2. **01 · About** — bio + a "status card" (location, availability, target roles)
3. **02 · Skills Matrix** — four skill-group chip clusters + two Chart.js visualizations
4. **03 · Projects** — a filterable grid of 14 projects across AI/LLM, Data & ML, BI, and Automation categories
5. **04 · Education & Certifications** — a timeline card + certification status list
6. **05 · Contact** — direct contact links + an availability status card, footer

---

## 🛠 Tech stack

- Plain **HTML5 / CSS3 / vanilla JS** — no framework, no build tools
- **Chart.js 4.4.4** (via CDN) for the two data visualizations
- **Google Fonts**: Space Grotesk (display), Inter (body), JetBrains Mono (data/labels)
- `IntersectionObserver` for scroll reveals, scrollspy, and counters (no scroll-event polling)

---

## 🚀 Running it

No install needed:

```bash
# just open it
open index.html          # macOS
start index.html         # Windows
xdg-open index.html      # Linux
```

Or serve it locally if you want clean relative paths for deployment testing:

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

## 📦 Deploying

This is a static single file — it deploys anywhere that serves static HTML:

- **GitHub Pages**: push `index.html` to a repo, enable Pages on the `main` branch
- **Netlify / Vercel**: drag-and-drop the file (or connect the repo) — zero config needed
- **Any static host**: just upload `index.html`

---

## ✏️ Customizing

- **Colors** — all theme colors are CSS custom properties in `:root` at the top of `<style>` (`--bg`, `--amber`, `--teal`, `--coral`, etc.). Change once, updates everywhere.
- **Content** — project cards, skills, education, and contact info are plain HTML in their respective `<section>` blocks; edit text directly.
- **Chart data** — the two Chart.js configs are at the bottom of the `<script>` tag; update the `data` and `labels` arrays to reflect new project counts or tech usage.
- **Project filter counts** — the filter chip labels (`ALL (14)`, `AI / LLM (4)`, etc.) are static text in the `.query-bar`; update the numbers if you add/remove projects, and make sure each new `.proj-card` has the matching `data-cat` attribute (`ai`, `data`, `bi`, or `auto`).
- **Boot sequence lines** — edit the five `.boot-line` divs inside `#boot` to change the intro copy.

---

## ♿ Accessibility notes

- Visible keyboard focus states (`:focus-visible`) throughout
- `prefers-reduced-motion` fully respected (boot sequence, reveals, chip stagger, and chart animation all disable)
- Semantic landmarks (`nav`, `header`, `section`, `footer`) and descriptive link text
- Color contrast kept above WCAG AA for body text against the dark background

---

*Built for Harsh Pandey — BCA graduate, Data Analyst / AI Analyst, Delhi NCR.*
