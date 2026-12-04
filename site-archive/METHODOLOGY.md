# NEIS methodology — indexed public text snapshot

Source: https://neis.ng/methodology  
Captured from indexed public search result on 2026-12-04. Not a byte-for-byte page capture or independent audit.

## Institutional boundary

The page describes NEIS as an independent civic information platform and says that NEIS review labels such as Reported, Verified, or Consensus Confirmed are not INEC certification or statutory declarations.

## Geographic model

The methodology describes a hierarchy of state, LGA, ward, and polling-unit records, with geography and race represented as separate data concepts.

## Multi-source model

It describes three broad information channels:
- Field observer or agent submissions
- Citizen corroboration
- Publicly available official collation information

A consensus-resolution process is described as comparing available sources and surfacing discrepancies. These labels and processes must not be treated as legal findings or guarantees of authenticity.

## Discrepancy handling

The page describes minor clerical differences, audit-review differences, and critical variance quarantine. Material unresolved differences are described as requiring escalation or qualification before publication.

## Lifecycle states

1. Reported (unverified)
2. Cross-checked / verified
3. Collation rollup
4. Official declaration boundary (INEC / legally designated authorities)

## Field-agent and ingestion concepts

The page describes an agent PWA, possible offline queues, retry handling, submission identifiers, validation, evidence media, and status labels such as received, processing, reviewed, published, rejected, or unavailable. These are documentation claims and need implementation-level verification.

## Security concepts described

- Two-factor device verification
- Role-based protection for observer records
- Transport idempotency
- Evidence/media vaulting
- Rate limits and bot controls for civic participation
- Data minimization and retention
- Disaster recovery and change management

The page does not publish backup locations, exact recovery objectives, or all internal implementation details.

## Scale and performance claims

The page states an observed peak of 40,000+ concurrent users during Osun collation. Treat this as a historical site claim until load-test reports, workload, environment, and monitoring evidence are reviewed.

## Public datasets and voter-register boundary

The methodology states that its voter-register audit uses published aggregate counts and transcriptions and says it does not bulk collect or republish voter names, photographs, addresses, or identifiers from INEC's display portal. Preserve this boundary in any archive or test fixture.

## Engineering verification checklist

- Confirm schema and foreign-key integrity for geography/race hierarchy.
- Confirm every rollup is reproducible from child records.
- Preserve source provenance and evidence checksums.
- Enforce immutable audit events for status transitions.
- Make ingest idempotent under retry and offline resubmission.
- Verify authorization at API and object-storage layers.
- Validate evidence upload content, size, malware status, and ownership.
- Verify encryption at rest and in transit in the actual deployment.
- Test key rotation, backup restoration, and disaster recovery.
- Ensure synthetic fixtures contain no real voter or observer identifiers.

## Source
https://neis.ng/methodology
