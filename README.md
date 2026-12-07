# Primus Invest &ndash; website

Static one-page site for Primus Invest (Johan Siwers), hosted for free on GitHub Pages
with the custom domain `www.primusinvest.se`.

No build step: plain HTML/CSS/JS. Open [index.html](index.html) directly in a browser
to preview, or run a local server, e.g. `python3 -m http.server` from this folder.

## What still needs to be filled in

Search the code for `TODO` to find every spot, or use this list:

- **Images**:
  - ~~`hero-image`~~ &rarr; done, using `assets/images/chamonix.jpg`.
  - ~~`about-portrait`~~ &rarr; done, using `assets/images/sm-johan-768x1024.webp` (section
    currently commented out in `index.html`, see below).
  - The header/hero/footer mark and favicon are currently a trial logo
    (`assets/branding/primus-symbol-test2.svg` / `assets/branding/favicon.png`). The
    original placeholder SVG symbol is still in `assets/branding/favicon.svg` (unused)
    for easy revert.

## Assets folder structure

- `assets/branding/` &ndash; the site's own mark/favicon (current + old placeholder versions).
- `assets/images/` &ndash; photos used on the page (hero, portrait).
- `assets/logos/` &ndash; portfolio company logos for the Investeringar band.
- `assets/fonts/` &ndash; self-hosted web fonts.
- `assets/originals/` &ndash; raw, as-downloaded source files (uncompressed photo, early logo
  drafts) kept locally for reference. Not referenced by the site and gitignored, so it
  only exists on this machine.

## Om Johan section

The "Om Johan" section is temporarily commented out in `index.html` (search for
`OM JOHAN`). Remove the surrounding `<!-- -->` to bring it back, and renumber the
`FIG.` labels in the following sections accordingly.

## Investeringar logo band

The "Investeringar" section (`#investeringar`) shows portfolio company logos in an
auto-scrolling band (19 companies currently). Logo files live in `assets/logos/`
(downloaded locally, not linked to the companies' own servers). Two companies
(Halmos Labs, Meitner) have no suitable standalone logo graphic and are shown as a
styled text item instead (`.logo-item.logo-item--text`) &ndash; see the next section.

To add/remove a company:

1. Add/remove its logo file in `assets/logos/` (or use a `.logo-item--text` entry
   instead of an `<img>` if no good logo is available).
2. Update the real (first, non-`aria-hidden`) `.logo-pass` list in `index.html`.
3. Mirror the same change in every duplicated `.logo-pass` (marked `aria-hidden="true"`)
   &ndash; there are 3 total passes, which keeps the strip wide enough to loop seamlessly
   even on ultra-wide monitors.
4. If you change the number of passes, update the `-33.3333%` value (`100% / passes`) in
   the `@keyframes logo-scroll` rule in `css/style.css`.
5. The scroll speed is tuned as a constant velocity (px/s), not a fixed duration, so
   adding/removing companies changes the pass width and the `animation` duration in
   `.logo-track` needs re-tuning to keep the same visual speed (see the duration math
   in the commit history for `93.6s` as a worked example).

### Logos shown as text instead of an image

- **Halmos Labs** &ndash; the site only has an abstract icon mark, no wordmark/company name
  graphic.
- **Meitner** &ndash; the only logo on meitner.com is a combined "EMM Labs & Meitner Audio"
  badge with a solid colored background, which doesn't fit the band's transparent,
  monochrome-able treatment.

## Domain setup (replaces the Google Sites steps in the brief)

The original brief pointed `www.primusinvest.se` at Google Sites. Since this is hosted
on GitHub Pages instead, give NMU these DNS records instead of the Google Sites ones:

| Type | Name | Value |
|---|---|---|
| CNAME | `www` | `siwwan.github.io` |

And forward the bare domain `primusinvest.se` (no www) to `https://www.primusinvest.se`,
same as the original plan. The Google Workspace email records (MX, SPF, DKIM, DMARC)
from the brief are unaffected &ndash; those stay exactly as planned, since email and web
hosting are independent.

After DNS propagates (usually under an hour, sometimes up to a day), GitHub Pages will
issue an HTTPS certificate for the domain automatically.

## Deploying changes

Any push to the `main` branch republishes the live site automatically via GitHub Pages
(no workflow/build step needed &ndash; it serves the static files directly).
