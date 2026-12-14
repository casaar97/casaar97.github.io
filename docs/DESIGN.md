# Personal Website Color Design

This document records the current colors and a proposed color update. It does not change
the site. Frontend must confirm the owner decisions below before implementation.
The existing design document covers only quotes, so this site-wide document lives at
`docs/DESIGN.md`.

The owner tracks the gym and diet page scope as decision item 7. Do not change either page
until the owner answers. The recommended option is to recolor the gym accent and keep the
diet green. Decide separately whether either page gets the warm off-white background.

## Page and Theme Map

| Pages | Styles | Theme |
|---|---|---|
| `/` and `/es/` | `styles.css` | Light and dark. JavaScript sets `data-theme` from the saved choice or OS preference. |
| `/quotes/` | `quotes/quotes.css` | Light and dark with `prefers-color-scheme`. It duplicates the main brand tokens. |
| `/gym/` | `gym/gym.css` | Light only. It has its own palette and uses the orange accent. |
| `/dieta/` | `dieta/dieta.css` | Light only. It has its own palette and a green accent. |

The quote page has no `--text` or `--header-bg` token. Its header uses `--bg`.
The gym and diet pages do not share the main CSS tokens.

## Current Palette

| Token | Main light | Main dark | Quotes light | Quotes dark |
|---|---|---|---|---|
| Background | `--bg: #ffffff` | `--bg: #0f0f0f` | `--bg: #ffffff` | `--bg: #0f0f0f` |
| Header | `rgba(255, 255, 255, 0.85)` | `rgba(15, 15, 15, 0.85)` | `--bg` | `--bg` |
| Foreground | `--fg: #111111` | `--fg: #f2f2f2` | `--fg: #111111` | `--fg: #f2f2f2` |
| Body text | `--text: #3d3d3d` | `--text: #c6c6c6` | Not defined | Not defined |
| Muted text | `--muted: #6f6f6f` | `--muted: #9a9a9a` | `--muted: #6f6f6f` | `--muted: #9a9a9a` |
| Border | `--border: #e8e8e8` | `--border: #262626` | `--border: #e8e8e8` | `--border: #262626` |
| Accent | `--accent: #ff5c00` | Inherited `#ff5c00` | `--accent: #ff5c00` | Inherited `#ff5c00` |
| Accent text | `--accent-text: #cc4600` | `--accent-text: #ff5c00` | `--accent-text: #cc4600` | `--accent-text: #ff5c00` |
| Selection text | `#ffffff` | `#ffffff` | `#ffffff` | `#ffffff` |

The main header is translucent. Its displayed color can include the content behind it.
The quotes header uses the page background directly.

The separate gym palette is `--bg: #fafafa`, `--surface: #ffffff`,
`--fg: #111111`, `--muted: #6f6f6f`, `--accent: #ff5c00`, and
`--border: #e8e8e8`. It has no dark scheme.

The separate diet palette is `--bg: #fafafa`, `--surface: #ffffff`,
`--fg: #111111`, `--muted: #6f6f6f`, `--accent: #4c9e72`, and
`--border: #e8e8e8`. It has no dark scheme.

## Proposed Palette

| Token | Light | Dark | Reason |
|---|---|---|---|
| Background | `#f7f5f2` | `#0f0f0f` | Warm off-white for light mode. Keep the existing dark background. |
| Header | `rgba(247, 245, 242, 0.85)` | `rgba(15, 15, 15, 0.85)` | Match each page background. |
| Foreground | `#111111` | `#f2f2f2` | Existing values keep strong contrast. |
| Body text | `#3d3d3d` | `#c6c6c6` | Existing values keep strong contrast. |
| Muted text | `#6f6f6f` | `#9a9a9a` | Existing values still pass for small text. |
| Accent | `#a87552` | `#c89b78` | Use a warm, mid-tone mocha in light mode and a lighter mocha on the dark background. |
| Accent text | `#8b593c` | `#c89b78` | Use the darker light-mode shade for small text. |
| Border | `#e8e8e8` | `#262626` | Keep for subtle dividers. These values do not reach 3:1 for component boundaries. |
| Selection text | `#111111` | `#111111` | Dark text passes over both mocha accents. |

Use the scheme accent for focus outlines and accent borders too. White text has only 3.94:1
contrast on the light mocha and 2.50:1 on the dark-mode mocha. The proposed dark selection
text has 4.79:1 and 7.57:1 contrast, respectively.

## WCAG Contrast

Ratios use the WCAG relative-luminance formula. Text below 18pt regular or 14pt bold needs
4.5:1. Large text and meaningful UI boundaries need 3:1.

| Text pair | Current light | Proposed light | Current dark | Proposed dark |
|---|---:|---:|---:|---:|
| Foreground on background | `#111111` / `#ffffff`: 18.88:1, pass | `#111111` / `#f7f5f2`: 17.35:1, pass | `#f2f2f2` / `#0f0f0f`: 17.12:1, pass | 17.12:1, pass |
| Body text on background | `#3d3d3d` / `#ffffff`: 10.86:1, pass | `#3d3d3d` / `#f7f5f2`: 9.98:1, pass | `#c6c6c6` / `#0f0f0f`: 11.22:1, pass | 11.22:1, pass |
| Muted text on background | `#6f6f6f` / `#ffffff`: 5.02:1, pass | `#6f6f6f` / `#f7f5f2`: 4.62:1, pass | `#9a9a9a` / `#0f0f0f`: 6.81:1, pass | 6.81:1, pass |
| Accent text on background | `#cc4600` / `#ffffff`: 4.73:1, pass | `#8b593c` / `#f7f5f2`: 5.37:1, pass | `#ff5c00` / `#0f0f0f`: 6.19:1, pass | `#c89b78` / `#0f0f0f`: 7.68:1, pass |
| Accent on background | `#ff5c00` / `#ffffff`: 3.10:1, pass for large text and UI; fail for small text | `#a87552` / `#f7f5f2`: 3.62:1, pass for large text and UI; fail for small text | `#ff5c00` / `#0f0f0f`: 6.19:1, pass | `#c89b78` / `#0f0f0f`: 7.68:1, pass |
| Selection text on accent | `#ffffff` / `#ff5c00`: 3.10:1, fail for small text | `#111111` / `#a87552`: 4.79:1, pass | `#ffffff` / `#ff5c00`: 6.19:1, pass | `#111111` / `#c89b78`: 7.57:1, pass |

The gym page uses `#ff5c00` directly for small labels and badge text. Its contrast is
about 3.1:1 on white and 3.0:1 on `#fafafa`, so those text uses fail AA. The proposed
mocha accent gives 3.77:1 on `#fafafa`, which still fails for small text. Use
`#8b593c` for small accent text; it gives 5.60:1 on `#fafafa`. Use `#111111`, not white,
for text placed on the mocha accent.

The current light border `#e8e8e8` on white has 1.23:1 contrast. The proposed off-white
background makes it 1.13:1. The current dark border on `#0f0f0f` has 1.27:1. These can
remain subtle separators, but they fail 3:1 if a border alone identifies a UI component.

## Orange and Pure White Occurrences

This inventory covers source files, design notes, SVGs, and raster images. It groups
repeated uses by file.

| Location and value | Use | Classification |
|---|---|---|
| `styles.css:3,11,14,36` — `#FF5C00`, `#ff5c00`, `#cc4600` | Brand comment, accent, and accessible accent text in both themes. | Must change to the proposed accent values. |
| `quotes/quotes.css:3,13,14,27` — `#FF5C00`, `#ff5c00`, `#cc4600` | Brand comment and duplicated quote-page accent tokens. | Must change with the main palette. |
| `gym/gym.css:3,11` — `#FF5C00`, `#ff5c00` | Brand comment and accent used by labels, badges, links, and markers. | Owner decision: include this separate page in the brand update. |
| `dieta/dieta.css:3,11` — `#4C9E72`, `#4c9e72` | Green brand comment and diet accent. | Keep. This is not the site orange. |
| `index.html:26`, `es/index.html:26`, `quotes/index.html:12` — `%23FF5C00` | Inline favicon fill. | Must change to the chocolate accent. |
| `og.png`, `og-es.png` — pixel value `#ff5c00` | Orange top rule, eyebrow text, and name punctuation. | Must update both preview images. |
| `assets/logos/aws.svg:23,61,66` — `#ffffff`, `#ff6200` | SVG page-color metadata and AWS logo brand color. | Keep. These belong to the company asset, not this site's palette. |
| `styles.css:7,16,63`; `quotes/quotes.css:10,16`; `gym/gym.css:8,39,170`; `dieta/dieta.css:8,39,172,528` — `#ffffff` | Page or surface backgrounds, translucent header, selection text, and white text on colored markers. | Must change main and quote backgrounds to `#f7f5f2`. Owner decision for gym and diet backgrounds. Use `#111111` for selection text and text on mocha markers. Keep other white text only where contrast passes. |
| `index.html:6,39,342`; `es/index.html:6,39,342`; `quotes/index.html:7` — `#ffffff` | Light browser theme color and the main pages' theme-color script. | Must change to `#f7f5f2`. Keep dark theme color `#0f0f0f`. |
| `docs/quotes/tokens.json:4,8-11,14,18-21`; `docs/quotes/BRIEF.md:33-37`; `docs/quotes/DESIGN.md:8-10,55-56,66,77,84,93,97,105,110`; `docs/quotes/TEST.md:36` — documented color values | Quote-page palette source and design/test records. | Must update when Frontend applies the palette. |
| `assets/logos/cabify.svg` — `fill="white"` | White inside the Cabify company mark. | Keep. It is not a site background. |
| `og.png`, `og-es.png` — pixel value `#ffffff` | Main preview-image background. | Must change to `#f7f5f2`. |

The files contain other whites and oranges used in independent page styles. See the page
map and the owner decision for gym and diet scope before changing those files.

## Frontend File Order

1. `styles.css`: update the shared light and dark tokens.
2. `quotes/quotes.css`: apply the matching light and dark tokens.
3. Do not change `gym/gym.css` until the owner answers decision item 7.
4. Do not change `dieta/dieta.css` until the owner answers decision item 7.
5. `index.html`, `es/index.html`, and `quotes/index.html`: update theme colors and inline
   favicon fills. Keep their page content and Open Graph URLs.
6. `docs/quotes/tokens.json`, `docs/quotes/BRIEF.md`, `docs/quotes/DESIGN.md`, and
   `docs/quotes/TEST.md`: keep the quote-page records in sync with its CSS.
7. Regenerate or edit `og.png` and `og-es.png` to use the new background and accent.

After approval, use `accentText` for small gym labels and `#111111` for text on mocha
markers. Do not recolor company logos in `assets/logos/`. Do not change the diet accent.
Keep the dark page background unless the owner requests a separate change.
