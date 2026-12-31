# CLAUDE.md — AI Assistant Guide for `shortcut`

## Project Overview

`shortcut` is a **single-file, static HTML browser start page** — a personal productivity dashboard that displays a grid of links to frequently visited web services. There are no build steps, no package managers, and no external dependencies: icons and flags are embedded in the page.

- **Primary file:** `index.html` (all HTML, CSS, and JS in one file)
- **Local assets:** `iconos/` (app icon only) and `manifest.webmanifest` (makes the page installable)
- **Deployment:** GitHub Pages (static serving of `index.html` directly)
- **No framework, no build tool, no test suite**

---

## Repository Structure

```
shortcut/
├── index.html        # Entire application (HTML + inline CSS + inline JS)
├── iconos/           # App icon: app.svg and its PNG versions
├── manifest.webmanifest # Installable app data
├── .gitignore        # Keeps accesos-empresa.json out
├── shorcut.png       # Project screenshot (used in README)
└── README.md         # Minimal project description
```

---

## Architecture: `index.html`

### CSS
- One inline `<style>` block in `<head>`
- Theming uses CSS custom properties (`--bg`, `--surface`, `--text`, `--muted`, `--accent`, `--card-size`...)
- Dark theme is the default; light theme is `data-theme="light"` on `<html>`
- Everything should fit without scrolling at 1440 × 765 with 100px cards and the planner closed: keep the header compact
- Breakpoints: `1240px` (above it, the header is a single line; below, clocks in two rows), `900px` (stacked header), `480px` (phone)

### HTML
- `<header>`: Barcelona time and date, search box, countdown to 18:00, size and theme buttons, and a row of 8 clocks ordered west to east. Each clock declares its time zone in `data-zone`; the green dot means office hours there (Mon-Fri, 9 to 18) and the orange one a holiday. The meeting planner and the holiday notice go below
- `<main>`: one `<section class="group">` per group (Trabajo, Sistemas, Datos e IA, Personal)

### JavaScript

| Function | Purpose |
|---|---|
| `toggleTheme()` / `applyTheme()` | Cycles automatic (system), light and dark theme |
| `adjustCardSize(change)` | Resizes cards ±10px (clamped 60-180px) |
| `togglePlanner()` / `updatePlan()` | Meeting planner: the clocks show a chosen day and time |
| `copyMeeting()` | Copies the planned time in every office as text |
| `holidaysOf(zone, year)` | Holidays of a country or city, computed from rules |
| `findBestTime()` | Best slot for a one-hour meeting with the chosen countries (Barcelona always takes part) |
| `showHolidays(date)` | Today's holidays and, outside the planner, those of the next 7 days |
| `updateCountdown()` | Countdown to 18:00 in Barcelona, warning style under 30 min; on weekends and holidays it shows a message |
| `filterCards()` / `searchGoogle()` | Filters the cards; with no match, searches Google |
| `loadLinks()` / `saveLinks()` / `showLinks()` | Reads, stores and draws the cards |
| `refreshLinks()` | Picks up changes made in other tabs. Call it before any change to `links` |
| `openEditor()` | Dialog to add, change, move or delete a link |
| `downloadLinks()` / `parseLinks()` | Exports and imports the JSON file |

### Holidays
- `HOLIDAYS` has one entry per country (key: time zone) and `LOCAL_HOLIDAYS` one for Barcelona and one for Madrid. Barcelona's local holidays count as closed office; Madrid's are only shown
- **Every autumn**, when the BOE publishes next year's calendar, check Barcelona and Madrid. Madrid's yearly changes go in the table by year inside `LOCAL_HOLIDAYS.Madrid`
- `CHINESE_NEW_YEAR` is a fixed table up to 2035
- Not included: Eid in the Philippines and Argentine bridge days or moves by decree (announced every year)

**State persistence:** `localStorage` stores `theme`, `cardSize`, `companyLinks`, the flag for changes not yet downloaded and `planWithout` (countries left out of the planner).

**Keyboard:** typing anywhere or `Ctrl+Space` focuses the search, `Enter` opens the marked card (or searches Google if there is none), `Ctrl+Enter` or `Cmd+Enter` always searches Google, `Esc` clears. It is used on both Mac and Windows.

---

## Shortcut Cards

Each card is an `<a>` inside the `.grid` of its group:

```html
<a class="card" target="_blank" rel="noopener" href="https://example.com" title="Description" style="--brand: #2684ff"><span class="icon" style="--icon: url(data:image/svg+xml,...)"></span><span class="name">Name</span></a>
```

The icon can be:
- `<span class="icon">`: single-color SVG painted with `--brand`, embedded as a percent-encoded `data:` URI (taken from simple-icons)
- `<span class="tile"><span class="icon">`: white icon on a `--brand` square (add `wide` for detailed drawings)
- `<img class="logo">`: image as a `data:` URI
- `<span class="letter">`: initial, when there is no logo

### Company links are private

This repository and its page are public. **Never commit company addresses** (internal hosts, or any tool the company uses). They live in `accesos-empresa.json`, a file the owner keeps outside the repository and imports with the "Importar accesos" button; the page stores it only in `localStorage`.

```json
{ "links": [ { "group": "Trabajo", "position": 0, "name": "Name", "url": "https://...", "title": "Description", "color": "#2684ff", "kind": "icon", "icon": "icon-url.svg", "tag": "PRO" } ] }
```

`kind` is `icon`, `tile`, `logo`, `letter` or `pulse`; `position` is the final place in the group; `tag` and `wide` (detailed drawings in a `tile`) are optional. Image logos go in `icon` as a `data:` URI. Icons that point to jsDelivr are downloaded once by `embedSavedIcons()` and kept in `localStorage`. Do not embed company logos in this repository, nor name files after company tools.

After the first edit in the page the links are stored and downloaded as `{ "version": 2, "links": [...] }`: the full ordered list, public links included, so new public cards in `index.html` no longer appear in that browser. Both formats can be imported.

Production and staging links carry `<small class="tag pro">PRO</small>` or `<small class="tag stg">STG</small>`.

---

## Conventions to Follow

### When Adding a New Shortcut Card
1. Add an `<a class="card">` to the right group, following the pattern above
2. Take the SVG from simple-icons and embed it percent-encoded (`encodeURIComponent`); do not link to external sites
3. Always include `target="_blank"`, `rel="noopener"` and a meaningful `title` (the search uses it)
4. Keep the name short (fits under a small card) and check that `--brand` is readable in both themes

### When Modifying CSS
- Use existing CSS variables; do not hardcode colors or sizes
- New theme-dependent styles should use `var(--...)` properties
- Add light variants under `[data-theme="light"]`

### When Modifying JavaScript
- Keep all JS in the existing `<script>` block — do not create external `.js` files
- Use `localStorage` for any new persistent settings
- Do not introduce framework or library dependencies

### General
- This is a **single-file application** — resist the urge to split into multiple files
- No build step exists; changes to `index.html` are immediately deployable
- No linter or formatter is configured; match the existing code style

---

## Git Workflow

- **Default branch:** `master`
- **Deployment branch:** `gh-pages` (mirrors master for GitHub Pages)
- **Feature branches:** Use the `claude/[description]-[sessionId]` naming convention
- **Merging:** PRs are merged into `master`, then `gh-pages` is kept in sync
- **Commit signing:** SSH-based signing is configured

```bash
# Standard development cycle
git checkout -b claude/feature-description-sessionId
# ... make changes to index.html ...
git add index.html
git commit -m "Descriptive message"
git push -u origin claude/feature-description-sessionId
```

---

## No Build, No Tests

- There is **no `npm install`**, no `package.json`, no bundler
- There are **no tests** — validate changes by opening `index.html` in a browser
- There is **no linter** — follow existing code style manually

---

## External Dependencies

None to load the page. `cdn.jsdelivr.net` is only contacted to embed the logo of a link added with "brand logo", or of imported links that still point there.

| Source | Used For |
|---|---|
| simple-icons v9, v13 | Brand SVG icons |
| flagcdn.com | Country flags (already embedded) |

No local npm packages. No lock file. No node_modules.
