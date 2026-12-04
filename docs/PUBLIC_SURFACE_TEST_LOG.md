# Public Surface Replication Test Log

**Target:** `https://neis.ng/` and linked `polls.neis.ng` public pages  
**Date:** 2026-12-04  
**Method:** passive public-page discovery and search-index inspection; direct URL-open attempts for common public metadata paths  
**Safety:** no login, credential use, endpoint guessing, directory brute force, vulnerability probing, rate-limit testing, or private-data access

## Result summary

This is a public-surface review, not a penetration test and not a complete download of the website. Search-indexed page text is evidence that public page content was discoverable; it is not proof that raw HTML, source files, original project folders, or every linked asset were downloaded.

| # | Test | Result | Evidence / limitation |
|---:|---|---|---|
| 1 | Public homepage discovery | FOUND | Search index returned the homepage, public product descriptions, and election-centre links. |
| 2 | Public methodology page | FOUND | Search index returned governance, geography, collation, observer, privacy and data-release descriptions. |
| 3 | Public privacy notice | FOUND | Search index returned categories of personal/operational data and privacy claims. Do not copy personal records. |
| 4 | Public media page | FOUND | Search index returned product descriptions, public claims and public page navigation. |
| 5 | Public results page | FOUND | Search index returned a pending-verification state. No result rows or candidate totals were harvested. |
| 6 | Public coverage page | FOUND | Search index returned aggregate coverage descriptions; it states individual agent identities/contact details are not public. |
| 7 | Public terms page | FOUND | Search index returned terms and the distinction between unofficial PVT and INEC declarations. |
| 8 | Public support page | FOUND | Search index returned help topics, login/payment/API/webhook help descriptions. No account access attempted. |
| 9 | Public projection page | FOUND | Search index returned a user-created scenario page. Its scenario values are not election results and were not copied as factual results. |
| 10 | Public civic polls page | FOUND | Search index returned a public poll page. Individual poll rows and identifiers were not collected. |
| 11 | `/robots.txt` direct open | INCONCLUSIVE | Research browser could not retrieve the URL. No HTTP status was available; do not infer absence or policy. |
| 12 | `/sitemap.xml` direct open | INCONCLUSIVE | Research browser could not retrieve the URL. No HTTP status was available. |
| 13 | `/manifest.webmanifest` direct open | INCONCLUSIVE | Research browser could not retrieve the URL. No HTTP status was available. |
| 14 | `/sw.js` direct open | INCONCLUSIVE | Research browser could not retrieve the URL. No HTTP status was available. |
| 15 | `/.well-known/security.txt` direct open | INCONCLUSIVE | Research browser could not retrieve the URL. No HTTP status was available. |

## What these tests did not establish

- No original source repository or source archive was located or downloaded.
- No complete HTML response archive, JS/CSS bundle inventory, source map, image/font inventory, or binary asset archive was obtained.
- No full route list was established. Search results are not an exhaustive crawl.
- No authenticated pages, private dashboards, server-side code, production database, backup, environment configuration, secrets, or private APIs were accessed.
- No API responses were requested using keys or credentials.
- No copyright or redistribution permission was established for NEIS branding, text, images, fonts, or compiled assets.

## Official information-integrity warning

The Federal Ministry of Information and National Orientation published an INEC statement dated 2026-11-29 saying NEIS.NG was not affiliated with, authorised by, or connected to INEC and that purported mock-election candidate results were false and misleading. The statement says the mock exercise used pseudo names and was not intended to produce candidate or party results.

Official notice: https://fmino.gov.ng/inec-disowns-neis-ng-warns-public-against-fake-mock-election-results/

Accordingly:
- Treat NEIS pages as third-party website captures, not official INEC records.
- Do not mirror disputed mock results as actual results.
- Preserve the official notice and its capture date alongside any future page archive.
- Do not infer that the notice proves the site's technical implementation is insecure; it is an information-integrity warning.

## How to complete a genuine file-by-file inventory

A complete inventory requires either (a) explicit written permission from the website owner for a defined passive asset capture, or (b) an owner-provided deployment/file manifest or source archive. With permission, record for every permitted public asset:

`source_url`, `retrieved_at_utc`, `http_status`, `content_type`, `byte_length`, `sha256`, `license_or_permission`, `destination_path`, `review_status`.

Do not attempt to infer server-side directories from URL guesses. Do not download or store private evidence, observer identities, personal data, credentials, API tokens, production databases, backups or source code without explicit authorisation. Public accessibility alone does not grant copyright or redistribution permission.

## Current conclusion

**10 public page discovery tests returned indexed content. Five conventional metadata/asset URL checks were inconclusive in the research browser. Zero original code files or binary website assets were verified as downloaded in this pass.**

The next legitimate step is a permissioned asset inventory or an owner-provided manifest. Until then, a complete exact clone cannot be claimed.
