# Deploy Instructions — manatee-fl-intel (operator-gated)

The build is staged and verified. The remaining steps require GitHub actions the autonomous
build cannot take (no `gh` CLI installed; creating a repo + enabling Pages + publishing PII
are operator decisions). Run these once.

## 0. Privacy decision (READ FIRST)
`data/leads.json` contains ~700 homeowner names and mailing addresses from public county
records. GitHub Pages serves the site PUBLICLY by URL even from a private repo (unless you
have GitHub Enterprise private Pages). Decide: publish publicly, or keep client access
gated (Enterprise / a password-gated host / share the JSON directly). Do not proceed until
this is settled.

## 1. Create the private repo (operator)
    # via web: https://github.com/new  -> owner xcerebroai, name manatee-fl-intel, PRIVATE
    # or, if you install gh:
    gh repo create xcerebroai/manatee-fl-intel --private

## 2. Publish the staged site
    cd runs/manatee_fl/build/deploy
    git init -b main
    git remote add origin https://github.com/xcerebroai/manatee-fl-intel.git
    git add -A
    git commit -m "build: manatee-fl-intel initial | leads=704 | sources=6/6 ok"
    git push -u origin main

## 3. Enable GitHub Pages
    Settings -> Pages -> Source "Deploy from a branch" -> Branch main / root -> Save.
    Live URL: https://xcerebroai.github.io/manatee-fl-intel/  (first deploy 1-3 min)

## 4. (Optional) automation — deferred
    Daily refresh + watchdog (scripts/daily_refresh.xml, watchdog) and Telegram alerts per
    06_deployment.md require: a real refresh.py wired to the scrapers, stored Task Scheduler
    credentials, and .env secrets. Not generated in this run — the scrapers/translators/
    aggregator/dashboard scripts under runs/manatee_fl/build/ are the pieces a refresh.py
    would orchestrate.

## Why this is staged, not pushed
- No `gh` CLI in the build environment; the target repo manatee-fl-intel does not exist.
- The current git remote is the FRAMEWORK repo (xcerebro-county-intel) — county PII must not
  be pushed there.
- Publishing PII externally is hard to reverse (CDN/caches/indexing) and needs your explicit go.
