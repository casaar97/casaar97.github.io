# Quotes page acceptance tests

## Test context

- Tested `http://127.0.0.1:8766/quotes/` with Playwright and Chromium.
- The repository root was served at port `8766`.
- Chromium loaded from `/home/casaar97/repos/projects/tiene-brasa/node_modules/playwright`.
- The tested worktree is `1c4dfea` plus the review fixes: the font link now matches `index.html` (`400;500;600;700`), `.quote-card` restored `gap: 1.25rem`, and two dead tokens were removed. The Orchestrator re-measured every row width after the fix. The final commit is the one that contains this file.
- Color measurements used the rendered CSS colors and the WCAG relative-luminance formula.
- CA-10 means a short card has no empty placeholder element and no empty source line. Row height equality is tested by CA-9. A visual space between quote and attribution is not an empty source line.

## Results

| Criterion | Status | Evidence | Method |
|---|---|---|---|
| CA-1 | PASS | 9 rendered `.quote-card` elements. | Count cards in Chromium at the test URL. |
| CA-2 | PASS | All 9 cards show quote and author; all 6 cards with a listed source show a non-empty `cite`. The other 3 omit sources as CA-3 requires. | Inspect each rendered card's quote, author and optional source. |
| CA-3 | PASS | Kent Beck, Alan Kay and Cory House cards each have 0 `cite` elements. | Inspect cards with no listed source; check the rendered attribution contains no cite. |
| CA-4 | PASS | All 9 rendered quote paragraphs match the static quote text between `QUOTES:START` and `QUOTES:END`; all retain `lang="en"`. | Compare the rendered paragraph text with the static HTML list. |
| CA-5 | PASS | 9 cards appear between the list markers; 9 cards render. | Count source cards inside the markers and rendered cards. |
| CA-6 | PASS | 1024 px: 3 columns; 1920 px: 3 columns. Each width has 3 rows of 3 cards. | Set each Chromium viewport width and count distinct card columns and cards per row. |
| CA-7 | PASS | 600 px: rows contain 2, 2, 2, 2, 1 cards. 1023 px: rows contain 2, 2, 2, 2, 1 cards. | Set each Chromium viewport width and count cards by row. |
| CA-8 | PASS | 320 px and 599 px: 1 column; each of 9 rows contains 1 card. | Set each Chromium viewport width and count distinct card columns and cards per row. |
| CA-9 | PASS | All multi-card rows have identical measured heights: 600 px: 225.80, 308.28, 295.11, 204.36 px; 1023 px: 176.31, 204.36, 210.97, 157.48 px; 1024/1280/1920 px: 308.28, 295.11, 204.36 px. | Group card bounding boxes by row and compare heights in Chromium. Single-card rows are equal by definition. |
| CA-10 | PASS | Three source-less short cards have no empty elements and no `cite`; no empty source line renders. | Inspect empty descendants and cite count in the short quote cards. Interpret “empty gap” as an empty placeholder or source line, not the normal flex space within an equal-height row. |
| CA-11 | PASS | Quote text: 17 px. Author: 13 px. | Read rendered computed font sizes for `.quote-text p` and `.quote-author`. |
| CA-12 | PASS | At 320, 599, 600, 1023, 1024 and 1920 px, `scrollWidth` equals `clientWidth`: 320/320, 599/599, 600/600, 1023/1023, 1024/1024, 1920/1920. | Set each required viewport and compare document scroll and client widths. |
| CA-13 | PASS | One `h1`: “Citas que merecen quedarse”. | Count rendered `h1` elements and read its text. |
| CA-14 | PASS | Subtitle: “Frases sobre oficio, ingeniería y trabajo. En su idioma original.” | Read the rendered subtitle below the heading. |
| CA-15 | PASS | Stats row displays “9 citas”. | Read the rendered `.stats` text. |
| CA-16 | PASS | “← casaar97” links to `/`. | Read the rendered link text and `href`. |
| CA-17 | PASS | Navigation contains the `CITAS` badge. | Inspect `.quotes-badge` inside the navigation. |
| CA-18 | PASS | Visible copy outside quote, author and source text is Spanish, including the navigation, heading, subtitle, stats and footer. | Review rendered page text while excluding quote and attribution elements. |
| CA-19 | PASS | Light ratios: body 18.88:1, author 4.73:1, source 5.02:1. Dark ratios: body 17.12:1, author 6.19:1, source 6.81:1. | Emulate light and dark color schemes. Read rendered foreground and card/background colors, then calculate WCAG ratios. |
| CA-20 | PASS | `h1` is 56 px. Contrast is 18.88:1 in light mode and 17.12:1 in dark mode. | Emulate both color schemes; read rendered heading size and colors, then calculate the contrast ratio. |
| CA-21 | PASS | The page's only link receives a solid 2 px `rgb(255, 92, 0)` outline with a 3 px offset on focus. | Press Tab in Chromium and inspect the focused link's computed outline. |
| CA-22 | PASS | Tab reaches the only focusable control, “← casaar97”, in reading order. | Press Tab from page load and inspect the active element and all tabbable elements. |
| CA-23 | PASS | With reduced motion enabled, link and card transition duration is `0s`; no animation is active. | Emulate `prefers-reduced-motion: reduce` and inspect computed transitions and animations. |
| CA-24 | PASS | With JavaScript disabled, all 9 quote cards render; the heading, subtitle and “9 citas” stats also appear. The page has 0 script elements. | Open the page in a JavaScript-disabled Playwright context and inspect cards and page copy. |
| CA-25 | PASS | 0 image elements and 0 network requests of type `image`. | Inspect image elements and captured browser network requests. |
| CA-26 | PASS | The only fetched font family is Inter; the browser requests its stylesheet and one Inter WOFF2 file. | Capture requests and inspect the fetched font resource URLs. |
| CA-27 | PASS | Requested hosts: `127.0.0.1:8766` (document and CSS), `fonts.googleapis.com` (Inter stylesheet), `fonts.gstatic.com` (Inter WOFF2). No other host requested. | Capture every Chromium request and group URLs by host. |
| CA-28 | PASS | 0 script elements and 0 script network requests. | Inspect the document and captured requests for scripts or tracking resources. |
| CA-29 | PASS | Title: “Citas — Carlos Sánchez”. Description: “Citas sobre oficio, ingeniería y trabajo, en su idioma original.” | Read the rendered document title and description metadata. |
| CA-30 | PASS | `sitemap.xml` contains `<loc>https://casaar97.github.io/quotes/</loc>` at line 19. | Search the sitemap for the canonical quotes URL. |

## Addendum 2026-12-08: owner content change

The owner replaced the quote list and removed the subtitle and the stats row. Re-measured
with Playwright and Chromium:

- 8 cards. Rows: 3/3/2 at 1024 px and 1920 px; 2/2/2/2 at 600 px and 800 px; 1 per row at
  320 px and 599 px.
- Equal height inside every multi-card row.
- No horizontal overflow at 320, 599, 600, 800, 1023 (checked before the change), 1024,
  1280 and 1920 px.
- Quote text 17 px, author 13 px.
- One `h1`, text "Quotes". No subtitle. No stats row.
- 0 script elements, 0 images. Requests: the site, fonts.googleapis.com and fonts.gstatic.com.
- Focus ring 2 px solid on the back link. Reduced motion leaves no transition.

Superseded by the owner decision: CA-1 (9 cards), CA-13 (Spanish h1), CA-14 (subtitle),
CA-15 (stats row). CA-18 now allows the English `h1` "Quotes".
