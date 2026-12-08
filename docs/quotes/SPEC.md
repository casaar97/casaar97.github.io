# Quotes page: specification

Status: draft for review. Source: `docs/quotes/BRIEF.md`.

## Product summary

The personal site gets a quotes page. The page shows quotes as cards. Each row holds three
cards on a desktop screen. The page matches the Gym and Diet pages in layout and tone.
The page copy is in Spanish. The quotes keep their original language, mostly English.

## User stories

- US-1: As a visitor, I want to read the quotes as cards, so that I can scan them quickly.
- US-2: As a visitor, I want to see the author and the source of each quote, so that I know where it comes from.
- US-3: As a visitor, I want the quote text to stand out, so that the words matter more than the author.
- US-4: As a visitor on a phone, I want one card per row, so that each quote fits the screen.
- US-5: As a visitor on a tablet, I want two cards per row, so that I see more quotes at once.
- US-6: As a visitor who uses a keyboard, I want a visible focus, so that I know where I am.
- US-7: As a visitor who prefers less motion, I want no motion effects, so that the page stays calm.
- US-8: As a visitor, I want a link back to the home page, so that I can return to the site.
- US-9: As the owner, I want the quote list in one place, so that I can edit it without changing the layout.

## Acceptance criteria

### Content

- CA-1: The page shows exactly 9 quote cards when the list holds 9 quotes.
- CA-2: Each card shows the quote text, the author name and the quote source.
- CA-3: A quote without a source shows the author name only, with no empty source line.
- CA-4: Each quote text is shown in its original language, unchanged from the list.
- CA-5: The page shows the quotes from the list only. No quote is added or changed by the page.

### Layout

- CA-6: At a viewport width of 1024 px or more, the cards form rows of exactly 3 cards.
  The last row may hold fewer cards.
- CA-7: At a viewport width from 600 px to 1023 px, the cards form rows of exactly 2 cards.
- CA-8: At a viewport width below 600 px, the cards form rows of exactly 1 card.
- CA-9: All cards in the same row have the same height.
- CA-10: A card with a short quote keeps the same height as the other cards in its row.
  No empty gap appears inside the card.
- CA-11: In each card, the quote text appears in a larger font size than the author name.
- CA-12: No horizontal scrollbar appears at any viewport width from 320 px to 1920 px.

### Hero and navigation

- CA-13: The page has exactly one first-level heading. Its text is in Spanish.
- CA-14: The page shows a subtitle in Spanish below the heading.
- CA-15: The page shows a stats row. The stats row shows the number of quotes, as a number.
- CA-16: The page has a back link with the text "← página principal". The link points to the home page.
- CA-17: The page shows a badge in the navigation area.
- CA-18: All page copy, except the quotes, is in Spanish. No English text appears outside the quotes and the author and source names.

### Accessibility

- CA-19: Body text has a contrast ratio of at least 4.5:1 against its background.
- CA-20: Large text has a contrast ratio of at least 3:1 against its background.
- CA-21: Every link and button receives a visible focus indicator when it has keyboard focus.
- CA-22: The page works with keyboard navigation only. Every link can be reached with the Tab key, in reading order.
- CA-23: When the visitor sets reduced motion, the page shows no animation or transition.

### Technical limits (as user-visible behavior)

- CA-24: The page works with scripts turned off. All quotes and copy appear without scripts.
- CA-25: The page loads no image.
- CA-26: The page loads no font other than the brand font.
- CA-27: The page makes no request to a host other than the site itself, except one: the Inter stylesheet from fonts.googleapis.com and its font files from fonts.gstatic.com, the same link that index.html uses.
  Amended 2026-12-08: the whole site keeps one brand font, Inter, which every page loads from Google Fonts.
- CA-28: The page loads no tracking script.

### Search and discovery

- CA-29: The page has a title and a short description in Spanish.
- CA-30: The page appears in the site map of the site.

## No-goals

- No comments, likes or sharing buttons.
- No search, filter or sorting of the quotes.
- No pagination or "load more" control.
- No quote of the day or random quote.
- No images, portraits or icons for the authors.
- No account, login or user data.
- No editor or admin screen for the quotes. The owner edits the list directly.
- No translation of the quotes. The original text stays.
- No English version of the page in this release.
- No change to the Gym page, the Diet page or the home page.

## Open questions

These questions block the content only. The layout can ship without them.

1. Which nine quotes does the owner want on the page?
2. Which language does the page copy use? The brief says Spanish. Does the owner confirm it?

## Owner decisions after the release (2026-12-08)

The owner changed the content and simplified the hero after the first release. These
decisions supersede the criteria listed here.

- The page shows 8 quotes, in Spanish, with the texts the owner gave. Supersedes CA-1 and CA-4.
- The hero shows only the `h1` "Citas". It has no subtitle and no stats row. Supersedes
  CA-14 and CA-15.
- The `h1` is "Citas". The owner tried "Quotes" and reverted it the same day. CA-13 holds.
- The page copy is Spanish. The quotes, authors and sources are in their own language. CA-18 holds.
- Two quotes have no verifiable author and show "Anónimo". One quote is an adaptation of a
  Miguel de Unamuno sentence.
