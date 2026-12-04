# NEIS archive data classification and transfer controls

## Repository warning

The destination repository `Akhbaraly01/Election-` was checked on 2026-12-04 and is PUBLIC. Treat every committed file and every historical commit as externally visible.

## Classification and destination

| Classification | Examples | Destination |
|---|---|---|
| Public | Approved public pages, public methodology, published static assets with redistribution rights | Public repository, after review |
| Internal | Architecture notes, sanitized schemas, test plans, non-sensitive logs | Private repository or controlled workspace |
| Confidential | Security findings, incident timelines, internal network maps, unredacted logs, non-public source | Restricted encrypted incident workspace |
| Restricted / personal | Observer identity, phone/email, credentials, precise location trails, user records, payment data, voter-linked records | Approved production system or restricted encrypted evidence store only; never public Git |

## Transfer gate

Before any file is uploaded:
1. Identify the source and owner.
2. Confirm authorization and license/redistribution rights.
3. Determine whether it contains personal data, secrets, production data or security-sensitive details.
4. Scan for secrets and sensitive identifiers.
5. Redact or synthesize where possible.
6. Encrypt confidential material before it leaves the controlled environment.
7. Store keys separately from ciphertext.
8. Verify the uploaded artifact's checksum and access policy.
9. Record provenance and reviewer approval.

## Encryption requirements

Use authenticated encryption (for example AES-256-GCM or an approved envelope-encryption service). Use unique nonces as required by the chosen scheme. Prefer managed KMS/HSM keys for production and incident evidence. Define key ownership, rotation, recovery, revocation, backup and audit logging.

Encryption does not make public Git a suitable home for sensitive material if keys, metadata, filenames, access patterns or plaintext copies remain exposed. Encryption also does not erase plaintext already committed to Git history.

## Safe test data

Use synthetic identities, generated polling-unit codes, fake phone numbers, fabricated credentials, and generated result-sheet images. Clearly label all fixtures as synthetic. Never derive test records from live people by merely replacing names.

## Current state

No production data, private source code, secrets, or confidential incident evidence has been transferred by this archive operation. Existing archive documents are public text snapshots and independently authored security guidance.
