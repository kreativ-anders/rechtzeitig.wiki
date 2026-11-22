<!-- Generated from checks/**/rule.yml of rechtzeitig v0.10.0 by npm run docs. Edit those, not this page. -->

Caching, compression, image formats, lazy loading, pages that work without JavaScript, green hosting. 7 checks, most severe first. All groups: [Checks](Checks).

## SUS-JS-001

**Imprint and privacy policy work without JavaScript** · medium · Website · § 5 DDG (easily recognizable, directly accessible), Art. 12(1) GDPR (easily accessible form)

- **How:** Checks that imprint and privacy links (`imprint`, `privacy`, link words of every language in `lang/*.yml`) exist on the start page with JavaScript off and that the page they lead to (found on the start page or its hreflang version in the scan language) shows at least 100 characters of text without JavaScript; gives info instead of no finding when a linked page was not loaded without JavaScript.
- **Fix:** Deliver the links and texts of the legal pages as static HTML.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/ddg/__5.html), [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/sustainability/legal-pages-without-js)

## SUS-CACHE-001

**Own static files may stay in the browser cache** · low · Website · Technical, no single law

- **How:** Loads pages with the browser cache off and lists the site's own scripts, stylesheets, images and fonts (`static` in `data/file-formats.yml`) whose answer has no positive `max-age`, no `immutable` and no future `Expires`, or says `no-store` or `no-cache`.
- **Fix:** Send Cache-Control: public, max-age=31536000, immutable for files with a version or hash in their name, and a shorter max-age for other static files.
- **Sources:** [w3.org](https://www.w3.org/TR/web-sustainability-guidelines/#client-side-caching), [rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9111.html#section-4.2.2) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/sustainability/cache-headers)

## SUS-FMT-001

**Images and fonts use efficient formats** · low · Website · Technical, no single law

- **How:** Lists the site's own images in JPEG, PNG or GIF and fonts in TTF or OTF, by Content-Type or else file extension (`data/file-formats.yml`), ignoring favicons and touch icons.
- **Fix:** Serve images as WebP or AVIF (with `<picture>` and a fallback where needed) and fonts as WOFF2.
- **Sources:** [w3.org](https://www.w3.org/TR/web-sustainability-guidelines/#optimized-media), [w3.org](https://www.w3.org/TR/web-sustainability-guidelines/#web-font-optimization) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/sustainability/modern-formats)

## SUS-HOST-001

**Site runs on green hosting** · low · Website · Technical, no single law

- **How:** Sends the host name of the start page to the Green Web Foundation API and warns when it has no evidence that the host runs on green energy.
- **Runs:** only with `green-hosting: true` (sends data to api.thegreenwebfoundation.org)
- **Fix:** Pick a host with proven renewable energy, or ask your host to submit its evidence to the Green Web Foundation.
- **Sources:** [w3.org](https://www.w3.org/TR/web-sustainability-guidelines/#use-sustainable-hosting), [developers.thegreenwebfoundation.org](https://developers.thegreenwebfoundation.org/api/greencheck/v3/check-single-domain/) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/sustainability/green-hosting)

## SUS-JS-002

**Start page shows content without JavaScript** · low · Website · Technical, no single law

- **How:** Compares the visible text of the start page with JavaScript off and on and warns when less than 20 % of it is shown without JavaScript (`data/thresholds.yml`); skips when one of the two loads failed.
- **Fix:** Deliver content as HTML from the server or at build time.
- **Sources:** [w3.org](https://www.w3.org/TR/web-sustainability-guidelines/#progressive-enhancement), [w3.org](https://www.w3.org/TR/web-sustainability-guidelines/#static-over-dynamic) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/sustainability/content-without-js)

## SUS-LAZY-001

**Images below the fold load lazily** · low · Website · Technical, no single law

- **How:** Lists images on all visited own pages, loaded with JavaScript, whose top edge lies below the first 1280x720 viewport and that have no `loading="lazy"`, ignoring images under 50x50 pixels (`data/thresholds.yml`) and the data: placeholders that script-based lazy loading shows until scrolling.
- **Fix:** Give images below the first screen loading="lazy", with width and height so nothing jumps. Load images in the first screen without lazy.
- **Sources:** [w3.org](https://www.w3.org/TR/web-sustainability-guidelines/#lazy-loading), [w3.org](https://www.w3.org/TR/web-sustainability-guidelines/#defer-the-loading-of-non-critical-resources) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/sustainability/lazy-loading)

## SUS-ZIP-001

**Own text files are sent compressed** · low · Website · Technical, no single law

- **How:** Lists the site's own answers with HTTP 200 and a text Content-Type (`compress` in `data/file-formats.yml`: HTML, CSS, JavaScript, JSON, SVG, XML) that have no Content-Encoding, leaving out answers whose Content-Length is below 1 KB (`data/thresholds.yml`).
- **Fix:** Turn on Brotli or gzip for text formats in the web server or CDN (in nginx, for example, gzip on; gzip_types text/css application/javascript image/svg+xml;).
- **Sources:** [w3.org](https://www.w3.org/TR/web-sustainability-guidelines/#server-side-compression), [rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9110.html#section-8.4) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/sustainability/compression)
