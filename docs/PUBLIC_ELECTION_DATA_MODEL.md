# Public election data model and validation requirements

**Status:** Reference specification only; not a description of verified production implementation.  
**Purpose:** Define a safe, auditable structure for future public geography and published election-result datasets.

## 1. Separate geography from elections

Geographic entities should be stored independently from election events.

### Geography hierarchy

| Entity | Minimum fields | Parent |
|---|---|---|
| State/FCT | stable source ID, published name, source/version | none |
| LGA | stable source ID, published name, source code | state |
| Ward / Registration Area | stable source ID, published name, source code | LGA |
| Polling unit | stable source ID, published name, INEC code | ward |

Keep original source identifiers and names. Do not derive identifiers from names. Never silently merge duplicate-looking names. Preserve historical versions where boundaries or codes change.

## 2. Election and race records

An election record should identify the election cycle, election date, jurisdiction, and source. A race/contest record should identify the office and constituency. Do not assume a printed constituency code is stable across election cycles.

## 3. Result record

A public result row should contain, at minimum:

- Election ID and race/contest ID.
- Geography ID and geography level.
- Candidate/party identifiers and names exactly as published.
- Vote count exactly as published.
- Source type: official declaration, official result sheet, independent collation, observer submission, or projection.
- Source document URL/identifier and retrieval timestamp.
- Source-file SHA-256 where a document is archived.
- Publication status: reported, verified against source, disputed, corrected, unavailable, or withdrawn.
- Whether a value is published by the source or calculated by the archive.
- Calculation method and input record references for every derived value.

Keep source-published and calculated fields separate. A derived turnout or vote-share calculation must never overwrite an official published figure.

## 4. Evidence and result-sheet records

A result-sheet evidence record should store document identity, source, retrieval timestamp, checksum, file format, and review state. Do not assume an uploaded image is authentic merely because it exists.

Do not put private agent names, phone numbers, identity documents, device IDs, location trails, or private access links in the public dataset. For public examples, use synthetic evidence metadata and clearly label it as synthetic.

## 5. Validation rules

### Geography integrity
- Every LGA must reference one valid state.
- Every ward must reference one valid LGA.
- Every polling unit must reference one valid ward.
- Source identifiers must be unique within their defined namespace and source version.
- Parent-child counts should be recomputed, not hard-coded.
- Missing coordinates remain null; do not infer coordinates from names.

### Result arithmetic
- Valid votes plus rejected votes must equal total votes cast where the source defines those fields that way.
- Candidate/party vote totals must reconcile with the source's valid-vote total where applicable.
- Accreditation, register, and votes-cast checks must use the correct source definitions and election-specific rules.
- A failed arithmetic check is a review flag, not automatic evidence of fraud.
- A missing result sheet is unavailable evidence, not zero votes and not proof that voting did not occur.

### Rollups
- Recompute ward totals from eligible polling-unit records.
- Recompute LGA totals from eligible ward records.
- Recompute state totals from eligible LGA records.
- Preserve the exact set of child records and status filters used in each rollup.
- Do not mix different election IDs, races, source types, or publication versions.

### Provenance and reproducibility
- Preserve original files unchanged.
- Record SHA-256, publisher, source URL, retrieval date, licence/terms, and source version.
- Keep transformation scripts and validation reports separate from original source files.
- Make all normalization and calculation steps reproducible.
- Record conflicts instead of silently choosing a preferred source.

## 6. Security and privacy boundary

This specification is for public reference data only. Production operational data, private observer/agent submissions, credentials, access tokens, encryption keys, and voter personal data must not be committed to this public repository.

If a confidential archive is authorized, encrypt it before transfer, store keys separately, and use a restricted destination approved for that data. Encryption after a public commit cannot remove the plaintext from Git history, forks, or caches.

## 7. Current acquisition status

This repository currently contains public-page snapshots, national summary counts, source registers, and acquisition-status notes. It does not yet contain the complete underlying national geography rows or a complete polling-unit result dataset. See:
- [Nigeria geography register](../data/NIGERIA_GEOGRAPHY_REGISTER.md)
- [Election results status](../data/ELECTION_RESULTS_STATUS.md)
- [Public acquisition log](../data/PUBLIC_DATA_ACQUISITION_LOG.md)
- [Additional public source register](../data/ADDITIONAL_PUBLIC_SOURCE_REGISTER.md)
