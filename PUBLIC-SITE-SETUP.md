# Public site setup

The page at `/` for visitors who are **not** signed in is now a real, indexable
public site instead of a sign-in gateway. Signed-in users still land on the
private catalogue, and the private routes remain blocked in `robots.txt`.

Files involved:

- `views/welcome.html` — public page content, SEO tags and structured data
- `public/public-site.css` — styles for the stock board, account steps, FAQ and contact
- `src/routes/pages.js` — serves the page and fills the generated tokens
- `src/routes/seo.js` — generated `robots.txt` and `sitemap.xml`

## 1. Replace the placeholders

Open `views/welcome.html` and replace **every** occurrence of these tokens with
your real details. They appear both in the visible page and inside the JSON-LD
structured-data block — replace them in both places.

| Token | What to put there | Example |
| --- | --- | --- |
| `__BUSINESS_NAME__` | Trading name | Sai Hardware Items |
| `__CITY__` | Town/city you serve | Vijayawada |
| `__REGION__` | State | Andhra Pradesh |
| `__ADDRESS__` | Yard street address | 12 Main Road, Industrial Estate |
| `__POSTAL_CODE__` | PIN code | 520001 |
| `__PHONE__` | Phone number as shown to customers | +91 98765 43210 |
| `__PHONE_DIGITS__` | Same number, digits only, for the `tel:` link | +919876543210 |
| `__EMAIL__` | Contact email | counter@example.com |
| `__LATITUDE__` | Yard latitude | 16.5062 |
| `__LONGITUDE__` | Yard longitude | 80.6480 |
| `__OPEN_TIME__` | Opening time, 24-hour | 09:00 |
| `__CLOSE_TIME__` | Closing time, 24-hour | 18:00 |

**Do not edit** `__CANONICAL_ORIGIN__`, `__CANONICAL_HOST__` or `__CSP_NONCE__`.
The server fills those at request time from `CANONICAL_HOST` / `CANONICAL_ORIGIN`.

> `src/routes/pages.js` reads `welcome.html` once when the server starts.
> **Restart the server after editing the file**, or you will keep seeing the old page.

The codebase's style sheet header refers to the business as *Sai Hardware Items*.
If that is correct, use it for `__BUSINESS_NAME__`.

## 2. Check the page

- Visit `/` in a private/incognito window — you should see the public site, not the sign-in page.
- View source and confirm no `__...__` tokens remain.
- Run the page through Google's [Rich Results Test](https://search.google.com/test/rich-results)
  to confirm the local-business and FAQ structured data are valid.
- Submit `https://steel-yard-ledger.fly.dev/sitemap.xml` in Google Search Console.

## 3. What actually makes it rank

No code change can put a site at the top of search results. Rankings are decided
by Google/Bing from relevance, authority and local signals. Do these things too:

1. **Create a Google Business Profile** for the yard. This is the biggest factor for
   "near me" and city searches on mobile. Use the exact same name, address and phone
   number on the profile and on this page.
2. **Get reviews** from trade customers with links to the profile.
3. **List the business in local directories** with identical name/address/phone details.
4. **Use a custom domain** instead of `steel-yard-ledger.fly.dev`, then set
   `CANONICAL_HOST` and `CANONICAL_ORIGIN` in the environment and redeploy.
5. **Add real content over time** — product guides, size/weight tables, buying advice.
   Search engines reward pages that answer specific questions.
6. **Be patient.** New sites normally take weeks to months to gain stable rankings.

## 4. Keep the private data private

The public page deliberately contains **no prices, no customer names and no stock
counts**, and links to the sign-in/request pages only. Do not paste live ledger
data onto the public page. The private catalogue keeps its `noindex` tag, and
`/admin`, `/catalogue`, `/customers`, `/orders` and `/api/` stay disallowed in
`robots.txt`.
