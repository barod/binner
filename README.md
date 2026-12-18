# binner
photobook custom brand: binner

## Website header

Static HTML/CSS — open `index.html` in a browser (no build step).

- `index.html` — hero header (logo, navigation, headline, feature highlights)
- `css/style.css` — styles, with breakpoints for desktop, laptop/tablet and mobile
- `assets/images/logo-mark.svg` — vector version of the Binner "B" mark (navy, for light backgrounds)
- `assets/images/logo-mark-light.svg` — the same mark with a cream top, for dark backgrounds
- `assets/images/hero-bg.{webp,jpg}` — hero background photo

### Partner logos

The "Our Partners" strip scrolls from right to left and pauses when hovered.
To add a real partner, replace a file in `assets/partners/` with their logo
(SVG or transparent PNG works best) and put their website in that logo's
`href` in `index.html`. Logos are shown in cream so they suit the photo.
