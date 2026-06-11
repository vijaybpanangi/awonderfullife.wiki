# The June 2026 Redesign

On **2026-06-11**, the blog shipped its second major redesign — a "Quiet Magazine" pass that built on the editorial foundation laid in May. Where the May work established the typography, the five categories, and the editorial-blue palette, the June work refined the homepage structure, deepened the post-page experience, and — its most visible change — replaced every Picsum stand-in hero with a cohesive AI-generated editorial-illustration series.

The full technical record lives in the CHANGELOG entry for 2026-06-11 and in the spec at `docs/superpowers/specs/2026-06-11-quiet-magazine-redesign-design.md`. This page is the narrative.

---

## The design direction: Quiet Magazine

The name came from the aesthetic target: quieter than a loud editorial redesign, more considered than a generic blog, closer to the print magazines Vijay has long admired (the kind that use illustration rather than photography when photography would feel too obvious).

The changes were organized into three areas:

### Homepage: featured opener + illustrated card grid

The May 2026 homepage was a thumbnail-led list — a `<ul>` of flex rows, thumbnail left, kicker/title/excerpt/date right. It was clean, but it treated all 16 posts as equal. The June redesign introduced hierarchy:

- **Featured opener:** the most recent post gets a full-width slot at the top of the page — illustration at full width, kicker, title below. Implemented as `.featured` / `.featured-link`.
- **Illustrated card grid:** the remaining 15 posts sit in a 2-column `.card-grid`, each card carrying the illustration, kicker, title, and excerpt. A `.container--wide` (1080px) widens the homepage frame so the grid breathes.

The old `.post-list` / `.post-item` / `.post-thumb` components were removed entirely.

### Category pages: card grids too

The five category pages (`categories/{reflection,society,politics,technology,travel}.html`) followed the same upgrade — from plain archive lists to illustrated card grids. The faceted browsing strip (category pills + period chips) was preserved unchanged above the grid.

### Single posts: breakout heroes, reading times, prev/next

Each post page gained three things:

1. **Breakout hero.** A `--breakout` `clamp()` on `.post-hero` lets the illustration bleed beyond the 800px text column without changing the text measure. The image feels cinematic on a wide screen while the post body stays legible.
2. **Reading time.** The byline (`<p class="post-byline">`) now includes `· N MIN READ`, computed as words ÷ 200, rounded. The reading time is statically written into the HTML — no JavaScript.
3. **Prev/next footer navigation.** A `<nav class="post-nav">` block at the bottom of each post links to the previous and next essays in chronological order. The components: `.post-nav`, `.post-nav-link`, `.post-nav-prev`, `.post-nav-next`, `.post-nav-label`, `.post-nav-title`.

### About page: editorial portrait

The author photo on `about.html` was switched from a round 150×150px portrait to an editorial 180×180px square frame — a small but deliberate shift away from the "social avatar" convention toward something that reads as a magazine contributor photo.

### Type scale and body text

- **Post H1:** scaled up to `clamp(2.2rem, 5vw, 3.2rem)` — display-scale, confident at all viewport widths. The May design used a fixed `2.25rem`.
- **Body text:** scaled from 17px (1.0625rem) to 18px equivalent (`1.125rem` on `<p>` and `.post-content`). A small lift that improves long-form readability.

### Stylesheet

Dead thumbnail-list CSS was pruned (`.post-item`, `.post-thumb`, and related rules). New components were added. The stylesheet grew from 421 lines to **480 lines**.

---

## The illustration series

The headline change. All 16 Picsum stand-ins were replaced with a cohesive AI-generated editorial-illustration series.

### Style brief

- **Medium:** Cloudflare Workers AI, `flux-1-schnell` model (free tier).
- **Style:** Flat editorial illustration — paper-cut layered shapes, no photography, no 3D rendering, no blur effects.
- **Palette:** Terracotta, slate-blue, cream — consistent across all 16 images.
- **People-posts rule:** For posts about real individuals (Ratan Tata, Trump vs Harris, India & Pakistan), the brief specified **symbolic no-likeness scenes** — the Ratan Tata image shows the Gateway of India and empty paper boats; the Trump vs Harris image shows two vintage microphones on a split background; the India & Pakistan image shows two kites with tangled strings above a wall. No faces, no portraits.

### The pipeline

A shell script at `docs/superpowers/tools/gen-hero.sh` handles generation:

```bash
docs/superpowers/tools/gen-hero.sh <slug> "<subject prompt>" <seed>
```

It calls the Workers AI REST API, saves the result to `assets/images/posts/<slug>.jpg`, and prints the file size. Credentials live at `$HOME/.cloudflare_ai_token` (API token) and `$HOME/.cloudflare_ai_account` (account ID) — **never committed to the repo**.

### QC and regenerations

Every image was individually viewed after generation. Several were regenerated:

- **Style fail — Siri image (initial attempt):** the first run for `siris-major-ai-overhaul` produced a photorealistic render, not a flat editorial illustration. The prompt was tightened with explicit no-photorealism, no-3D-shading, paper-cut-shapes language; the regeneration passed.
- **Quality regenerations:** the `how-integrity-and-empathy-define-us` and `leadership-contrasts-in-u-s-election` heroes were each regenerated once for quality and stronger series cohesion before being accepted.
- **Gallery-pass review:** after all 16 images were generated and accepted individually, a gallery-level cohesion review rated the series overall. 15 images were rated solid; the India-and-Pakistan image passed QC but was noted as the weakest for cohesion. See "Known follow-up" below.

### The manifest

Full provenance for all 16 images is recorded at `docs/superpowers/specs/2026-06-11-image-manifest.md` — one row per image with: slug, seed, final subject prompt, alt text, and file size in KB. Total payload: **1.5 MB for 16 images**.

### Alt text

Every hero `alt` attribute was rewritten to describe what the illustration *shows* rather than restating the post title. Examples:

- `alt="A lone figure with a backpack walks across a stone arch bridge over still water, a wooden scaffolding ladder leaning on the right side, bare trees framing the scene in cream, terracotta, and slate-blue tones."`
- `alt="Two flat paper-cut kites — one large bright green kite (center) and one smaller yellow-green kite (left) — fly above a crenellated terracotta wall under a pale dusk sky, with a large orange setting sun disk at right."`

This closed the *Alt text simplification* item from the ROADMAP.

---

## How it was executed

The redesign ran via **subagent-driven development** — independent tasks dispatched to separate subagents, each with isolated context, followed by spec-compliance and code-quality review subagents. Two-stage reviews (spec-compliance, then code quality) ran between task batches.

Vijay authorized the work **end-to-end autonomously** — the full redesign and illustration series shipped without per-commit interruptions. He reviewed the diff at PR stage.

---

## Known follow-up

**India-and-Pakistan hero regeneration.** The `india-and-pakistan-twin-dreams-divided-bound-by-hope.jpg` illustration passed QC but was rated weakest for series cohesion in the gallery review. It will be regenerated via `gen-hero.sh` once the Cloudflare Workers AI daily free-tier quota resets, then the manifest row will be updated. Tracked in [Roadmap](Roadmap).

---

## What changed in numbers

| Metric | Before (May) | After (June) |
|---|---|---|
| Stylesheet lines | ~421 | ~480 |
| Homepage layout | Thumbnail list | Featured opener + 2-col card grid |
| Category page layout | Compact archive list | Illustrated card grid |
| Hero images | 16 Picsum stand-ins | 16 AI-generated illustrations |
| Total hero payload | ~2.5 MB (variable Picsum) | 1.5 MB (16 images) |
| Post H1 size | `2.25rem` fixed | `clamp(2.2rem, 5vw, 3.2rem)` |
| Body text size | 17px | 18px (`1.125rem`) |
| Reading times | None | `· N MIN READ` in every byline |
| Prev/next navigation | None | `.post-nav` footer on every post |
| About photo | Round 150×150 | Square 180×180 editorial frame |
