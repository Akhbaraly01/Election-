# NEIS security incident preservation and response plan

**Purpose:** Controlled evidence preservation, containment, investigation, recovery and hardening after suspected unauthorized access.  
**Status:** Planning template. No breach has been independently verified in this repository.

## 1. Immediate safety boundary

This repository is PUBLIC. Do not upload raw production data, user/observer records, access logs containing tokens or personal data, database dumps, memory dumps, private keys, passwords, session cookies, or unredacted incident evidence here.

Use an access-controlled incident workspace and encrypted evidence storage. Keep encryption keys in a separate secrets manager or offline recovery process. Upload only sanitized summaries and synthetic reproductions to this repository.

## 2. First response

1. Assign an incident commander and record the time in UTC.
2. Preserve logs and evidence before rotation or cleanup, where safe and lawful.
3. Record source system, collector, collection time, timezone, method, SHA-256 hash, storage location and chain of custody.
4. Restrict access to affected accounts, services, storage buckets, admin panels and integrations.
5. Revoke or rotate potentially exposed credentials and tokens; invalidate sessions where appropriate.
6. Isolate affected hosts or workloads if compromise is ongoing, while preserving forensic evidence.
7. Avoid destructive cleanup, reinstalling, deleting logs or rewriting Git history before evidence is preserved.
8. Determine affected data categories, users, tenants, time window and systems.

## 3. Investigation questions

- Initial access: stolen credentials, exposed secrets, vulnerable dependency, injection, SSRF, misconfigured storage, exposed admin route, insecure direct object reference, weak authorization, or supply-chain compromise?
- Persistence: new accounts, SSH keys, OAuth grants, scheduled tasks, CI runners, webhooks, startup services, modified deployments?
- Lateral movement: database, object storage, email, payment provider, CI/CD, DNS, cloud control plane?
- Data access/exfiltration: what records, how many, which identities, and what evidence supports the conclusion?
- Integrity: were records, results, evidence images, audit trails, or code changed?
- Availability: service disruption, resource exhaustion, destructive actions?
- Scope: production, staging, developer workstations, GitHub, backups and third parties?

Do not infer that a system is safe merely because no alert fired.

## 4. Evidence handling

Maintain an evidence register in the private incident workspace with:
- Evidence ID
- Source system and owner
- Collection time (UTC)
- Collector identity
- Collection command/tool and version
- Original filename and byte size
- SHA-256 checksum
- Encryption and key reference (never the key itself)
- Storage URI and access policy
- Chain-of-custody events
- Redaction status and approved sharing classification

Use read-only snapshots where possible. Preserve originals; analyze working copies. Do not alter original timestamps or metadata.

## 5. Credential and key response

- Inventory credentials by service, scope, owner, last rotation and exposure status.
- Revoke exposed tokens; rotate database, cloud, SMTP, payment, webhook, OAuth, SSH and CI credentials.
- Rotate encryption keys with versioning and re-encryption plans; do not simply overwrite key material.
- Review Git history, CI logs, build artifacts, package registries and developer machines for secret leakage.
- Enable MFA/passkeys for privileged accounts and require least-privilege access.
- Keep break-glass credentials offline or in a managed vault with monitored access.

## 6. Containment and recovery

- Patch the exploited weakness only after preserving evidence and confirming scope.
- Rebuild compromised hosts from trusted images rather than trusting cleanup alone.
- Restore from known-good backups; verify backup integrity and run restore tests.
- Compare database and object-store records against audit logs and independent checksums.
- Reissue sessions, credentials and signing keys as appropriate.
- Monitor for repeated access and persistence after recovery.

## 7. Election-data integrity controls

- Immutable append-only audit events for create/update/delete/review/publish actions.
- Signed evidence manifests with SHA-256 checksums and trusted timestamps.
- Strict tenant and role isolation on every API and storage operation.
- Idempotent ingestion and replay protection for agent submissions and webhooks.
- Independent recalculation of polling-unit, ward, LGA and state totals.
- Provenance and review status visible on each record.
- Two-person approval for high-impact publication, corrections and exports.
- Alert on unexpected changes to historical records, role grants, exports and bulk downloads.

## 8. Privacy and regulatory response

Engage NEIS privacy/legal leadership to determine applicable notification duties, affected data subjects, regulator communications, and evidence preservation obligations under applicable Nigerian law. Do not publish affected-person identities or breach details in a public repository.

## 9. Post-incident validation

- Threat model updated
- Root cause supported by evidence
- Exploit path reproduced safely in staging
- Regression test added
- Access control tests cover horizontal and vertical privilege boundaries
- Secret scanning and dependency scanning pass
- Backup restoration tested
- Key rotation tested
- Monitoring and alerting tested
- Incident report reviewed and approved
- Data-subject/regulatory actions tracked where required

## 10. Current known limitation

The reported security breaches have not yet been described with incident IDs, dates, affected services, indicators of compromise or forensic evidence. This document is a safe response framework, not a finding that any particular breach occurred.
