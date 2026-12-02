# Public site setup (free, no credit card)

## Live address

**<https://yeswanthreddy7560-lab.github.io/steel-yard-ledger/>**

This is a free GitHub Pages site. It is deployed automatically by
`.github/workflows/pages.yml` whenever `main` is updated. GitHub Pages was
configured with source "GitHub Actions"; no payment method is involved.

The files that make up the live site are in `public-site/`:

| File | Purpose |
| --- | --- |
| `public-site/index.html` | All page content, SEO tags and structured data |
| `public-site/styles.css`, `landing.css`, `public-site.css` | Styling |
| `public-site/fonts/` | Self-hosted fonts |

## Editing the live page

Edit `public-site/index.html` directly, commit, and push. The site updates
within a minute or two.

The business name is **Sai Hardware Items**, taken from the project stylesheet
header. No address, phone number or city appears on the live page because none
are recorded in the repo. To add them, edit the contact section and the
`HardwareStore` structured-data block in `index.html`, then push.

The app's server-rendered template `views/welcome.html` is a separate page with
`__TOKEN__` placeholders. It is served at `https://steel-yard-ledger.fly.dev/`
only when that app is deployed. Its generated tokens (`__CANONICAL_ORIGIN__`,
`__CANONICAL_HOST__`, `__CSP_NONCE__`) are filled by `src/routes/pages.js`.

## Getting found in search

1. Open <https://search.google.com/search-console> → **URL Inspection**.
2. Paste `https://yeswanthreddy7560-lab.github.io/steel-yard-ledger/` and choose
   **Request indexing**.
3. Search for the exact business name after a few days. A `github.io` address
   can be indexed and ranked, but a custom domain would rank better later.
4. For local "near me" searches, add the business to Google Business Profile
   with the same name used on the page.

No code change can guarantee a top position. Rankings come from relevance,
local signals, reviews and time.

## Why the old fly.dev address still shows the old page

Fly.io ended the free trial on this account and requires a credit card, so the
app cannot be redeployed for free. Its existing machine still serves the old
`views/welcome.html` template. The private catalogue and its `robots.txt`
rules are unchanged; nothing private is published on the free site.
