# Hero Photography

Every post on the blog has a hero image displayed at full content width immediately after the byline. The same image is used (CSS-scaled) as the post's thumbnail on the homepage. This page documents the current state, the target state, and how to manage hero images.

## Current state: Picsum stand-ins

All 16 existing posts use **Picsum (lorem-picsum.io) placeholder images**. They were sourced during the May 2026 redesign as deterministic stand-ins while the user deferred curated photography.

The URL pattern: `https://picsum.photos/seed/<slug>/1600/900.jpg`. The `seed` parameter ensures the same image renders every time for a given slug — important because the file is checked into the repo and served from there. (The Picsum CDN was used once during the redesign to download each image; subsequent renders are local from `assets/images/posts/<slug>.jpg`.)

Picsum returns visually pleasant photos, but they're random — not topical. A post about Ratan Tata might show a sunset. A post about the 2024 election might show a flower. That's why this is a stand-in, not the final state.

### What's already on disk

16 files at `assets/images/posts/<slug>.jpg`, one per post. Filenames match the post slugs exactly. File sizes range from ~60KB to ~470KB (some Picsum returns exceed the 200KB target; this is acceptable for a stand-in).

### Why Picsum, not blanks?

The brainstorm presented several options for stand-ins:

- **Editorial photography** (curated stock per post) — best, but slow to do in bulk
- **Custom illustrations** (consistent house style) — most distinctive, ongoing production
- **Typographic-only hero** (no image, large text) — works without sourcing photos

Vijay chose **editorial photography**. When the actual sourcing was deferred, **Picsum stand-ins** were the chosen interim — they're real images (not empty boxes), they're deterministic (so the same image renders consistently), and they keep the layout looking finished while real photography is found.

## Target state: curated Unsplash

The [Roadmap](Roadmap) calls for replacing the 16 Picsum stand-ins with topical Unsplash photographs. Unsplash has a generous free license, an editorial-photography aesthetic that matches the blog's voice, and a CDN that serves pre-resized images via URL parameters.

### The Unsplash URL pattern

```
https://images.unsplash.com/<PHOTO_ID>?w=1600&q=80&fm=jpg&fit=crop&auto=format
```

Where `<PHOTO_ID>` looks like `photo-1502082553048-f009c37129b9` — a string that includes a timestamp and a random suffix. You get it by:

1. Visit unsplash.com, find a photo.
2. Click into the photo's page.
3. Right-click the high-res image or copy its URL.
4. The URL will be of the form `https://images.unsplash.com/photo-XXXXX-YYYYY?...`. Copy everything between `images.unsplash.com/` and `?`. That's your `<PHOTO_ID>`.

### Download command

```bash
curl -L --fail -o "assets/images/posts/<slug>.jpg" \
  "https://images.unsplash.com/<PHOTO_ID>?w=1600&q=80&fm=jpg&fit=crop&auto=format"
```

The URL params:

- `w=1600` — request a 1600px-wide image
- `q=80` — JPEG quality 80 (good compression vs quality balance)
- `fm=jpg` — request JPEG format
- `fit=crop` — crop to a sensible aspect, don't letterbox
- `auto=format` — let Unsplash choose the optimal encoding (usually JPEG; sometimes WebP if the requesting browser supports it, but `fm=jpg` overrides this for our use)

Typical file size: 100–300KB. If it exceeds 400KB, consider lowering `q` to 70.

### Verify after download

```bash
file "assets/images/posts/<slug>.jpg"
# Expected: JPEG image data, JFIF standard ...

ls -la "assets/images/posts/<slug>.jpg"
# Expected: file size between ~50KB and ~400KB
```

If `file` reports HTML or something other than JPEG, the download likely failed (Unsplash returned an error page). Re-check the URL, especially the `<PHOTO_ID>` substitution.

### Per-post suggested keywords

The redesign implementation plan at [`docs/superpowers/plans/2026-05-27-website-redesign.md`](https://github.com/vijaybpanangi/awonderfullife/blob/main/docs/superpowers/plans/2026-05-27-website-redesign.md) (Tasks 7–11 section) lists 2–3 keyword suggestions per post. The mapping:

#### Reflection

| Post | Suggested queries |
|---|---|
| `finding-stability-in-unfinished-work-a-guide-to-endurance` | `quiet workspace`, `unfinished journal`, `morning light desk` |
| `how-integrity-and-empathy-define-us` | `two hands together`, `quiet conversation`, `handshake silhouette` |
| `ratan-tata-the-giant-who-wore-his-greatness-lightly` | `mumbai skyline`, `industrial heritage`, `quiet boardroom` |

#### Society

| Post | Suggested queries |
|---|---|
| `data-dilemma-starving-for-truth-in-a-sea-of-misinformation` | `newspaper stack`, `data visualization screen`, `crowd watching screens` |
| `india-and-pakistan-twin-dreams-divided-bound-by-hope` | `partition memorial`, `train station india`, `border landscape` |
| `dream-big-transforming-education-for-every-child` | `classroom light`, `child reading`, `school chalkboard` |

#### Politics

| Post | Suggested queries |
|---|---|
| `the-united-states-and-canada-uneasy-neighbors-shared-failures` | `border crossing`, `parliament building`, `political map` |
| `fostering-unity-in-canada-combating-divisive-rhetoric` | `canada flag windy`, `crowd silhouette`, `parliament hill` |
| `2024-election-results-a-call-for-change` | `voting booth`, `ballot box`, `polling station` |
| `leadership-contrasts-in-u-s-election-a-canadians-view-on-global-impact` | `world map politics`, `flags united states canada`, `globe office` |
| `trump-vs-harris-policy-strategy-and-leadership-in-u-s-presidential-debate` | `debate stage lights`, `podium silhouette`, `news studio` |

#### Technology

| Post | Suggested queries |
|---|---|
| `siris-major-ai-overhaul-features-of-ios-18-5-you-need-to-know` | `iphone abstract`, `voice wave visualization`, `apple device macro` |
| `apple-intelligence-ai-for-us-everyday-users` | `apple device on desk`, `minimal tech still life`, `screen glow night` |

#### Travel

| Post | Suggested queries |
|---|---|
| `whispers-of-wanderlust-an-eco-friendly-journey-across-canada` | `canadian wilderness train`, `lake louise alberta`, `quiet road forest canada` |
| `an-ode-to-winter-discovering-unforeseen-charms-in-torontos-embrace` | `toronto snow`, `winter city walk`, `cn tower fog` |
| `wanderlust-diaries-journeys-beyond-borders` | `passport map`, `airport window dawn`, `open road horizon` |

These are starting points, not prescriptions. The right photo for a post is the one that *feels* right when paired with the title — atmospheric, not literal.

## Image specifications

### Aspect ratio

**16:9** is the target. Hero images render at full content width (~752px on desktop, less on mobile) with `object-fit: cover` and `aspect-ratio: 16/9`. Source images should match or exceed 1600 × 900.

If a source image is wider (e.g., 21:9 panoramic), it'll crop top-and-bottom less aggressively. If a source is taller (e.g., 4:5 portrait), it'll crop more aggressively — a portrait-orientation photo will lose face-cropping. Choose landscape-oriented photos where possible.

### File format

**JPEG** at quality 80. Don't use PNG (much larger files for photographic content) or WebP (good compression but inconsistent older-browser support; not worth the complexity for ~16 images).

### File size

**Target: ≤ 200 KB per image.** Some posts will exceed this; up to ~400 KB is acceptable. Beyond that, lower the `q` parameter or pick a less detailed image.

The Cloudflare Worker deploys the file as-is — there's no re-compression at the edge. So whatever size you commit is what visitors download.

### Filename

Must match the post's slug exactly, with `.jpg` extension:

```
assets/images/posts/<slug>.jpg
```

So the post at `posts/finding-stability-in-unfinished-work-a-guide-to-endurance.html` has its hero at `assets/images/posts/finding-stability-in-unfinished-work-a-guide-to-endurance.jpg`.

## When you replace a Picsum stand-in

The recommended flow for a single replacement:

1. Search Unsplash for the post's topic. Pick a candidate.
2. Download via the URL pattern above, overwriting the existing `assets/images/posts/<slug>.jpg`.
3. Verify the file with `file` and `ls -la`.
4. Preview locally (`python3 -m http.server 8000`), visit the post page and the homepage. Confirm the hero looks right on both.
5. **Simultaneously update the `alt` attribute** on the post page and the homepage thumbnail — switch from "title-as-alt" to either `alt=""` (decorative) or a descriptive-of-the-image string. See the [Roadmap](Roadmap) for the alt-text plan.
6. Commit:

```bash
git add assets/images/posts/<slug>.jpg posts/<slug>.html index.html
git commit -m "Replace Picsum stand-in with curated hero on <post-title>"
```

For batch replacement (e.g., all 3 Reflection posts in one sitting), one commit per post is cleanest. Easier to revert one image if it doesn't land well after seeing it deployed.

## Author portrait

One non-post image lives at `assets/images/vijay.jpg` — Vijay's portrait, used on the About page. **Don't touch this file** as part of any hero-image work. It's not deferred or stand-in; it's the actual portrait.

If at some point you do want to replace it, the recipe is the same: drop a new file at the same path with the same filename. The About page references `assets/images/vijay.jpg` directly with no version parameter, so the browser will pick up the new file on next request (modulo cache).

## License notes

Unsplash photographs are licensed under the **Unsplash License**, which allows free use for commercial and non-commercial purposes without attribution. The blog doesn't require attribution; if you want to add it (e.g., "Photo by X on Unsplash" as a caption), the `.post-hero-caption` style exists in the CSS for that purpose. It's not currently used.

**Don't** use:

- Getty Images, AP, Reuters, or any other paywalled/syndicated photo source.
- Photos found via Google Image Search without verifying the license.
- AI-generated photos that don't match the blog's editorial-photography aesthetic. (If at some point you want AI-generated hero images that *do* match — distinct house style, consistent treatment — that's a separate brainstorm.)

**Safe sources:**

- Unsplash (recommended; matches the blog's voice)
- Pexels (similar license, slightly different curation)
- Pixabay (CC-equivalent, less curated)
- Personal photography by Vijay (with the right metadata stripped)

## Long-term photography vision

The redesign brainstorm noted that **custom illustrations** were considered as an alternative to photography. They were rejected then for the right reasons (slow to produce, hard to keep consistent), but worth revisiting once the blog has a more substantial back-catalog. A house illustration style — recognizable, ownable, consistent — would be more distinctive than curated stock.

That's a multi-month project, not a quick one. Not on the current roadmap; flagged here for future-when-time-permits.
