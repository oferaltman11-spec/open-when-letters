# Open When Letters (`openwhen`)

Digital "open when" letters. The creator writes up to 12 letters, each with an envelope label
("Open when you miss me"), optional date lock, stationery, wax seal colour + initial, handwriting
font and sign-off. Free to write and preview; $4.99 USD per set to get a shareable link.
The recipient taps sealed envelopes on `/view/` to open them (animation, optional sound,
opened-state remembered in localStorage, print / save as PDF).

Static site, no build step, no dependencies besides Google Fonts. Paywall model B (SPEC.md).

## Files
- `index.html` – builder + SEO content. The **ideas library (99 labels)** is the static
  `<ul data-rel="…">` lists inside `#ideaLib`; the builder's "+ Add an envelope" picker reads
  them from the DOM, so edit the HTML lists to change ideas. Writing prompts are `PROMPTS` in JS.
- `view/index.html` – recipient experience (also used as the live preview in an iframe, `#p=1`).
- `pricing/`, `privacy/`, `terms/`, `404.html`, `robots.txt`, `sitemap.xml`, icons, `og.png`.
- `_qa/` – Playwright QA script, screenshots and asset generators (gitignored, not deployed).

## Config (top of the main `<script>` in index.html)
```js
const SITE = 'openwhen';
const API = 'https://wheel-access.riggewheel.workers.dev';
const LINKS = { gift: 'TODO_STRIPE_GIFT' };   // $4.99 Stripe payment link
```
Stripe payment link must redirect after payment to
`https://oferaltman11-spec.github.io/open-when-letters/?session_id={CHECKOUT_SESSION_ID}`.
The site appends `?client_reference_id=<h>` (h = first 16 hex of SHA-256 of the `g` string).

## Data format (URL fragment `#g=`)
JSON → deflate-raw → base64url:
`{v:1, t:to, f:from, s:[themeIdx, sealIdx, fontIdx], i:initial, o:signoff, l:[[label, body, "YYYY-MM-DD"?], …]}`.
THEMES / SEALS / FONTS order must stay identical in index.html and view/index.html.
Budget: `g` ≤ 6000 chars (meter in the builder; ~8k+ characters of text fit).

## Base URL
Canonical/OG/sitemap/JSON-LD use `https://oferaltman11-spec.github.io/open-when-letters`
(search-replace this string when a custom domain is added; 404.html uses it for links too).
Everything else is relative; share links are built from `new URL('.', location.href)`.

## Testing
Serve the parent folder (`cd /home/claude/sites && python3 -m http.server 8765`) and open
`http://localhost:8765/openwhen/?mockpay=1` — "Seal & send" then simulates a paid checkout.
`python3 _qa/qa.py` runs the Playwright flow at 390×844 and 1366×900.

## Deploy
GitHub Pages from the repo root (no CNAME yet).
