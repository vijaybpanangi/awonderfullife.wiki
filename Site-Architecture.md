# Site Architecture

Plain static HTML, one global stylesheet, no build system, no framework, no JavaScript bundle. This page lays out the structure so anyone editing for the first time can navigate it confidently.

## High-level layout

```
/                              ← Repo root = site root
│
├── index.html                 ← Homepage — featured opener + illustrated 2-col card grid (newest first)
├── about.html                 ← About page (180×180 editorial-square portrait + prose)
├── archive.html               ← Year-grouped compact list + faceted browsing strip
│
├── categories/                ← Per-category pages
│   ├── reflection.html
│   ├── society.html
│   ├── politics.html
│   ├── technology.html
│   └── travel.html
│
├── posts/                     ← Individual essays — one file per post
│   ├── finding-stability-in-unfinished-work-a-guide-to-endurance.html
│   ├── data-dilemma-starving-for-truth-in-a-sea-of-misinformation.html
│   └── ... (16 total)
│
├── assets/
│   ├── css/
│   │   └── style.css          ← Single global stylesheet (~480 lines)
│   └── images/
│       ├── vijay.jpg          ← Author portrait used on About page
│       └── posts/
│           └── <slug>.jpg     ← One hero image per post (16 total)
│
├── docs/                      ← Project documentation (specs, plans)
│   └── superpowers/
│       ├── specs/
│       └── plans/
│
├── wrangler.jsonc             ← Cloudflare Worker configuration
├── .assetsignore              ← What to exclude from the public deploy
├── README.md                  ← Human-facing project intro
├── CLAUDE.md                  ← Operating notes for Claude sessions
├── CHANGELOG.md               ← Past — what shipped
└── ROADMAP.md                 ← Future — planned and deferred items
```

## Page types

### Homepage (`/index.html`)

The first thing visitors see. Two sections:

1. **Featured opener** — the most recent post at full width. A `.featured` block wraps a `.featured-link` anchor containing the illustration at full width (`<img>` inside `.featured-link`), then a kicker and `<h2 class="post-title">` below. The featured section uses `.container--wide` (1080px) for breathing room.

2. **Illustrated card grid** — the remaining 15 posts in a 2-column `.card-grid`. Each `.card` contains a `.card-link` anchor wrapping the illustration, then a kicker, `<h2 class="post-title">`, and `<p class="post-excerpt">`. Also uses `.container--wide`.

Below the card grid: a newsletter signup card (Buttondown integration). Footer: copyright line.

### About page (`/about.html`)

Single-column layout — editorial 180 × 180 px square-framed portrait at the top, "Welcome — I'm Vijay" headline, prose below. No nav modifications. Simple structure.

### Archive page (`/archive.html`)

Two parts:

1. **Faceted browsing strip** at the top — two rows of pills:
   - Category row: `All [16]`, `Reflection [3]`, `Society [3]`, `Politics [5]`, `Technology [2]`, `Travel [3]`. The current page's pill is `is-current` (highlighted).
   - Period row: `2026`, `2025`, `2024` — anchor links to the year sections below.

2. **Year-grouped compact list** — `<h1 class="archive-year" id="yearYYYY">YYYY</h1>` headings, each followed by a `<ul class="archive-list">` of `<li class="archive-item">` rows. Each row is a title link + date, no thumbnails or excerpts.

### Category pages (`/categories/<slug>.html`)

The faceted browsing strip (category pills + period chips) appears at the top, identical to the archive page except the current category's pill is `is-current`. Below the strip: an **illustrated card grid** (same `.card-grid` / `.card` / `.card-link` components as the homepage) showing only posts in that category, still year-grouped under `<h1 class="archive-year">` headings.

Period chips only show years that have posts in this category. For example, the Politics category only has 2024 posts, so its Period row shows just `[2024]`.

### Post pages (`/posts/<slug>.html`)

Each post is a standalone HTML file. The structure inside `<main>`:

```html
<article>
  <header class="post-header">
    <a class="kicker" href="../categories/<slug>.html">Category</a>
    <h1>Post Title</h1>
    <p class="post-byline">VIJAY PANANGIPALLY · DATE · N MIN READ</p>
  </header>
  <img class="post-hero" src="../assets/images/posts/<slug>.jpg" alt="...">
  <div class="post-content">
    <!-- the essay body — paragraphs, headings, blockquotes, etc. -->
  </div>
</article>
<nav class="post-nav">
  <a class="post-nav-link post-nav-prev" href="...">
    <span class="post-nav-label">Previous</span>
    <span class="post-nav-title">Post title</span>
  </a>
  <a class="post-nav-link post-nav-next" href="...">
    <span class="post-nav-label">Next</span>
    <span class="post-nav-title">Post title</span>
  </a>
</nav>
```

After the post nav: the newsletter card, then the footer.

Key anatomy notes:
- **Byline** includes `· N MIN READ` — reading time statically computed as words ÷ 200.
- **Post hero** uses a `--breakout` clamp that lets the image bleed beyond the 800px text column. Posts do not use `.container--wide`; the breakout is handled purely in CSS on `.post-hero`.
- **Post H1** uses `clamp(2.2rem, 5vw, 3.2rem)` — display-scale, confident at all viewport widths.
- **Post nav** is absent on the oldest post (no Previous) and the newest post (no Next).

The post body inside `<div class="post-content">` is hand-written HTML. Paragraphs are `<p>`, emphasis uses `<strong>` and `<em>` (not Markdown `**` or `*` — those were cleaned up in the May 2026 post-body fix), section headings are `<h2>` or `<h3>`, quotations are `<blockquote>`, tables are `<table>` (one essay, the Trump vs Harris debate analysis, uses a scorecard table).

## The category-link kicker pattern

Throughout the site — homepage, post pages, and within posts when the kicker is mentioned — categories appear as `<a class="kicker">` elements linking to the category page. Relative path varies by location:

| From | href format |
|---|---|
| `/index.html` (homepage) | `categories/<slug>.html` |
| `/posts/<slug>.html` (post page) | `../categories/<slug>.html` |
| `/categories/<slug>.html` (other category pages) | `<slug>.html` (sibling) |

The `archive.html` page doesn't display kickers in the list itself; it uses the faceted-nav category pills instead.

## The faceted browsing strip

A consistent component on `archive.html` and on every `categories/<slug>.html` page. Markup pattern:

```html
<h2 class="browse-title">Browse the archive</h2>
<p class="browse-subtitle">Filter by category and period.</p>
<div class="facets">
  <nav class="facet" aria-label="Filter by category">
    <span class="facet-label">Category</span>
    <!-- one chip per category, plus an "All" -->
    <span class="facet-chip is-current">Current<span class="facet-chip-count">N</span></span>
    <a class="facet-chip" href="other.html">Other<span class="facet-chip-count">M</span></a>
  </nav>
  <nav class="facet" aria-label="Jump to period">
    <span class="facet-label">Period</span>
    <a class="facet-chip" href="#yearYYYY">YYYY</a>
  </nav>
</div>
```

Key conventions:

- The current page's category is rendered as a `<span class="facet-chip is-current">` (not a link).
- All other categories are `<a class="facet-chip" href="...">`.
- The "All" chip points to `archive.html` from category pages, or is itself `is-current` on the archive page.
- Period chips are always `<a>` — they're anchor links to year headings below.

The CSS for `.facet-chip` styles them as pill buttons with hover; `.is-current` swaps to inverted (dark background, light text) and `pointer-events: none`.

## Hero images

Every post has a hero illustration stored at `assets/images/posts/<slug>.jpg`. The image filename matches the post's URL slug exactly.

Image specs:

- **Aspect ratio:** ~16:9 (approximately 1600 × 900 from the generation pipeline).
- **Style:** flat editorial illustration — terracotta/slate-blue/cream palette, paper-cut layered shapes, generated via Cloudflare Workers AI `flux-1-schnell`.
- **Target file size:** ≤ 200 KB per image; the 16 shipped images range from 30 KB to 229 KB.

On the post page, the hero bleeds beyond the 800px text column via the `--breakout` clamp on `.post-hero`. On the homepage and category pages, the same image appears as the card illustration inside `.card-link`. See [Hero Illustrations](Hero-Photography) for the full pipeline and QC criteria.

## File depth and relative paths

The site's file layout means different pages need different `../` counts to reach shared assets:

| Page | Depth | Path to `style.css` | Path to `posts/<slug>.jpg` |
|---|---|---|---|
| `/index.html` | 0 | `assets/css/style.css` | `assets/images/posts/<slug>.jpg` |
| `/about.html`, `/archive.html` | 0 | `assets/css/style.css` | `assets/images/posts/<slug>.jpg` |
| `/categories/<slug>.html` | 1 | `../assets/css/style.css` | `../assets/images/posts/<slug>.jpg` |
| `/posts/<slug>.html` | 1 | `../assets/css/style.css` | `../assets/images/posts/<slug>.jpg` |

If you move or rename a file, recompute every `href` and `src` that depends on depth.

## Navigation

Header nav appears on every page (`Home / About / Archive`). It's hand-written per page, not a shared partial. If you change the nav, change it everywhere.

There's no JavaScript-driven nav. Active page detection (the highlighted nav item) is done by hard-coding `class="nav-active"` on the current page's nav link in each HTML file.

## Newsletter

Buttondown form embedded on the homepage and at the bottom of every post:

```html
<form class="newsletter-form" 
      action="https://buttondown.email/api/emails/embed-subscribe/awonderfullife" 
      method="post" 
      target="_blank">
  <input type="email" name="email" placeholder="your@email.com" required>
  <button type="submit">Subscribe</button>
</form>
```

The action URL is the live Buttondown endpoint. Don't change it.

## Footer

Copyright line only, hand-written per page. Centered. No links, no social icons. Intentionally minimal — the redesign brainstorm explicitly chose this.

## New CSS components (June 2026 redesign)

The following CSS component families were added in the June 2026 Quiet Magazine pass. Search for these class names in `assets/css/style.css` to find their definitions:

| Component | Use |
|---|---|
| `.featured` / `.featured-link` | Homepage featured opener (full-width first post) |
| `.card-grid` / `.card` / `.card-link` | 2-column illustrated card grid (homepage + category pages) |
| `.container--wide` | 1080px container used by homepage and category pages |
| `.post-nav` / `.post-nav-link` / `.post-nav-prev` / `.post-nav-next` / `.post-nav-label` / `.post-nav-title` | Prev/next footer navigation on single posts |
| `.post-hero` breakout | `--breakout` clamp inside `.post-hero` that lets the hero image bleed beyond the 800px text column |

The old `.post-list` / `.post-item` / `.post-thumb` / `.post-body` components were removed in the same pass.

## What's not in the site

Things deliberately absent (some on the [Roadmap](Roadmap), some out of scope):

- **No comments system.** No Disqus, no rolling-your-own. Readers respond via email or social.
- **No dark mode.** Single light palette.
- **No tags beyond categories.** A second taxonomy was considered and rejected during the redesign brainstorm.
- **No RSS feed.** Could be added; isn't urgent.
- **No dynamically-computed reading times.** Reading times are statically written into the byline as `· N MIN READ` (words ÷ 200); there is no runtime calculation.
- **No author bio block below each post.** The About page covers it.
- **No search.** With 16 posts the archive is the search.

These are all things that *could* exist on the site. They don't because each adds maintenance cost and the site is built to be sustainable by one person editing HTML files.
