# Provenance: Texas 89th Legislature (2025)

This repo is the archive of one finished legislative session: **Texas 89th Legislature (2025)**
(OpenStates session id `89R`, 2025-01-10 to 2025-06-02). It holds only that session's folder:

    country:us/state:tx/sessions/89R/

| | |
|---|---|
| Bills | 11,503 |
| Bills with roll-call votes | 2,443 |
| Roll-call votes | 9,407 |
| Bills with extracted text | 11,503 |
| Checked against | OpenStates' bulk export (generated 2025-09-07): 11,503 bills, every one here. 6,025 of its 6,471 roll-call votes match; of the other 446, 211 are empty (0-0) records, 233 are House tallies filed under the Senate (more than 31 voting), and 2 are House votes not here (see Known gaps). This repo has 9,407 votes |
| Scraped | run [47579575842](https://github.com/govbot-archive/tx-89r-scraper/actions/runs/47579575842), 2026-12-06, on Govbot's home runner (Ida): OpenStates' `tx` scraper, `bills votes` |
| Raw scrape | [`govbot-archive/tx-89r-scraper`](https://github.com/govbot-archive/tx-89r-scraper) @ [`15c0d1fd`](https://github.com/govbot-archive/tx-89r-scraper/tree/15c0d1fdbec82a9375a6ef3e50f6e1f4dc5deb17) |
| Formatted | run [47596031893](https://github.com/govbot-archive/tx-89r/actions/runs/47596031893), Govbot's formatter (`actions/format`) at [`d97330d3`](https://github.com/chihacknight/govbot/tree/d97330d33aa0b18310df2d608976d927a922477a) |
| Moved here | 2026-12-06: this repo from `govbot-data/tx-89r`, the scraper repo from `govbot-openstates-scrapers/tx-89r-scraper` |

**How it was built**

- Govbot's `jurisdictions.yml` listed this session as a one-off pair ([chihacknight/govbot#437](https://github.com/chihacknight/govbot/pull/437)); `jurisdictions.py apply`
  created `govbot-openstates-scrapers/tx-89r-scraper` and `govbot-data/tx-89r`.
- One manual scrape ran after the session had ended, and the formatter wrote its bills into the repo.
  `first_seen` says when Govbot saw an item, not when it happened (every action and vote carries its own date):
  2026-12-06 throughout.
- The extract-text workflow then downloaded each bill's text and extracted it into `files/`.
- Before the move, `.github/workflows/` was removed from this repo and the scraper repo, so nothing runs in
  either any more. Both moved to govbot-archive with their full git history.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
