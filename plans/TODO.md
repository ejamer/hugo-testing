# Outstanding TODOs

Items that need follow-up — kept current as pages are built and content is added. Resolved items are **deleted**, not ticked; if a resolved item holds context a pending item still needs, fold that context into the pending item.

---

## Circuit des Jeunes #2 (Longueuil) — day 2 results (2026-12-12)

- [ ] **Add day 2 (foil/sabre, Dec 13) to the partial results article** `content/news/2026/dec-12-2026-12-12-circuit-des-jeunes-longueuil.{en,fr}.md`. Save the day-2 Final Results pages into `~/Downloads/Circuit des Jeunes Longueuil 2026`, re-run `/fenb-data-get-results`, then hand-edit the existing article (add a `## Day 2 — Sunday, December 13` section, drop "— Day 1 Results" from the title, update intro/summary/notable finishes). Don't create a second article. Then point `events.yaml` `results_url_en/_fr` for Circuit des Jeunes #2 at the article, replacing the FTL link that's there for live results.

## Events data — 2026–2027 season review (2026-09-15)

`data/events.yaml` was populated for the full 2026–2027 season from the FENB tentative calendar (`~/Downloads/fenb_events/fenb 2026-2027 Calendar.pdf`), cross-referenced against the OFA and Quebec (FEQ) provisional calendars for out-of-province dates/locations. Needs a full review pass before publishing — in particular:

- [ ] **Tentative status** — several FENB-listed events were marked "(Tentative)" or "(? - TBD)" in the source PDF. Masquerade (now "Mask-erade: Lights Out!", Oct 31) was confirmed 2026-10-27 from unbfencing.com. Confirm which entries are locked in before publishing.
- [ ] **"UNB?" placeholders not added** — the FENB source calendar had three unconfirmed "UNB? - TBD" rows (Dec 5–6, 2026; Mar 13–14, 2027; Mar 20–21, 2027) with no title/category — these were intentionally left out of `events.yaml` rather than guessed. Add once the event name/details are confirmed.
- [ ] **TBA/TBD locations** — Challenge Desjarlais, Coupe du Printemps, Quebec Youth Provincials, and Quebec Senior Provincials all have `city: "TBA, QC"` and no `address` (Quebec's own provisional calendar also had these as "à définir") — set the real `city`, and add an `address` once the venue is confirmed.
- [ ] **`details_url`/`registration_url` blank for most new entries** — the source PDFs didn't include per-event links (only a general OFA calendar page and FEQ contact emails), so these fields are empty for all newly added out-of-province events. Fill in as links become available.

---

## Photo gallery

- [ ] **Build photo gallery** — new `/gallery/` page with tag/date filtering, backed by a separate GitHub repo (submodule) for image storage served via jsDelivr, with tagging metadata in `fenb-1/data/gallery/`. Requires a new `/fenb-content-add-gallery-photos` skill for uploads. See `plans/image-gallery.md` for the full plan, including an open question about that skill's git commit/push scope that needs resolving before it's built.

---

## Non-technical content maintenance

- [ ] **Editor tooling** — build shell scripts, editor guide, staging preview, and optionally Decap CMS to allow a non-technical administrator to maintain events, board members, news, and join URLs without developer involvement. See `plans/non-technical-maintenance.md` for the full plan and implementation order.

---

## Join section — data maintenance

- [ ] **Club registration form URL** — add Google Form URL to `fenb-1/data/join.yaml` → `club_form_url` when available; clubs page currently falls back to email contact

## Join section — review required

All four join pages need a visual review in the dev server before release. Key items:

- [ ] **Club registration page (`/join/clubs/`)** — add a short bilingual "Starting a new club" section — currently missing from the page. Source: the 2014 FENB PDF "Steps to Start a New Fencing Program in Your Community" (the old fencingnb.ca link is dead; a copy from the Wayback Machine is saved locally as `resources/FENB_Steps_to_Start_New_Program_140630.pdf`, reference only, not for publishing). Don't host the PDF as-is: it has the old logo, is English-only, and parts are likely out of date. Reuse the evergreen parts (contact the ED first; flooring with "give", min. 18 m × 8 m for 10 fencers; equipment rental/loans/grants and proper sizing; sanctioning requirements: memberships, waiver + Code of Conduct, Emergency Action Plan). Have FENB confirm before publishing: the 2014 "community instructor course" (12 h practical + 4 h theory, age 16+, groups of 4) vs. the current NCCP pathway — link the coach-training page instead; screening (criminal record check to the ED) vs. the current Safe Sport / HR / Volunteer Management policies — link the Safe Sport policy instead; and "CFF" → Fencing Canada. Also reconcile with the page's existing "minimum six members" and "NCCP-trained or FENB-approved coach" requirements. French needs review by a French speaker; add Google Form URL to `data/join.yaml` when available
- [ ] **Volunteer page (`/join/volunteer/`)** — verify role lists are still current with FENB's actual needs; review apply CTA wording

## About page

- [ ] **Board member roles** — only Celine Fournet (President) and the Executive Director role were confirmed from source data. The remaining 6 members are listed as "Director" — verify actual officer roles (Secretary, Treasurer, etc.) and update `fenb-1/data/board_members.yaml`.
- [ ] **Board member start dates** — `start_date` was added to every entry in `fenb-1/data/board_members.yaml` (2026-08-17) but left blank for most current members (only Sheena Singh-Ranger `2026-08` and Jean-Marc Sinnasse `2026-10` are known), and for Kathryn Howe's `previous_members` entry, since the actual month/year each joined isn't recorded anywhere; fill in when known. Doesn't block anything — `start_date` is historical record only, doesn't affect display.
- [ ] **Board history page** — `fenb-1/data/board_members.yaml` now has a `previous_members` list (added 2026-08-17) for past board members — populated when someone leaves the current `members` roster (see the file's header comment for the exact workflow) but not displayed anywhere yet. Build a "Board History" view when wanted.

## Programs page

### Programs — page-by-page design and content review

The pages below need a full review pass for both style and content quality before release. For each page: assess layout, spacing, typography, content accuracy, and French translation quality. Revise layout HTML, CSS, i18n strings, and/or content structure as needed.

- [ ] **`/programs/` (landing)** 
- [ ] **`/programs/armourer-development/`** — training examples, candidate resources, a quote, a link to the officials pay scale, and contact CTAs at the top and bottom were added around the original content (2026-11-06); review those too.
- [ ] **`/programs/athlete-development/`** 
- [ ] **`/programs/coach-training/`** — content is done (5 CFF pathway cards with "Learn more" modals and PDF downloads, plus the full-guide PDF link); only a layout/styling polish pass remains.
- [ ] **`/programs/referee-development/`** — candidate resources, a quote, a link to the officials pay scale, and contact CTAs at the top and bottom were added around the original content (2026-11-06); review those too.
- [ ] **`/programs/secretariat-development/`** 

## Referee development — follow-up (2026-11-06)

Details and sources are in `plans/REFEREE_PROGRAM_COMPARISON.md`.

- [ ] **Check for an updated CFF Referee Manual** — copies of the 2005 EN/FR manual are hosted in `static/documents/programs/referee-development/`. Check `https://fencing.ca/officials/` at least each season and replace both PDFs if a new edition appears. The CFF Officials Committee terms (approved 2026-02-08) call for a national training and certification program, so a replacement may be coming. Ask the CFF whether the 2005 requirements still apply, and where to find its Study Guide. Also tell them the English edition is wrong on hits scored while covering target (the report has the details). Last checked 2026-11-13: fencing.ca/officials still lists only the 2005 manual and mentions no new program.
- [ ] **FENB program vs. CFF manual** — needs a board decision: written pass mark (75% vs. 80%), provincial practical score and setting, renewal rules, and the out-of-province evaluator. The published program text was deliberately left unchanged. The page has no note explaining these differences, so candidates can see the manual's 80% beside FENB's 75% with no explanation.
- [ ] **Pay scale clarifications** — the FENB Pay Scale has a "Regional" level but the program has "Club"; "CFF rate" has no published figure; "flat" doesn't say per day or per tournament; the meal allowance guidelines are blank. Mileage and armoury rates look low against other provinces.
- [ ] **French review** — `data/referee_resources.yaml` and the new `programs_referee_resources_*`, `programs_resources_*`, `programs_officials_pay_*`, and `programs_referee_contact_*` strings need review by a French speaker, including the translated Referee.com quote.
- [ ] **Check hosted USA Fencing copies** — the 2022 study guide and 2010 handbook are unmodified copies in `static/documents/programs/referee-development/`. Check for newer editions each season. The handbook is CC BY-NC-ND 3.0 US, which allows this copy. The study guide states no licence, so confirm with USA Fencing that hosting it is OK. Last checked 2026-11-13: the 2022v1 study guide is still the newest on fencingarchive.com.
- [ ] **Recheck external study links each season** — `data/referee_resources.yaml`. The Fencing Referee YouTube channel has had no uploads since 2018-05-30; remove it if it disappears or becomes misleading. Last checked 2026-11-13: every link and hosted file resolves.

## Armourer development — follow-up (2026-11-06)

- [ ] **Define FENB's armourer pathway** — unlike the referee page, the armourer page has no FENB certification levels or requirements. The page's task and course examples come from Alberta, Ontario, and the 2025 CFF course, and it says FENB training may differ. Decide what FENB offers. Alberta's page refers to a CFF National Armoury Certification Pathway, but no CFF document for it was found, so ask the CFF.
- [ ] **Check hosted armourer documents** — copies are in `static/documents/programs/armourer-development/` (Ontario 2022, three USA Fencing documents, the c. 2000 US study guide). Check for newer editions each season. None states a licence, so confirm with the owners that hosting them is OK. Last checked 2026-11-13: no newer editions (USA Fencing's controle guide is still Rev. 5, 2025-05-14; the OFA PDF is unchanged since 2022-07-14).
- [ ] **Decide on "How to be an Armorer" (Chris Green)** — this USA Fencing guide is a 16 MB Word file, so it isn't hosted or linked directly. It's reachable through the USA Fencing page on the armourer page (still linked there as of 2026-11-13).
- [ ] **French review** — `data/armourer_resources.yaml` and the `programs_armourer_contact_*`, `programs_armourer_training_*`, `programs_armourer_tasks_*`, `programs_armourer_course_*`, and `programs_armourer_resources_*` strings need review by a French speaker.
- [ ] **Recheck external armourer links each season** — `data/armourer_resources.yaml`. The Ask an Armourer YouTube channel's last upload was 2024-02-23; remove it if it disappears or becomes misleading. Last checked 2026-11-13: every link and hosted file resolves. The Fencing Sports Academy article credits a marketing agency (KME.digital) as author; have an armourer confirm it's accurate.

## FencingTimeLive results — follow-up (2026-11-06)

- [ ] **Test `/fenb-data-get-results` on real saved pages** — `scripts/ftl-read-saved-pages.py` was tested on one international tournament's saved pages (schedule, Final Results with Place/Name/Country, unfinished event's pool page). A second international tournament (Dormagen, 2026-11-08) and an NB-hosted one with a Club/Division column (Hoplite Invitational, 2026-11-08) also worked and went all the way through `/fenb-content-add-results`. Still unseen: a `/events/competitors/` page, and a real run of the revised no-bracket rule (2026-11-13: an event with no DE bracket keeps its podium unless its name says "Pool(s)" or a later event splits its field), which so far has only been checked against the saved Fundy Open and Hoplite JSON.

---

## Hall of Fame

- [ ] **Marc-André LeBlanc bio** — `content/about/hall-of-fame/marc-andre-leblanc.{en,fr}.md` currently have no body content; update both files when his biography is published on the original site.
- [ ] **Marc-André LeBlanc category** — his category is currently set to `"Athlete"` as a placeholder; confirm and correct in both language files.
- [ ] **French bio review** — the French bios for Alfred Knappe, Rick Gosselin, and Kara Grant were machine-translated; have a French speaker review and correct `*.fr.md` files in `content/about/hall-of-fame/`.
- [ ] **Inductee photos** — add individual photos to `static/images/hall-of-fame/` when available; set the `photo` front matter field in the corresponding `.en.md` and `.fr.md` files (the `"Builder"` class renders an initials avatar as a placeholder).

## Release workflow

- [ ] **GitHub Releases** — consider adding a `gh release create --generate-notes` step to `/fenb-git-release` after the tag push. Low effort; auto-generates notes from PR/commit titles. Revisit when the project has stakeholders who want a changelog on GitHub.

## Project skills

- [ ] **`/fenb-git-release` Step 7** — the TODO.md review overlaps `/fenb-docs-update`; consider replacing it with a one-line reminder to run that skill first.
- [ ] **`/fenb-data-get-results` helper** — the skill has the AI map columns, extract podiums, match NB clubs and build the JSON from `ftl-read-saved-pages.py` output. Consider moving podium extraction / club matching into the helper. Trade-off: the helper deliberately doesn't interpret columns so an FTL layout change can't silently corrupt results — any move must keep failing loudly.

Skills still needing an end-to-end test run — remove a row once its skill passes a real run.

| Skill | Status | Notes |
|---|---|---|
| `/fenb-content-add-page` | Never run | |
| `/fenb-git-commit` | Partly tested | Restructured 2026-09-27 to a single confirmation popup (shows drafted message); absorbed the removed `/fenb-git-merge` as "Commit, push & merge into dev" on feature branches. "Commit & push" on `dev` passed a real run (2026-09-27, `9d5e0c8`); still untested: "Commit to new branch…" and "Commit, push & merge into dev" |
| `/fenb-git-release` | Partly tested | Restructured 2026-09-27 (single two-question popup). Full "Merge now" + tag path passed a real run 2026-10-28 (v0.6.4, PR #118). Still untested: Step 3 Hugo update (added 2026-10-28), "Leave open", "No tag", and the stash path |

---

## Logos

- [ ] **Logo files in `static/images/fenb-logo/`** — only 4 SVGs there are used by the site (nav logos and the hero fallback); the rest (`.ai`/`.eps` masters, PDF/PNG/JPG exports, TeamEquipeNB set, brand guide) is published as-is. The owner will decide what to do with them later — leave the folder untouched until then. Note: the brand guide `FENB-Logo-Standards.html` is also indexed by Pagefind, so it shows up in English site search (seen 2026-11-13); deleting or moving it fixes that.
- [ ] **Fencing Canada logo — replace with vector** — `static/images/organizations/fencing-canada.png` is a temporary raster (downloaded from 2mev.com, resized to 626×800). No public SVG exists (checked 2026-11-13: fencing.ca's media library and site header have PNGs only, and the header logo is a smaller 400×85), so ask Fencing Canada for one. Replace with an official vector (SVG) version and update `logo:` for `CFF` in `data/organizations.yaml` — every article using `{{< host-logo id="CFF" >}}` picks it up automatically.
- [ ] **USA Fencing logo — usage approval** — `static/images/organizations/usa-fencing{,-dark}.png` (id `USAF`, added 2026-12-02; shown on the NAC results' news cards via `card_logo: USAF`, not in the articles) come from USA Fencing's official logo package (usafencing.org/logo). That page says logo use requires approval via their request form and the logo must not be altered. Submit the form (link on that page) or decide not to; until then the logo is published unapproved. If approval is refused, delete the two files and the `USAF` entry in `data/organizations.yaml`, and drop `card_logo` from the NAC articles.
- [ ] **Dark-mode variants for news card logos** — since 2026-12-01 news cards show the article's host logo at 40px. Fencing Canada (`CFF`, dark lettering, tall portrait PNG so it renders tiny) and the Damocles club logo (`DAM`, dark "DAMOCLES" wordmark) nearly disappear on dark cards. Add a `logo_dark` for `CFF` in `organizations.yaml` (ideally with the vector above); `clubs.yaml` has no `logo_dark` field yet, so DAM would need one added to the data and `partials/org-logo.html`. Follow STYLE_GUIDE's `image_dark` guidance.

---

## Social share images

- [ ] **Per-category default share images** — every page currently shares the single site default `images/og-default.png` (`hugo.toml` → `params.images`), with `images: [...]` front matter as a manual per-article override. Consider a distinct default per article type (e.g. news vs. results vs. training/events — could key off `category`). Needs design thought first: which categories get their own image, who makes the 1200×630 artwork (EN/FR text or text-free?), and how to wire it without re-overriding Hugo's internal `_funcs/get-page-images` partial (an earlier first-photo override was dropped — see README "Social share image" for why `image`/`photos` aren't used).

---

## Judo NB comparison — recommendations (2026-10-15)

From the site comparison against judonb.org — read `plans/JUDO_NB_COMPARISON.html` first, especially its **Implementation notes** section (owner constraints: no platform change, no paid services, low maintenance; pre-flight checks per item). IDs match the report's roadmap. Not yet approved — confirm with the site owner which items to build. Items marked ⏸ are blocked on a human decision.

### Quick wins
- [ ] **R6 Partner / funder logo strip** — homepage or footer partial. Affiliations already appear on `/about/organization/` (sidebar, from `board_members.yaml` → `affiliations`). Move that list to a new `data/partners.yaml` (partners aren't board data), add a `logo` field, and repoint `layouts/about/organization/list.html` so the strip and the sidebar share one source. Also update README.md (~line 230), which documents `affiliations` under `board_members.yaml`. Any partner change must also update the Organization page.
- [ ] **R7 Auto-counted "by the numbers" on About** — computed from data files, no manual figures
- [ ] **R8 Task-led titles and descriptions** — section `_index` descriptions + homepage title, EN/FR

### Next up
- [ ] **R11 JSON-LD** — `SportsOrganization` on home, `SportsEvent` per upcoming event
- [ ] **R12 "Where do I start?" coaching tool** — small JS form on coach-training mapped to `coach_pathways.yaml`
- [ ] **R13 Officials pathway ladder** — `data/referee_levels.yaml` → stepped visual; reuse for armourer/secretariat
- [ ] ⏸ **R14 Team NB roster** — `data/team_nb.yaml` on the Canada Games page; **blocked:** needs agreed consent rule for minors
- [ ] **R15 Task-first homepage CTAs** — "Find a club" / "See upcoming events" buttons under the hero slider
- [ ] **R16 Richer club cards** — optional `weapons`, `ages`, `beginners` in `clubs.yaml`; hide when empty

### Later / consider
- [ ] **R17 "Learn fencing" hub** — bilingual glossary (`data/glossary.yaml`), weapons, first-class FAQ, rules links
- [ ] ⏸ **R18 Email updates** — promote RSS → Google Form digest → free RSS-to-email; **blocked:** free-tier limits unverified
- [ ] ⏸ **R19 "Support FENB" page** — Sport NB Gold Rush; **blocked:** confirm FENB eligibility with Sport NB
- [ ] **R20 Per-event pages for NB-hosted events** — content adapter (`_content.gotmpl`) over the events data
- [ ] ⏸ **R21 Role-based contacts on board page** — `role_email` in `board_members.yaml`; **blocked:** does FENB control fenb.ca mail forwarding?
- [ ] Board info document for prospective directors: the AGM 2026 email mentions "the board has prepared this document" for people wanting to know more about joining. Get the file and link it from `content/news/2026/nov-15-board-director-positions-2026.{en,fr}.md`.
