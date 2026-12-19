# binner
photobook custom brand: binner

## Website header

Static HTML/CSS — open `index.html` in a browser (no build step).

- `index.html` — hero header (logo, navigation, headline, feature highlights)
- `css/style.css` — styles, with breakpoints for desktop, laptop/tablet and mobile
- `assets/images/logo-mark.svg` — vector version of the Binner "B" mark (navy, for light backgrounds)
- `assets/images/logo-mark-light.svg` — the same mark with a cream top, for dark backgrounds
- `assets/images/hero-bg.{webp,jpg}` — background slide 1 (family, dark)
- `assets/fonts/` — Montserrat Black (main title) and Open Sans Regular/Semibold (other text), as Latin-only WOFF2
- `assets/images/hero-books.{webp,jpg}` — background slide 2 (photobook stack, light)

### Partner logos

The "Our Partners" strip scrolls from right to left and pauses when hovered.
To add a real partner, replace a file in `assets/partners/` with their logo
(SVG or transparent PNG works best) and put their website in that logo's
`href` in `index.html`. Logos are shown in cream so they suit the photo.

### Background slides

The header background changes every 5 seconds, sliding in from the right.
Each slide in `index.html` has `data-tone="dark"` or `data-tone="light"`, which
switches the text, logo and partner logos to suit that photo. The timing is
set in the script at the bottom of `index.html` (`5000` ms).

### Products section

Below the header, `#products` shows the Linen and Paper series. Page counts
and sizes are the radio buttons inside each card in `index.html`.

- **Linen Series** shows product photos from `assets/products/linen/`, switched
  by orientation. The list for each orientation is `LINEN_PHOTOS` in the script
  at the bottom of `index.html` (file name without `.webp`, then a short
  description). Each photo has a full image and a `-thumb.webp` thumbnail.
- **Paper Series** shows a to-scale drawing that gets thicker with more pages.
