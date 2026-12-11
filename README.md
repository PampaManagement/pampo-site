# pampo.app

The Pampo waitlist page, served at https://pampo.app by GitHub Pages (branch `main`, root folder).

- `index.html` is the whole page (plain HTML, no build). A push to `main` publishes it in about a minute.
- It talks to the Pampo Supabase project only through the public functions `waitlist_count`, `waitlist_join`, `waitlist_update` and `waitlist_status`. The key in the page is the public anon key; the `waitlist` table itself has no grants.
- `CNAME` keeps the custom domain. DNS is at Namecheap: four A records for `@` (185.199.108.153, .109.153, .110.153, .111.153) and `www` as a CNAME to `pampamanagement.github.io.`. Do not touch the MX, TXT and Resend records there.
- `404.html` sends any other path (old `/waitlist/?r=...` links included) to `/`, keeping the `?`.
- Never submit the form on the live page to test it: it writes a real row.
