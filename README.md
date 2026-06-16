# manatee-fl-intel

Daily-refreshed real-estate distress lead intelligence for **Manatee County, FL**.
Static dashboard (GitHub Pages). Built by the Xcerebro County Intelligence Harness.

- `index.html` — dashboard (CLIENT / OPERATOR views, filter by signal / status / confidence)
- `data/leads.json` — matched + enriched lead payload (aggregator output + display join)

## Sources (6 primary event sources)
clerk_official_records · court_civil · court_probate · court_eviction · sheriff_sales
(RealForeclose) · tax_collector (county-held certificates) — enriched by the Property
Appraiser (ArcGIS REST).

## Refresh
`python pipeline/refresh.py --push` (re-run scrapers -> translators -> aggregator ->
dashboard -> verify -> commit/push). See DEPLOY_INSTRUCTIONS.md for first-time setup.

## Privacy
Contains owner names + mailing addresses (public county records). Repo is PRIVATE; share the
live URL only with authorized clients.
