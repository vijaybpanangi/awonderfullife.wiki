# The May 2026 Redesign

The current state of the blog — Manrope typography, hero photography, faceted browsing, the five-category taxonomy, the editorial-blue palette — is the result of a deliberate, multi-stage redesign that happened on **2026-05-27** and **2026-05-28**. This page is the narrative of how that happened.

## Before

Pre-redesign, the blog was a generic Medium-lite layout. It had:

- A simple sans-serif font (system stack).
- A 680px max-width container.
- A homepage that listed only 5 posts (despite having 16 in the archive).
- A flat archive page with a single chronological list.
- Post pages with title + date + body. No hero images, no category context.
- WordPress import artifacts inside post bodies — `</h2></h3>` strings at every paragraph break, raw `**bold**` markdown that never got converted.
- No category system. No faceted browsing.
- No project documentation (no README, no CLAUDE.md, no spec/plan archive).

It worked. It wasn't broken. But it was generic — it looked like every other personal blog template, and the content (which is the actual value) was buried beneath that template-ness.

## The brainstorm

The redesign started as a brainstorm session using Claude's `superpowers:brainstorming` skill — a structured walk-through where Claude asks one clarifying question at a time and (where useful) shows visual mockups in a browser companion.

The questions and Vijay's answers, in sequence:

1. **What's the primary goal of the UI overhaul?**
   → "Modernize the visual style." (Not "more personality," not "better engagement," not "better reading." Modernize.)

2. **Which visual direction?** (Three options shown in browser: Editorial, Warm Literary, Modern Tech.)
   → **Editorial.** Magazine-inspired hierarchy. NYT/Atlantic feel.

3. **What kind of imagery?** (Three options: Editorial Photography, Custom Illustrations, Typographic Heroes.)
   → **Editorial Photography.** Curated stock per post, atmospheric not literal.

4. **Typography pairing?** (Three options: Fraunces+Newsreader+Inter, Newsreader+Inter, IBM Plex Serif+Sans.)
   → **None of them.** Vijay named **GE Inspira** as his reference font.

5. **GE Inspira alternatives?** (Three options proposed: Plus Jakarta Sans, Manrope, Public Sans.)
   → **Manrope.** Closest match to Inspira in the free-license space, geometric-humanist, single-family system.

6. **Body text for long-form essays?** (Sans throughout vs serif body with Manrope heads.)
   → **Sans throughout.** Wired/Bloomberg-style modern editorial.

7. **Homepage layout?** (Three options: text-only list, thumbnail per post, featured top + compact list.)
   → **Thumbnail per post.** Most visual, most magazine-like.

8. **About page treatment?** (Three options: Refined Classic, Editorial Profile, Split + Pull-Quote.)
   → **Refined Classic.** Same shape as before, sharper execution.

9. **Color palette?** (Three options: Crisp White + Ink, Warm Cream + Brick, Soft Off-White + Forest.)
   → **Crisp White + Ink + Editorial Blue.**

10. **Category system?**
    → **Yes.** Five categories chosen based on the existing 16-post survey: Reflection, Society, Politics, Technology, Travel.

11. **Archive page?**
    → **Compact list grouped by year.**

12. **Footer?**
    → **Keep minimal.** Just the copyright line.

The brainstorm produced a complete set of locked-in design decisions before any code was written. The decisions were committed to git as a design **spec**:

📄 [`docs/superpowers/specs/2026-05-27-website-redesign-design.md`](https://github.com/vijaybpanangi/awonderfullife/blob/main/docs/superpowers/specs/2026-05-27-website-redesign-design.md)

## The plan

After the spec was approved, Claude wrote a detailed implementation **plan** — twelve tasks, each broken into bite-sized steps, with exact code, exact file paths, exact commands. The plan was committed to git as:

📄 [`docs/superpowers/plans/2026-05-27-website-redesign.md`](https://github.com/vijaybpanangi/awonderfullife/blob/main/docs/superpowers/plans/2026-05-27-website-redesign.md)

The twelve tasks:

1. **Project setup and baseline preview** — verify clean working tree, post count, start local server.
2. **Rewrite `assets/css/style.css`** — the full new editorial stylesheet (foundation for everything else).
3. **Rewrite `index.html`** — thumbnail list of all 16 posts (was 5).
4. **Update `about.html`** — Google Fonts link, minor adjustments.
5. **Rewrite `archive.html`** — year-grouped compact list.
6. **Add kicker + hero image markup to all 16 posts** — Python helper script, applied mechanically.
7. **Source hero images for Reflection (3 posts)** — interactive image selection.
8. **Source hero images for Society (3 posts)** — same.
9. **Source hero images for Politics (5 posts)** — same.
10. **Source hero images for Technology (2 posts)** — same.
11. **Source hero images for Travel (3 posts)** — same.
12. **Final visual QA + responsive check** — desktop + mobile, accessibility basics.

## The execution

Tasks 1–6 and 12 ran via Claude's **subagent-driven-development** skill — a fresh subagent per task with isolated context, followed by spec-compliance review and code-quality review subagents.

Tasks 7–11 (hero image sourcing) ran inline with Vijay because each post's image required a human pick. Ultimately Vijay opted for Picsum stand-ins seeded by slug rather than curated Unsplash — leaving topical photography as a [Roadmap](Roadmap) follow-up.

Each task produced one or more commits. The full sequence (17 commits on 2026-05-27):

```
7b3eab3 Initial Load                             ← starting point
dc2a33f Fix spec post-count from 17 to 16
20839c1 Replace stylesheet with editorial redesign
ec0c295 Fix two alt-text typos on homepage thumbnails
2cb7a7b Rewrite homepage with thumbnail list and categories
6f9e65a Load Manrope on about page
9eaeac9 Rewrite archive as year-grouped compact list
2cb9c48 Add kicker, byline, and hero image markup to all 16 posts
d272a51 Add Picsum stand-in hero images for all 16 posts
7ebc61b Fix apple-intelligence title mismatch; align spec to implementation
6df6352 Clean up WordPress import artifacts in post bodies
190174c Fix two post-cleanup edge cases the script couldn't resolve
+ spec and plan commits
```

## The post-body cleanup

Mid-redesign, the user noticed that post bodies were rendering badly. Each line was suffixed with `</h2></h3>` (WordPress export artifact) and `**bold**` / `*italic*` markdown markers had never been converted to HTML.

A separate subagent dispatched to clean this up — a Python script that:

1. Located the `<div class="post-content">` boundary in each post.
2. Stripped all `</h2></h3>` artifacts.
3. Wrapped orphan text lines in `<p>...</p>`.
4. Converted markdown emphasis to HTML (`**` → `<strong>`, `*` → `<em>`, `***` → `<strong><em>`).
5. Fixed tangled headings like `<h3>***Title***</h2></h3>` → `<h3>Title</h3>`.

The script ran cleanly on all 16 posts. Two edge cases needed manual fixing:

- **Ratan Tata post** — a Longfellow couplet had italic markdown spanning a paragraph break. The script left stray `*` characters. Manually converted to a proper `<blockquote>` wrapping both lines.
- **Trump vs Harris post** — a scorecard table had collapsed into a single run-on paragraph with no separators. Manually rebuilt as a real `<table class="scorecard">` with six rows, and corresponding table CSS added to `style.css`.

The cleanup commit is `6df6352`. The edge-case fixes are in `190174c`.

## The infrastructure work (2026-05-28)

The day after the redesign shipped, infrastructure issues surfaced:

1. **`www.awonderfullife.ca`** was returning HTTP 522 — Cloudflare reaching a stale origin from earlier domain setup. A leftover `CNAME` DNS record was the cause. Solution: delete the CNAME, add `www.awonderfullife.ca` as a second Custom Domain on the Worker. Both apex and www now serve identical content.

2. **`.git/` was exposed publicly** — the Cloudflare auto-config PR that added `wrangler.jsonc` deployed *everything* in the repo, including `.git/HEAD`, `.git/index`, and all git objects. Anyone could `git clone https://awonderfullife.ca/` and reconstruct the full repo history. Fixed by adding `.assetsignore` with proper exclusions.

3. **Apple-intelligence title mismatch** — the homepage and archive listings used a title ("Apple Intelligence: AI for Us Everyday Users") that Claude had derived from the URL slug, while the actual post's `<h1>` was "How Apple's AI Enhances Everyday Life: A Review". Fixed by aligning the listings to the actual post H1 (preserving the "post titles stay as-is" rule from the spec).

## The documentation pass (2026-05-28)

Same day. With the site polished, the repo was given a proper documentation surface:

- `README.md` — public-facing project intro.
- `CLAUDE.md` — operating notes for Claude sessions.
- `docs/superpowers/README.md` — explains the brainstorm → spec → plan → execute workflow.
- `.gitignore` — covers OS metadata, editor scratch, env files, `.superpowers/`.
- `.assetsignore` — extended to keep documentation files out of the public deploy.
- GitHub About panel filled in (description, website URL, topics tags).

## The WordPress cleanup pass

Mid-day on 2026-05-28, Vijay asked: "you mentioned there being some wp remnants on the ezziclarity code... can we get rid of all of them?" Same audit was done on awonderfullife and produced minor findings — but most of the WP cleanup was on the sibling project. On this repo, the relevant artifacts had already been removed via the post-body cleanup work.

The cross-repo lesson — that WordPress-converted static sites often carry stale theme metadata, body classes, and DNS records — is preserved in both projects' Project-History pages.

## The Wiki, ROADMAP, and final polish (2026-05-28)

Final tranche of work:

- `ROADMAP.md` was created capturing five deferred items: curated hero photography, email migration, www→apex canonical redirect, alt-text simplification, drop-`.html` from internal links.
- The README "Recent updates" section was restructured from a bulleted digest into a `Date | Area | What changed` table for easier scanning.
- This Wiki was authored to capture the long-form context that wouldn't fit in the in-repo docs.

## What changed in numbers

- **HTML files:** 19 (was 16: index, about, archive + 16 posts + 5 new category pages — 23 actually after redesign; some posts already existed pre-redesign).
- **Posts:** 16 (unchanged).
- **Stylesheet lines:** ~370 (down from ~322, despite adding significantly more components — the redesign was more disciplined).
- **Container width:** 800px (up from 680px).
- **Homepage list:** all 16 posts shown (up from 5).
- **Categories:** 5 (new — didn't exist before).
- **Hero images:** 16 (new — didn't exist before).
- **Commits on 2026-05-27 redesign day:** 17 to `main`.
- **Lines of HTML/CSS net change:** roughly +500 / -300 (estimated; the diff is dominated by adding kicker/hero markup to 16 posts and rewriting the homepage).

## What the redesign got right

- **Editorial direction commits to a voice.** The blog now looks like a publication, not a generic blog template.
- **Categories give navigation.** Readers can pivot from a Ratan Tata reflection to other Reflection posts, or jump to Society pieces, without having to scroll the archive.
- **Hero photography (even as stand-ins) anchors each post visually.** A page with a hero image feels designed; a page with title + body alone feels unfinished.
- **Faceted browsing is composable.** Adding new categories or new years requires only adding chips to the existing facet rows.
- **The documentation discipline scales.** Spec → plan → execute → CHANGELOG → ROADMAP → Wiki is a system that survives multiple sessions, multiple humans, and the passage of time.

## What it deliberately left for later

The [Roadmap](Roadmap) lists five things that didn't ship with the redesign:

1. Curated hero photography (Picsum stand-ins are the placeholder).
2. Email migration off WordPress.com SPF/DMARC remnants.
3. www → apex canonical redirect.
4. Alt-text simplification (currently restates title).
5. Drop `.html` from internal links.

Each is small. None block the site from working. They were deferred to keep the redesign scope tight.

## The story for future-you

If you're reading this in a year, the takeaway: the site you see today is **not** what GitHub's history would suggest from skimming commits. There was a deliberate design exercise, a documented set of decisions, and a disciplined execution that took ~2 days for the core work plus ~1 more day for polish.

That documentation now lives in `docs/superpowers/specs/`, `docs/superpowers/plans/`, the `CHANGELOG`, the `ROADMAP`, and this Wiki. If you want to understand *why* anything is the way it is, those are the places to look — not the code, and not the git log alone.

---

## A note on what came next

This redesign — the thumbnail list, the Manrope direction, the five-category structure — laid the foundation. On **2026-06-11**, a follow-on pass superseded some of it: the Quiet Magazine redesign replaced the thumbnail-list homepage with a featured opener + illustrated card grid, swapped all 16 Picsum stand-in heroes for a cohesive AI-generated illustration series, and added breakout heroes, reading times, and prev/next post navigation to single post pages.

The May 2026 work is still the origin of the editorial direction. The June 2026 work refined it. The full story of that second pass is in **[The June 2026 Redesign](The-June-2026-Redesign)**.
