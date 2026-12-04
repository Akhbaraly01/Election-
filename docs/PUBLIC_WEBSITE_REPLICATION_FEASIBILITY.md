# Public Website Replication Feasibility Test

**Assessment date:** 2026-12-04  
**Target:** `https://neis.ng/` and publicly linked NEIS pages  
**Destination:** This repository is public; this report contains no private data or copied application source.

## Executive finding

A browser-visible replica is potentially achievable from public responses: page markup, public JavaScript and CSS bundles, images, fonts, public documents, and openly accessible API responses may be retrievable where the site serves them without authentication and where reuse is permitted.

A complete, exact system clone is **not demonstrated and cannot be inferred** from public browsing. A deployed website normally exposes rendered pages and compiled client assets, not its original source tree, server-side application, database schema/data, environment files, secrets, private APIs, deployment configuration, or operational workflows. Those are separate assets and are not made public merely because a page can be viewed.

This test is limited to public, non-invasive inspection. It does not attempt authentication, endpoint guessing at scale, directory brute force, origin discovery, CAPTCHA or rate-limit bypass, vulnerability exploitation, or access to private accounts/data.

## Public observations

1. The public homepage describes NEIS as an independent parallel-vote-tabulation platform and presents public election pages and private campaign workflows. These are claims made by the website, not independently verified operational capabilities. Source: https://neis.ng/
2. The public methodology page explicitly says observer identity/contact fields are operational data and are not part of public coverage displays. This is a boundary: do not attempt to obtain or reproduce those records. Source: https://neis.ng/methodology
3. The public coverage page says it publishes aggregate agent coverage and does not publish individual agent names, phone numbers, email addresses, or personal activity. Source: https://polls.neis.ng/coverage
4. The public results page currently presents a “Live Feed Pending Verification” state. Do not infer candidate totals or fabricate missing result rows from this state. Source: https://neis.ng/results
5. The public terms describe NEIS as an independent PVT system and state that INEC alone has statutory authority to declare official results. Source: https://polls.neis.ng/terms

## Material official notice

On 2026-11-29, Nigeria's Federal Ministry of Information and National Orientation published a notice reporting that INEC disowned NEIS.NG, said it was not affiliated with, authorised by, or connected to INEC, and warned that purported mock-election candidate results displayed by the site were false and misleading. The notice says the mock exercise used pseudo names and was not intended to produce results for candidates or parties.

Official notice: https://fmino.gov.ng/inec-disowns-neis-ng-warns-public-against-fake-mock-election-results/

**Handling rule:** Treat NEIS result claims as unofficial and disputed; do not present them as INEC results or verified election outcomes. Preserve the official notice alongside any future public-page capture.

## What can be replicated safely

| Asset class | Public-only feasibility | Conditions |
|---|---|---|
| Public HTML/page text | Usually yes | Respect terms, copyright, and attribution; preserve capture date and URL |
| Public CSS/JS bundles | Sometimes | Only if served publicly; compiled bundles are not original source; review licence and reuse rights |
| Public images/fonts/icons | Sometimes | Check copyright/licence and third-party terms before redistribution |
| Public downloadable reports/CSV/JSON | Sometimes | Confirm public access, provenance, terms, and absence of personal or confidential data |
| Public API responses | Sometimes | Use documented public endpoints, published limits, and no credentials not authorised for this purpose |
| Authenticated dashboards and private workflows | No, not in this test | Requires explicit owner authorisation and controlled test accounts |
| Server-side source, deployment files, secrets, database backups | No | Not browser-public; do not attempt extraction |
| Agent identities, contact details, precise location trails, submitted private evidence | No | Sensitive operational/personal data; exclude |
| Complete working clone | Not established | Requires lawful access to all necessary components and owner permission; public pages alone are insufficient |

## File-by-file replication test status

| Test | Status | Meaning |
|---|---|---|
| Public homepage and linked public page content | PARTIALLY OBSERVED | Search-indexed/public page content is visible; this is not a complete page-source archive |
| Original frontend source tree | NOT AVAILABLE FROM OBSERVATIONS | No evidence that original source files or repository are publicly exposed |
| Compiled JS/CSS and media asset inventory | NOT YET ENUMERATED | No verified exhaustive asset manifest has been collected |
| `robots.txt` and sitemap | INCONCLUSIVE | The research browser could not retrieve these URLs; this is not evidence that they are absent or blocked |
| Public API complete dataset | NOT ESTABLISHED | Public documentation and partial descriptions do not prove full dataset access |
| Private backend/database/operational files | NOT TESTED / OUT OF SCOPE | No access attempt will be made |
| Exact end-to-end clone | NOT PROVEN | No claim of a complete clone is justified |

## Required next steps for a legitimate completeness test

1. Obtain written authorisation from the site owner specifying domains, paths, asset types, rate limits, permitted storage, and whether redistribution is allowed.
2. Use an owner-provided staging copy, source archive, or read-only export if the objective is to test whether all files can be inventoried.
3. For public-only captures, build a manifest containing URL, HTTP status, content type, byte size, SHA-256, capture timestamp, licence/permission status, and inclusion/exclusion reason.
4. Store only assets explicitly approved for redistribution. Keep restricted evidence and personal data out of this public repository.
5. Compare the public capture with an owner-provided authoritative file manifest. Without that baseline, completeness cannot be measured.
6. Verify any reproduction in an isolated environment with synthetic data and no connection to live election workflows.

## Conclusion

**Possible:** a limited visual/content reproduction using public pages and legally reusable public assets.

**Not established:** an exact file-and-folder clone of the deployed NEIS application.

**Not appropriate:** attempting to obtain private source code, production records, observer identities, credentials, or restricted evidence without explicit authorisation.

This report records an initial public-surface assessment, not a penetration test, source-code audit, certification, or proof that the website is secure or insecure.
