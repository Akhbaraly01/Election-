# Public election geography and results data

This directory is reserved for **public, source-attributed, non-personal election reference data**.

## Current records

- [Nigeria geography register overview](NIGERIA_GEOGRAPHY_REGISTER.md)
- [Election results availability and provenance](ELECTION_RESULTS_STATUS.md)
- [Public data acquisition log](PUBLIC_DATA_ACQUISITION_LOG.md)
- [Additional public source register](ADDITIONAL_PUBLIC_SOURCE_REGISTER.md)

## What is not yet committed

The repository does **not** currently contain the complete 176,846-row polling-unit register, all 8,809 ward records, all 774 LGA records, a complete official polling-unit result dataset, all result-sheet images, candidate result rows, or scanned EC8A forms. Public directories and API documentation have been identified, but the services inspected require provider-issued API keys for complete row-level retrieval, and a third-party public GitHub dataset still needs licence and provenance review.

## Data acceptance rules

1. Record the publisher, source URL, retrieval date, geographic scope, election date, licence/terms, and version for every dataset.
2. Preserve original source files unchanged and calculate SHA-256 checksums.
3. Keep normalized/cleaned data separate from original source files.
4. Retain source identifiers and original spelling; never silently merge similarly named wards or polling units.
5. Distinguish official INEC declarations, IReV uploads, observer/agent submissions, projections, and independent parallel collation.
6. Mark missing, disputed, estimated, stale, and unverified values explicitly.
7. Do not include voter names, photographs, PVC/NIN details, phone numbers, private observer identities, credentials, tokens, or other personal/operational records.
8. Do not place confidential records, production database dumps, private source code, API keys, or private keys in this public repository.
9. Respect source terms, API authentication, and rate limits. Never use an undocumented scraper to bypass access controls.

## Suggested normalized hierarchy

`states` → `lgas` → `wards` (registration areas) → `polling_units`

Election results should be stored separately and reference a stable polling-unit identifier plus an election/race identifier. A result record should include candidate/party, votes, source document reference, source type, verification status, and provenance metadata.

## Important

A national total is not a substitute for the underlying rows. Never generate synthetic rows to make a dataset appear complete. Encrypt confidential data before any authorized transfer; encrypting it after a public Git commit does not remove plaintext from Git history, forks, or caches.
