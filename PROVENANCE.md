# Provenance: Virginia 2025 Regular Session

This repo is the archive of one finished legislative session: **Virginia 2025 Regular Session**
(OpenStates session id `2025`, 2025-01-08 to 2025-02-22). It holds only that session's folder:

    country:us/state:va/sessions/2025/

| | |
|---|---|
| Bills | 3,510 |
| Bills with roll-call votes | 1,792 |
| Roll-call votes | 8,933 |
| Bills with extracted text | 0 |
| Checked against | OpenStates' bulk export (generated 2025-12-26): 3,512 bills, of which this repo has 3,510 (see Known gaps). 8,891 of the export's 9,727 roll-call votes match. The rest come from a different scraper: the export from OpenStates' newer `bills` scraper, this repo from `csv_bills`, which also records action-like entries (voice votes, "Passed by for the day") |
| Scraped | run [46284631134](https://github.com/govbot-archive/va-2025-scraper/actions/runs/46284631134), 2026-11-29, on a GitHub-hosted runner through Govbot's proxy: OpenStates' `va` scraper, `csv_bills` |
| Raw scrape | [`govbot-archive/va-2025-scraper`](https://github.com/govbot-archive/va-2025-scraper) @ [`fe6fbd47`](https://github.com/govbot-archive/va-2025-scraper/tree/fe6fbd47b40ea02a16b6bc339e5e739fd2660d27) |
| Formatted | run [46284787950](https://github.com/govbot-archive/va-2025/actions/runs/46284787950), Govbot's formatter (`actions/format`) at [`c254de99`](https://github.com/chihacknight/govbot/tree/c254de996cd164a123d0a7739968c4c5d13cc50a) |
| Moved here | 2026-12-06: this repo from `govbot-data/va-2025`, the scraper repo from `govbot-openstates-scrapers/va-2025-scraper` |

**How it was built**

- Govbot's `jurisdictions.yml` listed this session as a one-off pair ([chihacknight/govbot#337](https://github.com/chihacknight/govbot/pull/337)); `jurisdictions.py apply`
  created `govbot-openstates-scrapers/va-2025-scraper` and `govbot-data/va-2025`.
- One manual scrape ran after the session had ended, and the formatter wrote its bills into the repo.
  `first_seen` says when Govbot saw an item, not when it happened (every action and vote carries its own date):
  2026-11-29 throughout.
- The extract-text workflow then ran, but found no text it could extract (see Known gaps in README.md).
- Before the move, `.github/workflows/` was removed from this repo and the scraper repo, so nothing runs in
  either any more. Both moved to govbot-archive with their full git history.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
