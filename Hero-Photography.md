# Hero Illustrations

Every post on the blog has a hero image displayed at full content width immediately after the byline — bleeding beyond the 800px text column thanks to the `--breakout` clamp on `.post-hero`. The same image appears as the post's card illustration on the homepage and category pages. This page documents the current system, the generation pipeline, and QC criteria.

## Current state: AI-generated editorial illustrations

As of the June 2026 Quiet Magazine redesign (2026-06-11), all 16 post heroes are **AI-generated editorial illustrations** produced via Cloudflare Workers AI (`flux-1-schnell`, free tier).

Style brief:

- **Medium:** flat editorial illustration — paper-cut layered shapes, no photography, no 3D rendering, no realistic shading.
- **Palette:** terracotta, slate-blue, cream — consistent across all 16 images.
- **People-posts rule:** for posts about real individuals (Ratan Tata, Trump vs Harris, India & Pakistan), the brief requires **symbolic no-likeness scenes** — objects, symbols, and settings that evoke the subject without depicting any person's face or likeness. Examples: the Ratan Tata hero shows the Gateway of India with empty paper boats; Trump vs Harris uses two vintage microphones on a split terracotta/slate-blue background.

The full manifest — slug, seed, prompt, alt text, file size for all 16 images — lives at `docs/superpowers/specs/2026-06-11-image-manifest.md` in the repo.

## The generation pipeline

A shell script at `docs/superpowers/tools/gen-hero.sh` drives generation:

```bash
docs/superpowers/tools/gen-hero.sh <slug> "<subject prompt>" <seed>
```

It calls the Workers AI REST API (`flux-1-schnell` model), saves the result to `assets/images/posts/<slug>.jpg`, and prints the file size.

**Credentials** (never committed to the repo):

- `$HOME/.cloudflare_ai_token` — Cloudflare AI API token
- `$HOME/.cloudflare_ai_account` — Cloudflare account ID

If these files are absent, the script will fail immediately. To verify credentials are in place before a generation run:

```bash
test -f "$HOME/.cloudflare_ai_token" && echo "token present" || echo "MISSING"
test -f "$HOME/.cloudflare_ai_account" && echo "account present" || echo "MISSING"
```

## QC criteria

Every generated image should be individually viewed before being accepted. Reject and regenerate if any of the following:

- **Style fail:** the image looks photorealistic, has 3D shading, or contains blurry bokeh effects. The flat editorial illustration style must be unmistakable.
- **Palette fail:** dominant colors are not terracotta, slate-blue, and/or cream. A single rogue green or purple background breaks series cohesion.
- **Likeness fail (people-posts only):** any recognizable face or portrait for a post about a real individual. Use symbolic scenes instead.
- **Text in the image:** any legible text, sign, lettering, or label — `flux-1-schnell` is notorious for inventing garbled text. Include explicit `no text` and `no lettering` language in the prompt to suppress this.
- **Weak cohesion:** the image is technically acceptable individually, but when viewed next to the other 15 heroes it reads as an outlier in mood, composition, or palette.

After individual QC passes, run a gallery-level review — view all 16 images side-by-side and rate each for cohesion. Any image rated weakest is a candidate for a follow-up regen.

## Adding a hero for a new post

1. **Compose a subject prompt.** Describe a scene that evokes the post's theme without being literal. Think: what single image captures the *feeling* of the essay? Use flat-illustration language: `flat editorial illustration, paper-cut layered shapes, terracotta and slate-blue and cream palette, no text, no faces, no 3D shading`.
2. **Pick a seed.** Any positive integer. The seed locks the random noise; if you need to regen with a tweaked prompt, reuse the same seed for easier comparison.
3. **Run the script:**
   ```bash
   docs/superpowers/tools/gen-hero.sh <slug> "<subject prompt>" <seed>
   ```
4. **View the result.** Open `assets/images/posts/<slug>.jpg` and assess against the QC criteria above. Regenerate with a refined prompt or different seed if needed.
5. **Write the `alt` attribute.** Describe what the illustration *shows* — not what the post is about. Example: `alt="A lone cyclist in a teal jacket rides away down a misty two-lane highway flanked by towering pine trees."` Do not restate the post title.
6. **Add a manifest row.** In `docs/superpowers/specs/2026-06-11-image-manifest.md`, record slug, seed, final prompt, alt text, and file size.

## Image specifications

### Aspect ratio

**16:9** is the target. Heroes render at full content width with `object-fit: cover` and `aspect-ratio: 16/9` in CSS. The `flux-1-schnell` model defaults to approximately 16:9 — no special params needed.

### File format and size

**JPEG.** The script saves output directly as `.jpg`. Target size: **≤ 200 KB**. The existing 16 illustrations range from 30 KB to 229 KB; the largest (the Toronto-winter scene) is 229 KB, which is acceptable given its detail density.

### Filename

Must match the post slug exactly:

```
assets/images/posts/<slug>.jpg
```

## Author portrait

`assets/images/vijay.jpg` — Vijay's portrait, used on the About page as an editorial 180×180px square frame. Do not modify this file as part of any hero illustration work.

---

## History: the Picsum era

Before the June 2026 redesign, all 16 hero images were **Picsum (lorem-picsum.io) placeholder images** — sourced during the May 2026 redesign as deterministic stand-ins while curated photography was deferred. The URL pattern was `https://picsum.photos/seed/<slug>/1600/900.jpg`; the seed guaranteed the same image every time. Picsum returned visually pleasant landscape photos, but they were random — not topical. A post about Ratan Tata might show a sunset; a post about the 2024 election might show a flower.

During the May 2026 brainstorm, three imagery options were weighed: editorial photography, custom illustrations, and typographic-only heroes. Vijay chose editorial photography; the actual curation was deferred and Picsum used in the interim. When the June 2026 redesign revisited the question, AI-generated editorial illustration was the option that could be produced quickly, at scale, with a consistent house style — and it turned out to produce a more distinctive result than curated stock photography would have.

The migration plan for Unsplash photography that was documented here previously is superseded. The [Roadmap](Roadmap) no longer carries "Curate hero photography" as an open item.
