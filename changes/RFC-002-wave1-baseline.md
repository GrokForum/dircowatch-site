# RFC-002: DIRCO Watch SA Wave 1 baseline

- **Date:** 28 Dec 2026
- **Environment:** DEV (branch `rfc/002-wave1-baseline`, draft PR)
- **Status:** SUCCEEDED (merged and published; see Close-out)
- **Pre-change commit:** `bbc9ca414d35bec9fa14e79cd77a3c37daf3f1b5`
- **Owner GO:** GO DW-ALL (t1429u, 28 Dec 2026), covering DW-4 (Wave 1 scope and zero-bias mandate). Merging and publishing need a separate GO.

## Goal

Build the Wave 1 baseline for DIRCO Watch SA from verified primary sources, with a draft site builder and fail-closed gates.

## Scope

1. **Source register** (`data/sources.json`): 22 sources checked on 28 Dec 2026. 19 are reachable and 3 are unavailable, each with the technical reason.
2. **Audits, budget, property, vacancies and performance** (`data/audits_budget.json`): 8 findings from the DIRCO Annual Report 2025/26, each beside the department's own account; programme expenditure for 2025/26; the Vote 6 allocation from the 2026 Estimates of National Expenditure; all 34 annual performance targets for 2025/26; consular case breakdown; examples of diplomatic and service activity.
3. **Parliamentary oversight** (`data/oversight.json`): all 29 committee meetings listed by PMG from 1 Jan 2026 to 28 Dec 2026, and all 42 questions to the Minister listed by PMG from 1 Nov 2026 to 28 Dec 2026.
4. **Leadership** (`data/leadership.json`): the 4 office holders on DIRCO's leadership page.
5. **Missions abroad** (`data/missions.json`): 201 entries and 203 mission listings from DIRCO's 24 South African Representation Abroad pages. Only the head of each mission is kept. Phone numbers, email addresses, street addresses and junior staff are not copied.
6. **Draft site**: home, `/audits/`, `/oversight/`, `/leadership/`, `/missions/`, `/sources/`, `/method/`, `/privacy/`, plus `robots.txt`, `sitemap.xml`, `llms.txt`, `manifest.json` and `assets/site.css`.

## Zero-bias selection rule

For each covered category and period, every item in the source is included. Findings are shown beside the department's own account. Every record carries a source link and one of the five fact labels. The diplomatic and service activity list is a set of examples and is described as such on the method page.

## Files

- `data/sources.json`, `data/audits_budget.json`, `data/oversight.json`, `data/leadership.json`, `data/missions.json`
- `pipeline/dw_common.py`, `pipeline/data_schemas.py`, `pipeline/popia_gate.py`, `pipeline/build_site.py`, `pipeline/site_gate.py`
- `pipeline/parse_missions.py`, `pipeline/mission_cities.json`, `pipeline/parse_leadership.py`, `pipeline/banned_terms.sha256`
- `tests/`, `pytest.ini`, `requirements.txt`
- `README.md`, `STATUS.md`, `LICENSE-DATA` (path list only), this record

## Gates

- `pipeline/popia_gate.py`: schema checks, reconciliation of totals, source references, and scans for identity numbers, phone numbers, email addresses, contact labels, local paths and internal names. Checks that the ten privacy rules are unchanged.
- `pipeline/build_site.py`: refuses to build if the data gate fails.
- `pipeline/site_gate.py`: `noindex, nofollow`, DRAFT banner, `robots.txt` `Disallow: /`, no `changes/` in the output, well-formed HTML, valid JSON and XML, working internal links and expected external hosts.

## What stays

`LICENSE`, `COMMERCIAL.md`, `.gitignore` and `changes/RFC-001-scoping.md` are unchanged. At the time of writing, nothing was merged or published and the site repository kept its placeholder. See Close-out for what followed.

## Success

`python pipeline/popia_gate.py data`, `python pipeline/build_site.py build/site`, `python pipeline/site_gate.py build/site` and `python -m pytest -q` all pass, and negative tests show each gate fails when its rule is broken.

## Rollback

Revert the merge commit. Git history is the rollback.

## Notes on the sources

- The published Annual Report PDF ends at page 275. Part F, listed in its contents as the Auditor-General's report and the annual financial statements, is not in the file. Audit findings are cited from the Audit Committee report.
- The overall count of 32 of 34 targets comes from the Minister's reply to NW4747. Each target is linked to its Annual Report page.
- Mission cities are taken only where a reviewed place name appears in that mission's listing. Four listings have no city.
- The missions list repeats some missions under international organisations. They are kept as listed.

## Seen, not touched

- No geography-key pin is added, because this dataset has no South African province or municipality keys.

## Close-out

- Pull request #1 (`rfc/002-wave1-baseline`), bound head `a524253051abc77a5b97264d649722c9bc9f697b`.
- Reviewer A: PASS_WITH_CONCERNS, 0 must-fix.
- Independent second reviewer: PASS_WITH_CONCERNS, 0 must-fix.
- Owner merge and publish GO: GO DW-PR1, 28 Dec 2026.
- Squash-merged to `main` as `89b737d5c738ab4b5988d68b0e12df9217c7f773`.
- Initial site publish: `GrokForum/dircowatch-site` `a016a142c9b72ddf646db1e8f488cc9a95f95c93` (the site repository no longer keeps its placeholder).
- HTTPS on `dircowatch.grokforum.site` live and enforced at `GrokForum/dircowatch-site` `6824ec37`, with a Let's Encrypt certificate through 2027-03-28.
- Pre-directory tidy-up items are handled in `changes/RFC-003-pre-directory-tidy-up.md`.
