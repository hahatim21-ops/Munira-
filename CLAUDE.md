# The Social Edit by Munira — portfolio site

Portfolio for Munira Sampalwala, a graphic designer and social media manager. Brand name: **The Social Edit by Munira**, tagline "Your story, our edit." One long scrolling page. Her work is kept like paper file folders on a graph-paper desk: a pile of folder tabs in the hero, a folder cover at the start of the work, and five folders that slide up over each other as you scroll.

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

| Token | Value | Use |
| --- | --- | --- |
| `--olive` | `#67662A` | About, accounts strip and contact backgrounds; Previous work folder; headings on cream |
| `--olive-d` | `#4c4b1d` | Social media folder; phone section base |
| `--cream` | `#F4F0DD` | Page background (with the graph-paper grid), text on olive |
| `--cream-2` | `#EAE3C8` | Branding folder |
| `--paper` | `#FBF8EC` | Cards, polaroids, tab labels, grid side panel |
| `--ink` | `#2a2914` | Body text |
| Design folder | `#858448` | A lighter olive tint. Any text set directly on it must be 24px or larger (contrast) |
| Print folder | `#D9CFA8` | A sand tint of cream |

Graph paper: olive lines at 6% opacity on 24px squares (`.paper` and `body`). The palette is fixed in light and dark modes because it's her brand. Small text on olive uses `#ECE7CF`, not `#D6D0AE` (contrast).

## Page structure (top to bottom)

1. `#top`: hero. Graph paper, the olive logo (`img/logo-olive.png`) with its wipe-in reveal, "Your story, our edit." on one line (`white-space: nowrap`, sized to fit 360px), a hand-drawn arrow that draws itself with the note "open a folder", and the five folder tabs (`#hPile`) peeking up from the bottom. No photos.
2. `#about`: olive section with a curved top (`[data-curve]`, `--cry` set from scroll). One polaroid of `img/munira.jpg` held by a paper clip, tumbling in with scroll, captioned "from pencils to pixels", and the faint coffee ring.
3. `#services`: five numbered lines that draw in. Each links to its folder. Hover is text only (colour and a small indent).
4. `.mq`: two marquee rows of account names that speed up with scroll velocity. Only the first copy of each row is focusable.
5. `#work`: the folder cover. A pile of the five folders (`#cPile`); clicking a tab scrolls to that folder.
6. `.folders`: the five folders, in order. Each `section.folder` has `--k` (its index), `--fc` (body colour) and `--ft` (text colour), set from the `folders` array. The tab (`.f-tab`) and head (`.f-head`: script name, description, bullets, paper-clipped polaroid and arrow) are rendered from that array.
   1. `#f-social` Social media: the pinned phone (`#ph`). The section is `brands.length * 85 + 15` vh tall with a sticky 100svh stage. Screens slide up one per brand; name, category, link, background colour, counter and dots update.
   2. `#f-previous` Previous work: two sub-tabs. **Grid layouts** (sticky side panel with a live counter, two columns with parallax on the second, strip reveal on each card) and **Creatives** (the stories, 9:16, grouped by brand).
   3. `#f-design` Design: cards from the `design` array.
   4. `#f-branding` Branding: cards from the `branding` array, or the note "New branding projects coming soon." while it's empty.
   5. `#f-print` Print: the Jamjar menu cards ("Sip. Savor. Scroll." and the Gin Seekers polaroid), then wedding invitations and the Finesse Decor catalogue from the `print` array.
7. `#contact`: "LET'S CREATE SOMETHING" in Perandory and "Beautiful" in Amoresa, with email, phone, Behance and the white logo.

**Folder tabs while reading (`.rail`):** on desktop the rail is a zero-height sticky strip under the nav. Each folder's tab appears there, at the same x position and `--k * --step` lower, the moment the folder's own tab reaches it, so tabs of passed folders stay as a cascade. At 760px and below it becomes one horizontal, scrollable tab bar under the nav that highlights the current folder (`.cur`, `aria-current`). Folder `scroll-margin-top` lines up with these positions, so in-page links land exactly.

**Lightbox (`#lb`, a native `<dialog>`):** every grid card, creative, design card and print item is a `<button class="vw" data-set="…" data-i="…">` with an accessible label, and its `::after` covers the whole item so a click anywhere opens it. Sets: `grids`, `creatives`, `design`, `branding`, `print`. Previous/next buttons, arrow keys, swipe, Esc, close button and backdrop click all work. Focus returns to the item on close. Page scroll and Lenis are stopped while it's open. The "view" cursor appears only over `[data-view]`, which is only set on items that open.

Global extras: a custom cursor (`.cur`), a film-grain overlay, and a loader with a percentage counter that waits for the hero logo and the web fonts (with a 3 s fallback).

## Content lives in JS arrays

At the top of the script. To add work:

- `brands` (Social media folder, phone): `['Name', 'Category', 'instagram_handle', ['screen-1','screen-2'], '#bgColour']`. Screens are full phone screenshots at about 640×1387. The counter, dots and section height follow the array length.
- `grids` (Previous work → Grid layouts): `['file-stem', width, height, 'Brand', 'Category']`. Width and height are the image's real pixel size, which prevents layout shift.
- `stories` (Previous work → Creatives): `['file-stem', 'Brand']`, at 9:16. Grouped by brand in order of first appearance.
- `design` (Design folder): `['file-stem', width, height, 'Client', 'Type', 'alt text']`.
- `branding` (Branding folder): same shape as `design`. Put the files in `img/branding/` and add one entry per project, e.g. `['branding/brand-logo', 1200, 1200, 'Brand', 'Brand identity', 'Alt text']`. While the array is empty the folder shows its note card.
- `print` (Print folder): `['file-stem', width, height, 'Title', 'Type', 'group', 'alt text']`, where group is `menus`, `invitations` or `catalogues` (headings in `pGroups`). Print photos live in `img/print/`.
- `folders`: the five folders' id, label, colours, description, bullets and polaroid preview.
- `accounts` and `agency`: the two marquee rows.

Images go in `img/` as JPEG: quality around 80, under 200 KB each, longest side 1000–1400 px. Every content image needs alt text.

## Rules

- Respect `prefers-reduced-motion`. Keep the existing guards (`RM`) and the CSS rule that switches motion off.
- Don't put `overflow: hidden` on ancestors of the sticky elements (`.rail`, `.ph-stage`, `.gl-side`), or the pinning breaks. `html` and `body` use `overflow-x: clip`.
- Keep text as real text (no text baked into images), with alt text on every content image.
- Word reveals (`[data-split]` → `.w`) have padding and matching negative margin so script swashes are never clipped. Keep that room if you change them.
- Test at 1920×1080, 1440×900, 1280×800, 1024×768, 768×1024, 390×844 and 360×740 before pushing. The phone section, the rail and the folder heads need the most care on mobile. Review screenshots go in `/review` (gitignored).
- Copy comes from Munira's deck. Don't invent clients, numbers or testimonials.

## Open items (need Munira's input)

- Khao Man Gai Instagram link: there's none in the deck. It's no longer in the Social media folder but still appears in the accounts marquee.
- Sandwich & Soda Fest link: in the deck it points to the same Behance gallery as the Jamjar menu.
- Her own Instagram handle, if she wants one in the contact section.
- Confirmation she's happy to show the work done at Detales Brand Communications, and the wedding invitations (they show couples' names).

## Deploy (GitHub → Vercel)

- Vercel project settings: Framework preset **Other**, no build command, output directory `.` (repo root).
- Pushing to `main` deploys to production. Every pull request gets a preview URL.
- Before pushing: check the console for errors, and make sure every `img/` and `fonts/` path in `index.html` and the JS arrays exists (filenames are case-sensitive on Vercel).
