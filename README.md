# Virginia legislature: 2025 Regular Session (2025)

**A finished legislative session, archived.** 2025-01-08 to 2025-02-22 (OpenStates' dates).
Part of [Govbot](https://github.com/chihacknight/govbot), open, version-controlled
U.S. legislation data built from OpenStates scrapes (Chi Hack Night).

## What this repo is
One session's bills, scraped once after the session ended (2026-11-29), when Govbot moved to one
repo per session (Nov 2026). It was `govbot-data/va-2025` until it moved here; its git history is that
scrape. Nothing here is scraped again. Corrections are made as visible
commits until the repo is locked read-only.

| | |
|---|---|
| This session's data, with its full git history | this repo |
| The raw scrape it was built from | [govbot-archive/va-2025-scraper](https://github.com/govbot-archive/va-2025-scraper) |
| Current sessions | [govbot-data](https://github.com/govbot-data) |
| Where this data came from | [PROVENANCE.md](PROVENANCE.md) |

## Known gaps
- No bill text: every bill version links to lis.virginia.gov's bill-details page, which holds no text, so there was nothing to extract. Getting the text from Virginia's own text pages is later work, as a correction.
- 35 roll-call votes are missing: Govbot's formatter dropped each as a copy of another vote with the same bill, day, motion, chamber and counts, though each is a separately numbered roll call (e.g. HB 1595: Senate roll calls SV801 and SV804, both "Passed Senate with substitute", 39-0, on 2025-02-20). A fix to the formatter is in review; once it is merged they can be added as a correction.
- 2 bills in OpenStates' bulk export are not here: HR 885 and HR 886 (commending resolutions, 2025-04-03).

## Layout
`country:us/state:va/sessions/2025/bills/{bill id}/`
- `metadata.json`: the bill (title, sponsors, actions, versions, sources)
- `action_logs.jsonl`: one line per action. `first_seen` is when Govbot first scraped it (2026-11-29 for every action here: the session was scraped once, after it ended).
- `vote_event_logs.jsonl`: one line per roll call. A vote can appear more than once; the last line per `id` is the current one.

## Licence
Data: CC BY 4.0. Credit "Govbot (Chi Hack Night)".
