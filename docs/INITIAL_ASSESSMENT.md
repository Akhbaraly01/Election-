# Initial Read-Only Assessment

**Assessment date:** 2026-12-04  
**Target:** https://neis.ng/  
**Repository:** https://github.com/Akhbaraly01/Election-/  
**Assessment stage:** Preliminary; Phases 1 and 2 in progress.

## 1. Repository inspection

| Check | Result | Evidence / limitation |
|---|---|---|
| Repository exists | VERIFIED | GitHub repository metadata returned successfully. |
| Visibility | VERIFIED: public | Repository metadata reports public visibility. |
| Default branch setting | VERIFIED: main | Metadata reports main. |
| Initial state | VERIFIED: empty | Before this audit, contents and commits endpoints reported an empty repository. |
| Branches | VERIFIED: none initially listed | Branch listing returned an empty array before the first commit. |
| Rulesets | VERIFIED: none returned | Rulesets endpoint returned an empty array; does not prove all branch controls are absent. |
| Push permission | VERIFIED by harmless write | README creation succeeded after the GitHub App was installed for Akhbaraly01. |
| Branch protection | UNVERIFIED | Read endpoint returned HTTP 403: Resource not accessible by integration. |
| First audit commit | VERIFIED | 1935d979ed25dcaab7254ff64839d6b1baabd2fb |
| Read-back | VERIFIED | README.md was fetched from main after the write. |

## 2. Website reconnaissance

The preliminary public inspection identified these candidate public pages:

- https://neis.ng/
- https://neis.ng/results
- https://neis.ng/privacy
- https://neis.ng/methodology
- https://neis.ng/support
- https://neis.ng/media
- https://polls.neis.ng/civicpolls
- https://polls.neis.ng/terms

Additional homepage-linked areas were identified for follow-up, including Situation Room, Projection Lab, Civic Agent Network, Civic Agent Coverage, Newsroom Data, Candidate Photos, Transparency Ledger, Media Citations, Contact, 2027 Election Centre, and 2026 state-election archives.

This is a discovery list, not a complete crawl. Each URL, linked asset, response status, content type, size, robots policy, license, and archival permission still requires individual verification. No website resource was downloaded or transferred in this initial stage.

## 3. Election information integrity

The audit must distinguish official results, independent observations, user-submitted reports, opinion polls, projections, simulations, and unverified information. Any demonstration must display:

**UNOFFICIAL SECURITY TEST — DUMMY DATA — NOT AN ELECTION SERVICE.**

Public reporting concerning NEIS and INEC makes provenance, attribution, and misinformation controls important areas for further evidence-based review. This note does not independently adjudicate those public claims.

## 4. Encryption and security status

| Control | Current status |
|---|---|
| HTTPS availability | Observed in preliminary public inspection; direct protocol verification pending |
| TLS versions/ciphers | UNVERIFIED |
| HTTP-to-HTTPS redirect | UNVERIFIED |
| HSTS and other security headers | Preliminary external scanner claims only; direct verification pending |
| Secure/HttpOnly/SameSite cookies | UNVERIFIED; no authenticated session inspected |
| Database encryption at rest | UNVERIFIED |
| Media/object storage encryption | UNVERIFIED |
| Backup encryption | UNVERIFIED |
| Key management and rotation | UNVERIFIED |
| Password hashing | UNVERIFIED; source/configuration evidence required |
| MFA and session lifecycle | UNVERIFIED |
| Authorization and API access controls | UNVERIFIED; authorized staging tests required |
| Logging, retention, deletion | Public documentation may describe practices; implementation evidence required |

HTTPS does not establish encryption at rest. No production credentials, encryption keys, private endpoints, or production data were accessed.

## 5. Transfer decision

No website files or data have been transferred. Candidate public resources may be archived only after checking copyright/licensing, terms, privacy, and technical access restrictions. Private application source, database exports, user/observer records, credentials, private keys, and confidential operational evidence are excluded unless the owner explicitly authorizes a secure, appropriate transfer channel.

**Important:** This is a public GitHub repository. Do not place private plaintext here with the intention of encrypting it later. Git history can retain earlier plaintext commits even after a later encrypted replacement.

## 6. Outstanding work

1. Complete page-by-page public resource inventory and verify response metadata.
2. Inspect robots.txt, sitemap(s), public JavaScript/CSS references, and documented APIs without bypassing controls.
3. Identify the exact second/original NEIS GitHub repository URL before assessing it.
4. Obtain owner authorization and a controlled staging environment for active tests.
5. Verify TLS, redirects, headers, and cookie attributes directly.
6. Obtain non-sensitive evidence for database, storage, backup encryption, key management, password hashing, MFA, and retention.
7. Use synthetic test fixtures for security and encryption tests.
8. Sanitize and review every artifact before publication.

## 7. Operation ledger

| Operation | Result | Reason |
|---|---|---|
| Preferred repository metadata read | SUCCESSFUL | API returned repository metadata. |
| Preferred repository content read | SUCCESSFUL: initially empty | GitHub reported repository empty before first commit. |
| Branch list read | SUCCESSFUL: initially empty | No branches listed before first commit. |
| First harmless write test | SUCCESSFUL | README created on main. |
| Read-back verification | SUCCESSFUL | README fetched from main. |
| Initial public-page discovery | PARTIALLY SUCCESSFUL | Candidate pages identified; complete crawl not performed. |
| Website file download | NOT ATTEMPTED | Awaiting per-resource rights and transfer review. |
| Website asset upload | NOT ATTEMPTED | No assets downloaded or approved. |
| Private-source/database access | NOT ATTEMPTED | Requires explicit owner authorization and secure access. |
| Active vulnerability testing | NOT ATTEMPTED | Requires authorized staging environment and synthetic accounts. |

## 8. Scope disclaimer

This is not a penetration-test certification, full security audit, or declaration that NEIS is secure or insecure. Conclusions must be upgraded only when supported by reproducible evidence and an explicitly authorized test scope.
