# A Wonderful Life — Project Wiki

> *Data, life, and the space between.*

This Wiki is the long-form companion to the [main repo](https://github.com/vijaybpanangi/awonderfullife). The repo's `README.md`, `CLAUDE.md`, `CHANGELOG.md`, and `ROADMAP.md` are the canonical source of truth for anything operational; this Wiki is where the *reasoning*, *context*, and *narrative* live — material that would otherwise bloat the repo home or sit awkwardly inside Markdown files next to code.

The live blog is at **[awonderfullife.ca](https://awonderfullife.ca)**.

## What you'll find here

| Page | What it covers |
|---|---|
| [About the Blog](About-the-Blog) | Vijay's voice, the tagline, the topics covered, the audiences who read it |
| [The Five Categories](The-Five-Categories) | Reflection, Society, Politics, Technology, Travel — what each contains and why |
| [Post Catalog](Post-Catalog) | All 16 essays with dates, categories, and links to the live versions |
| [Site Architecture](Site-Architecture) | File layout, post structure, the kicker pattern, faceted browsing |
| [Design System](Design-System) | Manrope typography, the editorial-blue palette, design tokens, component vocabulary |
| [Adding a Post](Adding-a-Post) | The four-plus-places rule, step-by-step, hero illustration guidance |
| [Hero Photography](Hero-Photography) | The AI-generated illustration series, the generation pipeline, the manifest |
| [Deployment](Deployment) | Cloudflare Workers + Static Assets, `wrangler.jsonc`, `.assetsignore`, the custom-domain setup |
| [The May 2026 Redesign](The-May-2026-Redesign) | The full brainstorm → spec → plan → execute narrative — 17 commits in one day, what changed and why |
| [The June 2026 Redesign](The-June-2026-Redesign) | The Quiet Magazine pass: featured opener + card grids, breakout heroes, reading times, prev/next, and the AI-generated illustration series |
| [Roadmap](Roadmap) | Email migration, canonical-URL redirect, drop-`.html`, India-Pakistan regen |
| [AI-Assisted Development](AI-Assisted-Development) | How this blog is maintained with Claude Code — the workflow, the docs system, the memory layer |

## Quick orientation

- **What it is:** A personal essay blog by **Vijay Panangipally** — a data-driven storyteller, observer of the world, and writer based in Southern Ontario.
- **Tagline:** *Data, life, and the space between.*
- **Tech stack:** Plain static HTML + one CSS file (`assets/css/style.css`, ~480 lines). No build system, no framework, no JavaScript bundle. Each page is hand-written.
- **Typography:** Manrope (humanist sans-serif, GE-Inspira-adjacent).
- **Palette:** Crisp white + near-black ink + deep editorial blue. 800px container.
- **Content as of this writing:** 16 essays across five categories (Reflection, Society, Politics, Technology, Travel).
- **Heroes:** 16 AI-generated editorial illustrations — flat terracotta/slate-blue/cream palette, produced via Cloudflare Workers AI (`flux-1-schnell`). The Picsum stand-ins are gone.
- **Deploy:** Cloudflare Workers with Static Assets. Push to `main` → auto-build → live in ~30s.
- **Live at:** [awonderfullife.ca](https://awonderfullife.ca) (and [www.awonderfullife.ca](https://www.awonderfullife.ca) as a second custom domain mirror).

## Where things live

| Looking for... | Open... |
|---|---|
| What the project is, how to preview/deploy | [`README.md`](https://github.com/vijaybpanangi/awonderfullife/blob/main/README.md) |
| Operating notes for Claude sessions | [`CLAUDE.md`](https://github.com/vijaybpanangi/awonderfullife/blob/main/CLAUDE.md) |
| Past — what has shipped | [`CHANGELOG.md`](https://github.com/vijaybpanangi/awonderfullife/blob/main/CHANGELOG.md) |
| Future — planned work and deferred items | [`ROADMAP.md`](https://github.com/vijaybpanangi/awonderfullife/blob/main/ROADMAP.md) |
| The May or June 2026 redesign spec + plan | [`docs/superpowers/`](https://github.com/vijaybpanangi/awonderfullife/tree/main/docs/superpowers) |
| Long-form context for why decisions were made | This Wiki |

## Reading order

If you're new to the project, the gentle on-ramp is:

1. [About the Blog](About-the-Blog) — what it is, who's writing
2. [The Five Categories](The-Five-Categories) — what kinds of essays
3. [Post Catalog](Post-Catalog) — the actual material
4. [Adding a Post](Adding-a-Post) — what you'll do day-to-day if you maintain it

If you're here to understand the build or the design choices, jump to:

1. [Site Architecture](Site-Architecture)
2. [Design System](Design-System)
3. [The May 2026 Redesign](The-May-2026-Redesign) and [The June 2026 Redesign](The-June-2026-Redesign) for the full design arc

If you're a future Claude session, start with [AI-Assisted Development](AI-Assisted-Development).
