# RFC-005: DIRCO Watch SA site, spending page

- **Date:** 29 Dec 2026
- **Environment:** DEV (branch `rfc/005-site-spending`, draft pull request). The matching code and data branch is `rfc/005-spending` in `GrokForum/dircowatch-sa`.
- **Status:** DRAFT, pending review. Merging and publishing need review and a separate owner GO.
- **Pre-change commit:** `8626309e` (`main`, RFC-004 site squash merge).
- **Request:** owner request of 29 Dec 2026 (03:56 SAST) for a DIRCO Watch breakdown of travel and other expenditure, including what it costs to host a summit or travel to one.

## Goal

Publish, as a draft, the site output of RFC-005 in `GrokForum/dircowatch-sa`: the spending page for travel, summits and other expenditure.

## Changes

The built site from `GrokForum/dircowatch-sa` branch `rfc/005-spending` is copied in with `pipeline/sync_site.py`, which keeps `.git`, `CNAME`, `LICENSE`, `LICENSE-DATA`, `COMMERCIAL.md`, `README.md`, `_config.yml` and `changes/`.

- New `spending/index.html`: DIRCO spending by financial year from 2020/21 to 2025/26 (final appropriation, actual expenditure, travel and subsistence split into local and foreign, operating leases, consultants, catering, venues and facilities, and transfers to foreign governments and international organisations), published figures for summits hosted (G20 2025, BRICS 2023, SADC 2026), reported travel to summits and missions abroad, and items not published. Every figure links its source and reference and is labelled with its amount type.
- Every page: the navigation gains "Spending".
- `index.html`: home page lists the spending page; the sources count is 54.
- `sources/index.html`: 17 sources added, with the use label "Spending".
- `method/index.html`: spending selection rule.
- `llms.txt`, `sitemap.xml` and `manifest.json`: the new page listed; the manifest records the spending dataset.
- This record is added to `changes/`.

## What stays

`CNAME`, `robots.txt` (`Disallow: /`), `_config.yml` (keeps `changes/` and `README.md` off the published site), `LICENSE` (AGPL-3.0), `LICENSE-DATA` (CC BY-SA 4.0), `COMMERCIAL.md`, `README.md`, the earlier records in `changes/`, the DRAFT banner, `noindex, nofollow` on every page, and the "retracted" footer notice. Nothing is merged or published by this change.

## Success

The site gate in `GrokForum/dircowatch-sa` passes on the build; every HTML page has `noindex, nofollow`, the DRAFT banner and the "retracted" footer; `robots.txt` is `Disallow: /`; `changes/` is intact; review_kit and gitleaks are clean.

## Rollback

Close the draft pull request, or revert the merge commit. Git history is the rollback. No `.bkp` files.

## Addition: named G20 sponsors (29 Dec 2026)

- **Pre-change commit:** `f1f97f6bdfde71c3d46f67a2a17378c347aa9b83` (previous head of `rfc/005-site-spending`).
- `spending/index.html`: the G20 figures are followed by a table of 40 named G20 sponsorship entries for 2025/26 (cash and in-kind) and a comparison with the total reported in the reply to NW97. BRICS and SADC figures follow.
- `method/index.html` and `manifest.json`: updated for the sponsor source and the changed dataset.
- Rollback: revert the commit that adds this change. Everything listed under "What stays" above is unchanged.
- **Correction (29 Dec 2026):** `spending/index.html` now attributes the excluded R60,000 "Various" in-kind entry to Cotonou instead of Conakry and states that the difference from the NW97 total includes the R1,968,000 in excluded entries; `manifest.json` has the updated data checksum.
