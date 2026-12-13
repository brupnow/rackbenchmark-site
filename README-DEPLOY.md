# RackBenchmark.com — 5-Minute Live Deploy Guide (Zero-Employee Static Stack)

## Option A: Fastest Live Launch (Cloudflare Pages Direct Upload — 3 Minutes)
1. Log into your personal Cloudflare account (free plan).
2. Add `rackbenchmark.com` to Cloudflare DNS -> copy Cloudflare's 2 nameservers -> paste them into GoDaddy DNS Settings for `rackbenchmark.com`.
3. In Cloudflare Dashboard -> Workers & Pages -> Create -> Pages -> "Upload assets".
4. Project name: `rackbenchmark` -> Drag and drop the unzipped contents of this folder (`index.html`, `styles.css`, `app.js`, `guides/`, `data/`, `methodology.html`, `llms.txt`, `robots.txt`, `sitemap.xml`).
5. Click Deploy -> Custom Domains -> Add `rackbenchmark.com` and `www.rackbenchmark.com` (free automatic SSL).

## Option B: GitHub Auto-Deploy (Recommended for Easy 2-Minute Updates)
1. Create a personal GitHub repository named `rackbenchmark-site`.
2. Upload these unzipped files to the root of the repo.
3. In Cloudflare Pages -> Connect to Git -> select `rackbenchmark-site` -> Framework preset: None -> Build output directory: `/` -> Save and Deploy.

## Wire Up Your 2 Tally.so Forms (2 Minutes)
1. Create Form #1 (Installer Self-Audit) and Form #2 (Buyer Project Scoping) in Tally using Doc 07 in your B2B Matchmaking Hub notebook.
2. Open `app.js` lines 5–6 and replace:
   - `TALLY_BUYER_MATCH_URL`
   - `TALLY_INSTALLER_VERIFY_URL`
   with your real Tally form URLs, then re-upload / push to GitHub.

## Day-1 Indexing (5 Minutes)
1. Submit `https://rackbenchmark.com/sitemap.xml` in Google Search Console.
2. Submit `https://rackbenchmark.com/sitemap.xml` in Bing Webmaster Tools (feeds ChatGPT & Copilot search).
