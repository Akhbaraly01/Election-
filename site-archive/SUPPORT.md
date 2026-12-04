# NEIS support — indexed public text snapshot

Source: https://neis.ng/support  
Captured from indexed public search result on 2026-12-04. Not a byte-for-byte page capture.

## Support categories shown

- Results not showing / charts or data missing or outdated
- Login and access issues
- Subscription and payment
- Data, API, and webhooks
- General enquiries

## Troubleshooting text captured

- Results: refresh and try another browser; check status indicators if information appears stale.
- Login: use the password-reset flow; suspended accounts may require waiting or support intervention.
- Subscription: review billing/subscription status and payment outcome.
- Webhooks: ensure the endpoint accepts POST JSON, validate the `X-NEIS-Signature` header, inspect server logs, and use the dashboard test function if available.
- Discrepancy flags: the page says a variance triggers review and does not automatically prove that a result is wrong.
- PWA: the page describes browser installation on supported desktop/mobile browsers.

## Security review note

Webhook HMAC validation must include canonical raw-body handling, constant-time signature comparison, timestamp/replay protection, key rotation, strict content-type and payload validation, and idempotent event processing. Never log webhook secrets or full sensitive payloads.

## Source
https://neis.ng/support
