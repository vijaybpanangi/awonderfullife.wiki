# Deployment

The blog is hosted on **Cloudflare Workers with Static Assets**, connected to the `vijaybpanangi/awonderfullife` GitHub repo. Pushes to `main` trigger an automatic build and rollout. There is no separate staging environment in active use beyond Cloudflare's per-commit preview URLs.

This is intentionally different from sibling project [ezziclarity](https://github.com/vijaybpanangi/ezziclarity), which uses Cloudflare Pages. The choice for this blog was Workers because:

- Cloudflare is positioning Workers as their unified compute+assets platform; Pages is in maintenance mode.
- Workers gives infrastructure-as-code parity (the `wrangler.jsonc` lives in the repo, version-controlled).
- Adding dynamic capabilities later (a comment system, an API endpoint, edge personalization) is zero-friction since you're already on the compute platform.
- The `.assetsignore` file lets us cleanly exclude internal repo files (`.git/`, `docs/`, `README.md`, `CLAUDE.md`, `CHANGELOG.md`, `ROADMAP.md`) from the public deploy.

## The auto-deploy flow

1. You push commits to the `main` branch on GitHub.
2. GitHub notifies Cloudflare via the integration that's set up on the project.
3. Cloudflare spawns a build environment, clones the repo at the new commit.
4. Wrangler (Cloudflare's CLI for Workers) reads `wrangler.jsonc`, identifies the static assets directory (the repo root), applies `.assetsignore` to filter what gets uploaded, and deploys the Worker.
5. The new version goes live at `awonderfullife.ca`, `www.awonderfullife.ca`, and the per-deployment preview URL.

Typical end-to-end time: **~25–30 seconds** from `git push` to live.

## Wrangler configuration

The `wrangler.jsonc` at the repo root tells Cloudflare how to deploy:

```jsonc
{
  "$schema": "node_modules/wrangler/config-schema.json",
  "name": "awonderfullife",
  "compatibility_date": "2026-05-27",
  "observability": {
    "enabled": true
  },
  "assets": {
    "directory": "."
  },
  "compatibility_flags": [
    "nodejs_compat"
  ]
}
```

Field-by-field:

- **`name: "awonderfullife"`** — the Worker name on Cloudflare. Must match the project name in the Cloudflare dashboard.
- **`compatibility_date: "2026-05-27"`** — pins Cloudflare's Worker runtime to its behavior on that date. Future runtime updates won't change behavior unless you bump this date deliberately.
- **`observability.enabled: true`** — turns on Cloudflare's request analytics for the Worker.
- **`assets.directory: "."`** — tells the Worker to serve the entire repo as static assets. This is the "no compute, just serve files" mode.
- **`compatibility_flags: ["nodejs_compat"]`** — harmless for a static-only site, useful if you ever add server-side Worker code (so Node.js APIs would work).

The config was added by a Cloudflare auto-config PR in May 2026 (`PR #1`, merged into `main`). Before that, the deploy settings lived in the Cloudflare dashboard only.

## The `.assetsignore` file

`.assetsignore` uses gitignore-style syntax to tell Wrangler what NOT to upload to the public asset bundle. Current content:

```
.git
.git/**

.wrangler
.wrangler/**
.dev.vars
.dev.vars.*
.env
.env.*

.superpowers
.superpowers/**

.gitignore
.assetsignore
wrangler.jsonc
README.md
CLAUDE.md
CHANGELOG.md
ROADMAP.md
docs
docs/**
```

The categories:

- **Git internals** (`.git/`, `.gitignore`) — never expose. Without this, the deploy log was actually showing `.git/HEAD` and other git objects getting uploaded; anyone could have cloned the repo from the live URL.
- **Wrangler internals** (`.wrangler/`, `.dev.vars*`) — local CLI cache and dev-mode secrets. Don't expose.
- **Env files** (`.env*`) — defense in depth even though the repo doesn't have any.
- **Brainstorming session artifacts** (`.superpowers/`) — Claude's visual-companion temp files, intentionally local.
- **Repo metadata** (`wrangler.jsonc`, `README.md`, `CLAUDE.md`, `CHANGELOG.md`, `ROADMAP.md`) — these are GitHub-visible but shouldn't appear on the live site.
- **Documentation** (`docs/`) — same; specs and plans are repo-internal.

The `.assetsignore` itself is also in the list (recursive exclusion).

### Why it matters

Without `.assetsignore`, Wrangler would deploy literally everything in the repo, including the `.git/` directory. That means `https://awonderfullife.ca/.git/HEAD` would return a real git ref. From there, anyone can reconstruct the full git history and clone the entire repo — including any private notes or secrets that ever appeared in any commit.

This was actually the case briefly during the May 2026 redesign work — `wrangler.jsonc` was added before `.assetsignore`, and the live site exposed `.git/` for a short window. The fix landed in commit `54b4b87` ("Add .assetsignore to stop serving .git and docs publicly").

The lesson: **any time you add a Workers Static Assets project, check what's actually getting uploaded before considering the deploy "done."** Run `curl https://your-site/.git/HEAD` and confirm it returns 404, not 200.

## Custom domains

The Worker has **two Custom Domains** configured, both serving the same content:

| Domain | Purpose | Status |
|---|---|---|
| `awonderfullife.ca` | Apex / canonical | Active, SSL provisioned automatically |
| `www.awonderfullife.ca` | www mirror | Active, serves identical content to apex |

Both were added via Cloudflare dashboard → `awonderfullife` Worker → Settings → Domains & Routes → Add → Custom Domain. The www variant required deleting a stale CNAME first (it was returning HTTP 522 due to a leftover record pointing nowhere) — story documented in [`CHANGELOG.md`](https://github.com/vijaybpanangi/awonderfullife/blob/main/CHANGELOG.md).

### Canonical URL — deferred

Both apex and www serve byte-identical content. No 301 redirect from one to the other is in place yet. This is on the [Roadmap](Roadmap) as a Cloudflare Redirect Rule to add: match `Hostname equals www.awonderfullife.ca`, static target `https://awonderfullife.ca`, preserve path and query, status 301.

The fix takes ~30 seconds in the dashboard. Deferred because the impact is low for a small personal blog.

## DNS

DNS for `awonderfullife.ca` is managed by Cloudflare. The current records:

| Name | Type | Content | Purpose |
|---|---|---|---|
| `awonderfullife.ca` | Worker | (awonderfullife) | Routes apex traffic to the Worker |
| `www.awonderfullife.ca` | Worker | (awonderfullife) | Routes www traffic to the Worker |
| `awonderfullife.ca` | TXT | `v=spf1 include:_spf.wpcloud.com ~all` | **Legacy** — leftover from WordPress.com era |
| `_dmarc.awonderfullife.ca` | TXT | `v=DMARC1;p=none;` | **Legacy** — DMARC in monitor-only mode |

The two Worker records are the live site routing. The two TXT records are email-related and slated for replacement during the iCloud+ Custom Email Domain migration (see [Roadmap](Roadmap)).

## Build settings

In the Cloudflare dashboard → `awonderfullife` Worker → Settings:

- **Build command:** _(empty — no build step needed; Wrangler reads `wrangler.jsonc` directly)_
- **Build output directory:** _(empty; the repo root is the assets root per `wrangler.jsonc`)_
- **Environment variables:** None
- **Compatibility date:** read from `wrangler.jsonc`

If you ever need to debug a deploy, the Cloudflare dashboard's Build log shows every step.

## Per-deployment preview URLs

Every push to `main` produces a unique preview URL of the form `https://<commit-hash>.awonderfullife.workers.dev`. These persist for the lifetime of the Worker project. Useful for:

- Verifying a change before propagating to the production custom domain.
- Sharing a "preview of the next version" link without committing to a deploy.
- Diff-checking against the previous version by opening both URLs side by side.

## Rolling back

If a deploy goes wrong:

1. Cloudflare dashboard → `awonderfullife` → Deployments.
2. Find the last good deployment.
3. Click its menu → **Rollback to this deployment**.

Rollback is instant — Cloudflare points the production domain back at the older deployment without rebuilding.

Alternatively, roll back via git (`git revert <bad-commit>` and push). Cleaner because git history stays consistent with what's deployed, but requires another ~30s build cycle.

## Monitoring

Cloudflare Worker Observability is enabled (`observability.enabled: true` in `wrangler.jsonc`). The dashboard's Analytics tab shows:

- Request count and bandwidth over time.
- Status code breakdown (2xx, 3xx, 4xx, 5xx).
- Top URLs by request count.
- Geographic distribution.

For a personal blog, this is more than enough. No external monitoring is set up.

## Local preview

Before pushing, preview locally:

```bash
cd /path/to/awonderfullife
python3 -m http.server 8000
```

Then open <http://localhost:8000/>. Click through the homepage, all 16 posts, the archive, each category page, and the about page. Test the mobile breakpoint by resizing the browser narrow (~375px).

The Python server doesn't enforce `.assetsignore`, so files like `.git/HEAD` are reachable in local preview — that's fine and expected. Only the Cloudflare deploy honors the exclusion list.

## Comparison: Workers vs Pages

For posterity, the trade-offs that led to choosing Workers for this blog:

| Aspect | Workers (this blog) | Pages (sibling site) |
|---|---|---|
| Config in repo | ✅ `wrangler.jsonc` | ❌ Dashboard-only |
| Asset filtering | ✅ `.assetsignore` | ❌ No exclusion mechanism |
| Mental model | "Compute platform that also serves static" | "Static site host with optional CI build" |
| Future dynamic features | Zero friction (same platform) | Requires Pages Functions (separate concept) |
| Cloudflare's strategic direction | Active investment | Maintenance mode |
| Setup friction | Slightly higher (wrangler config) | Lower (click-through UI) |

For a static-only personal blog, either works. For a site that might one day grow features (comments, a contact form handler, a subscriber-only post tier), Workers is the future-proof choice.
