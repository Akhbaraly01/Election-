# NEIS Public Route and Asset Manifest (Observed Only)

This is an inventory of public routes discovered in public search results. It is **not** a complete crawl, a server directory listing, or a list of downloaded source files. Capture dates and source URLs must be retained.

## Public routes discovered

| Route | Host | Observation | Archive note |
|---|---|---|---|
| `/` | neis.ng | Homepage indexed | See [HOME.md](HOME.md) |
| `/media` | neis.ng | Media/product overview indexed | See [MEDIA.md](MEDIA.md) |
| `/methodology` | neis.ng | Methodology and governance indexed | See [METHODOLOGY.md](METHODOLOGY.md) |
| `/privacy` | neis.ng | Privacy notice indexed | See [PRIVACY.md](PRIVACY.md) |
| `/results` | neis.ng | Results page indexed; pending-verification status observed | See [RESULTS.md](RESULTS.md) |
| `/projection` | polls.neis.ng | Scenario simulator indexed | See [PROJECTION_AND_TRANSPARENCY.md](PROJECTION_AND_TRANSPARENCY.md) |
| `/coverage` | polls.neis.ng | Aggregate coverage explorer indexed | See [COVERAGE.md](COVERAGE.md) |
| `/terms` | polls.neis.ng | Terms indexed | See [TERMS.md](TERMS.md) |
| `/support` | polls.neis.ng | Support/help page indexed | See [SUPPORT.md](SUPPORT.md) |
| `/polls` | polls.neis.ng | Civic opinion poll page indexed | See [CIVIC_POLLS.md](CIVIC_POLLS.md) |
| `/methodology` | polls.neis.ng | Methodology page indexed | See [METHODOLOGY.md](METHODOLOGY.md) |

## Conventional public metadata/asset paths checked

| Path | Result |
|---|---|
| `/robots.txt` | Research browser could not retrieve; inconclusive |
| `/sitemap.xml` | Research browser could not retrieve; inconclusive |
| `/manifest.webmanifest` | Research browser could not retrieve; inconclusive |
| `/sw.js` | Research browser could not retrieve; inconclusive |
| `/.well-known/security.txt` | Research browser could not retrieve; inconclusive |

## Code and asset classes

| Class | Obtained in this pass? | Notes |
|---|---|---|
| Original HTML source files | No | Search-indexed text is not a raw HTML download |
| Original source repository/folders | No | Not identified |
| Compiled JS bundles | No | No verified bundle URLs or bytes |
| CSS bundles | No | No verified stylesheet URLs or bytes |
| Source maps | No | Not searched for by guessing hidden paths |
| Images/logos/candidate photos | No | No image binaries archived |
| Fonts/icons | No | No asset binaries archived |
| PWA manifest/service worker | No | Direct URL checks inconclusive |
| Public CSV/JSON exports | No | Methodology describes a register release, but indexed page says release files are not present in that build |
| Authenticated backend/API code | No | Private/restricted; out of scope |
| Database, backups, environment/configuration | No | Private/restricted; out of scope |

## Integrity and reuse

The public pages include NEIS claims and descriptions. They are not independent proof that the described controls are implemented. INEC's public disavowal dated 2026-11-29 must accompany any capture that discusses purported mock-election results. Do not reproduce disputed mock results as real results.

A page or asset being visible without login does not automatically grant permission to republish it. Confirm copyright, licence and terms before committing raw page content, branding, images, fonts or bundles.

For the test-by-test record, see [PUBLIC_SURFACE_TEST_LOG.md](../docs/PUBLIC_SURFACE_TEST_LOG.md).
