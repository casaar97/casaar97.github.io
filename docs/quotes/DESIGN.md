# Quotes Page Design

This document sets the visual rules, layout, component inventory and states for `quotes/`. Every color, type size, weight, spacing value and radius comes from `docs/quotes/tokens.json`. Do not use any value outside `tokens.json`.

## 1. Brand Source and Real References

- **`styles.css` (Main Page — Brand Source of Truth):**
  - **Light palette (`:root`, `color.light`):** background `#ffffff` (`bg`), foreground `#111111` (`fg`), text `#3d3d3d` (`text`), muted `#6f6f6f` (`muted`), accent `#ff5c00` (`accent`), accessible small accent text `#cc4600` (`accentText`, 4.7:1 on `#ffffff`), border `#e8e8e8` (`border`), header background `rgba(255, 255, 255, 0.85)` (`headerBg`), selection text `#ffffff` (`selectionText`).
  - **Dark palette (`:root[data-theme="dark"]` / `@media (prefers-color-scheme: dark)`, `color.dark`):** background `#0f0f0f` (`bg`), foreground `#f2f2f2` (`fg`), text `#c6c6c6` (`text`), muted `#9a9a9a` (`muted`), accent `#ff5c00` (`accent`), small accent text `#ff5c00` (`accentText`, 6.2:1 on `#0f0f0f`), border `#262626` (`border`), header background `rgba(15, 15, 15, 0.85)` (`headerBg`), selection text `#ffffff` (`selectionText`).
  - **Six-step type scale (`font.size`):** `meta` (`0.8125rem`), `sm` (`0.9375rem`), `body` (`1rem`), `entry` (`1.0625rem`), `section` (`1.35rem`), `display` (`clamp(2.25rem, 6vw, 3.5rem)`).
  - **Font families and weights (`font.family`, `font.weight`):** Inter (`sans`) Loaded from Google Fonts (`wght@400;500;600` per `SPEC.md` CA-27) and monospace (`mono`). Weights are strictly `400` (`regular`), `500` (`medium`), and `600` (`semibold`).
  - **Focus and reduced motion:** Keyboard focus ring (`size.focusWidth` solid `accent`, `size.focusOffset` offset, `radius.focus`) and transition reset under `prefers-reduced-motion: reduce`.
- **`gym/` and `dieta/` (Layout References Only):**
  - `56rem` container max-width (`size.maxWidth`) and `1.5rem` horizontal page padding (`space.pageX`).
  - Header with top nav (`← casaar97` back-link on the left, bordered uppercase badge `CITAS` on the right) and hero block (`h1`, Spanish subtitle, stats row with a `4px` orange dot divider).
  - Three-column card grid (`.tips-grid`) with `1rem` gap (`space.gridGap`), `8px` card radius (`radius.card`), and responsive card padding (`1.25rem 1.5rem` on desktop, `1rem 1.25rem` below `600px`).

## 2. Theme Strategy (OS Theme via CSS Only, No JavaScript)

- **Decision:** The page follows the operating system theme automatically via CSS `@media (prefers-color-scheme: dark)` and does **not** ship a manual theme toggle button or any JavaScript.
- **Why:** `BRIEF.md` and `SPEC.md` (CA-24) mandate zero JavaScript unless required. Using `:root` for `color.light` (`color-scheme: light`) and `@media (prefers-color-scheme: dark) { :root { ... } }` for `color.dark` (`color-scheme: dark`) delivers full light and dark brand parity with zero JavaScript.

## 3. Screen Layout and Grid

The page uses a single centered column (`size.maxWidth`: `56rem`) with `1.5rem` horizontal padding (`space.pageX`) at all viewport widths.Page copy is in Spanish; quotes stay in their original language.

1. **Header (`<header>`):** Full-width `bg` background with a `1px solid` `border` bottom border.
   - **Nav (`<nav>`):** Max-width `56rem`, padding `1rem 1.5rem` (`space.navY`, `space.pageX`), flex row with space-between alignment.
     - Back link (`← casaar97`): `font.size.sm` (`0.9375rem`), `font.weight.medium` (`500`), `letterSpacing.tight` (`-0.01em`), color `fg` (hover: `accentText`).
     - Badge (`CITAS`): `font.family.mono`, `font.size.meta` (`0.8125rem`), `font.weight.medium` (`500`), uppercase, `letterSpacing.label` (`0.08em`), color `accentText`, `1px solid` `accent` border, padding `2px 8px` (`space.badgeY`, `space.badgeX`), radius `4px` (`radius.badge`).
   - **Hero (`<div>`):** Max-width `56rem`, padding `3rem 1.5rem 2.5rem` on desktop (`space.heroTopDesktop`, `space.pageX`, `space.heroBottomDesktop`) and `2rem 1.5rem 1.5rem` below `600px` (`space.heroTopMobile`, `space.pageX`, `space.heroBottomMobile`).
     - `h1`: `font.size.display` (`clamp(2.25rem, 6vw, 3.5rem)`), `font.weight.semibold` (`600`), `lineHeight.display` (`1.1`), `letterSpacing.display` (`-0.03em`), color `fg`, bottom margin `0.5rem` (`space.h1Bottom`).
     - Subtitle: `font.size.entry` (`1.0625rem`), `font.weight.regular` (`400`), `lineHeight.body` (`1.65`), color `muted`, bottom margin `1.25rem` (`space.subtitleBottom`).
     - Stats row: flex row with `0.75rem` gap (`space.statsGap`), `font.family.mono`, `font.size.meta` (`0.8125rem`), `font.weight.regular` (`400`), `letterSpacing.mono` (`0.02em`), color `muted`, separated by a `4px` (`size.statDivider`) circle (`radius.pill`) in `accent`.
2. **Main (`<main>`):** Max-width `56rem`, centered, padding `2.5rem 1.5rem 3rem` (`space.mainTop`, `space.pageX`, `space.mainBottom`).
   - **Quote Grid:** CSS Grid container holding the 9 quote cards.
   - **Desktop (`>= 1024px`, `grid.breakpointDesktop`):** 3 equal columns (`repeat(3, minmax(0, 1fr))`), gap `1rem` (`space.gridGap`).
   - **Tablet (`600px` to `1023px`, `grid.breakpointTablet`):** 2 equal columns (`repeat(2, minmax(0, 1fr))`), gap `1rem` (`space.gridGap`).
   - **Mobile (`< 600px`):** 1 column (`minmax(0, 1fr)`), gap `1rem` (`space.gridGap`).
   - **Row height alignment:** Grid items stretch to equal height (`align-items: stretch`). All cards in a row share the exact same height.
3. **Footer (`<footer>`):** Max-width `56rem`, centered, padding `1.5rem` (`space.footerY`), top border `1px solid` `border`, centered text (`font.size.meta`, `color.muted`).

## 4. Component Inventory

Do not add components outside this list:

1. **Top Navigation:** Back link (`← casaar97`) and Spanish page badge (`CITAS`).
2. **Hero Header:** Spanish page title (`h1`), Spanish subtitle and stats row (`9 citas` + dot divider + Spanish theme summary).
3. **Quote Card:** Semantic `<figure>` containing `<blockquote>` and `<figcaption>`.
4. **Page Footer:** Spanish footer note and link back to `/`.

## 5. Quote Card Anatomy and Hierarchy

Each card is a `<figure>` flex column (`display: flex; flex-direction: column; justify-content: space-between`) so that short quotes and long quotes share the row height while anchoring the attribution to the bottom of the card without leaving an empty hole above the border.

- **Container (`<figure>`):**
  - Background: `bg` (`#ffffff` in light, `#0f0f0f` in dark).
  - Border: `size.borderWidth` (`1px`) solid `border` (`#e8e8e8` in light, `#262626` in dark).
  - Radius: `radius.card` (`8px`).
  - Padding: `1.25rem 1.5rem` (`space.cardPadDesktopY`, `space.cardPadDesktopX`) at `>= 600px`; `1rem 1.25rem` (`space.cardPadMobileY`, `space.cardPadMobileX`) below `600px`.
  - Internal vertical gap between quote and attribution: `1.25rem` (`space.cardGap`).
- **Primary Element — Quote Text (`<blockquote>`):**
  - Font family: `font.family.sans` (Inter).
  - Font size: `font.size.entry` (`1.0625rem` / `17px`). Larger than both author (`0.8125rem`) and source (`0.8125rem`).
  - Font weight: `font.weight.regular` (`400`). Upright (`font-style: normal`).
  - Line height: `font.lineHeight.body` (`1.65`).
  - Letter spacing: `font.letterSpacing.tight` (`-0.01em`).
  - Color: `fg` (`#111111` on `#ffffff` = 18.9:1; `#f2f2f2` on `#0f0f0f` = 17.1:1).
  - Reset default browser margins (`margin: 0`).
- **Secondary Element — Attribution (`<figcaption>`):**
  - Pushed to the card bottom via flex layout (`margin-top: auto`), separated from the quote by a top border (`1px solid` `border`) and top padding `0.75rem` (`space.attributionTop`).
  - **Author Name:**
    - Font family: `font.family.sans` (Inter).
    - Font size: `font.size.meta` (`0.8125rem` / `13px`).
    - Font weight: `font.weight.semibold` (`600`).
    - Text transform: `uppercase`.
    - Letter spacing: `font.letterSpacing.label` (`0.08em`).
    - Line height: `font.lineHeight.section` (`1.2`).
    - Color: `accentText` (`#cc4600` in light = 4.7:1 on `#ffffff`; `#ff5c00` in dark = 6.2:1 on `#0f0f0f`, both passing WCAG AA 4.5:1 for small text).
  - **Optional Source (`<cite>` inside `<figcaption>`):**
    - Rendered on a new line below the author (`display: block; margin-top: 0.25rem` / `space.sourceTop`, `font-style: normal`).
    - Font family: `font.family.mono`.
    - Font size: `font.size.meta` (`0.8125rem` / `13px`).
    - Font weight: `font.weight.regular` (`400`).
    - Letter spacing: `font.letterSpacing.mono` (`0.02em`).
    - Color: `muted` (`#6f6f6f` in light = 5.0:1; `#9a9a9a` in dark = 6.8:1).
    - When a quote has no source, omit the `<cite>` element completely so no empty line or extra margin appears.

## 6. Four States of the Quote Card

1. **Default:**
   - Background `bg`, border `1px solid` `border`, radius `8px` (`radius.card`), no box-shadow.
   - Quote text in `fg`, author in `accentText`, optional source in `muted`.
2. **Hover:**
   - Border color transitions to `accent` (`#ff5c00`) over `0.2s ease` (`motion.duration`, `motion.easing`).
   - Background stays `bg`. No card lift, no transform, no drop shadow.
   - When `prefers-reduced-motion: reduce` is active, `transition: none` applies.
3. **Focus-visible:**
   - Navigation and footer links (`back-link`, footer link) show a `2px solid` `accent` (`#ff5c00`) outline with `3px` offset (`size.focusWidth`, `size.focusOffset`, `radius.focus`) on `:focus-visible`, and text color changes to `accentText` on hover.
   - If a card receives focus (`:focus-visible`), it uses the same `2px solid` `accent` outline with `3px` offset and border color `accent`.
4. **Long Quote:**
   - The card expands vertically with the text; `<blockquote>` never truncates, never uses `line-clamp`, and never scrolls internally.
   - Sibling cards in the same grid row stretch to match the tallest card's height (`align-items: stretch`).
   - Long words wrap cleanly (`overflow-wrap: break-word`) without pushing the column wider than `minmax(0, 1fr)`.

## 7. What the Page Must Not Do

- **No colors, sizes or weights from `gym.css` or `dieta.css`:** Only `styles.css` tokens (`tokens.json`) are permitted. Do not use weight `700` or `800`, and do not use `#fafafa`.
- **No italics on quotes, headings or sources:** Keep all quote text, headings, authors and `<cite>` elements upright (`font-style: normal`).
- **No decorative quotation marks:** Do not add background `“` glyphs, pseudo-element quote marks, icons or avatars.
- **No shadows or hover lifts:** Do not add `box-shadow` or `transform: translateY(...)` on cards.
- **No truncation or fixed card heights:** Never clip quote text with `overflow: hidden`, ellipsis or fixed pixel heights.
- **No low-contrast orange on small text in light mode:** Never use `#ff5c00` (3.1:1 on `#ffffff`) for small text in light mode; always use `accentText` (`#cc4600` in light, `#ff5c00` in dark).
- **No JavaScript, theme toggle button, filters, tags, search bars, copy buttons or share actions.**
