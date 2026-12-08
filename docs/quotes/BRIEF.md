# Quotes page — shared brief

Read this first. It gives the facts every role needs. Do not repeat it in your artifact.

## Request

Add a quotes page to the personal site. The page shows quotes as cards, in rows of
three cards. Gym and Diet are the two existing pages of the same kind.

## Repository

- Path: `/home/casaar97/repos/projects/casaar97.github.io`
- Branch: `feat/quotes` is already checked out. Do not run git commands.
- Plain HTML and CSS. No build step, no bundler, no framework.
- GitHub Pages serves `main`. A push to `main` publishes the site.
- Existing pages: `index.html` (landing), `es/index.html` (Spanish landing),
  `gym/` (`index.html` + `gym.css`), `dieta/` (`index.html` + `dieta.css`).

## Page pattern (copy it from gym and dieta)

- One folder with `index.html` and its own CSS file. The new page is `quotes/`.
- Nav with a back link `<a href="/" class="back-link">&larr; casaar97</a>` and a badge.
- Hero with `h1`, subtitle and a short stats row.
- The page does not share `styles.css` with the landing.
- Page copy in Spanish. Quotes stay in their original language, mostly English.

## Brand

- Orange `#ff5c00`. Text `#111111`. Muted text `#6f6f6f`. Border `#e8e8e8`.
- Surface `#ffffff`, background `#fafafa`.
- Font Inter, weights 400, 500, 600 (max 800 only if a rule needs it).
- Radius 8px. One accent per page, used with intent.

## Layout of the cards

- Desktop: a grid of three columns. Each row holds three cards.
- Tablet: two columns. Mobile: one column.
- All cards in a row share the same height. A short quote must not leave a hole.
- The quote is the main element. The author is secondary.
- No JavaScript. If the page needs it, say why in your artifact.

## Content seed

- Nine quotes on craft, engineering and work.
- Each quote has text, author and, optionally, the source.
- Use verifiable attributions. Do not invent a quote or an author.
- The owner replaces the list later. Keep the list easy to edit.

## Constraints

- Semantic HTML. One `h1` per page. Quotes use `blockquote` and `figcaption`.
- Contrast at least 4.5:1 for body text and 3:1 for large text.
- Keyboard focus visible. Respect `prefers-reduced-motion`.
- No image, no font beyond Inter, no tracking script, no external request.

## Artifacts (English, in `docs/quotes/`)

| Role | File |
|---|---|
| ProductOwner | `docs/quotes/SPEC.md` |
| Architect | `docs/quotes/PLAN.md` |
| Designer | `docs/quotes/DESIGN.md` and `docs/quotes/tokens.json` |
| Tester | `docs/quotes/TEST.md` |
| Frontend | `quotes/index.html`, `quotes/quotes.css` |
| Backend | `docs/quotes/SEO.md` and the sitemap entry |
| Reviewer | verdict in your reply |
| Merger | merge in `main` |

Write only your own files. You may read every file. Do not touch `gym/`, `dieta/`,
`index.html` or `es/index.html`.
