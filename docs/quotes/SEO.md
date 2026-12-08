# Quotes page: hosting and SEO contract

Role: Backend. Scope: hosting, canonical URL, sitemap, robots, page metadata.
Source: `docs/quotes/BRIEF.md` and `docs/quotes/SPEC.md`.

## Hosting facts

- The site is static. GitHub Pages serves the repository `main` branch from the repository
  root. There is no server, no build step, no bundler, no dependency and no framework.
- A push to `main` publishes the site. The `main` branch is the production branch.
  The remote is `https://github.com/casaar97/casaar97.github.io.git`.
- The file `.nojekyll` is present and empty. It stops GitHub Pages from running Jekyll.
  Every file in the repository is published as it is.
- Each page is a folder with an `index.html` and its own CSS file. The server resolves the
  folder to `index.html`. The new page is `quotes/`, so the live URL is
  `https://casaar97.github.io/quotes/`.
- A published page folder answers `HTTP/2 200` with `server: GitHub.com`. There is
  no redirect layer and no rewrite layer. The URL with the trailing slash is the real URL.
- The URL `https://casaar97.github.io/quotes/` answers `HTTP/2 404` today. The page does
  not exist on `main` yet. The 404 ends when `quotes/index.html` merges. It is the
  expected state before the merge, not a routing fault.
- The pages use a relative stylesheet link (`gym.css`, `dieta.css`). The new page uses
  `quotes.css` in the same way. No absolute path is needed.

## Canonical URL

The canonical URL of the new page is:

```
https://casaar97.github.io/quotes/
```

The page must declare it with a self-referencing canonical link:

```html
<link rel="canonical" href="https://casaar97.github.io/quotes/">
```

Facts behind this decision:

- The site is served from the apex path of `casaar97.github.io`. There is no `www` host and
  no custom domain. The repo has no `CNAME` file and no `.github/` workflow.
- The trailing slash is part of the canonical URL. GitHub Pages serves `/quotes/` from
  `quotes/index.html` and redirects `/quotes` to `/quotes/`. The canonical must use the
  slash form to match the final URL.
- The existing canonical links use the same shape. `index.html` uses
  `https://casaar97.github.io/` and `es/index.html` uses `https://casaar97.github.io/es/`.
- The new page is a single-language page. It has no English or Spanish alternate. It must
  not publish `hreflang` alternates, and it must not be added to the `hreflang` group of
  the landing pages.

### Note on the Gym and Diet pages

`gym/index.html` and `dieta/index.html` have no canonical link. Their `<head>` holds only
`charset`, `viewport`, `description`, `title`, `icon`, the font links and the stylesheet
link. The full SEO set (canonical, Open Graph, Twitter cards, `hreflang`, JSON-LD) exists
only in the two landing pages.

The new page does not copy that omission. A canonical link is cheap, it removes the
duplicate-URL question for a page that only differs by its trailing slash, and it does not
change the file layout of the page. The Frontend role owns `quotes/index.html`; the
canonical link and the metadata below are the acceptance criteria for it.

## Sitemap decision

**Decision: `/quotes/` belongs in `sitemap.xml`. The entry is now in the file.**

### What the repository does today

- `sitemap.xml` was created on 2026-12-01 in commit `e53483f`
  ("seo: social previews, sitemap, robots, structured data").
- That commit created `sitemap.xml` and `robots.txt` and edited `index.html` and
  `es/index.html`. It did not touch `gym/` or `dieta/`.
- `gym/index.html` was added on 2026-07-24 (`d453849`) and `dieta/index.html` on
  2026-10-20 (`0520d4a`). Both pages existed before the sitemap was written.
- The sitemap lists two URLs: `https://casaar97.github.io/` and
  `https://casaar97.github.io/es/`. Gym and Diet are not in it. The live file at
  `https://casaar97.github.io/sitemap.xml` confirms the same two URLs.

So the Gym and Diet pages are the precedent for a sub-page of this site, and that precedent
is exclusion.

### Why the quotes page is a different case

Three points decide it:

1. **The product contract asks for it.** `docs/quotes/SPEC.md` sets CA-30: "The page
   appears in the site map of the site." That criterion cannot pass if the page is not in
   `sitemap.xml`.
2. **A sitemap is a list of pages you want indexed, not a list of files in the repository.**
   The sitemap protocol defines the `<loc>` entries as the URLs a site wants search
   engines to index. The Gym and Diet exclusion is therefore a choice to leave those two
   pages unlisted. It is not a rule that says every folder must be left out.
3. **The Gym and Diet exclusion was never reviewed against them.** The sitemap was written
   for the two landing pages in one commit and never changed again. The Gym and Diet
   folders are personal tools: a private workout routine and a private diet plan. A quote
   collection is different. It is content that the owner wants other people to read, find
   and share.

The Gym and Diet pages remain unlisted. This change does not touch them and does not
change the sitemap for them. It adds one URL.

### The change

One `<url>` block was added to `sitemap.xml`. Nothing else in the file changed. The two
existing `<url>` blocks keep their `<loc>`, their `<lastmod>` and their `hreflang`
alternates.

```xml
<url>
    <loc>https://casaar97.github.io/quotes/</loc>
    <lastmod>2026-12-08</lastmod>
</url>
```

Notes on the format:

- The `<loc>` is the absolute URL with the trailing slash, as the sitemap protocol asks.
- The block has no `xhtml:link` alternates. The `hreflang` extension needs at least two
  language versions of the same content. The quotes page has one language.
- The `<lastmod>` is the date of the change.
- The block is placed after the two landing URLs. Order does not matter to the protocol.

## Robots

`robots.txt` needs no change. It reads:

```
User-agent: *
Allow: /

Sitemap: https://casaar97.github.io/sitemap.xml
```

Every URL is allowed and the sitemap is declared at the site root. The quotes page is
crawlable and the sitemap is discovered from `robots.txt`. Nothing has to be added for
the page to be found.

The sitemap is submitted through the `Sitemap:` line in `robots.txt`. No other submission
is needed for a site this size.

## Metadata the page needs

`quotes/index.html` must carry the following in its `<head>`. The Frontend role writes
the file; this is the contract.

### Required

| Tag | Value | Note |
|---|---|---|
| `<html lang>` | `es` | The page copy is Spanish. The quotes keep their own language. |
| `<meta name="description">` | One short Spanish sentence | Matches CA-29. |
| `<title>` | Spanish title, plus `Carlos Sánchez` | Matches CA-29. Gym and Diet both end the title with the author name. |
| `<link rel="canonical">` | `https://casaar97.github.io/quotes/` | Self-referencing. See above. |

### Not needed

- **`hreflang` alternates.** The page has one language. The landing pages keep their
  `en` / `es` / `x-default` group unchanged.
- **`robots` meta tag.** The site allows everything. A `noindex` tag would contradict the
  sitemap entry.
- **JSON-LD.** The `Person` schema on the landing pages describes the author, not the
  quotes. The quotes belong to their authors, and each quote carries its own attribution
  on the page. Adding a `Person` schema to a quote page would claim the page is about the
  site owner. It is not.
- **Open Graph and Twitter cards.** Gym and Diet have none. The site has one image pair
  (`og.png`, `og-es.png`) built for the landing page. Reusing `og.png` on the quotes page
  would show the landing preview. The page has no image of its own, because the brief
  forbids images. Leave the social cards off, as the Gym and Diet pages do.

### The metadata contract

```html
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="<short Spanish sentence>">
    <link rel="canonical" href="https://casaar97.github.io/quotes/">
    <title><Spanish title> — Carlos Sánchez</title>
    <link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><rect width='100' height='100' rx='22' fill='%23FF5C00'/></svg>">
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="quotes.css">
</head>
```

The icon, the font links and the stylesheet link copy `index.html`. The page loads the
same Inter weights as the landing page, and its CSS uses only 400, 500 and 600. The page
sends no request other than to the site itself and to the font host, as CA-27 asks.

## Discoverability note

`index.html` and `es/index.html` do not link to `gym/`, to `dieta/` or to `quotes/`. The
quotes page has a back link to `/`, but no page links to it.

A sitemap helps a crawler find an orphan page, but internal links are the better signal.
The task limits this role to `sitemap.xml` and this file, so the landing pages keep their
current links. The owner can add a link to the quotes page later if the page should rank
for the quote text.

## Checklist for the release

- [x] Canonical URL decided: `https://casaar97.github.io/quotes/`
- [x] Sitemap decision made and applied: `/quotes/` added to `sitemap.xml`
- [x] `robots.txt` needs no change
- [x] Metadata contract written for the Frontend role
- [ ] `quotes/index.html` carries the canonical link, the description and the title
- [ ] The page returns `HTTP/2 200` at `https://casaar97.github.io/quotes/` after the
      merge to `main`
