# Roadmap

This page mirrors the canonical [`ROADMAP.md`](https://github.com/vijaybpanangi/awonderfullife/blob/main/ROADMAP.md) in the repo with additional context. The repo file is the source of truth; this Wiki page is the long-form companion.

Items have no fixed timeline. They're surfaced so any future session — yours, mine, another Claude's — sees the gaps and can pick them up at the right moment. Once an item ships, it moves to [`CHANGELOG.md`](https://github.com/vijaybpanangi/awonderfullife/blob/main/CHANGELOG.md).

Priority order, highest visible value first:

1. [India-and-Pakistan hero regeneration](#1-india-and-pakistan-hero-regeneration)
2. [Email setup for the domain](#2-email-setup-for-the-domain)
3. [www → apex canonical redirect](#3-www--apex-canonical-redirect)
4. [Drop `.html` from internal links](#4-drop-html-from-internal-links)

---

## 1. India-and-Pakistan hero regeneration

### Current state

The `india-and-pakistan-twin-dreams-divided-bound-by-hope.jpg` illustration shipped in the June 2026 Quiet Magazine redesign and passed per-image QC. However, the gallery-pass cohesion review rated it the weakest of the 16 images for series cohesion. All other 15 heroes are solid.

### The plan

1. Wait for the Cloudflare Workers AI free-tier daily quota to reset.
2. Run `docs/superpowers/tools/gen-hero.sh india-and-pakistan-twin-dreams-divided-bound-by-hope "<refined subject prompt>" <new-seed>`. Try a prompt variation that emphasizes the flat editorial illustration style, terracotta/slate-blue/cream palette, and a symbolic geographic or unity motif. Include `no faces, no likeness, paper-cut layered shapes`.
3. View the result; regenerate if needed.
4. Overwrite `assets/images/posts/india-and-pakistan-twin-dreams-divided-bound-by-hope.jpg` and update the manifest row in `docs/superpowers/specs/2026-06-11-image-manifest.md`.
5. Open a small touch-up PR against `main`.

Small, scoped, one-image change.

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

## 4. Drop `.html` from internal links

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

---

## Closed / shipped items

These items were on the roadmap but have now shipped. Full details in [`CHANGELOG.md`](https://github.com/vijaybpanangi/awonderfullife/blob/main/CHANGELOG.md).

- **Curate the hero photography** — shipped 2026-06-11 as part of the Quiet Magazine redesign. All 16 Picsum stand-ins replaced with a cohesive AI-generated editorial-illustration series. See [The June 2026 Redesign](The-June-2026-Redesign) and [Hero Illustrations](Hero-Photography).
- **Simplify thumbnail and hero alt attributes** — shipped 2026-06-11 in the same PR. Every hero `alt` was rewritten to describe the illustration content rather than restating the post title.

---

## Accepted deviations from the 2026-06-11 spec

Three items from the Quiet Magazine redesign spec were consciously dropped during implementation. They are not bugs — they are deliberate trade-offs:

- **Manrope weight 800 never loaded.** The spec called for weight 800 for display headings; weight 700 rendered identically at the sizes used and the extra font-weight request was dropped. Revisitable if a heavier weight is ever needed.
- **Page background stayed pure `#ffffff`.** The spec suggested a warm off-white background; pure white was preferred in practice once the full page was visible.
- **Post body measure stays the 800px container (~75ch).** The spec targeted 68ch for optimal readability; the 800px container was kept for consistency with the May 2026 redesign. Revisitable as a CSS-only tweak.
