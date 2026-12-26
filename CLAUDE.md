# The Social Edit by Munira — portfolio site

Portfolio for Munira Sampalwala, a graphic designer and social media manager. Brand name: **The Social Edit by Munira**, tagline "Your story, our edit." One scrolling page, kept short on purpose (about 9,800 px at 1440 wide). Her work is kept like paper file folders on a graph-paper desk: a pile of folder tabs in the hero, then five folders that slide up over each other as you scroll. Inside each work folder, every brand has its own little paper folder; opening one shows all of that brand's work. The pile appears only in the hero (Munira found a second pile at the start of the work repetitive).

## Links

- GitHub repo: https://github.com/hahatim21-ops/Munira-
- Vercel project: https://vercel.com/hahatim21-ops-projects/the-social-edit
- Live site: https://thesocialedit-bymunira.vercel.app (the old https://the-social-edit-flame.vercel.app forwards here through a host redirect in `vercel.json`; thesocialedit.vercel.app belongs to another Vercel account)
- Reference build (first approved design): https://claude.ai/artifact/EcyYvfRju1vjqrpxXsbT1p

## Stack

- Static site with no build step: `index.html`, `img/` and `fonts/`. Vercel serves it as is.
- Smooth scroll: Lenis 1.1.13 from jsdelivr. The page must still work if it fails to load, because everything falls back to native scroll. Elements with `data-lenis-prevent` (the mobile tab bar, the lightbox) scroll natively.
- No other libraries. All scroll effects run in one `requestAnimationFrame` loop at the bottom of `index.html`.

Keep it static unless asked otherwise. If you split files, use `css/site.css` and `js/site.js` and keep relative paths.

## Fonts

Only the fonts Munira chose, self-hosted from `fonts/` as WOFF2 (licensed files supplied by the client; never swap in free look-alikes or download them from font sites without asking her). The script font is the one agreed exception: she wanted one simple handwriting font on every device and, shown Allura next to a rounded Comic Sans look, chose the rounded one everywhere (2026-12-26). It is Comic Neue Bold (free, SIL Open Font License, `fonts/ComicNeue-OFL.txt`); Comic Sans itself is not licensed for the web. Do not change the heading or body fonts unless she asks:

| Role | Family | Files | Fallback stack |
| --- | --- | --- | --- |
| Display: headings, folder titles, brand names, big numbers | Perandory | `Perandory-Regular.woff2` | Didot, "Bodoni 72", Georgia, serif |
| Body, labels, nav, captions, buttons | Century Gothic (`CenturyGothicWeb` in CSS) | `CenturyGothic.woff2`, `CenturyGothic-Italic.woff2`, `CenturyGothic-Bold.woff2` | "Century Gothic", "Questrial", "Avenir Next", system-ui, sans-serif |
| Script accents: "Beautiful", folder names, the polaroid caption, "My Creative Journey", "Aesthetic Feed Flow" | Comic Neue Bold (`ComicNeueWeb` in CSS, declared as weight 400) | `ComicNeue-Bold.woff2` (preloaded; no `local()` or named device fonts, so phones and computers always match) | cursive |

Copy uses Title Case for names, headings, labels and categories ("Social Media", "Ethnic Women’s Wear"); descriptions stay in sentence case. Headings (`h1`–`h3`) are uppercase Perandory with 0.01em letter spacing and line-height around 1.05. Script text inside a heading resets to `text-transform: none`. The CSS variables are `--f-display`, `--f-body` and `--f-script`.

## Design tokens

Colours come from Munira's palette card (Mahogany Jam, Almond Cream, Coconut Milk, Meadow Mist, Olive Grove).

| Token | Value | Use |
| --- | --- | --- |
| `--olive` | `#6F6C43` Olive Grove | About background, Design folder, icons, headings and service titles on light paper |
| `--mahogany` | `#4C0000` Mahogany Jam | Social media folder, contact section, service titles on hover |
| `--meadow` | `#ACB090` Meadow Mist | Branding folder, icon circles |
| `--cream` | `#F0EAD8` Almond Cream | Page background (with the graph-paper grid), script accents on dark colours |
| `--milk` / `--paper` | `#F1EEE6` Coconut Milk | Text on olive and mahogany, cards, polaroids, tab labels; Previous Work folder |
| `--ink` | `#2a2914` | Body text |
| `--soft` | `#5d5a40` | Small labels and secondary text on light backgrounds |
| Print folder | `#E8E0CA` | One shade deeper than Almond Cream so its tab stands out from the page. Also the light brand folders in Design |

The five folders run as one tonal blend, dark to light, in page order: Mahogany, Olive, Meadow, Print cream, Coconut Milk (Munira asked for the colours to blend without changing the order).

Graph paper: olive lines at 6% opacity on 24px squares (`.paper` and `body`). The palette is fixed in light and dark modes because it's her brand. Text on Olive Grove must be Coconut Milk (`--milk`), not Almond Cream: Almond only reaches 4.48:1 there. Folders with light bodies (Branding, Print, Previous Work) use ink text; Design (olive) uses Coconut Milk; don't put olive headings on Meadow Mist (2.4:1).

## Page structure (top to bottom)

1. `#top`: hero. Graph paper, the olive logo (`img/logo-olive.png`, recoloured to Olive Grove) with its wipe-in reveal, "Your story, our edit." on one line (`white-space: nowrap`, sized to fit 360px), a hand-drawn arrow that draws itself with the note "Open a Folder", and the five folder tabs (`#hPile`) peeking up from the bottom. No photos.
2. `#about`: olive section with a curved top (`[data-curve]`, `--cry` set from scroll). One polaroid of `img/munira.jpg`, tumbling in with scroll, captioned "From Pencils to Pixels" (centred in the 64px strip at the bottom), and the faint coffee ring.
3. `#services`: "What I bring to the table", five numbered services (titles in Olive Grove, Mahogany Jam on hover) (Social Media; Content & Creative Direction; Branding & Identity; Graphic Design & Print; SEO & Performance Marketing, with Google Ads and Meta Ads), each with a one-line list of what's included and a link to its folder (SEO links to contact). Hover is text only.
4. `#process`: "The Making of a Good Edit", four paper index cards, each with a line icon in Olive Grove in a Meadow Mist circle (speech bubbles, light bulb, pencil, sparkle). Two columns on phones.
5. `#brands` ("Clients" in the nav, between Services and Work): "Brands I've Collaborated With", the logo wall from the `logos` array: small paper cards, five to a row, with the brand's cut-out logo, name, category and one line about it, each linking to the brand's Instagram. A sideways-scrolling strip at 600px and below.
6. `#work`: the heading "The Work" with "A Little Less Talk, A Lot More Work". No folder pile here. (The accounts marquee was removed at Munira's request.)
7. `.folders`: the five folders, in this order. Each `section.folder` has `--k` (its index), `--fc` (body colour) and `--ft` (text colour), set from the `folders` array. The tab (`.f-tab`) and head (`.f-head`: line icon, script name, one line) are rendered from that array; tabs carry the same icon. No bullet lists or polaroids in the heads.
   1. `#f-social` Social Media ("Accounts I manage"; the last three rows are Smash Dock, Ummehani Adnan Yamani and A.M. Hasanali; Mariyam Tandiwala is not in this list, only on the logo wall and in Previous Work): one phone (`#sp`) beside a list of brands (`#sl`). The phone is sticky; whichever row is nearest the phone's middle is the brand it shows (`socUpdate` in the scroll loop), so scrolling flips through the pages. Clicking a row scrolls it to the phone; tapping the phone opens that brand's screens in the lightbox. The list has top and bottom padding of half the phone's height so every row can reach the middle.
   2. `#f-design` Design, 3. `#f-branding` Branding, 4. `#f-print` Print, 5. `#f-previous` Previous Work ("Aesthetic Feed Flow"; also holds Jamjar Diner's menus, Little Food Co. and the Shalimar Hotel, which are not in Design or Print): a grid of brand folders (`.bf`, `aria-expanded`). Opening one fills that folder's panel (`#bp-<folder>`) below the grid with the brand's heading, a line, its Behance or Instagram link and every piece; it scrolls into view. ✕ or a second click closes it. Only one brand per folder is open at a time.
8. `#contact` (Mahogany Jam): "LET'S CREATE SOMETHING" / "Beautiful", "Have something in mind? Let's make it happen.", then email (thesocialedit.bymunira@gmail.com), phone and WhatsApp, Behance and Instagram (@designedbymunira), and a small white logo in the footer.

**Folder tabs while reading (`.rail`):** on desktop the rail is a zero-height sticky strip under the nav. Each folder's tab appears there, at the same x position and `--k * --step` lower, the moment the folder's own tab reaches it, so tabs of passed folders stay as a cascade. At 760px and below it becomes one horizontal, scrollable tab bar under the nav that highlights the current folder (`.is-cur`, `aria-current`; not `.cur`, which is the custom cursor's class). Folder `scroll-margin-top` lines up with these positions, so in-page links land exactly.

**Lightbox (`#lb`, a native `<dialog>`):** every grid card, creative, design card and print item is a `<button class="vw" data-set="…" data-i="…">` with an accessible label, and its `::after` covers the whole item so a click anywhere opens it. Sets: `feed:<n>` (one per Instagram page) and `<folder>:<brand key>` (one per brand folder), so the counter and arrows stay inside one brand. Previous/next buttons, arrow keys, swipe, Esc, close button and backdrop click all work. Focus returns to the item on close. Page scroll and Lenis are stopped while it's open. The "view" cursor appears only over `[data-view]`, which is only set on items that open.

Nav: the wordmark "The Social Edit" (`.mk`) sits outside `.top-nav` on purpose. The nav links use `mix-blend-mode: difference`; the wordmark must always stay black (`#111`), on a soft Almond Cream pill so it reads over dark sections. Nav links: About, Services, Clients, Work, Contact; Services hides at 640px and below, About at 400px and below.

Global extras: a custom cursor (`.cur`), a film-grain overlay, and a loader with a percentage counter that waits for the hero logo and the web fonts (with a 3 s fallback).

## Content lives in JS arrays

At the top of the script. To add work:

- `brands` (Social Media phone): `['Name', 'Category', 'instagram_handle', ['screen-1','screen-2'], 'logo-stem']`. Screens are phone screenshots at 640×1387; the first shows on the phone, all of them open in the lightbox. `logo-stem` is a file in `img/logos/cut/` or `''` (initials are shown instead).
- `logos` (logo wall): `['logo-stem', 'Brand', 'Category', 'One line about the brand', 'instagram_handle']`. Logos are transparent WebP cut-outs in `img/logos/cut/`, made from her logo files on black: alpha comes from each pixel's brightest channel (dark pixels go fully transparent, so no black outlines), and edge pixels take the colour of the nearest solid pixel so there's no dark fringe. Designers' Escape loses its black disc and keeps only the gold.
- `design`, `branding`, `print`, `previous` share one shape: `['file-stem', width, height, 'Title', 'Type', 'brand key', 'alt text']`. Width and height are the image's real pixel size. Each has a brand table (`dBrands`, `bBrands`, `pBrands`, `wBrands`): `key: ['Brand', 'What is inside', 'One line about it', 'link or empty']`. Brand folders render in the table's order and show the first two pieces peeking out. A new brand needs one table entry and its pieces.
- `folders`: the five folders' id, label, colours, one-line description and the two colours its brand folders alternate between (`'#bg/#text'`). `ICON` holds the five line icons.

Every image appears once on the whole site: don't put the same piece (or another photo of the same design) in two folders.

Images go in `img/` as JPEG: quality around 80, under 200 KB each, longest side 1000–1400 px (shrink rather than drop below quality 70). Every content image needs alt text.

Sources: the branding work came from Munira's PDFs (Finesse Brand Guidelines, Eterna Branding) and her Behance (Nuvia, logo designs, Amafhh). Design and most print pieces came from her Behance (behance.net/munirasamp26f4); the personalised envelopes came from her Instagram (@designedbymunira).

## Rules

- Respect `prefers-reduced-motion`. Keep the existing guards (`RM`) and the CSS rule that switches motion off.
- Don't put `overflow: hidden` on ancestors of the sticky elements (`.rail` and the Social Media phone `.sp`), or the pinning breaks. `html` and `body` use `overflow-x: clip`.
- Keep text as real text (no text baked into images), with alt text on every content image.
- Word reveals (`[data-split]` → `.w`) have padding and matching negative margin so script swashes are never clipped. Keep that room if you change them.
- Test at 1920×1080, 1440×900, 1280×800, 1024×768, 768×1024, 390×844 and 360×740 before pushing. The phone section, the rail and the folder heads need the most care on mobile. Review screenshots go in `/review` (gitignored).
- Copy comes from Munira's deck. Don't invent clients, numbers or testimonials.

## Open items (need Munira's input)

- Fonts: the Perandory and three Century Gothic WOFF2 files are not in `fonts/` yet, so headings and body text show fallback fonts, which differ between devices. Once they're added, re-check heading sizes and clipping at all seven sizes.
- Logos: Ummehani Adnan Yamani still shows initials in the Social Media list and isn't on the logo wall.
- The phone screens for Jet Set Go Egypt and Designers' Escape are public profile views (light Instagram web UI); the others are her own dark-mode screenshots. Swap in her screenshots if she has them.
- Confirmation she's happy to show the work done at Detales Brand Communications, and the wedding invitations and envelopes (they show names).
- Testimonials ("client love") were suggested but need real quotes from her clients before they go on the site.

## Deploy (GitHub → Vercel)

- Vercel project settings: Framework preset **Other**, no build command, output directory `.` (repo root).
- Pushing to `main` deploys to production. Every pull request gets a preview URL.
- Before pushing: check the console for errors, and make sure every `img/` and `fonts/` path in `index.html` and the JS arrays exists (filenames are case-sensitive on Vercel).
