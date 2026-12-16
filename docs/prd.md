# Product Requirements Document: Margin & Spine Books

- Repository: `w0005-independent-bookstore-club`
- Concept: Independent bookstore and reading club
- Owner: gtkrshnaaa
- Status: Implemented (v1)
- Design direction: Classic obsidian amber

## 1. Product Summary
Margin & Spine is a design stock site for an independent bookstore and reading club. It centers on curated shelves, readable book detail pages, club schedules, events, and a persistent reading list that keeps browsing useful across visits.

## 2. Goals
- Make staff curation feel personal and easy to browse.
- Give each title a concise detail page with a clear reason to read it.
- Tie the catalog to club meetings and in-store events.
- Keep all browsing state local and dependency-free.

## 3. Non-Goals
- No live stock lookup or warehouse integration.
- No online payment or checkout.
- No social network or public user profiles.

## 4. Target Audience
Curious local readers, book club members, and gift shoppers who prefer curated shelves to endless search results.

## 5. Brand and Visual Direction
Classic obsidian amber theme: pitch black canvas, layered charcoal surfaces, amber accent buttons, Newsreader display headings, DM Sans interface copy, and thin white hairline borders.

## 6. Routes and Information Architecture
| Route | Purpose |
| --- | --- |
| `index.html` | Home with hero, featured shelves, club teaser, and visit CTA |
| `pages/shelves.html` | Shelf catalog with search, genre filters, and reading list |
| `pages/books/<slug>.html` | Book detail with synopsis, staff quote, and related titles |
| `pages/club.html` | Current pick, schedule, and past reads |
| `pages/events.html` | Event calendar and event detail placeholders |
| `pages/visit.html` | Hours, location, and shop notes |

## 7. Content Model
- Book: title, slug, author, genre, format, price, synopsis, staff quote, related titles.
- Club pick: book, month, meeting date, host, notes.
- Event: title, slug, date, time, host, description, capacity note.

## 8. MVP Features
- Shelf catalog with live search and genre filters.
- Book detail pages with staff quote and related titles.
- Reading list drawer with localStorage persistence.
- Club and events sections with clear date hierarchy.

## 9. Future Features
- Reading challenge tracker.
- Staff pick archive by year.
- Preorder notes for upcoming releases.

## 10. Interaction and State
- Storage keys: `margin-spine-list`, `margin-spine-favorites`.
- Search matches title, author, and staff quote.
- Dialogs trap focus and restore focus to the trigger.

## 11. Accessibility and Performance
- Semantic landmarks, skip link, visible focus rings, and live status regions.
- Cover images use intrinsic dimensions and compressed assets.
- Automated axe and Playwright coverage required once pages are implemented.

## 12. Technical Constraints
- Static HTML, modular CSS, classic deferred JavaScript under `window.MarginSpineApp`.
- Must run from `file://` and the unprivileged nginx container.
- Deployment enforces the dynamic 50% host CPU and memory budget.

## 13. Scaffold Status
The repo contains this PRD, the shared shell, themed placeholders, Docker config, and lifecycle scripts. Catalog data, content, interactions, and tests remain for later tasks.

## 14. Implementation Status
All PRD routes, data models, interactions, Three.js item renders, automated Playwright checks, and verification evidence are implemented in v1.
