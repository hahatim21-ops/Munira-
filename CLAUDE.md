# The Social Edit by Munira — portfolio site

Portfolio for Munira Sampalwala, a graphic designer and social media manager. Brand name: **The Social Edit by Munira**, tagline "Your story, our edit." One long scrolling page with motion: pinned sections, scroll-scrubbed transforms, reveals and a smooth scroll.

## Links

- GitHub repo: https://github.com/hahatim21-ops/Munira-
- Vercel project: https://vercel.com/hahatim21-ops-projects/the-social-edit
- Live site: https://the-social-edit-flame.vercel.app
- Reference build (approved design): https://claude.ai/artifact/EcyYvfRju1vjqrpxXsbT1p

## Stack

- Static site with no build step: `index.html` plus `img/`. Vercel serves it as is.
- Smooth scroll: Lenis 1.1.13 from jsdelivr. The page must still work if it fails to load, because everything falls back to native scroll.
- Fonts from Google Fonts: Instrument Serif (headings), Questrial (body), Pinyon Script (script accents).
- No other libraries. All scroll effects run in one `requestAnimationFrame` loop at the bottom of `index.html`.

Keep it static unless asked otherwise. If you split files, use `css/site.css` and `js/site.js` and keep relative paths.

## Design tokens

| Token | Value | Use |
| --- | --- | --- |
| `--olive` | `#67662A` | About, accounts strip and contact backgrounds; headings on cream |
| `--olive-d` | `#4c4b1d` | Phone section base |
| `--cream` | `#F4F0DD` | Page background, text on olive |
| `--cream-2` | `#EAE3C8` | Menu section |
| paper | `#FBF8EC` | Cards, polaroids, grid side panel |
| `--ink` | `#2a2914` | Body text |

The palette is fixed in light and dark modes because it's her brand.

## Page structure (top to bottom)

1. `#top`: the opening (hero). The olive logo (`img/logo-olive.png`) wipes in with a clip-path after the loader. Six feed tiles float with mouse and scroll parallax (`data-depth`).
2. `#about`: olive section with a curved top (`[data-curve]`, `--cry` set from scroll). Two polaroids (`[data-pol]`) tumble in, scrubbed by scroll.
3. `#services`: five lines that draw in. On hover, a preview image follows the cursor (`data-img`).
4. `.mq`: two marquee rows of account names that speed up with scroll velocity.
5. `#work`: grid layouts. A sticky side panel with a live counter, a two-column grid with parallax on the second column, and a strip reveal (`.strips`) on each card.
6. `#phone`: pinned phone. The section is `brands.length * 85 + 15` vh tall with a sticky 100svh stage. Screens slide up one per brand; the name, category, link, background colour and dots update.
7. `#stories`: sticky stage where vertical scroll drives a horizontal track. Height is set in JS from the track width.
8. `.menu`: menu cards, with the Gin Seekers polaroid.
9. `#contact`: "Let's create something *Beautiful*", with email, phone, Behance and the white logo.

Global extras: a custom cursor (`.cur`, which grows to "view" over `[data-view]`), a film-grain overlay and a loader with a percentage counter.

## Content lives in JS arrays

At the top of the script: `accounts`, `agency`, `grids`, `brands`, `stories`. To add work:

- Grid: `['file-stem', width, height, 'Brand', 'Category']`. Width and height are the image's real pixel size, which prevents layout shift.
- Instagram brand: `['Name', 'Category', 'instagram_handle', ['screen-1','screen-2'], '#bgColour']`. Screens are full phone screenshots at about 640×1387.
- Story: `['file-stem', 'Brand']`, at 9:16.

Images go in `img/` as JPEG: quality around 80, under 200 KB each, longest side 1000–1400 px.

## Rules

- Respect `prefers-reduced-motion`. Keep the existing guards (`RM`) and the CSS rule that switches motion off.
- Don't put `overflow: hidden` on ancestors of the sticky sections, or the pinning breaks. `body` uses `overflow-x: clip`.
- Keep text as real text (no text baked into images), with alt text on every content image.
- Test at 1440×900, 1024×768 and 390×844 before pushing. The phone and stories sections need the most care on mobile.
- Copy comes from Munira's deck. Don't invent clients, numbers or testimonials.

## Open items (need Munira's input)

- Khao Man Gai Instagram link: there's none in the deck, so the brand currently has no link.
- Sandwich & Soda Fest link: in the deck it points to the same Behance gallery as the Jamjar menu.
- Her own Instagram handle, if she wants one in the contact section.
- Confirmation she's happy to show the work done at Detales Brand Communications.

## Deploy (GitHub → Vercel)

- Vercel project settings: Framework preset **Other**, no build command, output directory `.` (repo root).
- Pushing to `main` deploys to production. Every pull request gets a preview URL.
- Before pushing: check the console for errors, and make sure every `img/` path in `index.html` and the JS arrays exists (filenames are case-sensitive on Vercel).
