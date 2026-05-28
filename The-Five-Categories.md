# The Five Categories

The blog uses a deliberate five-category taxonomy. Each post belongs to exactly one category. The categories appear as **kickers** above every post title — uppercase, tracked, editorial-blue — both on the homepage list and inside each post page. They're also clickable links to per-category landing pages.

The five were chosen during the May 2026 redesign brainstorm after surveying the existing 16 posts. They balance specificity (each is a recognizable beat) with coverage (every post fits cleanly into one).

---

## Reflection

> Endurance, integrity, identity, the lives of people worth remembering.

The most personal of the categories. Reflection essays sit closer to memoir than commentary — they're the writing that doesn't have a current-events hook, the writing that asks rather than asserts.

**Current posts (3):**

- *Finding Stability in Unfinished Work: A Guide to Endurance* (Feb 18, 2026)
- *How Integrity and Empathy Define Us* (Oct 09, 2024)
- *Ratan Tata: The Giant Who Wore His Greatness Lightly* (Oct 09, 2024)

**Tonal markers:** First-person, exploratory, willing to sit with uncertainty. Ratan Tata is a tribute, but it's framed as reflection on a kind of leadership rather than an obituary. *Finding Stability* opens at a dining table with someone asking *how are things now?* — the kind of small-domestic frame that signals reflection rather than analysis.

**Category page:** [`/categories/reflection.html`](https://awonderfullife.ca/categories/reflection.html)

---

## Society

> Data and truth, education, partition and unity, the structures that shape collective life.

Society essays look at the structures larger than the individual — the data flows that shape what we know, the institutions that shape opportunity, the historical fractures that still echo. More analytical than Reflection, less time-bound than Politics.

**Current posts (3):**

- *Data Dilemma: Starving for Truth in a Sea of Misinformation* (Mar 04, 2025)
- *India and Pakistan: Twin Dreams Divided, Bound by Hope* (Nov 18, 2024)
- *Dream Big: Transforming Education for Every Child* (Oct 09, 2024)

**Tonal markers:** Third-person framing, drawing on systemic patterns, often using a specific incident or data point as a starting place. *Data Dilemma* opens with a personal observation (groceries getting more expensive while headlines insist the economy is strong) but pivots quickly into the wider question of what data does to public trust.

**Category page:** [`/categories/society.html`](https://awonderfullife.ca/categories/society.html)

---

## Politics

> Elections, leadership, the U.S. / Canada relationship, the global order seen from north of the border.

The largest category by volume (5 posts) — partly because the 2024 U.S. election year produced a cluster of timely pieces. Politics essays are explicitly current-events: they engage with named candidates, named policies, named events.

**Current posts (5):**

- *Confronting Inequality: The American and Canadian Experience* (Nov 18, 2024)
- *Fostering Unity in Canada: Combating Divisive Rhetoric* (Nov 07, 2024)
- *2024 Election Results: A Call for Change* (Nov 06, 2024)
- *Leadership Contrasts in U.S. Election: A Canadian's View on Global Impact* (Sep 11, 2024)
- *Trump vs. Harris: Policy, Strategy, and Leadership in U.S. Presidential Debate* (Sep 11, 2024)

**Tonal markers:** Engaged with specifics — candidate names, policy positions, dates. Voice is opinionated but not partisan-aligned; the Canadian-observer frame is recurrent and useful. The Trump vs Harris piece carries a rebuilt scorecard table (during the post-body cleanup work on 2026-05-28, the WordPress-mangled comparison was reconstructed as a real HTML table with category-by-category scoring).

**Category page:** [`/categories/politics.html`](https://awonderfullife.ca/categories/politics.html)

---

## Technology

> Apple Intelligence, AI in everyday life, the changing shape of the devices we carry.

The smallest category by count (2 posts), and the most narrowly thematic — both essays are about Apple's on-device AI. Future Technology posts could broaden this to other consumer-AI topics, but the current frame is "what does AI actually mean for everyday device users?"

**Current posts (2):**

- *Siri's Major AI Overhaul: Features of iOS 18.5 You Need to Know* (Mar 03, 2025)
- *How Apple's AI Enhances Everyday Life: A Review* (Oct 29, 2024)

**Tonal markers:** Concrete and feature-led. These essays name specific iOS versions, specific features, specific user benefits. They're aimed at non-technical readers — not "what's going on under the hood" but "what does this actually do for you?" The Apple framing isn't accidental; it's the lens that lets the writing stay grounded in real product experience rather than abstract AI commentary.

**Category page:** [`/categories/technology.html`](https://awonderfullife.ca/categories/technology.html)

---

## Travel

> Toronto in winter, slow journeys across Canada, what borders mean once you've crossed enough of them.

Travel essays carry the strongest sense of place. They're not destination-guides; they're meditations on a specific place at a specific time — the embrace of Toronto winters, an eco-friendly route across the country, what the act of crossing borders means after enough crossings.

**Current posts (3):**

- *Whispers of Wanderlust: An Eco-Friendly Journey Across Canada* (Mar 15, 2024)
- *An Ode to Winter: Discovering Unforeseen Charms in Toronto's Embrace* (Mar 14, 2024)
- *Wanderlust Diaries: Journeys Beyond Borders* (Mar 14, 2024)

**Tonal markers:** Place-rooted, sensory, often more meditative than narrative. The Toronto-winter piece is a love letter to a season most people endure rather than enjoy — that framing (*find what's quietly worth loving in the thing you'd otherwise complain about*) recurs across the Travel posts.

**Category page:** [`/categories/travel.html`](https://awonderfullife.ca/categories/travel.html)

---

## Why these five?

The taxonomy was settled during the May 2026 redesign brainstorm. A few alternatives considered and rejected:

- **More categories** (e.g., separating "Personal" from "Reflection", or splitting Politics by topic). Rejected because the existing post count couldn't sustain finer granularity — categories of 1 or 2 posts feel anemic on a per-category page.
- **Fewer categories** (e.g., merging Politics and Society). Rejected because the tonal distinction is real: Politics is timely and named-specific, Society is structural and timeless.
- **Tag-style multi-category** (a post belongs to several categories). Rejected for simplicity — one post, one home.
- **Topic tags in addition to categories** (e.g., #canada, #ai, #2024-election). Out of scope for the current redesign; could be added later if the post count grows.

The five categories also produced clean per-category pages: each category has at least 2 posts (Technology, the smallest), making the per-category landing pages worth visiting.

## Where the category lives in the code

In each `posts/<slug>.html` file, the category appears as a clickable link near the top of the post header:

```html
<a class="kicker" href="../categories/reflection.html">Reflection</a>
```

The same category name (without the link wrapper) is implied by the category page the post belongs to. The category-to-post mapping is documented in the canonical implementation plan at [`docs/superpowers/plans/2026-05-27-website-redesign.md`](https://github.com/vijaybpanangi/awonderfullife/blob/main/docs/superpowers/plans/2026-05-27-website-redesign.md).

If a post needs to move categories, the changes are:

1. Update the kicker in `posts/<slug>.html` (change category name + href).
2. Update the kicker in the homepage list at `index.html`.
3. Remove the post from the old category page in `categories/`.
4. Add the post to the new category page in `categories/`.
5. The archive page (`archive.html`) doesn't display categories, so no change there.

See [Adding a Post](Adding-a-Post) for the full multi-place update flow.
