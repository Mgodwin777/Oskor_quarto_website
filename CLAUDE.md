# OsKOR group website — handover notes

Quarto website for the Oswestry Keele Orthopaedic Research group (OsKOR), RJAH Orthopaedic Hospital / Keele University.
Maintained by Morgan Godwin (PhD student). Rebuilt in Dec 2026 from the old Hugo/Wowchemy site, which is in
`C:\Users\Morgan\spinal-studies-rjah-site` (source of all migrated content and images; read-only reference).

## Build, preview, publish
- Preview: `quarto preview` (live reload). Full build: `quarto render` → `_site/`.
- Publish: push to `main`. `.github/workflows/publish.yml` renders on GitHub Actions and publishes to the `gh-pages` branch.
- Live URL: https://mgodwin777.github.io/Oskor_quarto_website/  (repo: Mgodwin777/Oskor_quarto_website)
- No R code is executed anywhere (old knitr chunks were converted to plain markdown), so R isn't needed to build.
- `_site/` is still tracked in git from early commits; `/_site/` is now in .gitignore. Optionally run `git rm -r --cached _site` to untrack it.

## Structure
- `_quarto.yml` — navbar (Home, Team, Research▾[Projects, Publications, Equipment], News▾[Events, Posts], Vacancies, Contact), footer, theme.
- `theme.scss` — cosmo + NHS blue (#005EB8). `styles.css` — home banner, quick-link cards, team grid, contact page.
- `index.qmd` — home: `.hero` banner (images/hero.jpg, black tint rgba(0,0,0,.40)), about text, quick-link cards (raw HTML block), latest 3 news items from events/ + posts/.
- `about.qmd` — Contact page (address, email, phone, OpenStreetMap iframe). `vacancies.qmd` — currently "no open vacancies".
- Listing pages: `people.qmd`, `projects.qmd`, `publications.qmd`, `equipment.qmd`, `events.qmd`, `posts.qmd`.
- Content folders: `people/` (32 .qmd, photos in `people/images/`), `projects/` (20), `publications/` (105), `equipment/` (5), `events/` (7), `posts/` (3). Each item's images sit in a sibling folder named after its slug.
- `images/` — logo.png, hero.jpg, placeholder-person.png (listed under `resources:` in _quarto.yml so it's always copied).

## Content conventions
**People** (`people/<name>.qmd`): front matter `title`, `subtitle` (job title shown on card), `group`, `order` (sort within group; lower = first), `email`, `image: images/<file>`, `about: {template: trestles, ...links}`. Body: `## About`, `## Interests`, `## Education`.
`group` must be exactly one of: `Principal Investigators`, `Researchers`, `Support team`, `PhD Students`, `MPhil students`, `Emeritus`, `Alumni` — `people.qmd` has one listing per group filtered on this field. To move someone to alumni, just change `group`.
**Publications**: `title`, `date`, `author` (list), `venue` (journal — shown in the table), `description` (same as venue; keeps listing from pulling body text), `categories` (Journal article, Conference paper, Book chapter…). Do NOT use a field called `journal` — Quarto reserves it and validation fails. Body: venue, DOI/PDF buttons, `## Abstract`.
**Projects**: `categories` include status tags `Current projects` / `Completed projects` / `Future projects` plus topic tags; `description` = funding line; `image` = featured image.
**Events/posts**: `date`, `description`, `image`. Newest 3 appear on the home page automatically.

## Gotchas
- Some old photos have wrong EXIF orientation tags (Claire Mennan's was flagged "rotate 180" but pixels were upright). When processing images, check before applying EXIF rotation; re-save without EXIF.
- The old site had two `placeholder_image.jpg` files; the correct banner (lab group photo) is from `assets/media/`, not `static/media/`.
- Keep photos small (people ≤600px wide, others ≤1600px).
- `posts/org-mode-basics-2020-12-03.qmd` is `draft: true` on purpose (it described the old Hugo workflow).

## Open to-dos
- 17 publications have no `venue` (blank Journal column) — fill in from DOI.
- Most people have no real job title (subtitle defaults to their group) — get titles from the team.
- Morgan_Godwin.qmd has no photo yet (`image:` missing) and a short bio.
- Several old bios mention outdated status (e.g. "first year PhD student") — ask people to review their pages.
- Delete `.git/stale-index-lock-claude` (harmless leftover).
