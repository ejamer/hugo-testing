# Fencing-Escrime NB — Website

Source for the Fencing-Escrime NB website, a bilingual static site built with Hugo that replaces the old [fencingnb.ca](https://fencingnb.ca).

**[► View live site](https://www.fenb.ca/)**

### Claude Code skills

Content and data workflows are available as Claude Code skills (invoked with `/fenb-*` in the CLI):

| Skill | What it does |
|---|---|
| `/fenb-content-add-news` | Create a bilingual news article with correct filenames and front matter |
| `/fenb-content-add-page` | Create a new bilingual content page pair |
| `/fenb-content-add-results` | Generate a bilingual EN/FR news article from a saved results JSON file |
| `/fenb-content-social-summary` | Write a short bilingual Facebook post for an existing news article |
| `/fenb-data-get-results` | Read tournament results from FencingTimeLive pages you saved by hand and report podiums or NB fencer placements |
| `/fenb-docs-update` | Check whether the current changes need updates to CLAUDE.md, README.md or `docs/` |

Git and release skills (`/fenb-git-commit`, `/fenb-git-release`) are in `.claude/commands/` too; the branch strategy they follow is in `docs/DEVELOPMENT.md`.

---

## Adding content

<details>
<summary><strong>Site-wide announcement banner</strong></summary>

A sticky red banner can be shown across all pages to alert visitors (e.g. "draft site", maintenance notices). It sticks with the nav so it never scrolls out of view.

All settings live in `fenb-1/hugo.toml` under `[params.announcement]`:

```toml
[params.announcement]
  enabled    = true          # false = banner hidden, no layout impact
  bg_color   = "#cc0000"    # background colour (any CSS colour value)
  text_color = "#ffffff"    # text colour
  text_en    = "DRAFT — EXPLORING WEBSITE UPDATE OPTIONS"
  text_fr    = "BROUILLON — EXPLORATION DES OPTIONS DE MISE À JOUR DU SITE"
```

**To hide the banner:** set `enabled = false`.  
**To change the message:** edit `text_en` and `text_fr`.  
**To change colours:** edit `bg_color` and `text_color`.

The banner is rendered by `layouts/partials/site-announcement.html` and hidden from print output automatically.

</details>

<details>
<summary><strong>New news post</strong></summary>

> **Skill available:** run `/fenb-content-add-news` in Claude Code — it prompts for date, slug, titles, category, and summaries, then creates both language files with correct front matter and filenames.
>
> **Without Claude:** `scripts/create-news-stub.sh 2026-06-01 provincial-team-announced announcement` creates the correctly named EN/FR pair (and the year folder's `_index` files for a new year); then fill in `title`, `summary` and the body.

**File naming:** `{mon}-{dd}-{title}.{lang}.md` inside the year subfolder — see [docs/STYLE_GUIDE.md](docs/STYLE_GUIDE.md) for the full naming convention. For recurring annual events (same tournament each season), include the year in the slug to prevent cross-season collisions: e.g. `east-coast-games-2026-registration`.

Example: `content/news/2026/jun-01-provincial-team-announced.en.md` + `.fr.md`

**Scheduling a post:** give it a future `date:` and release it as normal — Hugo leaves future-dated pages out of the build, and the scheduled rebuild (6:53 am ADT / 5:53 am AST, with a backup run around noon) publishes it on that date. To preview it locally before then, temporarily set `date:` to today (the dev server also hides future posts).

**Front matter:**

```yaml
---
title: "Post title"
date: 2026-06-01
category: [national, results]   # canonical ID(s) — same IDs used by events. A single value or a list; the first sets the badge and colours, all appear under their filter buttons
summary: "One-sentence summary shown on the homepage card."
update: "**Update:** The deadline has been extended to August 15, 2026."  # optional — alert banner above the article body, Markdown (no raw HTML)
image: "images/event-logos/ecg.png"           # optional — centred logo above body (no leading slash)
image_alt: "East Coast Games 2026"             # optional — alt text for image
image_dark: "images/event-logos/ecg-dark.png"  # optional — dark-mode variant of image (see STYLE_GUIDE before making one)
image_wide: true                               # optional — raises logo max-width 220px → 480px, for wide/banner-shaped images
card_logo: CFF       # optional — logo on the news card: a club/organization id, an image path (no leading slash), or false for none. Default: the first host-logo in the body
card_logo_dark: "images/..."  # optional — dark-mode variant when card_logo is a path
results_table: true  # optional — add to load the interactive sortable table on articles with result tables
photos:              # optional — photo gallery rendered below the article body
  - src: "images/news/2026/action-shot.jpg"   #   no leading slash
    alt: "Athletes competing"
    caption: "Caption shown below photo"       #   caption is optional per item
cta_label: "Registration"                      # optional — call-to-action banner below the article body
cta_heading: "Register by August 5"            #   cta_heading is the trigger; omit the whole block to skip it
cta_text: "Email us to reserve your spot."     #   optional supporting sentence
cta_button_label: "Email to Register"
cta_button_url: "mailto:someone@example.com"   #   or any URL
cta_note: "Spots are limited."                 #   optional small note under the button
related_news:         # optional — "Related News" sidebar, shown above "Recent News"
  - "news/2026/jun-01-another-article"        #   content path, no leading slash, no file extension
---

Full post body here (Markdown).
```

**Social share image (`og:image`):** every page shares the site default `images/og-default.png` (set in `hugo.toml` → `params.images`). Neither `image` nor `photos` is used automatically — Facebook crops to a 1.91:1 strip and needs at least 600×315 in JPEG/PNG/WebP, which tall flyers, small logos, headshots and `.avif` files fail. To hand-pick one, add `images: ["images/news/2026/share.jpg"]` to the front matter (no leading slash; ideally 1200×630 JPEG or PNG).

**Host logo beside a section:** in multi-event articles, add `{{< host-logo id="DAM" >}}` on its own line under an event's `##` heading to float the host's logo beside that section's text. In a single-event article it can replace the top `image` — put it on its own line after the greeting so the logo sits beside the intro. Results articles have no greeting, so put it as the first line of the body. Use the host club's id if a club hosted the event, otherwise the sanctioning body's: `CFF` for Canada Cups and May Nationals, `FENB` for the NB Provincial Championship, `FIE` for World Cups, `FEQ` for Quebec events. NACs are the exception: the event's NAC logo goes in `image` and the card gets `card_logo: USAF` (no host-logo in the body). `id` is a club id from `data/clubs.yaml` or an organization id from `data/organizations.yaml` (e.g. `CFF`, `FIE`, `FEQ`); `src="images/..." alt="..."` works for one-offs. The article's first host logo also appears on its news card; set `card_logo` in front matter to use a different one (e.g. an event logo that's only in `image`) or `card_logo: false` for none. See [docs/STYLE_GUIDE.md](docs/STYLE_GUIDE.md).

**Category values:** news articles share the same category IDs as events, plus the news-only `results`. An article can list several (`category: [competition, national]`). List the most important one first, since it sets the article's style. See [docs/STYLE_GUIDE.md](docs/STYLE_GUIDE.md#news-category-colours) for IDs, badge labels, colours, and which category to pick.

**`results_table: true`** — add this field to any article that contains markdown tables of placements; it loads `results-table.js` which makes the tables sortable. It is independent of category.

**`results_hide_placements: true`** — optional companion to `results_table`. When set, the last column (placement) is hidden by default with a "Show placements / Hide placements" toggle button. Use this for **away-tournament** articles where placement context varies across events. Omit it for **hosted-tournament** articles where placements should always be visible.

**`update`** — optional alert banner rendered above the article body (`fenb-callout fenb-callout--alert`, see [docs/STYLE_GUIDE.md](docs/STYLE_GUIDE.md)). Use for a short, urgent notice on an already-published article (e.g. an extended deadline). Write it in Markdown (rendered via `markdownify`): bold the lead-in with `**Update:**` (French: `**Mise à jour :**`) as shown above, and links work as usual. Raw HTML such as `<strong>` is stripped, not rendered, the same safety rule as article bodies.

**`cta_heading`** (+ `cta_label`, `cta_text`, `cta_button_label`, `cta_button_url`, `cta_note`) — optional call-to-action banner (`fenb-cta-banner`, see [docs/STYLE_GUIDE.md](docs/STYLE_GUIDE.md)) rendered below the article body. Use for a registration deadline or other action you want to visually separate from the body copy. `cta_heading` presence is what triggers the block — omit it (and the other `cta_*` fields) to skip the banner entirely. All values are literal strings, not i18n keys, so write them in the article's own language.

**`related_news`** — optional list of content paths to other news articles (e.g. `news/2026/jun-01-another-article`, matching the source file path without the `.{lang}.md` extension). Resolved via Hugo's `GetPage` — a typo or missing page is silently skipped (no build warning, no link rendered), so double-check paths by hand. Set it separately per language file — an EN article should list EN paths, an FR article FR paths — since `GetPage` only resolves pages in the current language. When present, renders a crimson "Related News" sidebar block above the standard "Recent News" block.

The article page header band shows "News & Results" (the section title) rather than the article title — controlled by `page_header_uses_section: true` in the news `_index.md` cascade. The article title appears in the scrolling body below the band.

**New year folder:** the first article of a new calendar year needs a year subfolder with `_index.md` and `_index.fr.md`, copied from the previous year folder. `scripts/create-news-stub.sh` (and both news skills, which call it) does this automatically.

**Internal links in article body:** use Hugo's `relref` shortcode rather than hardcoded paths. `relref` resolves to the correct URL at build time (including language prefix) and produces a build error if the target page doesn't exist.

```markdown
Visit our [club directory]({{< relref "clubs/" >}}) for more information.
```

Do **not** write `[clubs](/clubs/)` or `[clubs](/fr/clubs/)` — root-relative paths skip the base URL and will silently break if the site is ever served from a subdirectory. `relref` is language-aware: in a French article it automatically resolves to the French version of the target page.

Note: `relref` only works for Hugo content pages (`content/`). For links to static files (PDFs in `static/documents/`), use a plain Markdown link with a site-root-relative path: `[Annual Report](/documents/about/agm-minutes/2024.pdf)` — this is correct for production at `fenb.ca/` where there is no subpath.

</details>

<details>
<summary><strong>New event</strong></summary>

Add an entry to `data/events.yaml`.

**Fields:**

| Field | Required | Notes |
|---|---|---|
| `title` | ✅ | |
| `title_fr` | — | Optional French override for the title. Falls back to `title` if blank. Only needed for generic/translatable titles (e.g. "Training Camp", "Annual General Meeting") — proper nouns and tournament names are usually left as-is |
| `start_date` | ✅ | ISO `YYYY-MM-DD` — used for sort/filter and to compute the displayed date |
| `end_date` | — | ISO `YYYY-MM-DD`. Omit or leave blank for single-day events. If set, the displayed date shows as a range (`Sep 20–21` or `Nov 29 – Dec 1`) and the calendar draws bars across the full range. |
| `category` | ✅ | See categories below — must be a canonical ID from `data/event_categories.yaml` |
| `city` | ✅ | `"City, Province"` (or `""` if not known yet), shown on event cards (home page, Events page, calendar view). Same pattern as club cards. |
| `address` | — | Only a mappable place: `"Venue Name, Street Address, City, Province"` when the Learn More page or flyer gives an address (no postal code), or `"Venue Name, City, Province"` when it names only a venue. **Omit it when only the city is known — never repeat `city` here.** Cards link `city` to it in Google Maps, and the schedule list shows it in full (or `city` when it's missing). No `address` = no map link. Never use a club or business name alone, without an address: Maps finds similar businesses (fence builders). |
| `description_en` | — | Optional English description. Shown on the schedule page; not shown on homepage cards |
| `description_fr` | — | Optional French description. Falls back to `description_en` if blank |
| `details_url_en` | — | English URL for the **Learn More →** badge. Used for both languages when `details_url_fr` is blank. Can point to a scheduled (future-dated) news article, e.g. `/news/2026/oct-30-slug/` + `/fr/news/2026/oct-30-slug/` — the badge stays hidden until the article is published (`layouts/partials/event-details-url.html`) |
| `details_url_fr` | — | Optional French URL override for the **Learn More →** badge |
| `registration_url_en` | — | English URL for the **Register Now →** badge. Used for both languages when `registration_url_fr` is blank. Hidden from the event day on (shown only while start_date > today). |
| `registration_url_fr` | — | Optional French URL override for the **Register Now →** badge. Falls back to `registration_url_en` if blank. |
| `results_url_en` | — | English URL for the **View Results →** badge. Offered by `/fenb-data-get-results` after it reads a tournament's saved pages (FTL links are language-agnostic, so `_fr` is left blank). `/fenb-content-add-results` will also offer to redirect an existing FTL link here to the internal article it just created, once one exists. |
| `results_url_fr` | — | Optional French URL override for the **View Results →** badge (set when the results link is an internal bilingual news article). Falls back to `results_url_en` if blank. |
| `hide_card` | — | `true` = the event shows on the calendar grid (as a non-clickable bar) and the schedule page only. It gets no event card (homepage upcoming events, cards below the calendar) and is left out of the `.ics` subscription feed. Use for events the public can't attend, e.g. FENB Board Meetings. Omit otherwise. |

**Example:**

```yaml
- title: "Event Name"
  title_fr: ""                     # optional French override; falls back to title if blank
  start_date: "2026-06-01"         # ISO YYYY-MM-DD
  end_date: "2026-06-02"           # optional; omit for single-day events
  category: competition            # see categories below
  city: "City, NB"                 # shown on event cards
  address: "Venue Name, 123 Street Name, City, NB" # optional: only a mappable venue/address; omit if only the city is known
  description_en: ""               # optional; shown on schedule page, not homepage
  description_fr: ""               # optional; falls back to description_en if blank
  details_url_en: ""               # optional Learn More link (used for both languages if _fr is blank)
  details_url_fr: ""               # optional French override for the Learn More link
  registration_url_en: ""          # optional; hidden from the event day on
  registration_url_fr: ""          # optional French override; falls back to _en if blank
  results_url_en: ""               # optional; populated by /fenb-data-get-results
  results_url_fr: ""               # optional French override; falls back to _en if blank
  hide_card: true                  # optional; calendar grid + schedule only (e.g. board meetings) — omit otherwise
```

**Category:** must be a canonical ID from `data/event_categories.yaml`. For each category's colour and how to add a new one, see [docs/STYLE_GUIDE.md](docs/STYLE_GUIDE.md#event-category-colours).

The homepage always shows 4 event cards: the next 4 upcoming events (date ≥ today). This pulls from `partials/all-events.html` — current season + every archived season merged — so an event archived mid-season (e.g. a rollover run before the outgoing season's last event has happened) doesn't disappear from the homepage or the `/events/` calendar just because it moved to `events_archive/`. When there's a genuine gap in scheduled events (off-season), add a placeholder entry (category `announcement`) so the section stays populated instead of showing "more coming soon" placeholders.

#### Event flyers and registration links

Host flyers go in `static/documents/events/{season}/` (e.g. `2026-27/`) and are linked from `details_url_en` as `/documents/events/2026-27/<file>.pdf` (spaces as `%20`). Third-party flyers often arrive as a printed email or forward — before committing one, check it for:

- **Wrong years/dates** — copy-pasted from last year's flyer (e.g. "Tri-Sword 2025", "until 11 Nov 25"). Fix them in the PDF and cross-check against the event dates.
- **Email-forward leftovers** — Mailchimp/newsletter footers ("View email in browser", "unsubscribe" — those links are tied to the forwarder's subscription), the Mailchimp logo, and the PDF's internal title (e.g. "Gmail - FW: …", which shows in the browser tab).
- **Keep the original** in `~/Downloads` — edit the copy in `static/`. See `docs/GOTCHAS.md` → "Editing a third-party PDF in place".

**Registration URLs from newsletters** often carry a per-subscriber tracking parameter (Mailchimp `list-manage.com/...?e=<id>`), which attributes every click from the site to whoever forwarded the email. Prefer the host's own registration page or a clean link without `e=`; if only the tracked link exists, use it, but ask the host for a clean one.

#### Calendar export and views

Nothing to maintain — all generated from `data/events.yaml` + `data/events_archive/` at build time:

- **Season feed** — `/events/index.ics` and `/fr/events/index.ics` (template `layouts/events/list.calendar.ics`, enabled by `outputs:` in `content/events/_index{,.fr}.md`). Every event from `partials/all-events.html`, so archived seasons stay in subscribers' calendars. **Subscribe** opens a dialog offering Apple Calendar / Outlook (`webcal://`), Google Calendar, and the plain feed URL (saves as `fenb_schedule.ics`).
- **Add to Calendar** — the calendar icon on each upcoming event card and list-view row opens a dialog with two options: Apple Calendar / Outlook (a one-event `.ics` at a readable path, e.g. `calendar/en/fenb_2026-10-17_epees-de-l-est.ics` — iPhone/Mac Safari add it straight to Calendar) and Google Calendar (pre-filled add-event page). Hidden once the event has ended. Built by the `partials/ics/` partials; the dialog is `partials/calendar-dialog.html`.
- **Calendar | List views** — `/events/` and `/events/schedule/` share the "Events & Calendar" header and a view bar (`partials/events-viewbar.html`) so the toggle doesn't move when switching.
- **Deep links** — calendar month: `/events/#2026-10`; list-view season: `/events/schedule/#2025-2026` (an unknown or missing season falls back to the current one).

#### Season rollover

At the end of each season (typically late August), run:

```
scripts/season-rollover.sh 2025-2026 "2026–2027"
```

There's no skill for this — it's a fully mechanical set of steps (verify a label match, copy a file, template a fresh one, edit two front-matter fields), so it's just a script; ask Claude to run it and relay the output if you'd rather not run it yourself. The script:

1. Verifies `data/events.yaml`'s `season:` field matches the outgoing season you specified — stops if it doesn't.
2. Moves `data/events.yaml` to `data/events_archive/YYYY-YYYY.yaml` (regular hyphen filename) — refuses to overwrite an existing archive file.
3. Creates a fresh `data/events.yaml` with `season: "YYYY–YYYY"` (en-dash label) and an empty `events:` list.
4. Updates the `description:` subtitle in `content/events/_index.md` and `content/events/_index.fr.md`.

Archiving events that are still current/upcoming (a rollover doesn't necessarily land after the outgoing season's very last event) is safe — the homepage and `/events/` calendar merge current + archived seasons at render time, so nothing disappears (`partials/all-events.html`). Archives are split by season (Sept–Aug), not calendar year — a Jan 1 split would land mid-season — and kept in a separate folder so `hugo.Data.events.events` stays a plain list.

The season schedule page at `/events/schedule/` automatically adds a dropdown entry for the archived season on the next build — no layout or template changes needed there.

**Not handled by the script** (needs human/AI judgment):
- Add the first events of the new season to `data/events.yaml`
- Add an off-season placeholder announcement event if there's a gap before the first real event
- Update `membership_url` / `club_form_url` in `data/join.yaml` once 2MEV/a new form is published for the new season

</details>

<details>
<summary><strong>Board of Directors</strong></summary>

Edit `data/board_members.yaml`. Top-level keys:

- `contact` — board inquiry email used on the `/contact/` page
- `affiliations` — provincial/national affiliations shown in the Mission & Leadership page sidebar (`/about/organization/`):
  ```yaml
  affiliations:
    - name_en: "Canadian Fencing Federation"
      name_fr: "Fédération canadienne d'escrime"
      url: "https://fencing.ca/"
  ```
- `members` — the **current** board roster, shown on `/about/organization/`. Each entry:
  ```yaml
  - name: "Full Name"
    role_en: "President"       # displayed in English
    role_fr: "Présidente"      # displayed in French
    start_date: "2025-09"      # optional — "YYYY-MM" (month + year only), historical record only, doesn't affect display
  ```
  Members are displayed in the order they appear in the file. Add `card_color: teal` or `card_color: crimson` to any member whose avatar and role label should use a non-default colour (omit for standard directors, which use navy). To mark a position as **vacant**, set `name: ""` — the card will display "Vacant" (bilingual) with a `~` avatar.

  **Keep this list at exactly the board's bylaws-defined seat count at all times.** A departure should never change how many entries are here — see "When someone leaves" below.

- `previous_members` — past board members, not displayed anywhere yet (a future "Board History" page — see `plans/TODO.md`). Each entry adds `end_date` to the `members` schema:
  ```yaml
  - name: "Full Name"
    role_en: "Director"
    role_fr: "Administrateur"
    start_date: "2024-09"
    end_date: "2026-06"        # "YYYY-MM" — presence here is what marks them as no longer active
  ```

  **When someone leaves the board:**
  1. Copy their entry from `members` into `previous_members`, adding an `end_date`.
  2. In `members`, either set that entry's `name` back to `""` (seat now vacant) or overwrite it with their successor's info. Never delete the entry — the list length must stay constant.

</details>

<details>
<summary><strong>Policies &amp; Reports documents</strong></summary>

#### Add or update an individual policy

1. Create `content/about/policies/{slug}.en.md` and `{slug}.fr.md`:

   ```yaml
   ---
   title: "Policy Name"
   translationKey: "{slug}"
   ---

   Policy body in Markdown…
   ```

2. Add (or update) the entry in `data/policies.yaml` under `documents`:

   ```yaml
   - name_en: "Policy Name"
     name_fr: "Nom de la politique"
     url_en: about/policies/{slug}/
     url_fr: fr/about/policies/{slug}/
   ```

#### Add a new AGM minutes year

1. Drop the PDF in `static/documents/about/agm-minutes/YYYY.pdf` where `YYYY` is the **season start year** (e.g. `2025.pdf` = the 2025–2026 season).
2. Add an entry at the top of `annual_reports` in `data/policies.yaml`:

   ```yaml
   - year: 2025
     url: documents/about/agm-minutes/2025.pdf
   ```

The season label ("2025–2026 Season AGM Minutes") is computed automatically from `year` in the layout.

</details>

<details>
<summary><strong>Hall of Fame inductees</strong></summary>

Inductees are bilingual Markdown pairs in `content/about/hall-of-fame/`. File naming follows the standard bilingual convention: `{slug}.en.md` + `{slug}.fr.md`.

**Front matter:**

```yaml
---
title: "Full Name"
year_inducted: 2025
category:              # YAML array — one or more canonical IDs from data/hof_categories.yaml
  - "Athlete"
  - "Coach"
posthumous: false      # true if the award was given posthumously
award_recipient: ""    # name of person who accepted on the inductee's behalf (if posthumous)
links:                 # optional related links; use links: [] for none
  - label: "Link label"
    url: "https://…"
---

Biographical text in Markdown.
```

The body is the inductee's biography. Leave the body empty (no content after the `---`) to show a "Full biography coming soon." placeholder on the profile page.

**Category IDs** are defined in `data/hof_categories.yaml`. Currently: `athlete`, `coach`, `builder`. To add a new category:
1. Add the ID to `data/hof_categories.yaml`
2. Add `hof_cat_{id}` keys to both `i18n/en.yaml` and `i18n/fr.yaml`
3. Add `.fenb-hof-badge--{id}` CSS rules (light mode + dark mode) to `fenb-hof.css`

The landing page table at `/about/hall-of-fame/` is generated automatically from all `.en.md` / `.fr.md` file pairs in the directory — no layout changes needed when adding a new inductee.

**Inductee photos:** store in `static/images/hall-of-fame/{slug}.jpg` and set `photo: images/hall-of-fame/{slug}.jpg` in the front matter. If `photo` is omitted, a coloured circle with the inductee's initials is shown instead (colour driven by the first category).

</details>

<details>
<summary><strong>New club</strong></summary>

Add an entry to `data/clubs.yaml` and drop the logo in `static/images/clubs/`:

```yaml
- id: XYZ
  name: "Club Name"
  logo: images/clubs/club-logo-XYZ.png
  email: "club@example.com"
  website: "https://example.com"   # omit if none
  address: "123 Street Name, City, NB"    # Google Maps search for the city link; omit if unknown (no link)
  city: "City, NB"                 # shown on the card
```

**Non-club organization logos** (e.g. Fencing Canada) that articles reuse go in `data/organizations.yaml`, with the logo in `static/images/organizations/`:

```yaml
- id: CFF
  name_en: "Fencing Canada"
  name_fr: "Escrime Canada"        # falls back to name_en if blank
  logo: images/organizations/fencing-canada.png
  logo_dark: ""                    # optional dark-mode variant
  website: "https://fencing.ca/"
  card_size: small                 # optional — 34px instead of 40px on news cards, for dense or wide logos (also works in clubs.yaml)
```

Sourcing a third-party logo: prefer the organization's own transparent PNG or SVG (registration platforms like 2mev often host a better version than the org's site header), name the file after the brand on the logo (`fencing-canada.png`, not `cff.png`), crop it to the artwork (no empty margin — cards size logos by the whole canvas, so padding shrinks the visible logo; for an SVG, tighten the `viewBox` in a copy), and resize rasters to at most 800px on the long side. Show the candidate to the site owner before wiring it in.

</details>

<details>
<summary><strong>Officials program resources (referee, armourer)</strong></summary>

The resource cards on `/programs/referee-development/` and `/programs/armourer-development/` come from `data/referee_resources.yaml` and `data/armourer_resources.yaml`. Each group is one card, and its title comes from i18n (`programs_referee_resources_{id}_title` or `programs_armourer_resources_{id}_title`).

```yaml
referee_resources:
  - id: study
    items:
      - title_en: "Document title (2022)"
        title_fr: ""                    # falls back to title_en
        desc_en: "One-line description."
        desc_fr: ""
        note_en: ""                     # optional — caveat on its own line under the description
        note_fr: ""
        file_en: "documents/programs/referee-development/document-2022.pdf"   # hosted copy, no leading slash
        file_fr: ""
        source_url_en: "https://example.org/document.pdf"   # where the hosted copy came from
        source_name: ""                 # optional — owner's name for the link label, when the file's domain doesn't identify them
        english_only: true              # adds "(en anglais)" on the French page
```

For a web page rather than a file, use `url_en`/`url_fr` instead of `file_*` and `source_url_*`.

**Files:** host an unmodified copy in `static/documents/programs/<program>/`. Put the date in the filename and title when the document states one. Web pages stay as links.

</details>

<details>
<summary><strong>Hero carousel images</strong></summary>

Drop replacement images into `static/images/hero/` and update `data/hero_slides.yaml`:

```yaml
slides:
  - src_en: images/hero/hero1.jpg
    src_fr: ""                                    # optional — French-language variant of the image
    alt_en: "What the image shows"               # required — alt text for accessibility
    alt_fr: "Ce que montre l'image"              # leave empty to fall back to alt_en
    link_en: "news/2026/jun-16-some-article/"   # optional — makes slide clickable
    link_fr: ""                                  # leave empty to fall back to link_en
    publish_from: ""                              # optional — hide until this date
    expires: ""                                   # optional — hide after this date
  - src_en: images/hero/hero2.jpg
    src_fr: ""
    alt_en: "A fencer lunging at an opponent"
    alt_fr: "Un escrimeur en fente contre son adversaire"
    link_en: ""
    link_fr: ""
    publish_from: ""
    expires: ""
```

**`link_en` / `link_fr`** — optional. When provided, the slide becomes clickable and shows a "Read more →" / "Lire la suite →" badge in the bottom-right corner. Rules:
- Internal paths: no leading slash, e.g. `news/2026/jun-16-article/`
- External URLs: full URL, e.g. `https://example.com/page` — opens in a new tab automatically
- `link_fr` falls back to `link_en` if empty or omitted

**`src_en` / `src_fr`** — `src_fr` is optional; use it when a slide's image contains text that needs a French version (e.g. a bilingual notice graphic). `src_fr` falls back to `src_en` if empty or omitted.

**`publish_from` / `expires`** — optional, `"YYYY-MM-DD"`. Checked against the *visitor's own browser clock*, not the last build — so a time-boxed slide (a registration deadline, a hiring notice) goes live and retires itself on schedule without a redeploy.
- `publish_from`: slide is hidden until this date; omit/empty = live immediately.
- `expires`: slide is hidden starting the day *after* this date (it stays visible through the date itself); omit/empty = never expires.
- If every slide is currently outside its window, the carousel shows a default FENB logo slate instead of going empty.
- A slide that has already expired by the last site build is dropped from the page entirely (never shipped in the HTML); a slide with a future `publish_from` can be added ahead of time and will just wait for its date.
- A slide whose link is a site page (e.g. `news/2026/nov-03-slug/`) is also dropped until that page is in the build. A future-dated article only goes live at the first build after its date (the scheduled rebuild runs at 6:53 am ADT / 5:53 am AST), so this keeps the slide from linking to a 404 in between — no need to line `publish_from` up with the build. Slides with no link, an external link, or a file (PDF) link aren't checked.

Images should be 2.5:1 aspect ratio (e.g. 1250×500 px). The carousel auto-advances every 5 seconds; click the prev/next arrows or the dot indicators to navigate manually; use the pause/play button (top-right corner) to stop or resume auto-advance.

**Creating a new slide:** start from a template in `design-sources/hero/` rather than designing from scratch:
- `fenb-hero-template.svg` — FENB event slide (CTA, title, subtitle, date / location / audience row, photo on the right). Inkscape.
- `damocles-hero-template.svg` — the same layout in Damocles club colours and logo. Inkscape.
- `announcement-hero-template.html` — text-only bilingual announcement (e.g. a hiring notice); screenshot at 2000×800 (instructions in the file's header comment).

Copy the template to `resources/hero-sources/` (local, not committed) and edit the copy — `design-sources/` holds only the blank templates. Export EN/FR images to `static/images/hero/`.

</details>

<details>
<summary><strong>New section page</strong></summary>

> **Skill available:** run `/fenb-content-add-page` in Claude Code — it prompts for section, slug, titles, and an optional subtitle, then creates both language files with correct front matter.

1. Create `layouts/{section}/list.html` defining the `main` block
2. Create `content/{section}/_index.md` and `content/{section}/_index.fr.md` (set `description:` for a subtitle in the page header band)
3. Add i18n keys for any new UI strings to both `en.yaml` and `fr.yaml`

To show the section title on single pages, suppress the header band, or give sub-pages different HTML structures, see [docs/STYLE_GUIDE.md](docs/STYLE_GUIDE.md) → "Page header band" and "Per-page layouts within a section".

</details>

<details>
<summary><strong>Join section seasonal updates</strong></summary>

Two URLs in `data/join.yaml` need updating at the start of each season:

- `membership_url` — the 2MEV registration portal URL (includes the season slug, e.g. `fencing-nb-2025-2026`); update when 2MEV creates the new season's registration page
- `club_form_url` — the Google Form URL for club registration; leave blank to fall back to an email CTA (the clubs layout handles the empty case automatically)

</details>

---

## Related docs

| File | Covers |
|------|--------|
| [CLAUDE.md](CLAUDE.md) | Lean instructions for Claude Code (rules + pointers); skills live in `.claude/commands/` |
| [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) | Branch strategy, local build commands, GitHub Pages deployment |
| [docs/STYLE_GUIDE.md](docs/STYLE_GUIDE.md) | Brand, CSS, i18n, bilingual rules, naming conventions, category colours |
| [docs/PROJECT_LAYOUT.md](docs/PROJECT_LAYOUT.md) | Folder tree, plus tables of data files, layouts, partials, JS and scripts |
| [docs/GOTCHAS.md](docs/GOTCHAS.md) | Past build/template traps and their fixes — read before touching the areas it covers |
| [plans/TODO.md](plans/TODO.md) | Outstanding items |
