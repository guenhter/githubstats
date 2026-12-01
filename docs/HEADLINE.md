# Monthly headline

The site shows a curated **monthly headline** under the page title. Headlines are **not** computed in the browser. An agent (or human) writes each month’s blurb during the monthly data update and stores it in [`data/stats/headlines.json`](../data/stats/headlines.json). `index.html` only looks up the entry for the current “as of” month (chart zoom end) and renders it.

## File format

`data/stats/headlines.json` is a single JSON object: keys are `YYYY-MM`, values are **arrays of plain-text strings** — **one paragraph per language** (or story beat) you choose to mention. A quiet month is still an array with a single string.

```json
{
  "2026-11": [
    "Rust moved from 4th to 3rd in pull-request ranking this month…",
    "Lean jumped from 28th into 6th this month…"
  ]
}
```

On the page this becomes a labeled block with separate paragraphs:

```
November Headline:
Rust moved from 4th to 3rd in pull-request ranking this month…

Lean jumped from 28th into 6th this month…
```

- Add **one new key for every published month** — no gaps. The UI hides the headline only if a key is missing (error); new months must always have an entry.
- The story is always based on **pull-request count** (`pr-count`), not the other site metrics.
- Do **not** use markdown, HTML, or emoji inside the strings. Do **not** store a bare string — always an array.

## When to write it

During every monthly update (after ratings for month `M` exist):

1. Inspect the top **20** languages on **pull-request count** only (`data/stats/language-ratings-all-pr-count.jsonl`) across **1 month** (`M` vs `M−1`), **1 year** (`M` vs ~`M−12`), and **5 years** (`M` vs ~`M−60`), including the shape of each trend. Do not switch the headline story to pushes, issues, stars, or active-repos.
2. Follow the guidelines below and write **one short paragraph per language** you mention (array of strings).
3. Append `"YYYY-MM": [ "…", "…" ]` to `data/stats/headlines.json`.
4. Regenerate the README screenshot (`./scripts/capture_readme_screenshot.sh`) so the hero includes the latest headline.

## Guidelines for agents

These are judgment calls, not a formula. Prefer a readable editorial take over “largest move wins.” **It is about news**, not about covering the #1 language every month.

1. **Look at three horizons: 1 month, 1 year, 5 years.** Compare ranks (and, privately while judging, shares) for `M` vs `M−1`, vs ~`M−12`, and vs ~`M−60`, and whether the latest month continues, stalls, or reverses those arcs. A quiet month MoM can still be interesting if it sits on a strong 1y or 5y rise or decline; a loud MoM move matters less if it fights a flat or opposite longer trend. The **5-year** view is especially for structural arcs a single year can hide—languages that have been **steadily losing** (or steadily gaining) for years, former leaders fading, long climbs toward the top. Use that lens when it changes the story. Ignore tiny noise in the long tail.
2. **Weigh news value — skip mild leader wobble.** Judge significance using absolute and relative share change *behind the scenes*, but **do not publish % or percentage-point figures**. A small relative bump on a large language (e.g. TypeScript edging from the mid-20s to a couple of points higher) is often **not worth a paragraph**. Large languages need bigger structural moves (leadership swap, clear new rank tier) to feel like news; smaller top-20 languages can earn a paragraph on a sharp rank jump. **Rank #1 is not automatic inclusion** — if the leader barely moved in rank terms, omit it and write about whatever *is* newsworthy.
3. **Read the last few months of `headlines.json` before writing.** Do **not** re-run the same story beat month after month. If recent headlines already covered “Java’s long decline,” “TypeScript keeps climbing,” or “Rust’s rise,” skip that language unless this month adds something **extraordinary** (a leadership swap, a clear new rank tier, a reversal, a first-time top-20, etc.). A routine continuation of an already-told long-term grind is not news. Fresh angles only.
4. **Structure: one language → one paragraph; order by news value.** Put the most newsworthy language first — that is often *not* the top-ranked language. Add further paragraphs only for other languages that clear the news bar (a durable climber/decliner with a fresh beat, a top-20 entry/exit, a notable spike). Do not catalog the whole top 20. Do not cram two languages into one paragraph. Do **not** pad with absences (“no newcomers”, “no position changes”, “otherwise steady”) or obligatory “TypeScript remained first…” lines. Save “held steady / quiet” language for months that truly are quiet across the horizons that matter (a single short paragraph is fine then).
5. **Top-20 entries, exits, and spikes.** Languages that **enter** or **leave** the top 20 between `M−1` and `M` can be more interesting than reshuffles among incumbents. Prefer newcomers/dropouts that look durable (especially a return after absence, or a long-time member leaving).
   - **Spikes are allowed in the headline** when the move is large enough that a skimming reader would notice (e.g. first-time top-10 appearance, a leap from well outside the top 20 into the top ten). Give the spike its **own paragraph**.
   - In that paragraph, **flag the thin history**: say clearly that one month is a thin sample and that it will be worth watching whether that **position** holds in the months ahead. Prefer calm wording (“worth watching whether this holds”) over hype (“excited”, “can’t wait”). In the **published** text, prefer “recent popularity” / “sudden climb” over calling it “the spike.”
   - **Do not** treat a first-month spike as an established trend or leadership change. Durable arcs can still outrank a one-month spike when choosing the *lead* paragraph — unless the spike is the clear news of the month.
6. **Why a spike happened (optional, but preferred when clear).** For spike paragraphs, a brief plain-language **cause** helps when there is an obvious public driver visible in the same month’s GitHub activity (viral repos, large coordinated formalization or agent experiments, mass PR floods in Lean/proof projects, etc.). Keep it to one short clause or sentence; attribute lightly (“lines up with…”, “coincided with…”) rather than claiming proof. If you cannot find a concrete, checkable driver, **omit the why** — describe the rank move and the “watch whether it holds” caveat only. Still no speculation about jobs, hiring, or vague “AI boom” handwaving with no repo-level hook.
7. **Ask what a skimming reader would care about.** Leadership changes, a clear surge or slide that wasn’t just rehashed last month, top-20 churn, a shake-up in the top 5, a month that clearly continues (or breaks) a 1y/5y pattern in a *new* way, or a conspicuous spike with a watch-this caveat usually beat mild leader wobble.
8. **Numbers = ranks only.** In the published text, **never** mention pull-request share percentages, “points,” “pp,” or relative %-gains. If you cite a number, it must be a **ranking position** (e.g. “moved from 4th to 3rd,” “jumped from outside the top 20 into 6th,” “fell from 1st to 3rd over the past year”). Qualitative wording without digits is fine (“climbed sharply,” “long decline”). Do not write spreadsheet output.
9. **Tone.** Neutral, concise, present-tense or simple past. No hype (“crushes”, “destroys”). In the **published** text, say “this month”, “over the past year”, “five years ago”—never jargon like “horizons” or “1m/1y/5y”.
10. **Length.** About **20–60 words per paragraph**; typically **1–3 paragraphs** for an active month (hard cap ~4). A quiet month can be one short paragraph (~20–40 words). No emoji, no markdown, no trailing hashtags.
11. **Consistency.** Same style as existing entries in `headlines.json` (always an array of paragraphs). Every month gets a headline. If nothing clears the news bar, say so — a short “quiet month” blurb as a one-element array is correct; skipping the key is not. Do **not** rewrite older months unless fixing a factual error (older entries may still contain share %; new months must not).

### Good directions (examples of intent)

- A leadership swap or a clear new rank tier for a language — its own paragraph; skip the leader when the month is a mild wobble
- A fast mover in the top 10 whose latest month is a **fresh** beat (new position, acceleration, reversal) — not a rerun of last month’s blurb
- A multi-year loser or gainer called out only when the 5y arc is newly striking or the month breaks the pattern — not every month of the same grind; express it with ranks or qualitative wording, not %
- A language entering or leaving the top 20 after the move looks durable
- A conspicuous one-month spike in the top 20 — its own paragraph, with a “watch whether it holds” caveat and a brief why when a clear public driver exists
- A genuinely quiet month — one short paragraph that ranking among the leaders held steady

### Avoid

- Any published share %, “points,” “pp,” or relative %-gain figures (use rank positions instead)
- Mentioning the #1 language out of habit when its rank barely moved
- Repeating last month’s (or the last few months’) story about the same long-term rise/decline unless this month is extraordinary
- Auto-picking the max `|Δ pp|` (or max relative %) as the *only* story without asking whether the beat is news
- Presenting a first-time or never-close top-20 spike as if it were an established multi-month trend
- Omitting the “watch whether it holds” caveat on a clear spike paragraph
- Inventing causal stories with no checkable public hook
- Negating the news in an active month (“no newcomers”, “ranks unchanged”) when there is already a real story to tell
- Obligatory “TypeScript remained first…” / “JavaScript remained first…” padding
- Stuffing multiple languages into a single paragraph, or storing a bare string instead of an array
- Jargon in the public text (“horizons”, “1m/1y/5y”)
- Basing the headline on a non–pull-request metric, or writing as if the chart’s current metric dropdown selected the story
- Correcting or rewriting older months unless fixing a factual error
