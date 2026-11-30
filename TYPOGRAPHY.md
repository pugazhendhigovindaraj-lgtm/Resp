# RehabSense typography

The interface is configured to use **Santiago** for display/headings and **Bogota** for body/UI text, with local system fallbacks. The exact font binaries were not supplied and the names alone do not uniquely identify downloadable font families, so no unverified or potentially unlicensed font files are bundled.

If you later obtain licensed `.woff2`, `.woff`, `.ttf` or `.otf` files, place them in `frontend/public/fonts/` and add matching `@font-face` declarations in `frontend/src/styles.css`. The current CSS already uses the family names `Santiago` and `Bogota`.
