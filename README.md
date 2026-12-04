# NEIS Public Security Audit Workspace

> **UNOFFICIAL SECURITY TEST — DUMMY DATA — NOT AN ELECTION SERVICE.**

This repository contains public-safe audit planning and assessment notes for a review of https://neis.ng/. It is not affiliated with, endorsed by, or operated by NEIS or INEC.

## Scope and safety

- Only publicly accessible information and explicitly owner-authorized materials may be assessed or transferred.
- Public accessibility is not permission to access private infrastructure, accounts, source code, databases, user records, observer identities, credentials, private evidence, or operational records.
- No authentication, CAPTCHA, access-control, robots, rate-limit, or other technical protections may be bypassed.
- Active security testing requires explicit authorization and a controlled environment; use synthetic data only.
- This repository is public. Never commit plaintext personal information, secrets, credentials, private keys, production data, confidential evidence, or unreviewed exports.
- Encrypting files after committing them does **not** remove their plaintext from Git history. Do not use this public repository as a staging area for private files.

## Audit structure

- `docs/` — public-safe audit scope, findings, data model, replication feasibility, and test logs.
- `data/` — public-source registers, acquisition log, geography and results status notes.
- `site-archive/` — dated summaries of publicly indexed pages, observed routes, and official context notices.

No original NEIS application source, private backend code, production database, or private operational files have been obtained or are represented as present.

## Status labels

- **VERIFIED** — directly tested or independently evidenced.
- **DOCUMENTED** — stated in public documentation, not independently verified.
- **UNVERIFIED** — insufficient evidence.
- **NOT ATTEMPTED** — deliberately not performed.
- **FAILED** — attempted and failed, with reason recorded.
- **REQUIRES AUTHORIZATION** — requires owner permission or privileged access.

## Current replication assessment

- [Public website replication feasibility](docs/PUBLIC_WEBSITE_REPLICATION_FEASIBILITY.md)
- [15-check public-surface test log](docs/PUBLIC_SURFACE_TEST_LOG.md)
- [Observed public route and asset manifest](site-archive/REPLICATION_FILE_MANIFEST.md)
- [INEC disavowal notice archive](site-archive/INEC_DISAVOWAL_NOTICE.md)

The current inventory contains public-safe notes and page summaries only. It is not a full site clone. See the test log for the distinction between indexed page discovery and actual file downloads.

## Disclaimer

This workspace is an independent security-assessment project. Findings are scoped to the evidence actually collected. Absence of evidence is not evidence of absence, and no claim that the target is secure should be inferred from this repository.
