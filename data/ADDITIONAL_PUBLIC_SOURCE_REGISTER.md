# Additional public source register — Nigeria election geography and results

**Checked:** 2026-12-04  
**Purpose:** Record newly identified public sources and the conditions for safely acquiring data from them.  
**Repository:** Public. Only non-personal, legally redistributable material may be committed here.

## 1. Nigeria Open Data — polling-unit directory and API

- Directory: https://www.nigeriaopendata.com/elections/polling-units
- API documentation: https://www.nigeriaopendata.com/developers
- Publisher's stated source: INEC's polling-unit register as published on IReV.
- Directory states: 176,846 polling units in 8,809 wards across 36 states and the FCT.
- API documentation describes read-only JSON routes for states, LGAs, wards, polling units, and search.
- API access requires a key reviewed/issued by the publisher. The documentation states default limits of 1,000 requests/day and 60 requests/minute.

**Acquisition result:** Directory and API documentation are publicly viewable, but complete API retrieval requires an issued key. No API key was available in this workflow, so no complete row-level dataset was downloaded. Do not place an API key in this public repository or in chat. If the owner obtains access, configure the key locally as a secret and follow the provider's rate limits and redistribution terms.

## 2. Dataminal — INEC-derived geography, register, results and IReV reporting catalog

- Geography/API: https://dataminal.com/nigeria/elections/polling-units?tab=api
- Voter register/API: https://dataminal.com/nigeria/elections/voter-register?tab=api
- Results/API: https://dataminal.com/nigeria/elections/results?tab=api
- IReV reporting/API: https://dataminal.com/nigeria/elections/result-reporting?tab=api

The public documentation describes read-only JSON endpoints, pagination, source/release catalogs, methodology and quality-check routes. It says full data routes require an API key; without one, only limited samples are returned. It also distinguishes INEC-published values from derived calculations and warns that a missing result-sheet image is not zero votes.

**Acquisition result:** Public API documentation was inspected; no full row-level dataset was retrieved. Access requires a provider-issued key. Do not infer missing result rows or treat derived values as INEC-published values. Review the provider's current terms, licence and redistribution conditions before storing any returned data.

## 3. Public GitHub project containing INEC geography files

- Repository: https://github.com/kcemenike/find-my-polling-unit
- Its README describes state-level JSON hierarchy files and separate polling-unit coordinate files in an `inec_scraped/` directory.
- The README describes the data as raw INEC data and gives a structure for state → LGA → ward → polling unit.

**Acquisition result:** A public repository and README were identified, but no data files were copied into this project during this check. The README alone does not establish a clear licence, permission to redistribute, freshness, completeness, checksum provenance, or compliance of the original collection method with INEC portal terms. Before importing, inspect the repository's LICENSE, commit history, data files, source dates, and collection method. Do not execute its scraper or re-scrape INEC as a shortcut.

## 4. INEC IReV public portal

- Portal: https://irev.inecnigeria.org/

A publicly indexed election page displayed 176,846 polling units and zero submitted results at the time of this check. This is a page-level observation only; it does not establish that all elections or all IReV records are empty or unavailable.

**Acquisition result:** No result sheets or candidate-result rows were downloaded. Access and reuse must follow INEC's published portal rules. Do not scrape, bulk-copy, or republish voter personal information.

## 5. NEIS public platform

- Homepage: https://neis.ng/
- Methodology: https://polls.neis.ng/methodology
- Results: https://neis.ng/results

The current homepage describes polling-unit-to-state drill-down, result-sheet verification, arithmetic checks, and a public results layer. These are platform descriptions and claims; they are not independent proof that all underlying records or controls are available. The results page and homepage can show different status/context, so preserve page-specific timestamps and do not infer a complete export from a homepage summary.

## 6. Safe acquisition checklist

Before importing any dataset:
1. Confirm publisher identity, source URL, publication/retrieval date, licence, terms, and redistribution permission.
2. Confirm whether the dataset is official, third-party transcribed, derived, simulated, or user-submitted.
3. Download only through a documented, permitted route; respect API keys and rate limits.
4. Preserve the original file and calculate SHA-256; separately document transformations.
5. Validate row counts, identifiers, parent-child relationships, duplicates, nulls, and source checksums.
6. Record discrepancies rather than silently correcting them.
7. Exclude voter names, photographs, addresses, PVC/NIN details, contact information, private agent/observer records, access tokens, and credentials.
8. Keep projections and simulations in a separate dataset from actual election returns.
9. Do not publish plaintext confidential information with an intention to encrypt it after committing; Git history, forks, and caches may retain it.

## Current conclusion

Useful public data catalogs and API documentation have been identified, but the complete row-level datasets are not yet in this repository. The two API services above require provider-issued keys for full data, and the public GitHub project requires a separate licence/provenance review before reuse. No rows have been invented and no private credentials were requested or stored.
