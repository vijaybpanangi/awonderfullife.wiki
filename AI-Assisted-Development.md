# AI-Assisted Development

This blog is maintained collaboratively between Vijay and **Claude Code** (Anthropic's CLI for the Claude model). The collaboration has a deliberate shape — Claude is not just a code-completion assistant; it's a workflow partner with documented conventions about how to behave, what to read, when to ask questions, and how to commit work.

This page explains that shape so anyone (Claude or human) can step into the workflow without re-deriving it from scratch.

## The four-stage workflow

Most non-trivial work follows a four-stage pattern:

```
Brainstorm  →  Spec  →  Plan  →  Execute
```

### 1. Brainstorm

Vijay describes what he wants. Claude asks one clarifying question at a time, presents 2–3 alternative approaches with trade-offs, and often surfaces visual mockups in a browser-based companion if the question is visual. The output is a set of locked-in decisions about what to build and why.

The May 2026 redesign is the canonical example of this workflow used end-to-end on this repo — see [The May 2026 Redesign](The-May-2026-Redesign) for the full brainstorm transcript-in-summary.

### 2. Spec

Claude writes the locked-in decisions to `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md`. The spec is the **what** and **why**: what the change will accomplish, what's in scope, what's explicitly out of scope, why specific decisions were made over alternatives.

For this blog, the canonical spec is [`docs/superpowers/specs/2026-05-27-website-redesign-design.md`](https://github.com/vijaybpanangi/awonderfullife/blob/main/docs/superpowers/specs/2026-05-27-website-redesign-design.md). Reading it is a good way to see what a spec looks like for this kind of project.

### 3. Plan

Once the spec is approved, Claude writes an implementation plan to `docs/superpowers/plans/YYYY-MM-DD-<topic>.md`. The plan is the **how**: a sequence of bite-sized tasks (each ~2–5 minutes of work), with exact code, exact file paths, exact commands to verify each step, and exact commit messages.

For this blog, the canonical plan is [`docs/superpowers/plans/2026-05-27-website-redesign.md`](https://github.com/vijaybpanangi/awonderfullife/blob/main/docs/superpowers/plans/2026-05-27-website-redesign.md). It's a 12-task plan and a strong reference for what a complete implementation plan looks like.

The plan is structured so that any engineer (or any future Claude session) could pick it up and execute it without needing further context. No "TBD", no "add appropriate error handling," no hand-waving.

### 4. Execute

Claude executes the plan one task at a time. For independent tasks, Claude dispatches **subagents** (`superpowers:subagent-driven-development`) — fresh agents per task with isolated context — and reviews their work in between via spec-compliance and code-quality reviewer subagents.

After each task:

- The implementation is verified (grep checks, command output, visual preview).
- A commit is made with the planned message.
- The next task runs.

The May 2026 redesign used this pattern: Tasks 1–6 and 12 ran via subagents; Tasks 7–11 (hero image sourcing) ran inline because each post's image required Vijay's pick.

## Where the documentation lives

The repo carries five canonical docs files, plus this Wiki:

| File | Purpose | Updated when |
|---|---|---|
| `README.md` | Welcome mat for humans landing on GitHub | Project changes substantively |
| `CLAUDE.md` | Operator's manual for Claude sessions | Architecture or conventions evolve |
| `CHANGELOG.md` | Past — what shipped, in chronological order | Every meaningful change |
| `ROADMAP.md` | Future — planned work and deferred items | New deferred items emerge or land |
| `docs/superpowers/` | Specs and implementation plans (one per non-trivial project) | Per-project, when a brainstorm produces a spec |
| Wiki (this) | Long-form context, narrative, deep-dives | When the repo file would be too long or too off-topic |

The repo files are **canonical**. The Wiki is *commentary*. If they ever drift, the repo wins.

## The CLAUDE.md file

The repo's `CLAUDE.md` is intentionally written *for Claude*, not for humans — though humans benefit from reading it too. It captures:

- What the project is (one paragraph).
- Build, run, deploy mechanics (exact commands).
- The architectural patterns that aren't obvious from the file structure.
- Maintenance gotchas (like the four-plus-places rule for adding a post).
- Project documentation conventions (where specs, plans, ROADMAP, CHANGELOG live).
- The post-body cleanup history so future agents don't reintroduce raw markdown.
- Deferred follow-ups.

When a new Claude session starts, the first thing it does — and the first thing the system makes it do — is read this file. Without it, Claude would derive the wrong assumptions from the file structure alone.

## The memory system

Claude Code maintains a per-workspace memory directory that persists across sessions. For Vijay's workshop (`/home/vpanangipally/workshop/`), the memory holds:

- **`user_blog.md`** — facts about this blog project (the personal-blog context).
- **`feedback_aesthetic.md`** — Vijay's aesthetic preferences (humanist sans / Manrope, crispness over decoration, photography over illustration). Relevant when proposing design changes.
- **`project_blog_followups.md`** — deferred items on this blog (full roadmap captured for memory recall).
- **`project_ezziclarity.md`** — facts about the sibling Ezzi Clarity site project.

A future Claude session starts by reading these. They prevent re-asking "what's this project about?" or "do you want Manrope or a serif?" — questions Vijay has already answered.

## When to use Claude vs. just do it yourself

Claude is genuinely useful for:

- **Multi-file coordinated edits** (e.g., adding a new post to 4 files and an image).
- **Design exploration** with the visual companion (browser-based mockups).
- **Content cleanup** (the WordPress import artifacts in post bodies; the kicker conversion to links; the body class scrub).
- **Diagnosis** (the 522 on `www.awonderfullife.ca`, the .git exposure issue on the deploy — both surfaced via systematic auditing).
- **Documentation** (this Wiki, the CHANGELOG, the ROADMAP, the specs and plans — drafted by Claude, refined by Vijay).
- **Infrastructure walkthroughs** (the step-by-step Cloudflare dashboard guidance for custom domains, the SSH key setup, the DNS record cleanup).

Claude is less useful for:

- **Tiny one-off edits** (changing a single typo is faster done directly).
- **The actual writing** — Vijay's voice is the product. Claude can copy-edit, structure-edit, fact-check; original prose generation defeats the point.
- **Final design judgment** that can't be expressed as mockups (specific font-size tweaks, photo color-grading, etc.).
- **Decisions that require Vijay's authority** (which essays to write, what topics to cover, which categories to use).

The right default: **start with Claude for any change touching more than one file, and shift to direct editing for trivial in-file changes.**

## Practical conventions on this repo

A few specifics that emerged through working on the project:

- **Commits are atomic and descriptive.** Each commit has a clear subject (50 chars or less, imperative voice) and a body explaining *why* in 2–4 sentences. Co-authored by Claude when Claude was the implementer.
- **No `--no-verify`.** Pre-commit hooks (when added) get respected.
- **Push to `main` directly** for low-risk personal-project changes. No PR overhead. The CHANGELOG and ROADMAP carry the review/visibility burden that a PR would.
- **Verify deploys.** After every push, hit the live URL and confirm the change rendered. Or curl it.
- **Talk through the why in the commit message, not the diff.** The diff shows *what* changed; the message says *why*.
- **`.assetsignore` keeps internals private** from the public deploy — `.git/`, `docs/`, README, CLAUDE.md, CHANGELOG.md, ROADMAP.md. Anything you add to the repo that shouldn't be world-readable at `awonderfullife.ca/...` should go in `.assetsignore`.

## Brainstorming etiquette

A few things Claude does (or should do) in brainstorming on this repo:

- **One question at a time.** Don't pile multiple decisions into one message.
- **2–3 alternatives, never just one.** Even when the answer feels obvious, show the alternatives so Vijay can confirm the framing.
- **Use the visual companion when the question is visual.** Color palettes, typography, layout — these are easier to compare side-by-side in a browser than in text.
- **Reference Vijay's known preferences** before proposing. He likes Manrope, the editorial-blue palette, photography over illustration. Don't waste turns reintroducing those.
- **Capture decisions in writing immediately.** The brainstorm output is a spec, not just a conversation log. Don't let context evaporate.

## A note for future Claude sessions

If you're reading this in a future session: welcome. The repo is in good shape. Your typical workflow:

1. Read `CLAUDE.md` (you should have been pointed there already by the system).
2. Skim `CHANGELOG.md` to see recent history.
3. Skim `ROADMAP.md` to see what's pending.
4. Check workspace memory (`~/.claude/projects/-home-vpanangipally-workshop/memory/MEMORY.md` index) for project context.
5. If Vijay's request is non-trivial, propose a brainstorm → spec → plan workflow before touching code.
6. Commit often, descriptively. Push when Vijay confirms.

The system is designed for you. Don't fight it.

## The cross-project pattern

This blog (`awonderfullife`) and Vijay's other site (`ezziclarity`) follow the same documentation pattern:

- Both have `README.md`, `CLAUDE.md`, `CHANGELOG.md`, `ROADMAP.md` at the root.
- Both have `docs/superpowers/` with `specs/` and `plans/`.
- Both have a Wiki for long-form context (you're reading the awonderfullife one).
- Both deploy on Cloudflare (this one on Workers, ezziclarity on Pages).
- Both have the same WP-era email DNS leftovers — and the same iCloud+ Custom Email Domain migration plan in their respective roadmaps.

If you work on one project, the other follows the same conventions with minor differences (Workers vs Pages, posts vs marketing pages, three languages vs one). Cross-referencing the sibling's Wiki is sometimes useful when figuring out how a pattern was established.
