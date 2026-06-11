# Adding a Post

There is no CMS for this blog. New posts are added by editing HTML files directly and pushing to `main`. Cloudflare Workers auto-deploys the new version.

This page is the complete recipe for adding a post end-to-end.

## The big picture

A new post lives in **four** places, plus several additional steps:

1. `posts/<slug>.html` — the post itself.
2. `index.html` — add as a new card in the illustrated card grid (and update the featured opener if this is the most recent post).
3. `archive.html` — entry in the right year section.
4. `categories/<category>.html` — add a card to that category's grid.

**Additional steps for every new post:**

- **Update neighboring posts' prev/next nav.** The post that was previously the newest gets a "next" link added; the post immediately before the new one gets a "previous" update. Check both `<nav class="post-nav">` blocks.
- **Generate a hero illustration** via `gen-hero.sh`.
- **Add a manifest row** in `docs/superpowers/specs/2026-06-11-image-manifest.md`.

Forgetting any of these creates an inconsistency (the post exists but isn't surfaced anywhere, or surfaces only in some places). The blog deliberately accepted this maintenance cost in exchange for zero build dependencies.

## Step-by-step

### Step 1 — Pick a slug

The slug is the URL-friendly version of the title. Convention: **lowercase, words separated by hyphens, no apostrophes, no punctuation**. Truncate long titles sensibly.

Examples:

| Title | Slug |
|---|---|
| Finding Stability in Unfinished Work: A Guide to Endurance | `finding-stability-in-unfinished-work-a-guide-to-endurance` |
| 2024 Election Results: A Call for Change | `2024-election-results-a-call-for-change` |
| Apple's AI Enhances Everyday Life | `apple-intelligence-ai-for-us-everyday-users` (legacy mismatch — slug doesn't have to match title verbatim) |

Slug stability matters more than aesthetic perfection — once a post is published, the slug becomes a permanent URL. If the title changes later, the slug stays.

### Step 2 — Pick a category

Five options: **Reflection, Society, Politics, Technology, Travel**. Each post gets exactly one. See [The Five Categories](The-Five-Categories) for how to pick.

### Step 3 — Generate the hero illustration

Every post uses an AI-generated editorial illustration produced via Cloudflare Workers AI (`flux-1-schnell`):

```bash
docs/superpowers/tools/gen-hero.sh <slug> "<subject prompt>" <seed>
```

- **Subject prompt:** describe a flat editorial scene that evokes the post's theme. Always append: `flat editorial illustration, paper-cut layered shapes, terracotta and slate-blue and cream palette, no text, no faces, no 3D shading` (adjust `no faces` to `no likeness` for people-posts about real individuals).
- **Seed:** any positive integer. Reuse it if you regenerate with a tweaked prompt.
- **Credentials** needed: `$HOME/.cloudflare_ai_token` and `$HOME/.cloudflare_ai_account`. Never commit these.
- **QC:** view the result and regenerate if the style, palette, or cohesion is wrong.
- **Alt text:** write a description of what the illustration *shows*, not what the post is about.

See [Hero Illustrations](Hero-Photography) for the full pipeline and QC criteria.

### Step 4 — Create `posts/<slug>.html`

Easiest method: **copy an existing post in the same category** as a template.

```bash
cp posts/how-integrity-and-empathy-define-us.html posts/<new-slug>.html
```

Then edit the new file:

1. Update `<title>` to match your post title (suffix `- A Wonderful Life`).
2. Update `<meta name="description">` to a brief summary.
3. Update the kicker `<a class="kicker">` — change category name and `href` if different from the template.
4. Update `<h1>` to the post title.
5. Update `<p class="post-byline">` to `VIJAY PANANGIPALLY · MONTH DD, YYYY · N MIN READ` (uppercase, full month name, two-digit day; compute N as total word count ÷ 200, rounded).
6. Update `<img class="post-hero">` `src` to the new image path and `alt` to a description.
7. Replace the `<div class="post-content">` contents with your essay. Use:
   - `<p>` for paragraphs.
   - `<strong>` for bold (NOT `**markdown**`).
   - `<em>` for italic (NOT `*markdown*`).
   - `<h2>` and `<h3>` for section headings.
   - `<blockquote><p>...</p></blockquote>` for pull quotes.
   - `<a href="...">` for links.

The post body should be valid HTML. No raw markdown markers — the May 2026 cleanup removed all of them from existing posts and the cleanup is supposed to stick.

### Step 5 — Add to `index.html` (homepage)

Open `index.html`. The homepage has two sections:

**If this is the most recent post:** replace or update the `.featured` block at the top to point at the new post. The featured post that was displaced drops into the card grid as a new first card.

**Add to the card grid:** inside the `.card-grid`, add a new `.card` as the **first** card (newest first, or second if the new post is the featured one):

```html
<div class="card">
  <a class="card-link" href="posts/<new-slug>.html">
    <img src="assets/images/posts/<new-slug>.jpg" alt="<illustration description>">
  </a>
  <a class="kicker" href="categories/<category>.html">Category</a>
  <h2 class="post-title"><a href="posts/<new-slug>.html">Post Title</a></h2>
  <p class="post-excerpt">A 2-3 sentence summary that distills the essay. Same voice as the post itself.</p>
</div>
```

Notes:
- Path to illustration: `assets/images/posts/<slug>.jpg` (no `../`).
- Path to category page: `categories/<category>.html`.
- Path to post: `posts/<slug>.html`.

### Step 6 — Add to `archive.html`

Open `archive.html`. Find the right `<h1 class="archive-year" id="yearYYYY">YYYY</h1>` section. Add a new `<li class="archive-item">` at the top of the `<ul class="archive-list">` (newest first within the year):

```html
<li class="archive-item">
  <span class="archive-title"><a href="posts/<new-slug>.html">Post Title</a></span>
  <span class="archive-date">Month DD, YYYY</span>
</li>
```

If you're adding a post in a new year (e.g., the first 2027 post), create a new `<h1 class="archive-year" id="year2027">2027</h1>` section at the top above the existing year sections, with its own `<ul class="archive-list">` containing the new post.

When adding a new year, also update the period chips at the top:

```html
<a class="facet-chip" href="#year2027">2027</a>
```

Add it as the first chip (newest first) in the Period facet row.

### Step 7 — Add to `categories/<category>.html`

Open the relevant category page (e.g., `categories/reflection.html`). Category pages use the same `.card-grid` / `.card` / `.card-link` structure as the homepage. Find the right `<h1 class="archive-year">` section and add a new `.card` at the top of its grid (newest first). If the year section doesn't exist yet in this category, create it with a new `<h1 class="archive-year" id="yearYYYY">` and a new `.card-grid`.

Update the category's period chips too if you added a new year.

### Step 8 — Update neighboring post-nav links

The new post needs prev/next neighbors updated:

- **Previously-newest post:** add a `<a class="post-nav-link post-nav-next">` pointing at the new post.
- **Post before the new one in chronological order (the new post's Previous):** confirm its `<nav class="post-nav">` points correctly to the post that comes before it (unchanged) and does not yet have a "Next" — now add the new post as its Next.
- The new post itself gets "Previous" pointing to the post before it and "Next" pointing to the post after it (if any).

### Step 8b — Add a manifest row

In `docs/superpowers/specs/2026-06-11-image-manifest.md`, add a row for the new post's hero illustration:

| # | Slug | Seed | Subject prompt (final wording) | Alt text | KB |
|---|---|---|---|---|---|
| 17 | `<slug>` | `<seed>` | `<final prompt>` | `<alt text>` | `<file size in KB>` |

### Step 9 — Update CHANGELOG.md (optional but recommended)

In `CHANGELOG.md`, add a brief entry under the current date (or a new date heading):

```markdown
## 2027-MM-DD

### Content
- New post: "<Post Title>" (category: <Category>). Slug: `<new-slug>`.
```

This isn't strictly required for the site to work, but it keeps the project history readable.

### Step 10 — Preview locally

```bash
python3 -m http.server 8000
```

Then in a browser:

- <http://localhost:8000/> — confirm the new post appears as the featured opener (if newest) or as the first card in the grid; check the illustration, kicker, title, excerpt.
- <http://localhost:8000/posts/<new-slug>.html> — confirm the post renders correctly (Manrope, kicker link works, hero illustration displays and bleeds past the text column, byline shows reading time, prev/next nav is present at the bottom).
- <http://localhost:8000/archive.html> — confirm the new entry is in the right year section.
- <http://localhost:8000/categories/<category>.html> — confirm the new entry is in this category page.

Click around. Verify the kicker link from the post navigates correctly to the category page. Verify the category page links back to the post.

Resize the browser to ~375px wide to test mobile rendering.

### Step 11 — Commit

Stage and commit with a descriptive message:

```bash
git add posts/<new-slug>.html \
        assets/images/posts/<new-slug>.jpg \
        index.html \
        archive.html \
        categories/<category>.html \
        docs/superpowers/specs/2026-06-11-image-manifest.md \
        CHANGELOG.md  # if you updated it
# Also stage the neighboring post files whose post-nav changed:
git add posts/<prev-slug>.html posts/<next-slug>.html
git commit -m "Publish post: <Title>

<Brief 1-2 sentence summary of the essay and why it's being published now.>"
```

### Step 12 — Push

```bash
git push origin main
```

Cloudflare Workers picks up the push, builds (which is just an asset-upload step since there's no build command), and deploys. Live within ~30 seconds.

Verify on the live URL: <https://awonderfullife.ca/posts/<new-slug>.html>.

## Working with Claude on a new post

If you'd like Claude to help — drafting the post, writing the excerpt, picking the hero image, doing the multi-file updates — the workflow is:

1. **Tell Claude the topic and category.** Provide the post title (or working draft), the category, the date.
2. **Draft together.** Claude can help write the essay, but the voice should come from Vijay — Claude's role is structure, copy-edit, fact-check, not original prose generation.
3. **Let Claude do the multi-file update.** Once the post is drafted and approved, Claude executes Steps 4–7 (create the post file, update index, update archive, update category page) atomically.
4. **Vijay reviews the diff.** Spot-check the touchpoints.
5. **Commit and push.**

For larger structural changes (adding a new category, changing the site nav, adding RSS), the brainstorm → spec → plan → execute workflow is the right tool, not the new-post recipe above. See [AI-Assisted Development](AI-Assisted-Development).

## Common pitfalls

- **Wrong relative paths in `posts/<slug>.html`.** Post pages are at depth 1, so they need `../assets/...` for assets and `../categories/...` for category links. If your stylesheet doesn't load or your hero is broken, check this first.
- **Forgot to update `archive.html` or the category page.** The post exists but is invisible on the homepage or unreachable from category browsing.
- **Forgot to update neighboring posts' prev/next nav.** The new post's previous neighbor still shows no "Next" link; readers have no way to reach the new post from the previous one.
- **Forgot to add the manifest row.** The illustration exists on disk but has no recorded seed, prompt, or alt text — a future regen becomes guesswork.
- **Missing `· N MIN READ` in the byline.** Statically written; won't appear automatically.
- **Wrong year section.** Easy to add the new post into the wrong `<h1 class="archive-year">` section. Sanity-check the date.
- **Date format inconsistency.** Use `Month DD, YYYY` (title case) — CSS does the uppercasing where needed. Don't write `02/18/2026` or `Feb 18, 2026`.
- **Hero illustration wrong filename.** The image must be named exactly `<slug>.jpg` — same string as the HTML filename.
- **Markdown in the post body.** Don't paste a Markdown draft directly into `<div class="post-content">` and hope for the best. Convert `**bold**` to `<strong>bold</strong>`, `*italic*` to `<em>italic</em>`, etc. The May 2026 cleanup explicitly removed these markers; reintroducing them defeats the work.

## Removing a post

The mirror process. Remove the file, remove from `index.html`, remove from `archive.html`, remove from the category page, optionally remove the hero image. Add a note to CHANGELOG.md explaining why (most personal-blog "removals" should probably be "drafts" instead, i.e., keep the file but unlink it from the homepage).

If the post was indexed by search engines, consider adding a `_redirects`-style rule pointing the old URL to a sensible replacement, or simply letting it return 404.
