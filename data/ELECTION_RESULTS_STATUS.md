# Election results — public availability and provenance

**Snapshot date:** 2026-12-04  
**Status:** No complete polling-unit result dataset has been acquired for this repository.

## NEIS public results page

Source: https://neis.ng/results

The indexed page snapshot currently shows:
- Status: pending / validation in progress.
- Live feed: pending verification.
- It says parallel collation updates are temporarily held while analysts verify incoming data.
- It lists Presidential, Governorship, Senate, House of Representatives and State Assembly race categories.

The indexed page did not expose a complete candidate-by-candidate or polling-unit-by-polling-unit results table at capture time. Therefore this repository does not claim to contain NEIS's complete results.

## NEIS homepage examples

The indexed homepage references:
- 2026 Osun governorship: 30 LGAs, 332 wards, 3,763 polling units, with 89.8% reporting shown in the page snapshot.
- 2026 Ekiti governorship: 16 LGAs, 177 wards, 2,444 polling units.

These are coverage/example statements from the NEIS homepage, not a verified complete results dataset. They must not be interpreted as certified election outcomes.

## Official results source

INEC is the authority responsible for declaring official election results. For each election, preserve the distinction between:
- Official declared results and official collation documents.
- IReV polling-unit result-sheet uploads.
- Independent observer or party-agent submissions.
- NEIS parallel collation.
- Statistical projections or simulations.

Do not combine these source types into a single “official results” field.

## Required result-record provenance

Every future result row should carry:
- Election identifier, election date, state/LGA/ward/polling-unit identifiers.
- Office/race and constituency identifier.
- Candidate and party identifiers as published.
- Vote count exactly as shown in the source.
- Source type and original source URL/document identifier.
- Retrieval timestamp in UTC and dataset version.
- Image/document checksum where a source sheet is archived.
- Arithmetic validation status, comparison status, and reviewer/audit trail.
- Explicit labels for missing, disputed, corrected, estimated, or unverified records.

## Not included

No candidate totals, EC8A images, IReV uploads, party-agent reports, private Situation Room records, unpublished returns, or production database extracts have been copied into this public repository.