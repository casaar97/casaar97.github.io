# Quotes page: implementation plan

Role: Architect. Source: `docs/quotes/BRIEF.md` and `docs/quotes/SPEC.md`.

## Stack

Use plain HTML and CSS in `quotes/index.html` and `quotes/quotes.css`. Static cards meet every
requirement without client-side code. GitHub Pages can serve both files directly. This keeps the
quotes available with scripts disabled and avoids a build step. A framework, JavaScript, a bundler
and a data fetch would add failure modes without adding required behavior. The page does not import
the landing stylesheet and does not change another page.

## File contract

| File | Responsibility |
|---|---|
| `quotes/index.html` | Metadata, navigation, hero, stats and the complete static quote list. |
| `quotes/quotes.css` | Brand tokens, page layout, cards, responsive grid, focus and reduced motion. |
| `docs/quotes/DESIGN.md` | Visual decisions and component states. |
| `docs/quotes/tokens.json` | Design tokens used by the CSS implementation. |
| `docs/quotes/SEO.md` | Canonical URL, metadata and discovery contract. |
| `docs/quotes/TEST.md` | Acceptance test steps and recorded results. |
| `sitemap.xml` | One entry for the canonical quotes URL. |

## Static data contract

The quote list lives directly in `quotes/index.html`. It is not a JSON file, a script or a separate
include. This is the only storage format that needs neither JavaScript nor a build step.

Adapt the marker pattern from `dieta/index.html`. Use `<!-- QUOTES:START -->` immediately before the
first card. Use `<!-- QUOTES:END -->` immediately after the last card. Everything between these
markers is the owner-editable list. The release contains nine cards between the markers.

The owner edits one complete card at a time:

1. Change only the text inside the quote paragraph, author span and optional source cite.
2. Preserve the quote text and its original language. Set the blockquote `lang` attribute when its
   language differs from the page language.
3. Duplicate or remove a complete `figure.quote-card` to change the list. Do not change its element
   structure.
4. Remove the entire `cite.quote-source` element when a quote has no source. Never leave an empty
   cite, separator or source line.
5. Update the numeric quote count in the hero stats after adding or removing a card. The initial
   value is `9`. Static HTML cannot calculate this total without adding prohibited behavior.
6. Keep only verifiable attributions. Do not invent replacement text, authors or sources.

The markers are editing boundaries only. They do not need a script or a preprocessing tool.

## Markup contract

### Grid

The cards are direct grid children. Do not add row wrappers or an extra container around each card.

```text
main.quotes-main
└── section.quotes-grid[aria-label="Citas"]
    ├── <!-- QUOTES:START -->
    ├── figure.quote-card × 9
    │   └── card contract below
    └── <!-- QUOTES:END -->
```

The page header stays outside `main`. It follows the Gym and Diet pattern. The navigation contains
the home link and badge. The hero contains one Spanish `h1`, a Spanish subtitle and a stats row.
The stats row contains the visible number `9`. The page head contains the Spanish title and
description plus the canonical URL from `docs/quotes/SEO.md`.

### One card

```text
figure.quote-card
├── blockquote.quote-text[lang="original language code"]
│   └── p
│       └── quote text only
└── figcaption.quote-attribution
    ├── span.quote-author
    │   └── author name
    └── cite.quote-source [optional]
        └── source name
```

The paragraph holds the quote without an author or source. The figcaption holds the complete
attribution. The source cite is absent when no source exists. No card needs a link, button, image,
icon or empty placeholder element.

## CSS contract

`quotes/quotes.css` owns all page styles. Use the brand tokens from the brief and record them in
`docs/quotes/tokens.json`. Apply global `border-box` sizing. Reset the default margins of `body`,
`figure`, `blockquote` and the quote paragraph.

### Grid and breakpoints

Use mobile-first media queries. The lower bound is inclusive in each rule.

| Viewport | Rule | Columns |
|---|---|---|
| Below 600 px | Base `.quotes-grid` rule | `minmax(0, 1fr)` |
| 600 px through 1023 px | `@media (min-width: 600px)` | `repeat(2, minmax(0, 1fr))` |
| 1024 px and above | `@media (min-width: 1024px)` | `repeat(3, minmax(0, 1fr))` |

The grid uses `display: grid`, a `1.25rem` gap and `align-items: stretch`. The main container uses
the same `56rem` maximum width and horizontal padding pattern as Gym and Diet. Let the stats row
wrap on narrow screens.

Use `minmax(0, 1fr)` in every column rule. Set `min-width: 0` on cards. Allow long words and source
names to wrap. These rules prevent a card from forcing horizontal overflow from 320 px through
1920 px.

### Equal-height cards

Grid stretching controls the height of each row. Keep `grid-auto-rows` at `auto` so each row sizes
to its own tallest card. Do not set `align-items: start`, fixed card heights or equal heights across
all rows.

Each card uses flex layout with a column direction. The blockquote grows to fill the remaining card
space. The figcaption follows at the bottom with a normal top margin. A short quote needs no filler
element or empty source line. Every card keeps `height: auto`. Grid stretch supplies the row height.

### Type scale

| Element | Size | Line height | Weight | Color role |
|---|---:|---:|---:|---|
| Hero `h1` | `2.25rem` | `1.2` | `600` | Primary |
| Quote paragraph | `1.125rem` | `1.6` | `400` | Primary |
| Subtitle | `1rem` | `1.6` | `400` | Muted |
| Author | `0.875rem` | `1.5` | `600` | Primary |
| Stats and back link | `0.85rem` | `1.5` | `500` | Primary or muted |
| Source | `0.8rem` | `1.5` | `400` | Muted |
| Navigation badge | `0.7rem` | `1.4` | `600` | Accent |

The quote paragraph must remain larger than the author at every viewport. Use locally available
Inter, followed by system sans-serif fallbacks. Do not download a font. Use the brand surface,
background, text, muted and border tokens to meet the contrast criteria.

### Interaction and motion

Use a visible `2px` accent outline with offset on `:focus-visible`. Never remove the browser outline
without a visible replacement. Keep the home link in normal reading order. Add no animation,
transition or smooth scrolling. If a later design adds motion, a `prefers-reduced-motion: reduce`
rule must remove it before release.

Do not add image URLs, tracking resources, script tags, stylesheet imports or off-site asset links.
In particular, omit Google Fonts and its preconnect links.

## The decision a builder can miss

**Do not copy the Google Fonts links from Gym, Diet or the current metadata example in
`docs/quotes/SEO.md`.** They conflict with CA-27, which permits requests only to the site itself.
The specification takes precedence. Declare Inter in the CSS font stack without a web-font request.
The Backend ticket must update the SEO example. Do not change the existing Gym or Diet pages.

## Ticket graph

```text
T-1 → T-2 → T-3 ─┐
          └→ T-4 ─┴→ T-5 → T-6 → T-7
```

Each ticket is one work session. A failed test or review returns a scoped finding to the responsible
role. It does not expand the release scope.

### T-1 — Design contract

- **Deliverable:** Visual decisions and tokens for the grid, cards, type, contrast and focus states.
- **Files:** `docs/quotes/DESIGN.md`, `docs/quotes/tokens.json`.
- **Dependencies:** None. Use this approved plan and the brief.
- **Covers:** Design decisions for CA-6 through CA-12, CA-19 through CA-21, CA-23 and CA-26.

### T-2 — Static page and quote list

- **Deliverable:** Complete semantic page shell, metadata and nine verified static quote cards.
- **Files:** `quotes/index.html`.
- **Dependencies:** T-1.
- **Covers:** CA-1 through CA-5, CA-13 through CA-18 and CA-24 through CA-29.

### T-3 — Responsive card styling

- **Deliverable:** Complete page CSS with the grid, equal-height cards, type scale and focus states.
- **Files:** `quotes/quotes.css`.
- **Dependencies:** T-1 and T-2.
- **Covers:** CA-6 through CA-12, CA-19 through CA-23 and the visual parts of CA-25 through CA-27.

### T-4 — SEO and discovery alignment

- **Deliverable:** Updated SEO contract and one retained sitemap entry for `/quotes/`. Verify the
  canonical metadata in the page. Remove the external-font example from the SEO contract. Do not
  duplicate the sitemap entry that already exists.
- **Files:** `docs/quotes/SEO.md`, `sitemap.xml`.
- **Dependencies:** T-2.
- **Covers:** CA-27, CA-29 and CA-30.

### T-5 — Acceptance testing

- **Deliverable:** Repeatable test steps and pass or fail evidence for every acceptance criterion.
  Include 320, 599, 600, 1023, 1024 and 1920 px widths. Test scripts disabled, keyboard-only use,
  reduced motion, optional sources and network requests.
- **Files:** `docs/quotes/TEST.md`.
- **Dependencies:** T-3 and T-4.
- **Covers:** Verification of CA-1 through CA-30.

### T-6 — Release review

- **Deliverable:** Read-only review against the specification and test evidence. Return an explicit
  approve or reject verdict in the reviewer reply.
- **Files:** None. Review all release files without editing them.
- **Dependencies:** T-5.
- **Covers:** Final verification of CA-1 through CA-30 and the no-goals.

### T-7 — Merge and publish

- **Deliverable:** Approved branch merged into `main`. Verify the published page and sitemap afterward.
- **Files:** No new files. Merge the reviewed release without direct content changes.
- **Dependencies:** T-6 with an approve verdict.
- **Covers:** Release of CA-1 through CA-30.
