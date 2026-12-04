# Public election geography and results data

This directory is reserved for **public, source-attributed, non-personal election reference data**.

## What is currently committed

- [Nigeria geography register overview](NIGERIA_GEOGRAPHY_REGISTER.md)
- [Election results availability and provenance](ELECTION_RESULTS_STATUS.md)

## What is not yet committed

The repository does **not** currently contain the complete 176,846-row polling-unit register, all 8,809 ward names, all 774 LGA records, official polling-unit result sheets, candidate result rows, or scanned EC8A forms. The public pages and search results consulted so far provide national counts and selected examples, not the complete underlying datasets.

## Data acceptance rules

1. Record the publisher, source URL, retrieval date, geographic scope, election date, and version for every dataset.
2. Preserve original source files unchanged and calculate SHA-256 checksums.
3. Keep normalized/cleaned data separate from original source files.
4. Retain source identifiers and original spelling; never silently merge similarly named wards or polling units.
5. Distinguish official INEC declarations, IReV uploads, observer/agent submissions, projections, and independent parallel collation.
6. Mark missing, disputed, estimated, stale, and unverified values explicitly.
7. Do not include voter names, PVC/NIN details, phone numbers, private observer identities, credentials, tokens, or other personal/operational records.
8. Do not place confidential records, production database dumps, or private keys in this public repository.

## Suggested normalized hierarchy

`states` → `lgas` → `wards` (registration areas) → `polling_units`

Election results should be stored separately and reference a stable polling-unit identifier plus an election/race identifier. A result record should include candidate/party, votes, source document reference, source type, verification status, and provenance metadata.

## Important

A national total is not a substitute for the underlying rows. Never generate synthetic rows to make a dataset appear complete.