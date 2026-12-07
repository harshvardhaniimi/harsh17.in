# harsh17.in — agent notes

Hugo + PaperMod, deployed by Netlify from GitHub (`harshvardhaniimi/harsh17.in`).
Local build: `hugo --gc`.
For post scaffolding conventions, use the `hugo-post` skill; this file documents the site machinery added in the July 2026 optimization pass.

## Things that are automatic (do not redo them by hand)

- **KaTeX** loads only on pages whose markdown contains `$$…$$` or `\(…\)`, detected at build time in `layouts/partials/extend_footer.html`.
No `math: true` front matter exists or is needed anywhere.
- **Content images** referenced in markdown are converted to capped-width (1500px) WebP with a 750w srcset variant, width/height attributes, and lazy loading by `layouts/_default/_markup/render-image.html`.
GIF, SVG, and external images pass through untouched.
Per-page opt-out: set `processImages: false` in front matter.
- **Project thumbnails** on /projects/ are generated at 240×180 (plus 2x) WebP by `layouts/projects/list.html` from each bundle's `featured.*`.
- **Confetti-on-click** is skipped for users with `prefers-reduced-motion: reduce`; the rickshaw cursor and confetti are intentional and stay.

## Rules that keep the Netlify build green

- `resources/_gen/` is **committed on purpose** (processed-image cache, ~40MB).
After adding or changing images, run `hugo --gc` locally and commit `resources/_gen` together with the content; otherwise Netlify re-encodes everything (or, worse, hits an undecodable image cold).
- **Image bytes must match the file extension.**
A WebP saved as `.jpg` crashes Hugo's processing with `image: unknown format` — this has happened twice (`2022-11-24-infallible-memory/featured.jpg`, `01-dharamkshetra-gandhari/sidebar.png`, both re-encoded 2026-07-07).
Check suspicious files with `file <img>`.

## Fonts

- All site text uses Source Serif 4 (Latin) with Martel for Devanagari, on a pure white page with black ink in light mode (chosen by the owner on December 8, 2026, replacing ABC Areal and the cream background). Body text is 18px on desktop. Code keeps Fira Code.
- Both are open-source (SIL OFL) and self-hosted in `static/fonts/` as Google's own unicode-range subsets: Source Serif 4 variable (weight 400-700 plus optical size; roman and italic; latin and latin-ext) and Martel devanagari at 400, 600, and 700. Martel has no italic, so italic Hindi is slanted by the browser.
- To update: fetch `https://fonts.googleapis.com/css2?family=Source+Serif+4:ital,opsz,wght@0,8..60,400..700;1,8..60,400..700&family=Martel:wght@400;600;700&display=swap` with a Chrome UA, download the woff2 URLs for those subsets, replace the files, and keep the `unicode-range` values in `assets/css/extended/custom.css` in sync.
- Source Serif 4 roman (latin) is preloaded site-wide in `layouts/partials/extend_head.html`; the other subsets load only when needed.
- `.fonts/TiroDevanagariHindi-Regular.ttf` (repo root, not deployed) exists for OG-image generation.

## OG images

- `generate-og-images.py` renders `og.png` (1200×630) for any bundle missing one, using the Tiro TTF from `.fonts/`.
- **The post title is baked into the image pixels, and the script skips any bundle that already has an `og.png`.**
Changing a post's `title:` therefore leaves a stale card that goes on advertising the old title to every link preview on LinkedIn, Slack, and Twitter, with nothing in the build to flag it.
After any title change, move the old `og.png` to `~/Desktop/deleted by clwd/` (never delete it) and re-run `python generate-og-images.py`.
This script does not self-invalidate — it only ever fills in what is missing.
- PIL cannot shape Devanagari conjuncts.
For Hindi titles, render the same design via headless Chrome instead:
build an HTML page with the OG layout (cream `#faf8f5`, maroon `#7a4522` bar, Tiro @font-face), then
`"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless --force-device-scale-factor=1 --window-size=1200,630 --screenshot=og.png page.html`.

## Search

- `assets/js/fastsearch.js` (project-level, shadows PaperMod's) implements two-tier search: literal word/phrase matches with highlighted snippets, then fuzzy Fuse.js results ("Related matches").
- The `index.json` search index intentionally contains full post content — do not trim it; the owner wants exact recall of half-remembered phrases.
- Search runs entirely in the browser against Hugo's generated `index.json`.
No API key, embeddings regeneration, or serverless function is required.

## Research section

- `/research/` entries read `authors`, `venue`, `pdf`, `doi`, `link` + `linkText` from front matter (`layouts/research/list.html`).
When a new paper is added, fill these from the CV (`static/docs/cv.pdf`) — never invent venue or DOI data.

## Caching

- `netlify.toml` serves `/assets/*` and `/fonts/*` with immutable 1-year caching (both are fingerprinted/versioned), `/img/*` with 1 week.
If a font file must change, rename it.

## Live presence (playhtml)

- `layouts/partials/playhtml.html` adds three features from [playhtml](https://playhtml.fun): other readers' cursors shown as rickshaws (desktop, fine pointer, ≥900px, not under reduced motion), an "N other readers here now" note in the post meta, and a persistent "leave a ☕" counter after the content of writing posts.
- Which features a page gets is decided in `extend_head.html` and passed through `<meta name="playhtml">`, because the footer is partialCached per Kind. Configure under `params.playhtml` in `hugo.yaml`; opt one page out with `playhtml: false` in front matter.
- The library loads from jsDelivr at a pinned version (`params.playhtml.version`), after `window.load` in idle time, and never on Save-Data. If the CDN or PartyKit is unreachable, nothing renders.
- State lives on the library author's public PartyKit server, unencrypted, keyed by hostname + pathname. Keep it to anonymous, non-sensitive signals. The ☕ count is best-effort (one per browser via localStorage) and can be inflated by anyone who tries.
- Cursors are anchored to `main.main`, so a rickshaw sits on the same paragraph for every reader regardless of window width.
