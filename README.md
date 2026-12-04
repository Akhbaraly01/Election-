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

- docs/ — public-safe audit scope, findings, and plans.
- public-resources/ — resources approved for redistribution after license, privacy, and terms review.
- test-fixtures/ — synthetic data only.
- security-tests/ — authorized, non-destructive tests.
- scripts/ — reviewed audit utilities.
- reports/ — sanitized reports only.

## Status labels

- **VERIFIED** — directly tested or independently evidenced.
- **DOCUMENTED** — stated in public documentation, not independently verified.
- **UNVERIFIED** — insufficient evidence.
- **NOT ATTEMPTED** — deliberately not performed.
- **FAILED** — attempted and failed, with reason recorded.
- **REQUIRES AUTHORIZATION** — requires owner permission or privileged access.

## Disclaimer

This workspace is an independent security-assessment project. Findings are scoped to the evidence actually collected. Absence of evidence is not evidence of absence, and no claim that the target is secure should be inferred from this repository.
