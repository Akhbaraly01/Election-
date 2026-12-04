# NEIS methodology — public indexed snapshot

Source: https://polls.neis.ng/methodology  
Captured: 2026-12-04 from publicly indexed page text. This is a text summary, not a byte-for-byte mirror, source-code copy, independent audit, or verification that every described control is deployed.

## Institutional and legal boundary

The page describes NEIS as an independent, non-partisan civic information platform. It expressly distinguishes NEIS review labels (such as Reported, Verified, or Consensus Confirmed) from INEC certification and statutory election declarations. INEC and legally designated authorities retain the official declaration role.

## Geography and scale figures displayed by the page

The current indexed page displays these database figures:
- Registered-voter baseline: 93,755,885
- Polling units: 176,846
- States and FCT: 37 units
- Local government areas: 774
- Electoral wards: 8,809
- Senatorial districts: 109
- Federal constituencies: 360
- State assembly constituencies: 993

These are figures displayed by NEIS, not independently reconciled data in this repository. The page itself says source reconciliation and unresolved geography work are tracked separately. Do not silently treat the values as current INEC-certified counts.

## Multi-source collation model described

The page describes three broad information channels:
1. Field observer or agent submissions, where the workflow is available.
2. Citizen corroboration and community information.
3. Publicly available official collation information.

A consensus-resolution workflow is described as comparing available sources, flagging discrepancies, and publishing qualified summaries. A received submission is not an official result.

## Discrepancy and lifecycle labels

The page describes clerical tolerance, audit review, and critical variance quarantine. Its lifecycle labels include Reported (unverified), Cross-checked / Verified, Collation Rollup, and the official declaration boundary. These are NEIS review/workflow labels, not legal findings or guarantees of authenticity.

## Field-agent and ingestion concepts

The page describes an agent PWA, possible offline queues, retry handling, submission identifiers, validation, evidence media, and statuses such as received, processing, reviewed, published, rejected, or unavailable. These are documentation claims and require implementation-level verification.

## Observer privacy and security statements

The page says observer contact and identity fields are operational data and are not part of public coverage displays. It describes location context, credential-format checks, identity-token checks, network consistency checks, two-factor verification, and role-restricted operational records. It explicitly does not claim a specific encryption algorithm or absolute privacy guarantee.

Do not copy observer names, contact details, identity documents, device identifiers, location trails, credentials, or private submission records into this public repository.

## Performance and resilience claims

The page states a historical peak of 40,000+ concurrent users during Osun collation. Treat this as a site claim until workload, environment, monitoring, and test evidence are independently reviewed. Disaster-recovery practices are described, but exact backup locations, schedules, and recovery objectives are not published.

## Voter-register audit and downloadable files

The page describes a 2023 polling-unit aggregate baseline, reconciled state by state against published INEC totals. It says the release is counts-only and excludes voter names, photographs, addresses, and identifiers. It also says the figures appear once a release is built and names a generator, `tools/export_register_baseline_release.php`.

In the indexed page snapshot captured on 2026-12-04, the “Download the data” table contains headings but no visible file rows or downloadable CSV/JSON links. Therefore, this repository does not claim to have acquired the register release. Do not invent rows or construct a dataset from the displayed national totals.

The page states that INEC's voter-register display terms prohibit automated collection, bulk copying of voter details, and republication of names or photographs. This archive does not scrape that portal.

## Simulator boundary

The page describes the presidential simulator as a user-created scenario tool, not a forecast or official result. Scenario outputs must remain clearly separated from actual election returns.

## Engineering verification checklist

- Verify geography identifiers, parent-child links, and authoritative source provenance.
- Recompute every ward/LGA/state rollup from eligible child records.
- Preserve source provenance and evidence checksums.
- Make ingestion idempotent under retries and offline resubmission.
- Enforce authorization at API and object-storage layers.
- Validate evidence uploads for content, size, malware, ownership, and retention.
- Verify encryption at rest and in transit in the actual deployment.
- Test key rotation, backup restoration, and disaster recovery.
- Ensure synthetic fixtures contain no real voter, agent, or observer identifiers.
- Keep NEIS review labels distinct from INEC's official declaration.

## Source

https://polls.neis.ng/methodology
