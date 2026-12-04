# NEIS Civic Agent Coverage — indexed public text snapshot

Source: https://polls.neis.ng/coverage  
Captured from indexed public search result on 2026-12-04. Not a byte-for-byte capture or a private agent-data export.

## Public interface described

The page describes a national coverage view, six geopolitical zones, recruitment-priority states, a coverage explorer, and a polling-unit search.

## Public disclosure boundary stated by the page

The page says it publishes aggregate civic-agent assignment data and does not publish individual agent names, phone numbers, email addresses, or personal activity. It describes up to three active agents per polling unit and defines full coverage as three active assignments.

## Privacy and security requirements

- Keep individual agent identity and contact details in private operational storage.
- Expose only aggregate coverage counts after privacy review.
- Enforce role-based access to agent assignment records.
- Ensure API responses do not leak hidden fields even if the UI omits them.
- Apply pagination, query limits, and rate limiting to coverage exploration.
- Avoid exposing exact personal activity or precise location trails.

## Source
https://polls.neis.ng/coverage
