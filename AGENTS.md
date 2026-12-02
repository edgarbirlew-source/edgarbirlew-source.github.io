# AGENTS.md — BIRCO root site
Root GitHub Pages site for edgarbirlew-source. Holds only `app-ads.txt` for BIRCO games (AdMob publisher pub-5250558350593664).

## Rules
- Never delete or rename `app-ads.txt`; AdMob verification for all BIRCO games depends on it.
- Add lines only for new ad networks Edgar approves. No other content.
- Public repo: no secrets.

## Deployment & Railway
- Host: NOT Railway. GitHub Pages root site; only `app-ads.txt` is served. No build, start or env vars.
- AI agents: after pushing, check deploy status via the host's CLI/API or GitHub commit checks; never invent deployment settings not listed here.
