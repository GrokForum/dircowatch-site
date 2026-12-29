# RFC-004: DIRCO Watch SA site, Wave 2 first slice (statements and UN votes pages)

- **Date:** 29 Dec 2026
- **Environment:** DEV (branch `rfc/004-site-wave2`, draft pull request). The matching code and data branch is `rfc/004-wave2` in `GrokForum/dircowatch-sa`.
- **Status:** DRAFT, pending review. Merging and publishing need review and a separate owner GO.
- **Pre-change commit:** `07e0ef26` (`main`, RFC-003 site squash merge).
- **Request:** owner build GO of 29 Dec 2026 (02:12 SAST) for Wave 2 of DIRCO Watch SA.

## Goal

Publish, as a draft, the site output of RFC-004 in `GrokForum/dircowatch-sa`: the statements timeline and the UN General Assembly votes page.

## Changes

The built site from `GrokForum/dircowatch-sa` branch `rfc/004-wave2` is copied in with `pipeline/sync_site.py`, which keeps `.git`, `CNAME`, `LICENSE`, `LICENSE-DATA`, `COMMERCIAL.md`, `README.md`, `_config.yml` and `changes/`.

- New `statements/index.html`: 114 DIRCO media statements and joint communiqués from 3 January 2026 to 28 December 2026, each linked to its post page, with attached PDFs linked where the post publishes the statement only as a PDF.
- New `votes/index.html`: 288 recorded General Assembly votes at the 80th and 81st sessions with South Africa's position, a summary of positions, and the source of each row.
- `index.html`: home page lists both new pages. The navigation on every page links both.
- `sources/index.html`: Wave 2 sources added; the "wave2" label reads "Wave 2".
- `method/index.html`: selection rules for statements and UN votes.
- `llms.txt`, `sitemap.xml` and `manifest.json`: both new pages listed; `data_as_of` 2026-12-29.
- This record is added to `changes/`.

## What stays

`CNAME`, `robots.txt` (`Disallow: /`), `_config.yml` (keeps `changes/` and `README.md` off the published site), `LICENSE` (AGPL-3.0), `LICENSE-DATA` (CC BY-SA 4.0), `COMMERCIAL.md`, `README.md`, the earlier records in `changes/`, the DRAFT banner, `noindex, nofollow` on every page, and the "retracted" footer notice. Nothing is merged or published by this change.

## Success

The site gate in `GrokForum/dircowatch-sa` passes on the build; every HTML page has `noindex, nofollow`, the DRAFT banner and the "retracted" footer; `robots.txt` is `Disallow: /`; `changes/` is intact; review_kit and gitleaks are clean.

## Rollback

Close the draft pull request, or revert the merge commit. Git history is the rollback. No `.bkp` files.
