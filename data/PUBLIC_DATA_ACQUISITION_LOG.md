# Public data acquisition log

**Checked:** 2026-12-04  
**Repository:** https://github.com/Akhbaraly01/Election-  
**Purpose:** Track public election reference material that can safely be archived with source attribution.

## NEIS methodology — voter-register baseline

Source: https://polls.neis.ng/methodology

The public methodology page describes a 2023 polling-unit registered-voter baseline, state-level reconciliation, and a counts-only CSV/JSON release with SHA-256 checksums. It states that the release excludes names, photographs, addresses, and voter identifiers.

At the time of this check, the indexed page displayed the heading “Download the data” and the table headings, but no actual CSV/JSON file rows, filenames, download URLs, or checksum manifest. The page says the files appear once the release has been built and identifies a generator path, `tools/export_register_baseline_release.php`.

**Acquisition result: NOT AVAILABLE FROM THE PUBLIC PAGE SNAPSHOT.** No data files were fabricated or inferred. Recheck the page for actual downloadable assets before attempting an acquisition.

## Public results

Source: https://neis.ng/results

The indexed public results page has previously displayed a “Live Feed Pending Verification” state rather than a complete machine-readable results release. A public-facing result page or chart is not proof that a full downloadable polling-unit dataset exists.

**Acquisition result: NO COMPLETE PUBLIC RESULTS DATASET VERIFIED.** Do not treat projection scenarios, demonstration content, or pending/unverified feeds as actual election returns.

## Public geography sources

- NEIS methodology: https://polls.neis.ng/methodology
- NEIS homepage: https://neis.ng/
- Nigeria Open Data polling-unit directory: https://www.nigeriaopendata.com/elections/polling-units
- INEC polling-unit locator: https://www.inecnigeria.org/polling-units/

The public pages report national geography counts, but this check did not establish a downloadable, complete, authoritative file containing every state, LGA, ward, and polling-unit row with stable identifiers. A hierarchy count is not a substitute for the underlying register.

**Acquisition result: SUMMARY COUNTS ARCHIVED; FULL ROW-LEVEL REGISTER NOT YET ACQUIRED.**

## Rules for future acquisition

1. Use only publicly downloadable datasets or documented public APIs whose terms permit the intended access and redistribution.
2. Do not scrape a portal where its terms prohibit automated collection or bulk copying.
3. Do not request, upload, or commit voter names, photographs, PVC details, addresses, contact information, credentials, or private observer/agent records.
4. Keep public aggregate counts separate from individual-level records.
5. Preserve the original filename, source URL, retrieval date, licence/terms, SHA-256 checksum, and any source-provided version.
6. Validate file structure and checksums before committing. Never fill missing rows with guesses.
7. Clearly label projections, simulations, test fixtures, and unverified reports so they cannot be mistaken for official results.
8. Because this repository is public, do not commit plaintext confidential material with the intention of encrypting it later. Encryption after a public commit does not erase the plaintext from Git history, forks, or caches.

## Current status

| Dataset | Status |
|---|---|
| NEIS public page snapshots | Archived as text summaries |
| National geography summary counts | Archived with provenance caveats |
| Complete state/LGA/ward/PU row-level register | Not acquired |
| 2023 counts-only voter baseline CSV/JSON | No public download file verified |
| Complete polling-unit election returns | No complete public dataset verified |
| Private Situation Room / agent submissions | Excluded from this public repository |
| Production database and source code | Not supplied or mirrored |

This log records what was visible during the stated check; it is not a claim that no files exist elsewhere or that future releases will remain unavailable.
