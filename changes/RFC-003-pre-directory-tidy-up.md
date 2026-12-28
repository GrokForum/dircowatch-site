# RFC-003: DIRCO Watch SA pre-directory tidy-up

- **Date:** 28 Dec 2026
- **Environment:** DEV (branch `rfc/003-pre-directory-tidy-up`, draft pull request). The matching site-repository branch is `rfc/003-site-tidy-up` in `GrokForum/dircowatch-site`.
- **Status:** DRAFT, pending review. Merging and publishing need review and a separate owner GO.
- **Pre-change commit:** `89b737d5c738ab4b5988d68b0e12df9217c7f773` (`main`, RFC-002 squash merge).
- **Request:** owner direction of 28 Dec 2026 to continue with the roadmap, following the independent pre-directory inspection of 28 Dec 2026 (verdict NEEDS_TIDY_UP).

## Goal

Clear the tidy-up items found by the pre-directory inspection before DIRCO Watch SA is listed on `watch.grokforum.site`. The HTTPS blocker found by the inspection is already resolved: the custom domain serves a valid Let's Encrypt certificate (through 2027-03-28), HTTPS is enforced, and `http://` returns 301 to `https://`.

## Changes

1. **Footer notice.** `pipeline/build_site.py`: the footer now reads "E&OE. Findings are subject to the source data. Report errors to privacy@grokforum.site; confirmed errors will be retracted." (was "corrected"), matching the owner rule t70u and the shared site kit RFC-WD-006. `pipeline/site_gate.py` fails if any HTML page lacks the notice or still says "confirmed errors will be corrected".
2. **Manifest cadence.** `manifest.json` gains `"cadence_days": null`, because no refresh routine is scheduled yet. It becomes a positive whole number once a routine is live. The site gate fails if `cadence_days` is missing or is anything other than `null` or a positive whole number.
3. **Custom 404 page.** `pipeline/build_site.py` writes `404.html` with the same head (`noindex, nofollow`, CSP), DRAFT banner, navigation and footer notice as every other page, and a "Back to the home page" link to `/`. The site gate requires `404.html`, checks it like every other page, and checks the link back to `/`. `404.html` is not added to `sitemap.xml` or to the manifest `pages` list.
4. **Read-only CI.** `.github/workflows/ci.yml` runs on pull requests and pushes to `main`: data gate, site build, site gate and pytest. Actions are pinned to full commit SHAs, `permissions: contents: read`, checkout with `persist-credentials: false`, no secrets, no publish and no push.
5. **Publish sync keeps repository files.** New `pipeline/sync_site.py` copies a built site into the site repository checkout and never deletes or overwrites `.git`, `CNAME`, `LICENSE`, `LICENSE-DATA`, `COMMERCIAL.md`, `README.md`, `_config.yml` or `changes/`. It refuses a source that is not a built site and a destination that is not a git checkout. The earlier sync script kept only `.git` and `CNAME`, so it would have deleted the governance files added to the site repository.
6. **Records.** `STATUS.md` and `changes/RFC-002-wave1-baseline.md` now record the Wave 1 close-out (see below). This record and a `STATUS.md` row are added.
7. **Tests.** `tests/test_site.py` adds checks for the footer notice on all nine HTML files, the custom 404 page, `cadence_days`, negative cases for each new gate rule, and the sync keep-list.

## Wave 1 close-out facts recorded

- Pull request #1 (`rfc/002-wave1-baseline`), bound head `a524253051abc77a5b97264d649722c9bc9f697b`.
- Reviewer A: PASS_WITH_CONCERNS, 0 must-fix.
- Independent second reviewer: PASS_WITH_CONCERNS, 0 must-fix.
- Owner merge and publish GO: GO DW-PR1, 28 Dec 2026.
- Squash-merge commit on `main`: `89b737d5c738ab4b5988d68b0e12df9217c7f773`.
- Initial site publish: `GrokForum/dircowatch-site` `a016a142c9b72ddf646db1e8f488cc9a95f95c93`.
- HTTPS live and enforced: `GrokForum/dircowatch-site` `6824ec37`, Let's Encrypt certificate through 2027-03-28.

## Site repository

`GrokForum/dircowatch-site` branch `rfc/003-site-tidy-up` receives the rebuilt output (`404.html`, updated footer, updated `manifest.json`) and adds `LICENSE` (AGPL-3.0), `LICENSE-DATA` (CC BY-SA 4.0), `COMMERCIAL.md`, `README.md`, `changes/` and `_config.yml`. `_config.yml` excludes `changes/` and `README.md` from the published site, following the CrimeWatch SA and PoliticianWatch SA site repositories, so `/changes/` stays 404 on the live site. `CNAME` and `robots.txt` are unchanged.

## What stays

All data files, the ten privacy rules on the privacy page, `noindex, nofollow` on every page, `robots.txt` `Disallow: /`, the DRAFT banner, the CSP, `changes/` in the repository, and the licences. Nothing is merged or published by this change.

## Success

`python pipeline/popia_gate.py data`, `python pipeline/build_site.py build/site`, `python pipeline/site_gate.py build/site` and `python -m pytest -q` pass; negative tests show the site gate fails when the footer notice, the 404 page or `cadence_days` is broken; review_kit and gitleaks are clean.

## Rollback

Close the draft pull requests, or revert the merge commits. Git history is the rollback. No `.bkp` files.

## Seen, not touched

- The inspection's nice-to-have items are left for a later change: E&OE in `<abbr>` markup, a licence line and Watch-network backlink in the footer, meta description, canonical link, favicon, and sideways scrolling for wide tables on phones.
- `site_id` stays `dircowatch-sa`, as on the other newer sites.
- The inspection's open question on honorary consuls (privacy rule 1) is not a finding and is not changed here.
- Branch protection on `main` is a repository setting, not a code change.
