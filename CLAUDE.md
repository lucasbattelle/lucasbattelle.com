# Personal website

Static single page on GitHub Pages, published from `docs/` on `master` with no build (`docs/.nojekyll`). Custom domain `lucasbattelle.com` via `docs/CNAME`. Files outside `docs/` aren't served. Minimal: name, LinkedIn logo and job history on ivory.

The embedded Libre Caslon font is subset to only the characters on the page. After changing any text, re-fetch it from Google Fonts with `text=` set to the page's characters, or new letters fall back to another font.

## Size

- Keep the page under 14 kB compressed, response headers included. TCP slow start sends about 10 packets (10 × 1,460 B) in the first round trip, and anything past that costs another full round trip. HTTP/2 and HTTP/3 don't change this.
- Make the first 14 kB enough to show the page on its own.
- Check the size with `gzip -9c docs/index.html | wc -c`.
- Stretch goal: one packet, about 1,460 B.
