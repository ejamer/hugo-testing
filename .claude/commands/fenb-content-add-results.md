---
description: Generate a bilingual EN/FR news article from a results JSON file saved by /fenb-data-get-results.
allowed-tools: AskUserQuestion Read Write Skill Bash(ls *) Bash(find *) Bash(scripts/create-news-stub.sh *)
---

Create a bilingual news article summarising results from a saved results JSON file.

---

## Step 1 — Locate the JSON file

If the user provided a file path, use it. Otherwise list `scripts/output/` and ask the user which file to use via `AskUserQuestion`.

Read the JSON file.

**Detect format** — the JSON is one of two shapes:
- **Away format** (standard NB-fencer tracking): top-level key `events_with_nb_fencers`. Shows NB athletes only across all placements.
- **Hosted format** (NB-hosted tournament): top-level key `events`, each entry has a `podium` array. Shows all medalists regardless of province, top-4 only per event.

All steps below branch on this format. Follow the appropriate branch throughout.

---

## Step 2 — Check for in-progress events

**Away format:** Scan `events_with_nb_fencers` for any entry where `source` is `"competitors"` (place values are empty — results not yet posted).

**Hosted format:** Scan `events` for any entry whose `podium` array is empty or missing — this means final results were not entered in the system. **Skip entries with `pools_only: true`** — their podium is deliberately empty (a seeding pool with no DE bracket, not an unfinished event); they are handled in Step 5 as pool-round mentions, not flagged here.

**If any exist**, report:
- A warning that not all events are finished.
- A list of the in-progress events (name, day, start time).

Then ask the user via `AskUserQuestion` whether to:
- **Wait** — stop here; re-run `/fenb-content-add-results` once all events are complete.
- **Proceed anyway** — continue generating the article. Two sub-cases:
  - **Day 1 of a multi-day tournament** — exclude the in-progress events entirely (don't show them with "—"). Frame the title and intro as Day 1 results (e.g. "East Coast Games 2026 — Day 1 Results") with a closing note that Day 2 results will follow. When Day 2 finishes, re-run `/fenb-data-get-results` for a fresh JSON, then **manually update the existing article** — do not create a second article. Add a `## Day 2 — [date]` section, append the new event tables, and update the title to "Final Results".
  - **Single-day event with a late result** — include the in-progress event with "—" for placement and a note that the result is pending.

Stop if the user chooses to wait. Otherwise continue.

---

## Step 3 — Confirm article parameters

Determine the tournament **start date** by finding the earliest `day` value across all events and converting it to `YYYY-MM-DD` format (e.g. "Friday May 15, 2026" → `2026-05-15`).

Ask the user two things via `AskUserQuestion`:

1. **Publication date** — default today's date (YYYY-MM-DD)
2. **Article slug suffix** — a short kebab-case label the user can edit; suggest one derived from the tournament name (e.g. for "May Nationals 2026" suggest `may-nationals`). The full slug will be `{tournament-start-date}-{suffix}` (e.g. `2026-05-15-may-nationals`).

   **Caution:** the full slug already contains the year via the start-date prefix (e.g. `2026-05-15`). Do not repeat the year in the suffix — use `may-nationals`, not `may-nationals-2026`.

---

## Step 4 — Identify top results

**Away format:**
Count unique NB fencers across all events (deduplicate by name across multiple events).

From all finished events, collect:
- **Medalists**: any NB fencer with a numeric place of 1, 2, or 3. Strip any trailing `T` before comparing. Map to medal emoji: 1 → 🥇, 2 → 🥈, 3 → 🥉.
- **Notable non-medal finishes**: any NB fencer with a numeric place (strip trailing `T`) that is (a) not a medal position and (b) within the top 50% of that event's `total_fencers` — i.e. `place <= total_fencers / 2` (round down). A fencer outside the top half of their field is not called out by name in the prose; their result still appears in the per-event table below. Example: 7th of 9 fails (7 > 4.5); 4th of 8 passes (4 ≤ 4).

**Hosted format:**
No pre-processing needed — the `podium` array for each event already contains only medalists (4 entries: 1st, 2nd, 3T, 3T). Medal emoji map: place 1 → 🥇, 2 → 🥈, 3 (or 3T) → 🥉.

---

## Step 4.5 — Choose an article title

Don't default every article to "New Brunswick Fencers at {Tournament}" — vary the framing so consecutive articles don't read as a copy-paste job. Pick a template based on the medal results (from Step 4), and rotate in new variations over time rather than always reaching for the same one:

- **No medals**: `New Brunswick Fencers at {Tournament}` — the plain-participation fallback when there's no medal story to lead with.
- **Exactly one fencer earned any medal(s)** (even multiple medals, e.g. two golds in different age groups): spotlight them by name, singular — `{Name} Claims {Medal(s)} at {Tournament}` (e.g. "Flynn Stevens Claims Double Bronze at Terre des Hommes 2026").
- **Two or more different fencers earned medals**: team framing — `New Brunswick Fencers Bring Back Medals from {Tournament}`.
- **A softer tone fits better** than a medal callout (e.g. mixed results): `New Brunswick Finds Success at {Tournament}`.

**Get it right:** "Fencers" (plural) in a title implies more than one person earned the credit — never use plural team framing when only one fencer is behind the headline result.

When more than one template plausibly fits, offer 2–3 candidates via `AskUserQuestion` rather than silently picking one.

---

## Step 5 — Write EN article body

**Spelling — "Sabre", never "Saber":** FTL event names use the American "Saber" (e.g. "Cadet Men's Saber"). Always write the Canadian spelling "Sabre" everywhere in the EN article — event headings, medalist lines, notable-finish lists, `summary`, and prose. Only the display text changes; `results_url` links stay as-is.

### Away format

**Paragraph 1** (2 sentences):
- Name the tournament, location, and dates. State the total number of unique NB fencers and how many events they appeared in.

**Paragraph 2** — top performers block:
- Open with a congratulatory sentence naming the medalist(s) if there are only one or two (e.g. "Congratulations to Flynn Stevens, who claimed bronze in both..."); use a generic line ("Congratulations to our podium finishers!") only when there are more medalists than fit naturally in a sentence.
- List each medalist on its own line using a backslash line-break (`\`):
  ```
  🥇 NAME — Event\
  🥈 NAME — Event\
  🥉 NAME — Event
  ```
- If there are any **notable non-medal finishes** (Step 4), introduce them with a natural, varied sentence — don't reuse the same boilerplate phrase (e.g. "We also celebrate strong finishes from...") across articles, and reference the specific standing when it reads naturally (e.g. "a top-10 finish"):
  - **1–2 qualifying fencers:** an inline sentence, e.g. `NAME (Event, Nth of N)`.
  - **3 or more qualifying fencers:** a bullet list instead of a sentence, one per line: `- NAME — Event (Nth of N)`.
  - **Zero qualifying fencers:** omit this part of the paragraph — don't force a sentence with nothing to say.

**Per-event sections** (one per event, in the order they appear in the JSON):
- Heading: `### [Event name]` — hyperlink the heading text to `results_url`
- Markdown table with columns **`Name | Club | Place`** (Place is always last)
- Add the appropriate medal emoji before the fencer's name for places 1–3 (e.g. `🥇 YANO Wendy`)
- Leave Place as `—` for any in-progress event rows
- One blank line between the table and the next heading

### Hosted format

**Paragraph 1** (2 sentences):
- Name the tournament, location, and dates. State the number of events contested and the weapons/age groups covered.

No top-performers block. Go directly to per-event sections.

**Combined pool/seeding rounds (hosted format only):** Some tournaments run combined pool rounds used only to seed separate DE brackets — by age (e.g. "U11/U13 Mixed Sabre Pools") or by division/gender (e.g. a "Senior Men's Épée" pool split into Div. 1/Div. 2). These are not standalone competitions — do not include them as per-event podium sections, and do not count them in the intro's "N events contested" total. Instead, reference them by name with a hyperlink to their `results_url` in the intro paragraph (e.g. "Pool rounds for [U11/U13 Mixed Sabre](...) and [Senior Men's Épée](...) were held as combined groups to seed the direct elimination brackets below."). Treat an event as a combined pool round if **either**:
- it has `pools_only: true` in the JSON — `/fenb-data-get-results` sets this for an event with no DE bracket whose name says "Pool(s)" or whose field a later event splits (by gender, division, or age), and the user confirmed it in that skill's report. This is the authoritative signal; or
- for older JSON files that predate the `pools_only` field: its name contains "Pool" or "Pools", or a later event in the same weapon splits its field by gender (*Mixed* → *Men's*/*Women's*), division (*Div 1/2*), or age (*U11/U13* → *U11*, *U13*).

An event with no DE bracket that doesn't meet either condition is a **pools-only competition**, not a seeding round: give it a normal per-event podium section.

If there are no combined pool rounds, omit the pool-round sentence entirely.

**Per-event sections** (one per event, in order from the JSON, excluding combined pool rounds):
- Heading: `### [Event name]` — hyperlink to `results_url`
- Markdown table with columns **`Name | Club | Place`** (Place is always last)
- Add the appropriate medal emoji before the fencer's name for places 1–3 (e.g. `🥇 ZHANG Zhirong`)
- If a fencer has no club recorded, use `—` in the Club column
- If an event's `podium` is empty (results not in system) and it is not `pools_only`, note this under the heading instead of a table
- One blank line between the table and the next heading

`static/js/results-table.js` makes the headers sortable (and hides the Place column only when `results_hide_placements: true`, i.e. away articles) — the markdown table format is all that is needed.

---

## Step 6 — Write FR article body

Translate the full article into French using the same structure (away or hosted, matching whatever was used for EN). Use standard French fencing terminology; these are the mappings that aren't obvious:

| English         | French       |
|-----------------|--------------|
| Veteran         | Vétéran      |
| Vet-50 / Vet-60 | Vét-50 / Vét-60 |
| Place (column)  | Position     |
| Name (column)   | Nom          |
| Pool round(s)   | ronde(s) de poules |

Translate event name headings fully, with the weapon first and the category and gender adjectives after it (e.g. "Senior Women's Épée" → "Épée senior féminin", "Cadet Men's Sabre" → "Sabre cadet masculin"). The FR table header for the name column is `Nom`, for place is `Position`. Translate all prose. Keep fencer names and club names unchanged. Medal emoji and backslash line-breaks carry over unchanged.

---

## Step 7 — Write files

1. Full slug: `{tournament-start-date}-{suffix}` (e.g. `2026-05-15-may-nationals`).
2. Pick `{category}` per [docs/STYLE_GUIDE.md](docs/STYLE_GUIDE.md#news-category-colours): `[national, results]` for national events (Canada Cups, National Championships, May Nationals), `[provincial, results]` for the NB Provincial Championship, otherwise `results`. Pick the logo the same way: the host club's id if a club hosted it, otherwise the sanctioning body's (`CFF` national events, `FENB` NB Provincials, `FIE` World Cups, `FEQ` Quebec events). For a USA Fencing NAC, omit the `host-logo` line; instead add `image: "images/news/{year}/{month}-nac-{year}-logo.png"` (the event's NAC logo, if the user supplied one), `image_alt`, and `card_logo: USAF` to both files' front matter. If no logo fits, omit the `host-logo` line. The first host logo also shows on the news card; if the only logo is an event logo in `image`, add `card_logo: "{same path}"` to both files' front matter instead. From the repo root, run `scripts/create-news-stub.sh {publication-date} {slug} {first-category}`. The script takes one ID; the full list goes into the front matter below. It creates the year folder's `_index` files if needed and writes empty stubs at `fenb-1/content/news/{year}/{mon}-{dd}-{slug}.{en,fr}.md` (`{year}`, `{mon}`, `{dd}` come from the **publication date**), printing the paths. If it exits with an error (e.g. the article already exists), report it and stop.
3. Read the EN stub, then overwrite it with:
   ```yaml
   ---
   title: "{English title}"
   date: {YYYY-MM-DD}
   category: {category}
   results_table: true
   summary: "{One-sentence English summary for the homepage card}"
   ---

   {{< host-logo id="{logo-id}" >}}

   {EN article body}
   ```
   For **away tournaments** (NB athletes competed out of province), also add `results_hide_placements: true` below `results_table: true`. This hides the Place column in the rendered table since placement context differs across events.
   For **hosted tournaments**, `results_table: true` is sufficient — placements are shown.

4. Read the FR stub, then overwrite it with:
   ```yaml
   ---
   title: "{French title}"
   date: {YYYY-MM-DD}
   category: {category}
   results_table: true
   summary: "{One-sentence French summary for the homepage card}"
   ---

   {{< host-logo id="{logo-id}" >}}

   {FR article body}
   ```
   Apply the same `results_hide_placements: true` rule as the EN file.

Report the two file paths created and tell the user to review them before committing.

---

## Step 8 — Point the event's results link at this article

Search `fenb-1/data/events.yaml` and `fenb-1/data/events_archive/*.yaml` for an event entry matching this tournament (by title and start date). If found and its `results_url_en` currently points elsewhere (e.g. a fencingtimelive.com URL), offer via `AskUserQuestion` to redirect it to the new internal article instead — an internal article is preferred over an external results host once one exists.

If the user agrees, set:
```yaml
results_url_en: "/news/{year}/{mon}-{dd}-{slug}/"
results_url_fr: "/fr/news/{year}/{mon}-{dd}-{slug}/"
```
using the same slug/date values from Step 7. Note the leading `/` here is intentional (site-root-relative href, not piped through a Hugo URL function) — matching the existing convention for internal results links.

If no matching event entry is found, skip this step silently — not every results article corresponds to a tracked calendar event (e.g. away tournaments not on the NB calendar).

---

Then ask the user via `AskUserQuestion` whether they'd also like a sample Facebook post for this article. If yes, invoke `/fenb-content-social-summary` against the two files just created.
