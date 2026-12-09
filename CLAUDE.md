# The Social Edit by Munira — portfolio site

Portfolio for Munira Sampalwala, a graphic designer and social media manager. Brand name: **The Social Edit by Munira**, tagline "Your story, our edit." One long scrolling page. Her work is kept like paper file folders on a graph-paper desk: a pile of folder tabs in the hero, then five folders that slide up over each other as you scroll. The pile appears only in the hero (Munira found a second pile at the start of the work repetitive).

## Links

- GitHub repo: https://github.com/hahatim21-ops/Munira-
- Vercel project: https://vercel.com/hahatim21-ops-projects/the-social-edit
- Live site: https://the-social-edit-flame.vercel.app
- Reference build (first approved design): https://claude.ai/artifact/EcyYvfRju1vjqrpxXsbT1p

## Stack

- Static site with no build step: `index.html`, `img/` and `fonts/`. Vercel serves it as is.
- Smooth scroll: Lenis 1.1.13 from jsdelivr. The page must still work if it fails to load, because everything falls back to native scroll. Elements with `data-lenis-prevent` (the mobile tab bar, the lightbox) scroll natively.
- No other libraries. All scroll effects run in one `requestAnimationFrame` loop at the bottom of `index.html`.

Keep it static unless asked otherwise. If you split files, use `css/site.css` and `js/site.js` and keep relative paths.

## Fonts

Only the fonts from her PDF portfolio, self-hosted from `fonts/` as WOFF2 (licensed files supplied by the client; never swap in free look-alikes or download them from font sites):

| Role | Family | Files | Fallback stack |
| --- | --- | --- | --- |
| Display: headings, folder titles, brand names, big numbers | Perandory | `Perandory-Regular.woff2` | Didot, "Bodoni 72", Georgia, serif |
| Body, labels, nav, captions, buttons | Century Gothic (`CenturyGothicWeb` in CSS) | `CenturyGothic.woff2`, `CenturyGothic-Italic.woff2`, `CenturyGothic-Bold.woff2` | "Century Gothic", "Questrial", "Avenir Next", system-ui, sans-serif |
| Script accents: "Beautiful", open folder names, polaroid captions, "my creative journey" | Amoresa | `Amoresa.woff2` | "Snell Roundhand", cursive |

Headings (`h1`–`h3`) are uppercase Perandory with 0.01em letter spacing and line-height around 1.05. Script text inside a heading resets to `text-transform: none`. The CSS variables are `--f-display`, `--f-body` and `--f-script`.

## Design tokens

Colours come from Munira's palette card (Mahogany Jam, Almond Cream, Coconut Milk, Meadow Mist, Olive Grove).

| Token | Value | Use |
| --- | --- | --- |
| `--olive` | `#6F6C43` Olive Grove | About and marquee backgrounds, Previous work folder, headings on light paper |
| `--mahogany` | `#4C0000` Mahogany Jam | Social media folder, contact section |
| `--meadow` | `#ACB090` Meadow Mist | Design folder, marquee dots |
| `--cream` | `#F0EAD8` Almond Cream | Page background (with the graph-paper grid), script accents on dark colours |
| `--milk` / `--paper` | `#F1EEE6` Coconut Milk | Text on olive and mahogany, cards, polaroids, tab labels; Branding folder |
| `--ink` | `#2a2914` | Body text |
| `--soft` | `#5d5a40` | Small labels and secondary text on light backgrounds |
| Print folder | `#E8E0CA` | One shade deeper than Almond Cream so its tab stands out from the page |

Graph paper: olive lines at 6% opacity on 24px squares (`.paper` and `body`). The palette is fixed in light and dark modes because it's her brand. Text on Olive Grove must be Coconut Milk (`--milk`), not Almond Cream: Almond only reaches 4.48:1 there. Folders with light bodies (Design, Branding, Print) use ink text; don't put olive headings on Meadow Mist (2.4:1).

## Page structure (top to bottom)

1. `#top`: hero. Graph paper, the olive logo (`img/logo-olive.png`, recoloured to Olive Grove) with its wipe-in reveal, "Your story, our edit." on one line (`white-space: nowrap`, sized to fit 360px), a hand-drawn arrow that draws itself with the note "open a folder", and the five folder tabs (`#hPile`) peeking up from the bottom. No photos.
2. `#about`: olive section with a curved top (`[data-curve]`, `--cry` set from scroll). One polaroid of `img/munira.jpg`, tumbling in with scroll, captioned "from pencils to pixels", and the faint coffee ring.
3. `#services`: "What I bring to the table", four numbered services (Social media; Content & creative direction; Branding & identity; Graphic design & print), each with a one-line list of what's included and a link to its folder. Hover is text only.
4. `#process`: "The making of a good edit", four paper index cards (conversation, brainstorm, creation, final edit).
5. `#brands`: "Brands I've collaborated with", the logo wall from the `logos` array, each tile linking to the brand's Instagram.
6. `.mq`: two marquee rows of account names that speed up with scroll velocity. Only the first copy of each row is focusable.
7. `#work`: the heading "The work" with "a little less talk, a lot more work". No folder pile here.
8. `.folders`: the five folders, in order. Each `section.folder` has `--k` (its index), `--fc` (body colour) and `--ft` (text colour), set from the `folders` array. The tab (`.f-tab`) and head (`.f-head`: script name, description, bullets, paper-clipped polaroid and arrow) are rendered from that array.
   1. `#f-social` Social media: kept short on purpose. A compact head (no polaroid) and a sideways-scrolling strip of phones (`#feeds`), one per brand, with the brand's logo (or initials), category and Instagram link. Arrow buttons (`#fdP`, `#fdN`) scroll the strip. Clicking a phone opens that brand's screens in the lightbox.
   2. `#f-previous` Previous work: two sub-tabs. **Grid layouts** (sticky side panel with a live counter, two columns with parallax on the second, strip reveal on each card) and **Creatives** (the stories, 9:16, grouped by brand).
   3. `#f-design` Design: groups from `design` + `dGroups` (Novotel, Hosa, event posters, pitch decks, book cover).
   4. `#f-branding` Branding: groups from `branding` + `bGroups` (Nuvia Hospitalities, Finesse Decor, Eterna, logo designs, Amafhh Herbarium).
   5. `#f-print` Print: the Jamjar intro ("Sip. Savor. Scroll." and the Gin Seekers polaroid), then groups from `print` + `pGroups` (menus, invitations, personalised envelopes, planners/diaries/visiting cards, packaging, catalogues and flyers).
   Every group shows its first 6 pieces; a "Show all N" button (`.pg-more`, `aria-expanded`) reveals the rest. Groups with a link show "See the project on Behance ↗".
9. `#contact` (Mahogany Jam): "LET'S CREATE SOMETHING" / "Beautiful", a line saying she's available for retainers and one-off projects, then email (thesocialedit.bymunira@gmail.com), phone and WhatsApp, Behance and Instagram (@designedbymunira), and the white logo.

**Folder tabs while reading (`.rail`):** on desktop the rail is a zero-height sticky strip under the nav. Each folder's tab appears there, at the same x position and `--k * --step` lower, the moment the folder's own tab reaches it, so tabs of passed folders stay as a cascade. At 760px and below it becomes one horizontal, scrollable tab bar under the nav that highlights the current folder (`.cur`, `aria-current`). Folder `scroll-margin-top` lines up with these positions, so in-page links land exactly.

**Lightbox (`#lb`, a native `<dialog>`):** every grid card, creative, design card and print item is a `<button class="vw" data-set="…" data-i="…">` with an accessible label, and its `::after` covers the whole item so a click anywhere opens it. Sets: `feeds`, `grids`, `creatives`, `design`, `branding`, `print`. Previous/next buttons, arrow keys, swipe, Esc, close button and backdrop click all work. Focus returns to the item on close. Page scroll and Lenis are stopped while it's open. The "view" cursor appears only over `[data-view]`, which is only set on items that open.

Global extras: a custom cursor (`.cur`), a film-grain overlay, and a loader with a percentage counter that waits for the hero logo and the web fonts (with a 3 s fallback).

## Content lives in JS arrays

At the top of the script. To add work:

- `brands` (Social media folder, phone strip): `['Name', 'Category', 'instagram_handle', ['screen-1','screen-2'], 'logo-stem']`. Screens are full phone screenshots at about 640×1387; the first is shown on the phone, all of them open in the lightbox. `logo-stem` is a file in `img/logos/` or `''` (initials are shown instead).
- `logos` (logo wall): `['logo-stem', 'Brand', 'instagram_handle', '#tile background']`. Logos are square JPEGs in `img/logos/`, cropped with the logo's own background; the tile colour fills any gap.
- `grids` (Previous work → Grid layouts): `['file-stem', width, height, 'Brand', 'Category']`. Width and height are the image's real pixel size, which prevents layout shift.
- `stories` (Previous work → Creatives): `['file-stem', 'Brand']`, at 9:16. Grouped by brand in order of first appearance.
- `design`, `branding`, `print` (folders 3 to 5) share one shape: `['file-stem', width, height, 'Title', 'Type', 'group', 'alt text']`. Files live in `img/design/`, `img/branding/` and `img/print/`. `group` is a key in that folder's table (`dGroups`, `bGroups`, `pGroups`): `key: ['Heading', 'One line about it', 'link or empty']`. Groups render in the table's order; a new project needs one table entry and its images. The first `menus` entry in `print` is the Gin Seekers polaroid and is left out of the grid.
- `folders`: the five folders' id, label, colours, description, bullets and polaroid preview.
- `accounts` and `agency`: the two marquee rows.

Images go in `img/` as JPEG: quality around 80, under 200 KB each, longest side 1000–1400 px (shrink rather than drop below quality 70). Every content image needs alt text.

Sources: the branding work came from Munira's PDFs (Finesse Brand Guidelines, Eterna Branding) and her Behance (Nuvia, logo designs, Amafhh). Design and most print pieces came from her Behance (behance.net/munirasamp26f4); the personalised envelopes came from her Instagram (@designedbymunira).

## Rules

- Respect `prefers-reduced-motion`. Keep the existing guards (`RM`) and the CSS rule that switches motion off.
- Don't put `overflow: hidden` on ancestors of the sticky elements (`.rail`, `.ph-stage`, `.gl-side`), or the pinning breaks. `html` and `body` use `overflow-x: clip`.
- Keep text as real text (no text baked into images), with alt text on every content image.
- Word reveals (`[data-split]` → `.w`) have padding and matching negative margin so script swashes are never clipped. Keep that room if you change them.
- Test at 1920×1080, 1440×900, 1280×800, 1024×768, 768×1024, 390×844 and 360×740 before pushing. The phone section, the rail and the folder heads need the most care on mobile. Review screenshots go in `/review` (gitignored).
- Copy comes from Munira's deck. Don't invent clients, numbers or testimonials.

## Open items (need Munira's input)

- Fonts: the five WOFF2 files aren't in `fonts/` yet, so the site shows fallback fonts. Once they're added, re-check heading sizes and clipping at all seven sizes.
- Logos: three brands in the Social media folder still show initials (A.M. Hasanali, Lily's Boutique, Ummehani Adnan Yamani). Add their logos to `img/logos/` and set the stem in `brands` (and `logos` for the wall).
- Khao Man Gai Instagram link: there's none in the deck. It's no longer in the Social media folder but still appears in the accounts marquee.
- Confirmation she's happy to show the work done at Detales Brand Communications, and the wedding invitations and envelopes (they show names).
- Testimonials ("client love") were suggested but need real quotes from her clients before they go on the site.

## Deploy (GitHub → Vercel)

- Vercel project settings: Framework preset **Other**, no build command, output directory `.` (repo root).
- Pushing to `main` deploys to production. Every pull request gets a preview URL.
- Before pushing: check the console for errors, and make sure every `img/` and `fonts/` path in `index.html` and the JS arrays exists (filenames are case-sensitive on Vercel).
