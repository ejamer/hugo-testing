# Style Guide

## Brand

### Colours
- **Primary:** `#006156` (deep teal) — CSS var `--teal` — nav, headings, buttons, section accents
- **Accent:** `#79242f` (crimson) — CSS var `--crimson` — CTA buttons, hero badge, event category badges
- **Crimson as text:** use `--crimson-text` for crimson text and links. It equals `--crimson` in light mode and is `#cd6676` in dark mode (4.6:1 on the dark card background, meeting WCAG AA). Never use `--crimson-light` as dark-mode text (2.2:1); it is kept for gradient backgrounds.

### Logos
- `static/images/fenb-logo` — folder contains the FENB-Logo-Standards.html guidelines, and subfolders with different official logo files
- `FENB-Logo-Landscape-FullColour` — full landscape logo for light backgrounds; used in desktop nav (`fenb-nav-logo--color`)
- `FENB-Logo-Landscape-White` — full landscape logo for dark/teal backgrounds; used in desktop dark-mode nav (`fenb-nav-logo--white`)
- `FENB-Logo-Small-FullColor` — compact mark for light backgrounds; in the nav markup (`fenb-nav-logo--small-color`) but hidden by CSS at every width — phones show the landscape logo
- `FENB-Logo-Small-White` — compact mark for dark backgrounds; in the nav markup (`fenb-nav-logo--small-white`) but hidden there too; used by the homepage hero's fallback slide
 

### Fonts
Avenir, Nunito Sans, system-ui

---

## CSS

Styles are split across files in `fenb-1/assets/ananke/css/`, one per concern (this table is the canonical list). Ananke's `resources.Concat` pipeline merges and minifies them into a single output at build time — no extra HTTP requests.

| File | Scope |
|---|---|
| `fenb-base.css` | `:root` variables, reset, shared section/container utilities, buttons, Ananke override |
| `fenb-nav.css` | Nav, search overlay, language switcher, page header band |
| `fenb-hero.css` | Homepage hero, slider, scroll arrow, animations |
| `fenb-events.css` | Event cards, tags, calendar page |
| `fenb-news.css` | News cards, article layout, article sidebar, results tables, 404 page |
| `fenb-clubs.css` | Programs quick-links, clubs grid/map/CTA |
| `fenb-about.css` | About page, policies page |
| `fenb-hof.css` | Hall of Fame landing table and inductee profile pages |
| `fenb-schedule.css` | Season schedule page |
| `fenb-join.css` | Join & Register section (landing page, membership, club registration, volunteer) |
| `fenb-programs.css` | Programs & Development section, including the coach pathway modal |
| `fenb-responsive.css` | All `@media` breakpoints and print query — loaded last |

The load order is declared in `hugo.toml` under `params.ananke.custom_css`. Files must live in `fenb-1/assets/ananke/css/` — **not** `fenb-1/static/css/` — so Ananke's pipeline picks them up for concatenation, minification, and (in production) fingerprinting. A file placed in `static/` would be served separately, uncached, and unminified.

- No inline styles for anything reusable — add a class to the appropriate file instead
- Use CSS custom properties defined at `:root` rather than raw hex values: `--teal`, `--crimson`, `--shadow-sm`, `--radius`, category colours (`--cat-announcement`, `--cat-training`, `--cat-clinic`, `--cat-national`, `--cat-meeting` and their `--cat-*-pale` variants; plus the news-only `--cat-news-competition` / `-light` / `-pale` used for competition news posts), brand colour channels for `rgba()` (`--teal-rgb`, `--crimson-rgb`)

### Container width modifiers

`.fenb-container` defaults to `max-width: 1200px`. Use these modifier classes when a section needs a narrower width — add them directly to the `<div class="fenb-container …">` element rather than writing a new descendant selector override.

| Class | Max-width | Used by (e.g.) |
|---|---|---|
| `.fenb-container--narrow` | 1100px | Events calendar + list views (must match — see `partials/events-viewbar.html`), About, Join and policy pages |
| `.fenb-container--tight` | 900px | Contact page |

### Hero breakout

Elements wider than `.fenb-hero-content` (max-width ~760px) use a negative-margin breakout to span the full viewport while surrounding text stays at normal width:

```css
width: Xvw;
margin: 0 calc((100% - Xvw) / 2);
```

### Two-column sidebar layout

Several pages use a main-content + right-sidebar layout. **The sidebar always goes on the right** — HTML order should be main content first, then `<aside>`, and the CSS grid column order should be `1fr <sidebar-width>`.

#### Functional sidebars (controls/filters)

Used on Events calendar and Season schedule. These contain active UI controls and use a teal-bordered style.

| Page | Wrapper | Main column | Sidebar | Sidebar width |
|---|---|---|---|---|
| Events calendar | `.fenb-cal-layout` | `.fenb-cal-main` | `.fenb-cal-legend` | 185px |
| Season schedule | `.fenb-schedule-layout` | `.fenb-schedule-main` | `.fenb-schedule-sidebar` | 200px |

```css
border: 1px solid var(--teal);
border-radius: var(--radius);
padding: 1rem 1.25rem;
background: var(--off-white);
```

**Responsive:** the schedule sidebar hides (`display: none`) at ≤720px when the layout collapses to a single column. The calendar legend reflows to 100% width at ≤720px and hides entirely at ≤540px; at that same breakpoint the calendar grid switches from text bars to coloured dot indicators (one dot per event, each a tappable button, except `hide_card` events). The grid always starts on a Sunday and ends on a Saturday. Days from the previous or next month that fill out the first and last weeks are drawn dimmed (`.fenb-cal-cell--outside`) but still show their events. Clicking one switches the calendar to that month and scrolls to the event's card. An event that overlaps the displayed month (e.g. Oct 31–Nov 1) just scrolls, since its card is already listed. `hide_card: true` events (e.g. board meetings) have no card to scroll to, so their bars and dots are plain, non-clickable labels (`.fenb-cal-bar--no-card`); a day whose only events are hidden doesn't react to clicks or hover. Informational sidebars also hide at their page's single-column breakpoint. Neither type stacks below the main content on narrow screens.

#### Informational sidebars (links/metadata)

Used on About, Policies & Reports, individual policy pages, Canada Winter Games, and news articles. These display supplementary links or metadata.

Reference style — `fenb-about-sidebar-card` (defined in `fenb-about.css`):
```css
background: var(--off-white);
border: 1px solid var(--light-gray);
border-radius: var(--radius-sm);
padding: 1.5rem;
```
Heading (`h3`): `font-size: 0.75rem; font-weight: 700; text-transform: uppercase; letter-spacing: 0.08em; color: var(--teal); margin: 0 0 0.75rem`.

Use `.fenb-about-sidebar-card` directly when possible. When the sidebar needs its own layout wrapper (sticky positioning, specific column width), define page-specific layout CSS but style the card to match this reference. Dark mode: heading and links use `var(--teal-light)`.

**Crimson variant** — `fenb-sidebar-block--crimson` (defined in `fenb-news.css`, used for the news article "Related News" block). Background swapped to `var(--crimson-pale)` (instead of the default `var(--off-white)`, which has a faint teal cast), heading and link-hover colours swapped to `var(--crimson)` (`var(--crimson-light)` in dark mode). Stack it above a standard teal sidebar block inside the same `<aside>` — it carries its own `margin-bottom` for the gap.

**Responsive:** sidebar hides (`display: none`) at the page's single-column breakpoint — it does not stack below the main content.

---

## Nav dropdown menus

A top-level nav item can show a hover dropdown listing its sub-pages. The template (`layouts/partials/nav.html`) already handles any item whose Hugo menu entry has children — no template changes are needed to add a new dropdown.

**To add a dropdown to a top-level nav item:**

1. Add `identifier = "slug"` to the parent entry in `hugo.toml` (both EN and FR blocks).
2. Add child entries with `parent = "slug"` pointing to the sub-page URLs. Use `weight` to control order.

```toml
[[languages.en.menus.main]]
  name   = "Programs"
  url    = "programs/"
  weight = 3
  identifier = "programs"

[[languages.en.menus.main]]
  name   = "Athlete Development (LTAD)"
  url    = "programs/athlete-development/"
  weight = 1
  parent = "programs"
```

The template renders the chevron, dropdown panel, and hover/focus behaviour automatically via the `fenb-nav-has-dropdown` / `fenb-nav-dropdown` CSS classes in `fenb-nav.css`.

**CSS rules to keep in mind:**
- `.fenb-nav-links > ul` and `.fenb-nav-links > ul > li:last-child` use direct-child selectors deliberately — this prevents the crimson Join pill and the flex layout from bleeding into nested dropdown `<ul>` elements. Any new nav list rules must also use `> ul` rather than the bare descendant selector `ul`.
- `--nav-height` (in `fenb-base.css` `:root`) is the single source of truth for the nav bar height — used by `.fenb-nav-inner` and the mobile menu's `top` offset. Never hardcode the pixel value.
- The dropdown `min-width` is currently `260px` — increase it if you add items with long translated labels.
- The nav collapses to the hamburger menu at **≤ 1000px** (below that, the desktop menu plus the action icons no longer fit beside the logo). Page layouts switch separately, at ≤ 860px — both in `fenb-responsive.css`. In the hamburger menu, dropdown items show as indented sub-items.
- **Action icons** (`.fenb-nav-actions`), in order: search, Facebook, theme, language. The Facebook link comes from `hugo.toml` → `params.ananke.social.facebook.profilelink` and shares the search button's look (`.fenb-nav-social`). At ≤ 480px there's no room in the bar, so it's hidden there and shown instead at the bottom of the open menu (`.fenb-nav-social-menu`). That block sits after the menu's `<ul>`, not inside it, because the last `<li>` is styled as the Join pill.

---

## Shared UI components

Before adding any new visual element, check whether one of these existing shared components already fits. Creating one-off versions fragments the visual language. If the component almost fits, add a CSS modifier class rather than a new component.

### `fenb-cta-banner` — call-to-action banner

A teal background banner with text on the left and a button on the right. Defined in `fenb-base.css`.

**Required structure — all four parts must be present:**
```html
<div class="fenb-cta-banner">
  <div class="fenb-cta-banner-body">
    <p class="fenb-section-label">{{ i18n "section_label_key" }}</p>
    <h3 class="fenb-cta-banner-heading">{{ i18n "heading_key" }}</h3>
    <p>{{ i18n "body_text_key" }}</p>
  </div>
  <div class="fenb-cta-banner-action">
    <a href="…" class="fenb-btn fenb-btn-white">{{ i18n "button_label_key" }}</a>
    <!-- optional: <p class="fenb-cta-banner-note">…</p> -->
  </div>
</div>
```

The `fenb-cta-banner-heading` class sets `font-size: 1.25rem` — do not use `fenb-section-title` inside a banner (it's too large at `clamp(1.6rem, 3.5vw, 2.1rem)`). The button is always `fenb-btn fenb-btn-white` on the teal background. Omitting the label, heading, or action wrapper produces visual inconsistency.

**In a news article:** don't write this markup by hand in the article body — Goldmark's `unsafe = false` setting strips raw HTML from Markdown content, so it would silently disappear. Instead set the `cta_*` front matter fields (`cta_heading` is the trigger); `layouts/news/single.html` renders the banner below the article body. See [README.md](../README.md) news front matter docs for the field list.

### `fenb-callout` — note block

A left-border block for supplementary notes, caveats, or explanatory asides. Defined in `fenb-base.css`.

```html
<div class="fenb-callout">Supplementary note text.</div>
```

Modifier `--quote` for pull-quotes and mission statements:
```html
<blockquote class="fenb-callout fenb-callout--quote">…</blockquote>
```

Modifier `--alert` for an urgent notice on an already-published news article (e.g. an extended deadline) — crimson border/text, bold. Set via the `update` front matter field on a news article rather than writing the markup directly. The field is Markdown (`**Update:** …`), so the `<strong>` below comes from `markdownify`; raw HTML in the field is stripped. See [README.md](../README.md) news front matter docs.
```html
<div class="fenb-callout fenb-callout--alert"><strong>Update:</strong> …</div>
```

**Use for:** rules, caveats, important asides — content the reader needs but that sits outside the main flow.

**Do not use for:** navigation sentences (inline text + link is correct), promotional links, or anything that is just a styled box for visual interest.

### `fenb-landing-card` — nav/path card grid

A grid of clickable cards linking to sub-pages. Defined in `fenb-base.css`. Used on the About, Join, and Programs landing pages.

```html
<div class="fenb-landing-cards">
  <a href="…" class="fenb-landing-card">
    <div class="fenb-landing-card-icon">…</div>  <!-- or --pill variant for logo badges -->
    <h2>Card title</h2>
    <p>Card description</p>
    <span class="fenb-landing-card-cta">Label →</span>
  </a>
</div>
```

### Button variants (`fenb-btn-*`)

All buttons share `fenb-btn` as the base class. Always pair with a variant modifier.

| Modifier | Appearance | Use on |
|---|---|---|
| `fenb-btn-teal` | Teal bg, white text | Light/white backgrounds |
| `fenb-btn-crimson` | Crimson bg, white text | High-emphasis CTAs |
| `fenb-btn-white` | White bg, teal text | Teal/coloured backgrounds (e.g. inside `fenb-cta-banner`) |
| `fenb-btn-outline` | Transparent bg, white border | Hero section or dark backgrounds |
| `fenb-btn-teal-outline` | Transparent bg, teal text/border | Light/white backgrounds, de-emphasized CTA (e.g. a link that's still useful but no longer the primary action) |

### `back-link.html` partial — back-navigation link

Use this partial for all back-navigation links. Never add a new page-specific back-link style.

```html
{{ partial "back-link.html" (dict "url" "section/" "key" "i18n_back_key") }}
```

Place it at the top of the page, above all content, outside any grid or two-column layout wrapper.

### `program-*.html` partials — officials program pages

Shared by `/programs/referee-development/` and `/programs/armourer-development/`. Reuse them for any further officials page (e.g. secretariat) rather than copying the markup.

| Partial | Params | Renders |
|---|---|---|
| `program-contact-cta.html` | `title`, `body` (i18n keys) | `fenb-cta-banner` linking to the contact page; used at the top and bottom of the page |
| `program-pay-section.html` | `intro` (i18n key) | Pay scale section; links to the source document only, never copied rates |
| `program-quote.html` | `quote` (i18n key); optional `source` (i18n key) and `url` | `fenb-callout--quote` pull quote, with an attribution when `source` is set |
| `program-resource-cards.html` | `groups` (data list), `prefix` (i18n prefix) | Resource cards from `data/*_resources.yaml`; see README.md for the fields |

### Third-party files and source links

When a page offers a third-party document, host an unmodified local copy and link its title to that copy. Put the date in the filename and title when the document states one. Link back to the original with the `external-link.svg` icon as the only link content, and give the link an `aria-label` and `title` naming the source. `program-resource-cards.html` does all of this from the data file.

### Link colour

The site has no global link colour. A link in a new section falls back to browser blue, which is nearly unreadable in dark mode, unless that section sets a colour. Set `color: var(--teal)`, plus `color: var(--teal-light)` under `[data-theme="dark"]`.

### `fenb-article-event-logo` — event logo in a news article

A centred logo/image above the article body — 220px max-width, rounded corners, dark-mode drop shadow. Rendered automatically from the `image` / `image_alt` / `image_dark` / `image_wide` front matter (field reference in [README.md](../README.md) → New news post). This is the required style for new articles; the legacy `figure` shortcode in the body still works but is discouraged and can't do the dark-mode swap.

**Before making an `image_dark` variant:** composite the logo onto the dark-mode background (`#141f1d`) and look at it first. Line-art logos with **opaque white fills** (e.g. the Halifax Enguardians wings/shield) already read well on dark and need no variant. Don't recolour every pixel white — on a filled logo that produces a solid white blob — and a plain colour inversion turns the fills black, which reads worse. A recolour-to-white variant only suits logos that are purely dark strokes on a transparent background.

**`image_wide: true`** adds the `fenb-article-event-logo--wide` modifier (max-width 480px) — for banner-shaped images wider than ~3:1, which the 220px cap would crush.

CSS targets `.fenb-article-event-logo img`; the light/dark swap uses `.fenb-article-event-logo-img--light` / `--dark` toggled by `[data-theme="dark"]`.

### `host-logo` shortcode — host logo beside a section's opening text

For articles covering more than one event (e.g. a multi-tournament registration roundup), put the host's logo beside each event section instead of using the single top `image`. Place the shortcode on its own line directly under the section heading. A single-event article can use it too, in place of the top `image`: put it on its own line after the greeting (e.g. `{{</* host-logo id="PEIFA" */>}}` in the PEI Foil Invitational article) so the logo floats beside the intro:

```markdown
## Hoplite Invitational — November 7–8 (Fredericton, NB)

{{</* host-logo id="DAM" */>}}

The Damocles Fencing Club is hosting…
```

- **`id`** — looks up `data/clubs.yaml` (club `id`, e.g. `DAM`), then `data/organizations.yaml` (non-club bodies, e.g. `CFF` for Fencing Canada). The logo path and alt text come from the data file, and organizations get a bilingual `name_en`/`name_fr`, so the same line works in both language files. Add recurring non-club logos (national/regional federations, Games organizers) to `organizations.yaml` rather than hard-coding paths in articles.
- **`src` + `alt`** — one-off image instead of an `id` (no leading slash). **`alt`** also overrides the looked-up name. **`src_dark`** (or `logo_dark` in `organizations.yaml`) — optional dark-mode variant.

Rendered as `figure.fenb-host-logo` (in `fenb-news.css`): floated right at 130px on desktop, centred above the text at 110px under 540px. `h2`, `h3` and `table` inside `.fenb-article-body` have `clear: both`, so the logo never sits beside the next heading or a schedule table. The template errors at build time if an `id` doesn't match a club or organization. The lookup lives in `partials/org-logo.html`, shared with the news card logo below. Keep attribute values in double quotes — the card reads the first host-logo's `id`/`src`/`src_dark`/`alt` from the raw Markdown.

### `fenb-news-card-logo` — logo on a news card

`news-card.html` stacks the category badge over the date (`.fenb-news-card-meta-text`) and, when the article has a logo, puts it on the right of that block (`.fenb-news-card-logo`: 40px tall, max 96px wide). The meta row has `min-height: 40px`, so cards with and without a logo line up. The logo comes from:

1. `card_logo` front matter — a club/organization id (looked up like `host-logo`; errors at build time if not found), an image path with optional `card_logo_dark`, or `false` for no logo;
2. otherwise the article's first `host-logo` shortcode;
3. otherwise none. The top `image` is never used automatically — it's often a photo or poster — so set `card_logo` when an article's only logo is an event logo in `image`.

Sizing uses the image's whole canvas, so empty margin in the file shrinks the visible logo: `FENB` points at cropped copies (`images/organizations/fenb-small{,-dark}.svg`, tighter `viewBox`) because the originals in `images/fenb-logo/` sit in a square canvas that's half empty. Tall, narrow logos (e.g. Fencing Canada) will still look small at 40px. Dense or wide logos look heavier than the rest at full height: set `card_size: small` on the club/organization entry to add `fenb-news-card-logo--small` (34px; used by `FENB` and `FEQ`, sized to match the Damocles logo's visual weight). It affects cards only, not the article `host-logo`. Dark-mode swap uses `.fenb-news-card-logo-img--light/--dark`, driven by the org's `logo_dark` or `card_logo_dark`. A logo with dark lettering and no `logo_dark` (e.g. Fencing Canada) nearly disappears on dark cards — see the `image_dark` guidance above before making a variant.

### `fenb-article-photo-gallery` — optional photo grid at the bottom of a news article

Set `photos:` in front matter to render a responsive image grid below the article body. `caption` is optional per item. The grid is hidden when the list is absent — no empty space.

```yaml
photos:
  - src: "images/news/2026/action-shot.jpg"
    alt: "Athletes competing"
    caption: "Optional caption shown below"
```

Grid uses CSS Grid `auto-fill / minmax(200px, 1fr)` — collapses to 2 columns at ≤540px. Images are lightbox-enabled automatically. CSS classes: `.fenb-article-photo-gallery`, `.fenb-article-photo-gallery-grid`, `.fenb-article-photo-gallery-item`.

### Article image lightbox — zoom-in viewer for news article images

All `<img>` elements inside any element marked `data-lightbox-zone` get an automatic zoom-in lightbox on click. Behaviour: click the image → full-screen dark overlay at up to 90vw/90vh. Close via `×`, click outside, or Escape.

`lightbox.js` is loaded globally by `baseof.html` — it is active on every page. To opt a container in, add `data-lightbox-zone` to it. To exclude a specific image, add `class="fenb-no-lightbox"`. The `fenb-article-event-logo` div, `fenb-article-body` div, and `fenb-article-photo-gallery` div all carry `data-lightbox-zone` — so the front-matter `image`/`image_dark` logo is zoomable too.

CSS lives in `fenb-news.css` (`.fenb-lightbox`, `.fenb-lightbox--open`, `.fenb-lightbox-img`, `.fenb-lightbox-close`).

### Pathway diagram modal — `/programs/coach-training/` only

A centred modal dialog showing a full-size CFF pathway diagram with a title and close button, opened by a trigger button on the page. Defined in `fenb-programs.css` and `static/js/coach-pathways.js`, currently used only on `/programs/coach-training/`. **This is not the general image lightbox** — for zooming article images use the article image lightbox above.

**Reusing it on another page** (referee, armourer, or any other pathway): don't copy the modal markup below. First move it into a shared partial (e.g. `partials/pathway-modal.html`, following the `calendar-dialog.html` pattern: one include plus its script tag per page), rename the script to a non-coach name, and then rewrite this section to document the partial instead of the raw HTML.

**Trigger button** — anywhere on the page:
```html
<button type="button" class="fenb-btn fenb-btn-teal"
  data-pathway-modal-open
  data-image="{{ $image | relURL }}"
  data-title="{{ $title }}"
  data-alt="{{ i18n "..._diagram_alt" (dict "Title" $title) }}">
  {{ i18n "..._learn_more" }}
</button>
```

**Modal markup** — once per page, after the closing `</section>`:
```html
<div class="fenb-pathway-modal" id="fenb-pathway-modal" hidden>
  <div class="fenb-pathway-modal-backdrop" data-pathway-modal-close></div>
  <div class="fenb-pathway-modal-dialog" role="dialog" aria-modal="true" aria-labelledby="fenb-pathway-modal-title">
    <button type="button" class="fenb-pathway-modal-close" data-pathway-modal-close aria-label="{{ i18n "..._modal_close" }}">
      {{ partial "icon.html" (dict "name" "close.svg" "w" 16 "h" 16) }}
    </button>
    <h2 id="fenb-pathway-modal-title" class="fenb-pathway-modal-title"></h2>
    <img class="fenb-pathway-modal-image" src="" alt="">
  </div>
</div>
<script src="{{ "js/coach-pathways.js" | absURL }}" defer></script>
```

The script reads `data-image` / `data-title` / `data-alt` from the clicked trigger into the modal, and closes on close-button click, backdrop click, or `Escape` — restoring focus to the trigger element on close.

---

### `events-viewbar.html` partial — Calendar | List view bar

Shared by `/events/` (`list.html`) and `/events/schedule/` (`schedule.html`): a segmented `[Calendar | List]` toggle on the left (`.fenb-view-toggle` / `.fenb-view-toggle-btn`, plain links between the two pages, current view marked `aria-current="page"`), and `.fenb-events-viewbar-actions` on the right — Print (list view only) and Subscribe, which opens the shared calendar dialog (see below).

```go-html-template
{{ partial "events-viewbar.html" (dict "page" . "view" "calendar") }}   {{/* or "list" */}}
```

Render it as the **first child of the same `.fenb-container--narrow`** on both pages — that, plus the schedule page's `page_header_uses_section: true`, is what keeps the toggle at an identical position when switching views. Don't give either page a different container width or its own header.

### `map-link.html` partial — place name that opens Google Maps (`.fenb-map-link`)

Turns a place name into a Google Maps search link that opens in a new tab: the city on event and club cards, and the address on the printable schedule. Maps search links need no API key.

```go-html-template
{{ partial "map-link.html" (dict "text" (.address | default .city) "query" (.address | default "")) }}  {{/* schedule list: full address */}}
{{ partial "map-link.html" (dict "text" .city "query" (.address | default "")) }}  {{/* event cards: show city */}}
{{ partial "map-link.html" (dict "text" .city "query" (.address | default "")) }}  {{/* club cards: same as event cards */}}
```

Events and clubs both use the same two fields: `city` ("City, Province") is shown on cards, and the optional `address` (a mappable venue or address, never just the city) is what the link searches, so no `address` means no link. An event with a blank `city` gets no pin line on its card at all. The printable schedule shows the full `address` (or `city` when there isn't one), with the description on its own line below it. Pass `query` to search something other than what's shown. If `query` is passed but empty, there's no link, so a card without an `address` shows its city as plain text. Search only a location (an address, or a venue with an address), never a club name alone. Club names give false hits for similar businesses (fence builders), and some clubs aren't on Google Maps at all. `partials/map-url.html` builds the URL and holds the one rule: an empty place, or one containing TBA, TBD or "à définir", gets no link and stays plain text. The link isn't labelled "directions" because many locations are only a city. It keeps the surrounding text colour with a dotted underline (solid and teal on hover). The calendar view builds the same markup in `static/js/events-calendar.js` from `map_url`/`map_label`, which `layouts/events/list.html` adds to each event, so keep the two in step.

### Icon button with tooltip — `.fenb-event-ics-btn`

Icon-only `<button>` (currently: Add to Calendar, rendered by `partials/ics/add-button.html`) — pinned to a card's bottom-right corner on event cards, and in-flow at the right end of the links row on the printable schedule (`fenb-schedule.css` resets the absolute positioning). The visible label is a CSS tooltip from `data-tooltip` via `::after`, shown on `:hover` and `:focus-visible`; the same text goes in `aria-label` for screen readers.

```go-html-template
{{ partial "ics/add-button.html" . }}   {{/* context = the event */}}
```

The tooltip opens **upward and right-aligned** so it stays inside the card (`.fenb-event-card` has `overflow: hidden`), and the card body reserves a bottom strip (`padding-bottom: 2.9rem`) so the icon never covers wrapped text on phones. Reuse the pattern for other icon-only card actions rather than adding a new tooltip style.

The footer's Website privacy icon (`.fenb-footer-icon`, `partials/site-footer.html`) uses the same tooltip — its selectors are listed alongside `.fenb-event-ics-btn` in the `::after` rules in `fenb-events.css`. Add new tooltip icons there the same way.

### `calendar-dialog.html` partial — shared modal (`.fenb-cal-dialog`)

One native `<dialog>` per page (`showModal()` gives the backdrop, Escape-to-close and focus containment), filled in by `static/js/calendar-dialog.js` from the `data-cal-*` attributes of the trigger that opened it. Two modes via `data-cal-dialog`: `"event"` (heading, event title + date · location summary, Apple/Outlook `.ics` + Google buttons) and `"subscribe"` (heading, intro line, Apple/Outlook `webcal://`, Google, and the plain feed URL). Closes on Escape, backdrop click, ✕, or choosing an option; focus returns to the trigger.

Include it once on any page with triggers (currently the homepage, `/events/` and `/events/schedule/`):

```go-html-template
{{ partial "calendar-dialog.html" . }}
<script src="{{ "js/calendar-dialog.js" | absURL }}" defer></script>
```

Triggers are delegated, so cards built later by `events-calendar.js` work without re-binding. `.fenb-cal-dialog [hidden] { display: none !important; }` is required — the action links are `.fenb-btn` (`display: inline-flex`), which would otherwise beat the `hidden` attribute (docs/GOTCHAS.md). For a different modal use, extend this one with a new mode rather than adding another dialog.

## Dark mode

The toggle sets `data-theme="dark"` on `<html>`; a `[data-theme="dark"]` block in `fenb-base.css` overrides the semantic background, text, shadow, and pale-tint variables. Brand colours (`--teal`, `--crimson`, `--navy`) are unchanged, but two behave differently enough to note:

- **`--teal-light`** resolves to `#4dbfad` in dark mode (~7.7:1 on dark bg). **Use it instead of `var(--teal)` for any teal text or border in a `[data-theme="dark"]` rule** — `var(--teal)` (#006156) is ~2.5:1 and fails contrast.
- **`--teal-pale`** resolves to `#1e3632` — a dark hover background, not a visible tint.
- **`--navy-light`** resolves to `#6aabdf` in dark mode. **Use it instead of `var(--navy)` for any navy text or border in a `[data-theme="dark"]` rule** — `var(--navy)` (#1e3a5f) is near-black on the dark background and fails contrast.

**Badge/pill swap:** light mode uses pale-tint bg + brand-colour text. In dark mode the pale tints are near-black, so invert to full brand-colour bg + `#fff` text (`var(--teal)` bg + white = ~7.5:1 ✓). **Exception — count/indicator badges** (e.g. `fenb-hof-filter-badge`) where `var(--teal)` itself is the light-mode background: `var(--teal)` (#006156) is too dark on a dark surface for white text to pass contrast. Use hardcoded hex values instead of CSS variables in the dark-mode rule — `--teal-pale` and similar variables are themselves remapped in dark mode and cannot be relied on to stay light. Confirmed values: `background: #e6f2f0; color: #004840`.

**Hardcoded values to watch:** semi-transparent darks (`rgba(0,0,0,0.05)` borders) become invisible on dark surfaces — use `var(--light-gray)` instead. Tachyons utility classes like `bg-near-white` hardcode a hex value that ignores CSS variables; override them explicitly in `[data-theme="dark"]`. Conversely, use `#fff` (not `var(--white)`) for text on coloured backgrounds — `--white` remaps to `#141f1d` in dark mode, so `color: var(--white)` on a teal button silently produces dark text.

**Rule location:** add `[data-theme="dark"]` overrides at the bottom of the same CSS file as the component, not in a separate file.

---

## URL paths — no leading slash

`absURL`, `relURL` and `relLangURL` treat a leading `/` as host-root-relative and drop the base path. With the development `baseURL` (`/hugo-testing/` subpath):

- `"/events/" | relLangURL` → `/events/` ❌
- `"events/" | relLangURL` → `/hugo-testing/events/` ✓

**Never use a leading `/` with a Hugo URL function** — in templates or in data YAML values piped through one.

**Exceptions — `results_url_en`/`_fr` and `details_url_en`/`_fr` in `events.yaml`:** rendered as a raw `href` (event card, schedule, calendar JSON, `.ics`), never through a URL function, so internal links keep their leading and trailing `/` (e.g. `/news/2026/oct-30-slug/` + `/fr/news/2026/oct-30-slug/`). The templates open only `http(s)` links in a new tab, and `layouts/partials/event-details-url.html` keys off that shape to hide Learn More until a future-dated article is published. Don't "fix" these.

## Event link types

Three link types appear on event cards and schedule rows. Each has a specific CSS class — always use it so colours stay consistent across card, schedule, and print contexts:

| Link | Class | Screen colour | Dark mode |
|---|---|---|---|
| Learn More → | `fenb-event-details-link` | `--teal` | `--teal-light` |
| Register Now → | `fenb-event-register-link` | `--crimson` | `--text-body` |
| View Results → | `fenb-event-results-link` | `--navy` | `--navy-light` |

`Register Now` is suppressed from the event day on (shown only while start_date > today). `View Results` shows regardless of date when `results_url_en` is set.

`View Results` opens in the same tab when it points at an internal news article (root-relative, e.g. `/news/2026/.../`) and in a new tab for external hosts (e.g. fencingtimelive.com) — the templates decide this by checking for a leading `/`, so internal results links must keep it.

Any layout that renders event links (card partial, schedule list, future widgets) must use these classes — **not** a plain `<a>` with a local colour rule — so that print and dark-mode overrides apply automatically.

**Markdown links in article/page bodies** (e.g. a results table heading like `### [Event Name](https://fencingtimelive.com/...)`) follow the same same-tab/new-tab split automatically via a Hugo render hook at `layouts/_default/_markup/render-link.html`. It opens a link in a new tab (`target="_blank" rel="noopener noreferrer"`) whenever the destination is an absolute `http(s)` URL that doesn't match the current environment's `Site.BaseURL`; anything else (relative paths, root-relative internal paths, anchors) stays same-tab. This applies site-wide to all Markdown content — no per-article markup needed.

**Markdown images in page bodies** (e.g. the concussion pathway chart on the Concussion Protocol policy) are rendered by `layouts/_default/_markup/render-image.html`. Put the file under `static/images/<folder>/` and reference it **without a leading slash**: `![Alt text describing the image](images/policies/concussion-pathway-en.png)`. The hook resolves it with `relURL`, so it works on the `/hugo-testing/` preview and in production. It also adds lazy loading and wraps the image in a link to its full-size file, which helps on phones. The alt text is required: write what the image shows or summarises. Styles are `.fenb-md-image` in `fenb-base.css` (centred, never wider than the column, white frame in dark mode). News articles still use `image`/`photos` front matter instead (see README.md).

**Markdown tables** go through `layouts/_default/_markup/render-table.html`, which reproduces Hugo's default table HTML exactly. So news results tables (and `results-table.js`) see no difference. Markdown can't merge cells, so for "step N → note → step N+1" tables a page can opt in with front matter `merge_note_rows: true`. Every body row whose **only** text is in its first cell is then output as one full-width row (`<tr class="fenb-table-note-row"><td colspan="N"><span class="fenb-table-note">…`), styled as a shaded, italic note. Write those rows with the other cells empty: `| If the athlete can tolerate …, progress to step 3. |  |  |  |`. On phones (≤600px) wide policy tables scroll inside their own box, and the note text stays pinned to the visible part (`fenb-responsive.css`). Currently used only by the Concussion Protocol (EN/FR). Don't turn it on for results articles, because a placement row with only a name filled in would be merged by mistake.

**Policy tables** (`.fenb-policy-doc table`, `fenb-about.css`) use the same look as news article tables: full width, light row borders, and a shaded header.

The two concussion pathway charts (`static/images/policies/concussion-pathway-{en,fr}.png`) are cropped from Parachute's *Canadian Harmonized Sport Concussion Protocol Template*, 2024 edition: the EN template's page 13 and the FR template's page 15. The Word files are linked from parachute.ca (`/en/resource/canadian-harmonized-sport-concussion-protocol-template/` and `/fr/resource/canadian-harmonized-sport-concussion-protocol-template-fr/`). Each was converted to PDF, rendered at 2×, and cropped to 900px wide, leaving out the title, which contains an "[organization name]" placeholder. When Parachute updates the protocol, replace both charts from the same source.

**Google Docs and Sheets links:** always link to the `/preview` URL (`https://docs.google.com/document/d/{id}/preview`, or `spreadsheets/d/{id}/preview`). Never link to `/edit` or the bare document URL, because both open the editor view. Google Forms links (`/viewform`) are fine.

---

## i18n — UI text

Never hardcode display text in a layout. Add keys to **both** `i18n/en.yaml` and `i18n/fr.yaml`. Use `{{ i18n "key" }}` in templates. For strings with dynamic values: `{{ i18n "key" (dict "Var" value) }}` with `{{ .Var }}` in the YAML value.

### Language-switcher labels

When rendering an "also available in [language]" link, the label text must be in the **target language** (the one you're switching *to*), not the current page's language. Achieve this by storing the label in the *opposite* language's i18n file:

```yaml
# en.yaml — shown on EN pages, so write it in French
policies_also_in: "Aussi disponible en"

# fr.yaml — shown on FR pages, so write it in English
policies_also_in: "Also available in"
```

The language name itself (`.Language.Label`) comes from the translation page and is already correct — only the surrounding label text needs this treatment.

---

## Per-page layouts within a section

When pages in a section share a section index (`_index.md`) but need **different HTML structures** from each other — not just different content — use the `layout:` front matter field rather than a shared `single.html`:

```yaml
# content/join/membership.en.md
layout: membership
```

Hugo resolves this to `layouts/{section}/{layout}.html` (e.g. `layouts/join/membership.html`). The join section uses this pattern because each sub-page (membership registration, club registration, volunteer) has a structurally distinct layout.

Use a shared `single.html` when pages differ only in data. Use `layout:` when the HTML structure itself differs enough that a shared template would need complex conditionals.

---

## Bilingual content

Every content page needs both an English and French file so the language switcher links directly to the translated page rather than falling back to the home page.

- Section index files: `_index.md` (EN) + `_index.fr.md` (FR)
- Article files: `{name}.en.md` (EN) + `{name}.fr.md` (FR)

For subtitles and the header band, see [Page header band](#page-header-band).

---

## News article naming

Files go inside a year subfolder: `content/news/{year}/{mon}-{dd}-{title}.{lang}.md`

- `{mon}` — 3-letter lowercase month (`jan`–`dec`)
- `{dd}` — zero-padded day
- `{title}` — short kebab-case slug; omit the year (the folder provides it) — **exception:** for recurring annual events, include the year to prevent cross-season collisions (e.g. `east-coast-games-2026-registration`)
- `{lang}` — `en` or `fr`, separated by a **dot** — Hugo uses `.en.md` / `.fr.md` to link translations automatically; a dash (`-en.md`) breaks that link

Example:
```
content/news/2026/apr-05-provincial-results.en.md
content/news/2026/apr-05-provincial-results.fr.md
```

When the first article of a new calendar year arrives, create the year subfolder with `_index.md` + `_index.fr.md` (copy from the previous year folder). `scripts/create-news-stub.sh` does this automatically, and writes the EN/FR pair with correct filenames; both news skills call it.

---

## News category colours

News articles use the same category IDs as events, plus the news-only `results` category. Colours match the event categories with one exception: `competition` news posts (registrations) are plum, while `competition` events stay teal. That keeps registration posts visually distinct from teal `results` posts, the two most common article types. The badge label is looked up via i18n; never put a display string in the front matter.

**Several categories:** `category` can be a single ID or a list, e.g. `category: [national, results]`. The **first** ID is the primary one: it alone sets the badge, card stripe and article dividers. Every listed ID puts the article under that filter button on `/news/`. The partial `news-categories.html` turns either form into a list, so templates must read categories through it rather than `.Params.category` directly.

| `category` | Badge EN | Badge FR | CSS variable | Colour |
|---|---|---|---|---|
| `competition` | Competition | Compétition | `--cat-news-competition` | Plum (news only — competition **events** stay teal) |
| `results` | Results | Résultats | `--teal` | Teal (news only) |
| `national` | National Event | Événement national | `--crimson` | Crimson |
| `provincial` | NB Provincial | Provincial NB | `--crimson` | Crimson |
| `training` | Training Camp | Camp d'entraînement | `--cat-training` | Yellow |
| `clinic` | Clinic | Clinique | `--cat-clinic` | Dark orange |
| `announcement` | Announcement | Annonce | `--cat-announcement` | Blue |
| `meeting` | FENB Meeting | Réunion FENB | `--cat-meeting` | Grey |

**Typical mappings when writing news articles:**
- Results from a national event (Canada Cups, including the National Championships, and May Nationals) → `[national, results]`: crimson, so they stand out from regular results, and still under the Results filter
- Results from the NB Provincial Championship → `[provincial, results]`
- Results from any other competition, NB-hosted or away → `results`
- Results articles open with the host or sanctioning body's logo (`{{</* host-logo id="CFF" */>}}` for national events, `FENB` for the NB Provincial Championship); see the `host-logo` shortcode above
- Registration or announcement for a competition → `competition`; for a national event, `[competition, national]` so it also shows under National Event
- Registration or announcement for a training camp / summer camp → `training`
- Registration or announcement for a skills clinic (armoury, referee, etc.) → `clinic`
- General announcements → `announcement`

**Results table JS:** Add `results_table: true` to the front matter to load `results-table.js`, which adds sortable columns to markdown tables in the article body. This is decoupled from category so it can be used with any category. Add `results_hide_placements: true` to also hide the last column (placement) behind a toggle — omit it when placements should always be visible.

---

## Event category colours

Each category drives four visual elements: the date badge on the event card, the tag pill, the calendar bar on the desktop month grid, and the calendar dot on the mobile month grid (≤540px).

| `category` | CSS variable | Colour |
|---|---|---|
| `competition` | `--teal` | Teal |
| `training` | `--cat-training` | Yellow |
| `clinic` | `--cat-clinic` | Dark orange |
| `national` | `--crimson` | Crimson |
| `provincial` | `--crimson` | Crimson |
| `meeting` | `--cat-meeting` | Grey |
| `announcement` | `--cat-announcement` | Blue |

`category` is the canonical ID and CSS hook — must match exactly (lowercase, no spaces) and must be listed in `data/event_categories.yaml` (which drives the calendar legend and schedule filter buttons). Display labels are looked up from `i18n/en.yaml` and `i18n/fr.yaml` automatically; the raw category key is shown as a fallback. Each non-brand category also has a `--cat-*-pale` variant used for tag backgrounds.

To add a new category: add the ID to `data/event_categories.yaml`, add i18n keys to `en.yaml` and `fr.yaml`, and add CSS colour rules for `.fenb-cal-bar--{id}, .fenb-cal-dot--{id}` (combined selector — both share the same background variable), `.fenb-tag--{id}`, and their dark-mode and pale variants in `fenb-events.css`.

---

## Results tables (news articles)

Results news articles use an enhanced table pattern driven by `static/js/results-table.js`, which `layouts/news/single.html` loads when the front matter sets `results_table: true` (any category).

**Column order:** always `Name | Club | Place` — Place must be the last column so the JS can target it by index.

**Medal emoji:** add 🥇 🥈 🥉 before the fencer name in the Name cell for places 1–3 (e.g. `🥇 YANO Wendy`). Use the plain name for all other places.

**In-progress rows:** use `—` in the Place cell when results are not yet posted.

**JS behaviour (automatic — no extra markup needed):**
- With `results_hide_placements: true`, hides the Place column and inserts a "Show placements" / "Afficher les positions" toggle button above each table.
- Default sort is ascending by Place (best results first) so the table is meaningful without placements visible.
- All visible column headers are clickable to re-sort; `aria-sort` is updated for accessibility.
- Button labels are bilingual, detected from `html[lang]`.

**CSS classes** (applied by JS, not the markdown author):
- `.fenb-results-table` — table-level: `border-collapse`, padding, hover row
- `.fenb-sortable-th` — header: pointer cursor, `↕ / ↑ / ↓` indicator
- `.fenb-results-toggle` — toggle button: right-aligned above the table

---

## Page header band

`site-header.html` renders a coloured `.fenb-page-header` band below the nav for all non-home pages. By default it shows the page's own `.Title`.

**Show the section title on single pages** — useful when every article in a section should show the section name (e.g. "News & Results") rather than its own title. Add this cascade to the section's `_index.md` and `_index.fr.md`:

```yaml
cascade:
  - target:
      kind: page
    page_header_uses_section: true
```

`site-header.html` checks `.Params.page_header_uses_section` and substitutes `.CurrentSection.Title` / `.CurrentSection.Params.description`. The `target: kind: page` scoping leaves the section list page unaffected.

**Add a subtitle** — set `description:` in the section's `_index.md` / `_index.fr.md` front matter. The partial renders it automatically as the subtitle below the title.

**Suppress the band** — only needed when a layout renders its own header with dynamic content. Set `hide_page_header: true` in the section's `_index.md` front matter and add an explicit `<header class="fenb-page-header">` block in the layout. Do not use this just to add a static subtitle — use `description:` instead.

---

## Icon system

All decorative SVG icons live in `fenb-1/static/images/svg/` as individual files, each with a `viewBox` and `aria-hidden="true"`. Most files also carry `width`/`height` attributes, which act as the default size when the callsite passes none. When the callsite passes `w`/`h`, `icon.html` inserts its own `width`/`height` straight after `<svg`. Browsers use the first copy of a duplicated attribute, so the callsite size always wins.

### Rendering icons in templates

Use the `icon.html` partial when you need to control size or inject a CSS class:

```html
{{ partial "icon.html" (dict "name" "map-pin.svg" "w" 13 "h" 13) }}
{{ partial "icon.html" (dict "name" "sun.svg" "w" 21 "h" 21 "class" "fenb-theme-icon fenb-theme-icon--sun") }}
```

For data-file-driven loops where the icon filename comes from YAML, pass the size in the template (the template knows its own layout context):

```html
{{ range hugo.Data.join_paths.join_paths }}
  {{ partial "icon.html" (dict "name" .icon "w" 40 "h" 40) }}
{{ end }}
```

Even with no size or class override, use the partial — `{{ partial "icon.html" (dict "name" .icon) }}` — rather than `readFile … | safeHTML`. The partial is the one place SVG files are read, and it fails the build with a clear error if the file is missing.

**Brand logos:** `facebook.svg` is the Facebook mark copied from the Ananke theme (`themes/ananke/assets/ananke/socials/facebook.svg`; the 24×24 path matches the Simple Icons set, which is public domain). It's a brand mark, so keep it unmodified apart from `fill="currentColor"`.

### Adding a new icon

1. Drop the `.svg` file in `fenb-1/static/images/svg/`.
2. Keep the `viewBox`. `width`/`height` are optional: they only set the default size for callsites that pass no `w`/`h`.
3. Add `aria-hidden="true"` to the `<svg>` tag.
4. Reference it by filename via the `icon.html` partial.

### Data files that reference icons

| Data file | Used by | Icon field |
|---|---|---|
| `data/quick_links.yaml` | `layouts/index.html` | `icon` |
| `data/join_paths.yaml` | `layouts/join/list.html` | `icon` |
| `data/program_cards.yaml` | `layouts/programs/list.html` | `icon` (SVG) or `img` (raster) |

---

## Layout-driven section pages

If a section's `_index.md` body is never rendered (the layout uses i18n strings or `hugo.Data` exclusively and never calls `.Content`), add an HTML comment naming the actual content source:

```markdown
---
title: "..."
---

<!-- Page content is not read from this file. Edit in data/clubs.yaml. -->
```

HTML comments in the body are never output — they exist only for editors who open the file expecting editable content.

---

## Template patterns

### Return-value partials for computed display strings

When display text must be computed from data (e.g. a bilingual date from `start_date` + `end_date`), extract the logic into a return-value partial:

```go
{{- return $computedString -}}
```

Called as: `{{ partial "event-date.html" . }}`

This keeps the logic in one file regardless of how many templates render the same thing. Examples:

- `event-date.html` — an event's date or date range, EN/FR
- `news-date.html` — a news article's date, long or short month (`(dict "date" .Date "month" "long")`)
- `localized.html` — a bilingual data field in the current language, with `_fr` falling back to English (`(dict "item" . "field" "title")`). This is the only place that fallback rule is written; don't inline it.

### Filterable list pages — SSR + JS visibility pattern

For filterable lists (e.g. `/events/schedule/`), prefer SSR + JS visibility toggling over JS-only rendering: Hugo renders every item with `data-*` HTML attributes; JS shows/hides them in response to filter controls. This gives a no-JS fallback and print support for free. `static/js/events-schedule.js` is the established example.

### Build-time date staleness — client-side recompute pattern

Hugo's `now` is frozen at build time, and the site only rebuilds on release and twice a day on a schedule (docs/DEVELOPMENT.md → Live site), so "is this event still upcoming" checks computed from it can drift stale between deploys. `static/js/event-dates.js` exposes `window.FenbEventDates` (`todayMidnight()`, `parseDate()`, `isUpcoming()`, `isWithinWindow(fromStr, toStr)`) so pages recompute against the visitor's real clock instead.

Templates render a safe superset server-side (e.g. every event still upcoming as of the build, not just the first 4) tagged with a `data-event-date` attribute, and JS narrows it down client-side on load: `static/js/upcoming-events.js` trims the homepage grid to the true first 4, and `events-calendar.js`/`events-schedule.js` re-check register-link visibility the same way. Use this pattern for any date-sensitive "is this still current" check rather than trusting Hugo's build-time `now`.

`static/js/hero-slider.js` is the two-sided variant: homepage hero slides carry optional `data-publish-from`/`data-expires` attributes (from `hero_slides.yaml`), and `isWithinWindow()` hides a slide before its `publish_from` date and after its `expires` date. If every slide is currently outside its window, a default FENB-logo fallback slate is shown instead of an empty carousel.

---

## 404 page

Hugo generates one root `404.html` (English). A small inline script detects when the URL starts with `/fr/` and swaps: page text, nav link labels (from Hugo's French menu baked in at build time), nav link hrefs, logo href, and the language-switcher button. If French strings in `i18n/fr.yaml` change, update the hardcoded strings in `layouts/404.html` to match.
