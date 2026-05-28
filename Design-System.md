# Design System

The blog's visual identity is intentionally restrained — humanist sans typography, a crisp two-color palette, generous whitespace, and editorial hierarchy that puts the writing first. This page documents the system in enough detail that any change feels coherent with the rest.

## Typography

**Manrope** — a humanist sans-serif by Mikhail Sharanda, loaded from Google Fonts. Manrope was selected during the May 2026 redesign brainstorm specifically as a free GE-Inspira-adjacent alternative (Vijay named GE Inspira as his reference font; Manrope is the closest match in the free-license-and-good-coverage space).

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Manrope:wght@400;500;600;700&display=swap" rel="stylesheet">
```

Four weights loaded: **400** (body), **500** (UI labels), **600** (sub-headings, emphasis), **700** (titles, strong emphasis).

### Type scale

Headlines use weight 700 with **tight negative tracking** (`letter-spacing: -0.025em`) and **line-height 1.1**. Body uses weight 400 with comfortable **line-height 1.7**. Specifically:

| Class | Font size | Weight | Letter-spacing | Line-height |
|---|---|---|---|---|
| `h1` (page heading) | `2.25rem` | 700 | `-0.025em` | `1.15` |
| `.post-title` (homepage row) | `1.35rem` | 700 | `-0.02em` | `1.2` |
| `h2` | `1.5rem` | 700 | `-0.025em` | `1.15` |
| `h3` | `1.25rem` | 700 | `-0.025em` | `1.15` |
| Body `p` | `1rem` (base 16px) | 400 | normal | `1.7` |
| `.post-content` body | `1.05rem` | 400 | normal | `1.8` |
| `.kicker` (category label) | `0.7rem` | 500 | `0.15em`, uppercase | normal |
| `.post-byline` | `0.75rem` | 500 | `0.1em`, uppercase | normal |
| `.post-date` (homepage row) | `0.75rem` | 500 | `0.08em`, uppercase | normal |
| `.archive-year` (heading) | `1.5rem` | 600 | `-0.02em` | normal |
| `.archive-date` | `0.75rem` | 500 | `0.08em`, uppercase | normal |
| `.facet-chip` | `0.85rem` | 500 | normal | normal |

The pattern: large headlines are confident and tight-tracked; small labels (kicker, byline, date, archive-date) are uppercase with letter-spacing and feel editorial; body is generous and readable.

### Why Manrope, specifically

The brainstorm walked through three font pairings (Fraunces+Newsreader+Inter; Newsreader+Inter; IBM Plex Serif+Sans), all of which were rejected. Vijay then named GE Inspira and the conversation pivoted to free alternatives. Three were proposed (Plus Jakarta Sans, Manrope, Public Sans), and Manrope won on:

- **Geometric humanist character** — same warmth + modernist clarity as Inspira.
- **Open-source license** (SIL Open Font License via Google Fonts).
- **Single-family system** — same family handles headlines, body, and UI without needing a serif pairing.

The follow-up question was whether to use a serif for long-form post bodies (Wired/Bloomberg-style pairing) or sans throughout. Vijay picked **sans throughout** — Manrope for everything.

## Color palette

Crisp, minimal, two-color editorial. Defined as CSS custom properties in `:root`:

| Token | Hex | Use |
|---|---|---|
| `--color-bg` | `#ffffff` | Page background (pure white) |
| `--color-text` | `#111111` | Body text, headings (near-black, not pure black) |
| `--color-text-light` | `#666666` | Secondary text, dates, captions |
| `--color-border` | `#e5e5e5` | Hairline rules, dividers |
| `--color-accent` | `#0a4a9a` | **Editorial blue** — links, kickers, accent rules |
| `--color-bg-soft` | `#f9f9f9` | Newsletter card background, code blocks |
| `--font` | `'Manrope', -apple-system, ...` | Font stack with system fallback |
| `--max-width` | `800px` | Page container width |

### Why this palette

The brainstorm offered three palette directions:

1. **Crisp White + Ink** — pure white, near-black, deep editorial blue (chosen)
2. **Warm Cream + Brick** — cream paper background, brick-red accent
3. **Soft Off-White + Forest** — pale stone, deep forest green

Vijay picked the crisp/white direction. It pairs well with Manrope (clarity over warmth), reads well in long-form content, and feels closer to the editorial-magazine aesthetic Vijay named ("NYT/Atlantic feel" was the brainstorm phrase).

The deep editorial blue (`#0a4a9a`) is darker than a typical link blue. Contrast with white: ~7.7:1 (AAA-compliant for normal text). It's used sparingly — only for clickable elements, the small uppercase kicker, the short editorial rule below post headers — so it lands as accent rather than decoration.

## Container width

`--max-width: 800px` is the standard content width. This was bumped from `680px` to `800px` during the May 2026 work — Vijay noted the original was too narrow for comfortable reading. At 800px with the default 16px font size, the body text reads at ~95 characters per line, which sits at the upper end of comfortable reading but works well for the editorial direction (longer lines feel more newspaper-like).

The container has `1.5rem` horizontal padding so the effective content width inside is `~752px` on desktop.

Mobile (`@media max-width: 640px`) reduces the root font size slightly (`15px`), reducing all `rem`-based dimensions proportionally.

## Component vocabulary

The CSS is organized in commented sections. Each section handles a clear component family. Below, the key components and what they're for:

### Page chrome

- **`.container`** — max-width wrapper, applied inside every page section.
- **`header`** (the site header) — top bar with site title, tagline, nav.
- **`.site-title`** — the "A Wonderful Life" wordmark, links back to home.
- **`.site-tagline`** — "Data, life, and the space between" beneath the title.
- **`nav`** — Home / About / Archive links.
- **`nav a`** — link styles; hover state turns text from `--color-text-light` to `--color-text`.

### Kicker

The single most distinctive component on the blog.

```css
.kicker {
  font-size: 0.7rem;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  font-weight: 500;
  color: var(--color-accent);
  margin-bottom: 0.5rem;
  display: block;
}
a.kicker {
  text-decoration: none;
  transition: opacity 0.15s;
}
a.kicker:hover {
  opacity: 0.7;
}
```

Used above every post title (homepage rows, post pages). Wraps the category name as a link (`<a class="kicker">`).

### Homepage post list

- **`.post-list`** — `<ul>` container, no list markers.
- **`.post-item`** — `<li>` flex row, thumbnail + body, bottom border separator.
- **`.post-thumb`** — 120 × 90 image on desktop, 90 × 68 on mobile. `object-fit: cover`.
- **`.post-body`** — the text column inside a row.
- **`.post-title`** — `<h2>` link.
- **`.post-excerpt`** — short summary, secondary color.
- **`.post-date`** — uppercase tracked date, smallest text.

### Single post page

- **`.post-header`** — `<header>` wrapping kicker, `<h1>`, byline.
- **`.post-header h1`** — main post title, 2.25rem, tight.
- **`.post-byline`** — `VIJAY PANANGIPALLY · DATE`, uppercase tracked.
- **`.post-hero`** — full-width hero image, aspect ratio 16/9, `object-fit: cover`, 2px border-radius.
- **`.post-hero-caption`** — optional caption below the hero (not used currently).
- **`.post-content`** — the essay body, larger font (1.05rem) and looser line-height (1.8).
- **`.post-content blockquote`** — quotations, left-bordered with `--color-accent`, italic, secondary color.
- **`.post-content table`** — the Trump-vs-Harris scorecard table styles (added during 2026-05-28 cleanup). Tabular numerics, accent bottom border on headers.

### Archive and category pages

- **`.browse-title`** — "Browse the archive" heading, 1.75rem.
- **`.browse-subtitle`** — "Filter by category and period." short lead, secondary color.
- **`.facets`** — wrapper around the two facet nav rows.
- **`.facet`** — single facet row (category or period).
- **`.facet-label`** — the "Category" / "Period" label on the left of a facet row.
- **`.facet-chip`** — individual pill button.
- **`.facet-chip.is-current`** — current-page pill, inverted (dark bg, light text), `pointer-events: none`.
- **`.facet-chip-count`** — the small dimmer count next to the category name.
- **`.archive-year`** — `<h1>` year heading with bottom border.
- **`.archive-list`** — `<ul>` of items under a year.
- **`.archive-item`** — flex row, title left + date right.
- **`.archive-title`** — title link, normal-weight.
- **`.archive-date`** — uppercase tracked date.

### About

- **`.about-header`** — centered wrapper around portrait + name.
- **`.about-photo`** — 150 × 150 round portrait, `object-fit: cover`.
- **`.about-content`** — prose container, slightly larger font.

### Newsletter

- **`.newsletter`** — card with soft background and border, centered text.
- **`.newsletter-form`** — flex container holding email input + subscribe button.
- **`.newsletter-form input`** — text input, full-width within the form.
- **`.newsletter-form button`** — primary action, accent blue background.

### Footer

- **`footer`** — top border, vertical padding, secondary-color centered copyright line.

## Responsive rules

A single mobile breakpoint at `640px`:

```css
@media (max-width: 640px) {
  html { font-size: 15px; }
  /* component-specific overrides */
}
```

Mobile changes:

- Root font drops from 16px to 15px (proportional scaling of all rem dimensions).
- Site title shrinks (`1.25rem`).
- Post-item thumbnails go from 120 × 90 to 90 × 68.
- Post titles shrink (`1.15rem` from `1.35rem`).
- Post-header `<h1>` shrinks (`1.75rem` from `2.25rem`).
- Newsletter form stacks input above button (column instead of row), button goes full-width.
- Archive items wrap title above date (column instead of justify-space-between).
- Facet labels lose their min-width (allowing them to wrap above the chips).

## Accessibility

Preserved on every edit:

- **`<html lang="en">`** on every page.
- **`<img alt="">`** — currently restates the title; the [Roadmap](Roadmap) calls for simplifying to `alt=""` (decorative) or descriptive once curated photography lands.
- **Focus states** via `:focus-visible` — 2px outline in `--color-accent` with 2px offset.
- **`aria-label`** on the language switcher and nav (where applicable).
- **`aria-current="page"`** on the active nav link.

## What you should and shouldn't change

**Safe to touch:**

- Adjust the value of any `:root` token to nudge the palette globally.
- Add new components following the existing patterns (Manrope, accent blue for links, generous padding).
- Add new media query overrides for finer-grained responsive control.

**Touch with care:**

- The kicker styling — it's distinctive and consistent across the site. If you change it on one page, change it everywhere.
- The faceted browsing strip — used on archive + 5 category pages. Changes here ripple through 6 files.
- The mobile breakpoint at 640px — pages were tested at this exact width.

**Don't touch without good reason:**

- The Manrope font choice — it's the result of a deliberate selection process and signals the brand's voice.
- The editorial-blue accent — same.
- The 800px container width — same.

If you find yourself wanting a different look, propose it via a brainstorm → spec cycle rather than just editing the CSS. See [AI-Assisted Development](AI-Assisted-Development).
