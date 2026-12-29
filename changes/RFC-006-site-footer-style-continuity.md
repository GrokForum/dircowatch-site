# RFC-006: DIRCO Watch SA site footer style continuity

- **Environment**: DEV (branch `style/footer-licence-lines`, draft pull request; merge and publish gated)
- **Source repo commit**: `GrokForum/dircowatch-sa` `4795f2a4d09e53ef9b9ee3286ddb8608b0cb2795` (RFC-006)
- **Rollback SHA**: `2cf24d1b0bebe627a9b2e8687c885e54ca1c34b0` (RFC-005 on `main`)

## Goal
Rebuild the static draft site output from `dircowatch-sa` RFC-006 so every published HTML page (including `404.html`) carries the Watch network directory link, the `Software: AGPL-3.0. Data and text: CC BY-SA 4.0.` licence line, and the full E&OE methodology and retraction notice.

## What stays
- `CNAME`, `robots.txt` (`Disallow: /`), `_config.yml` (excluding `changes/` and `README.md`), `LICENSE`, `LICENSE-DATA`, `COMMERCIAL.md`, `README.md`, `<meta name="robots" content="noindex, nofollow">`, and the DRAFT banner remain intact.

## Rollback
Git revert of the merge commit on `main` restores `2cf24d1b0bebe627a9b2e8687c885e54ca1c34b0`.
