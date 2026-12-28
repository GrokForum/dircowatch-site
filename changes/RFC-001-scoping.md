# RFC-001: DIRCO Watch SA repository scoping

- **Date:** 28 Dec 2026
- **Environment:** DEV (repository seed on `main`)
- **Status:** SUCCEEDED (repository seeded)
- **Pre-change state:** new repository, no earlier commit.
- **Owner GO:** GO DW-ALL (t1429u, 28 Dec 2026), covering DW-3 (create repositories) and DW-4 (Wave 1 scope and zero-bias mandate).

## Goal

Create the DIRCO Watch SA repository and record its scope before any data or site code is added.

## Decisions recorded

- **Name and domain:** DIRCO Watch SA at dircowatch.grokforum.site.
- **Repositories:** `GrokForum/dircowatch-sa` for code, data and change records; `GrokForum/dircowatch-site` for the published static draft site.
- **Scope:** DIRCO as an institution. Profiles of individual politicians and procurement data stay with the sister watch sites and are linked rather than rebuilt.
- **Zero bias:** no editorialising; primary sources first; the whole record for each covered category and period; the department's own explanation beside each finding.
- **Label set:** Proven, Established, Alleged, Disputed, Not established.
- **Privacy:** the ten shared watch-site privacy rules are published word for word on the privacy page. Contact is privacy@grokforum.site.
- **Directorship disclosure:** no director name, registration number or physical address is published.
- **Draft rules:** DRAFT banner, `noindex, nofollow`, `robots.txt` `Disallow: /`. `changes/` stays in this repository and is never published.
- **Licences:** AGPL-3.0 for software, CC BY-SA 4.0 for editorial text and arrangement, `COMMERCIAL.md` for closed use.

## What changes (files)

- `README.md`, `LICENSE`, `LICENSE-DATA`, `COMMERCIAL.md`, `.gitignore`
- `changes/RFC-001-scoping.md`

## What stays

No data, pipeline or site content is added in this change. The site repository holds only a placeholder.

## Success

The repository exists with the files above, committed under the neutral project identity.

## Rollback

Git history. There is no earlier commit.

## Roadmap

| Wave | Output |
|---|---|
| Wave 1 | Source register; audits, budget, property, vacancies and performance; parliamentary oversight; leadership and missions abroad; method and privacy pages; draft site builder, gates and tests |
| Wave 2 | Media statements timeline; UN General Assembly votes; treaties; diplomatic disputes log; cross-links to sister watch sites |
