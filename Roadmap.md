# Roadmap

This page mirrors the canonical [`ROADMAP.md`](https://github.com/vijaybpanangi/awonderfullife/blob/main/ROADMAP.md) in the repo with additional context. The repo file is the source of truth; this Wiki page is the long-form companion.

Items have no fixed timeline. They're surfaced so any future session — yours, mine, another Claude's — sees the gaps and can pick them up at the right moment. Once an item ships, it moves to [`CHANGELOG.md`](https://github.com/vijaybpanangi/awonderfullife/blob/main/CHANGELOG.md).

Priority order, highest visible value first:

1. [Curate the hero photography](#1-curate-the-hero-photography)
2. [Email setup for the domain](#2-email-setup-for-the-domain)
3. [www → apex canonical redirect](#3-www--apex-canonical-redirect)
4. [Simplify thumbnail and hero alt attributes](#4-simplify-thumbnail-and-hero-alt-attributes)
5. [Drop `.html` from internal links](#5-drop-html-from-internal-links)

---

## 1. Curate the hero photography

### Current state

All 16 hero images in `assets/images/posts/<slug>.jpg` are **Picsum stand-ins** — deterministic, seeded by post slug. They render and the layout works, but they aren't topical to the posts. The user explicitly accepted them as placeholders during the May 2026 redesign while curated photography was deferred.

### Why it matters

This is the highest-visibility deferred item. Every post page opens with a hero image; that image sets tone. A Politics post on the 2024 election shouldn't open with a beach. A Reflection post on Ratan Tata shouldn't open with a forest. The Picsum stand-ins are presentable but they're miscommunicating.

### The plan

For each of the 16 posts:

1. Search **Unsplash** for 2–3 candidates relevant to the post's title and theme. Suggested keywords per post live in [Hero Photography](Hero-Photography) and in [`docs/superpowers/plans/2026-05-27-website-redesign.md`](https://github.com/vijaybpanangi/awonderfullife/blob/main/docs/superpowers/plans/2026-05-27-website-redesign.md) (Task 7–11 section).
2. Pick one image per post.
3. Download via the Unsplash CDN with sizing params:
   ```
   https://images.unsplash.com/<PHOTO_ID>?w=1600&q=80&fm=jpg&fit=crop&auto=format
   ```
4. Save to `assets/images/posts/<slug>.jpg`, overwriting the Picsum stand-in.
5. Commit per category batch (Reflection / Society / Politics / Technology / Travel) so commits stay scoped.
6. While you're there: **simplify the `alt` text** to describe what the image *shows* rather than restating the post title. See item #4 below.

### Risks / things to know

- **Unsplash CDN URLs are stable** once you find a photo you like. But getting the photo ID requires visiting unsplash.com and inspecting the URL.
- **Target file size ≤ 200 KB.** The `q=80` quality parameter gets you there most of the time; a few topical photos may run larger (~400 KB) — still acceptable.
- **License is permissive.** Unsplash, Pexels, and Pixabay are safe. Avoid Getty/AP/Reuters (paywalled/syndicated) and unverified Google Image Search results.

### Concrete subtasks

Batch by category for clean commits:

- [ ] Reflection (3 posts) — finding-stability, how-integrity-empathy, ratan-tata
- [ ] Society (3 posts) — data-dilemma, india-and-pakistan, dream-big
- [ ] Politics (5 posts) — uneasy-neighbors, fostering-unity-canada, 2024-election-results, leadership-contrasts, trump-vs-harris
- [ ] Technology (2 posts) — siris-major-ai, apple-intelligence
- [ ] Travel (3 posts) — whispers-of-wanderlust, ode-to-winter, wanderlust-diaries

---

## 2. Email setup for the domain

### Current state

The site has been on Cloudflare Workers for a while, but the DNS still carries WordPress.com-era email records:

```
awonderfullife.ca       TXT   "v=spf1 include:_spf.wpcloud.com ~all"
_dmarc.awonderfullife.ca TXT  "v=DMARC1;p=none;"
```

The SPF authorizes WordPress.com mail servers to send mail as `@awonderfullife.ca`; DMARC is in monitor-only mode (`p=none`, no enforcement, no reporting).

### Why it matters

Two issues:

1. **Misleading SPF.** Receivers doing SPF checks will accept WordPress.com servers as authentic awonderfullife.ca senders. If WordPress.com isn't sending mail anymore, this works but is brittle and confusing.
2. **No real DMARC protection.** `p=none` means a spoofer pretending to be `@awonderfullife.ca` gets their mail delivered with no signal of misalignment.

For a personal blog, the immediate risk is small. But once email is set up properly, brand protection improves.

### The plan

**Step 1 — Decide if email is wanted.**

A personal essay blog doesn't strictly need its own email — but a single contact address (e.g., `vijay@awonderfullife.ca`, `hello@awonderfullife.ca`) is useful for readers responding to posts.

**Step 2 — Migrate to iCloud+ Custom Email Domain.**

Vijay has an existing **iCloud+ family subscription** which includes Custom Email Domain support (up to 5 domains, 3 addresses per domain). The sibling [ezziclarity](https://github.com/vijaybpanangi/ezziclarity) site has the same WP-era leftover SPF/DMARC and the same migration plan — both can be done back-to-back.

1. **Apple iCloud Settings → iCloud+ → Custom Email Domain.** Add `awonderfullife.ca` and follow the verification flow.
2. **Apple provides DNS records** to add at Cloudflare DNS:
   - **MX** — `mx01.mail.icloud.com` (priority 10), `mx02.mail.icloud.com` (priority 10).
   - **TXT verification** — a string Apple generates.
   - **SPF** — `v=spf1 include:icloud.com ~all`. This *replaces* the existing wpcloud SPF.
   - **DKIM** — typically a CNAME at `selector._domainkey.awonderfullife.ca` pointing to Apple's DKIM endpoint.
3. **Update DMARC** — once mail flows cleanly:
   - Week 1: `v=DMARC1; p=quarantine; rua=mailto:postmaster@awonderfullife.ca` (quarantine non-aligned, send reports).
   - After monitoring: `v=DMARC1; p=reject; rua=mailto:postmaster@awonderfullife.ca`.
4. **Configure aliases** (e.g., `vijay@awonderfullife.ca` → Vijay's iCloud inbox).
5. **Test** inbound and outbound; verify sender renders correctly in Gmail, Apple Mail, Outlook.

### Risks / things to know

- **iCloud+ family plan caps at 5 domains.** Headroom is fine (this would be domain #2 if both blogs migrate; ezziclarity is the other).
- **DKIM is required** for deliverability. Don't skip it.
- **DMARC `p=reject` is the eventual goal** but only after monitoring. Premature `p=reject` can block legitimate mail.

### Same plan applies to ezziclarity

The two migrations can be done back-to-back. Same Apple flow, same Cloudflare DNS pattern, same family subscription.

---

## 3. www → apex canonical redirect

### Current state

Both `https://awonderfullife.ca/` and `https://www.awonderfullife.ca/` resolve and serve **byte-identical content** (verified via SHA-256 hash compare on 2026-05-28). Cloudflare Worker custom-domain routing maps both hostnames to the same Worker.

But there's no canonical URL chosen — no 301 redirect from one to the other.

### Why it matters (a little)

- **Search engines** may index both versions and split signals.
- **Analytics** (if added later) would split between the two variants.
- **Link sharing** is inconsistent — some people include `www`, some don't.

For a small personal blog the impact is minor. For a site investing in search visibility, it's worth fixing.

### The plan

A Cloudflare Redirect Rule in ~30 seconds:

1. **Cloudflare dashboard → `awonderfullife.ca` → Rules → Redirect Rules → Create rule.**
2. **Rule name:** `Redirect www to apex`.
3. **`When incoming requests match`:**
   - Field: **Hostname**
   - Operator: **equals**
   - Value: `www.awonderfullife.ca`
4. **`Then`:**
   - Type: **Static**
   - URL: `https://awonderfullife.ca`
   - Preserve query string: **ON**
   - Preserve path suffix: **ON**
   - Status code: **301**
5. **Deploy.**

### Verification

```bash
curl -sIL https://www.awonderfullife.ca/posts/finding-stability-in-unfinished-work-a-guide-to-endurance.html
# Expected: HTTP/2 301 with location: https://awonderfullife.ca/posts/finding-stability-...
# Followed by: HTTP/2 200 from awonderfullife.ca
```

The apex URL should continue returning 200 directly with no redirect.

---

## 4. Simplify thumbnail and hero alt attributes

### Current state

Every `<img class="post-thumb">` on the homepage and every `<img class="post-hero">` inside a post page currently uses the post's **title** as its `alt` attribute. Code-review subagents flagged this repeatedly as a screen-reader redundancy — the linked `<h1>` or `<h2>` already announces the title.

### Why it matters

Screen reader users hear the title twice: once from the heading, once from the alt. It's not broken; it's inelegant.

### The plan

When the curated Unsplash photography lands (item #1 above), update each `alt` to one of:

- **Decorative pattern:** `alt=""` for purely supportive imagery. Screen readers skip it.
- **Descriptive pattern:** describe what the image *shows*, not what the post is about. Example: `alt="A wooden desk by a window, papers and a half-finished cup of coffee"` for a Reflection-category hero.

Both are acceptable; the right choice depends on whether the image carries semantic information (descriptive) or is just visual support (decorative).

### Risks / things to know

- **SEO impact:** descriptive alt text helps image search. If you want the blog's hero images indexed (for visual search traffic), prefer descriptive over empty.
- **Match the alt on both thumbnail and hero** for a given post.

### Why this is deferred

Doing this now (with Picsum stand-ins) means describing whatever Picsum returned, which is throwaway work. Naturally pairs with item #1.

---

## 5. Drop `.html` from internal links

### Current state

Cloudflare canonicalizes URLs without `.html` (e.g., the canonical form of `https://awonderfullife.ca/archive.html` is `https://awonderfullife.ca/archive`). Internal hrefs in the codebase still use `.html`, so every internal click goes through one 301 hop.

### Why it matters (very little)

- Each internal click adds ~50ms latency for the 301 hop.
- The URL bar momentarily shows `.html` before settling.

Cosmetic.

### The plan

Find-and-replace across all HTML files:

- `href="index.html"` → `href="."` or `href="/"`
- `href="archive.html"` → `href="archive"` (or absolute `/archive`)
- `href="about.html"` → `href="about"`
- `href="categories/<slug>.html"` → `href="categories/<slug>"`
- `href="posts/<slug>.html"` → `href="posts/<slug>"`

Verify by clicking around the local preview before committing — relative vs absolute paths can interact oddly with Cloudflare canonicalization on staging.

### Why this is deferred

Lowest impact of the five items. Doesn't affect rendering, doesn't affect SEO meaningfully, doesn't affect user experience in any visible way. Pure cleanup.

---

## How items get added or moved off this roadmap

When a new deferred item comes up:

1. Add it to [`ROADMAP.md`](https://github.com/vijaybpanangi/awonderfullife/blob/main/ROADMAP.md) at the root of the repo (the canonical version).
2. Optionally expand the entry here on the Wiki for long-form context.

When something ships:

1. Move its description from `ROADMAP.md` to a dated entry in [`CHANGELOG.md`](https://github.com/vijaybpanangi/awonderfullife/blob/main/CHANGELOG.md).
2. Update this Wiki page to remove the shipped item (or to note "✅ shipped on YYYY-MM-DD").

The Wiki is the *story*; the repo files are the *record*.
