# AGENTS.md — BIRCO root site
Root GitHub Pages site for edgarbirlew-source. Holds `app-ads.txt` for BIRCO games (AdMob publisher pub-5250558350593664) and the BIRCO company site: home + division pages (/business/, /games/, /educational/, /life/), assets/, sitemap.xml, robots.txt.

## Rules
- Never delete or rename `app-ads.txt`; AdMob verification for all BIRCO games depends on it.
- app-ads.txt: add lines only for new ad networks Edgar approves.
- Company pages: product copy only from repo descriptions, existing site copy or the product's own site/store listing; link a product only if its URL returns 200, else "Coming soon". No tracking on kids pages (/games/, /educational/). Do not add a CNAME file until Edgar sets bircoinc.com DNS.
- Public repo: no secrets.

## Deployment & Railway
- Host: NOT Railway. GitHub Pages root site (static files from main). No build, start or env vars.
- AI agents: after pushing, check deploy status via the host's CLI/API or GitHub commit checks; never invent deployment settings not listed here.

## Store submissions (Edgar 2026-12-27)
There is already an App Store Submissions head. Do not submit to any store yourself. When your app is ready, write "READY FOR STORE SUBMISSION" at the top of your STATUS.md. The submissions head takes over from there.
