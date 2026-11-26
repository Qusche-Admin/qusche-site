# qusche-site

The public "coming soon" page for qusche.com.

It is a small static site: plain HTML with one inline style block, no JavaScript, no external fonts,
scripts or other resources, no cookies and no analytics. There is no build step.

## Files
| File | What it is |
|---|---|
| `index.html` | The coming-soon page |
| `404.html` | Shown for addresses that don't exist |
| `assets/` | The Qusche logo and icons |
| `.nojekyll` | Serves the files exactly as they are |
| `.gitattributes` | Keeps LF line endings (see below) |

## Content Security Policy and the style hash
Each page sets a Content Security Policy in a `<meta>` tag:

```
default-src 'none'; img-src 'self'; style-src 'sha256-…'; base-uri 'none'; form-action 'none'
```

The only style the browser accepts is the page's own `<style>` block, identified by its SHA-256 hash.
Both pages use the identical block, so they share one hash. Each page also sets
`<meta name="referrer" content="no-referrer">`.

**If you change the `<style>` block, update the hash in both pages.** Compute it from the exact
text between `<style>` and `</style>`, including the newline after `<style>` and before `</style>`:

```bash
node -e "const s=require('fs').readFileSync('index.html','utf8');const m=/<style>([\s\S]*?)<\/style>/.exec(s)[1];console.log('sha256-'+require('crypto').createHash('sha256').update(m,'utf8').digest('base64'))"
```

If the hash is wrong, the browser blocks the styles and the page appears unstyled.

The hash covers the exact bytes of the style block, so the files must keep LF line endings.
`.gitattributes` enforces this; a checkout with CRLF line endings would change the bytes and break
the hash.

## Accessibility
The pages aim for WCAG 2.2 AA: real text, alt text on the logo, a visible focus outline on links,
text contrast of at least 5.8:1, no horizontal scrolling at 320 px width, zoom left enabled, and
reduced motion respected. The pages use a light colour scheme and stay light in dark mode.
