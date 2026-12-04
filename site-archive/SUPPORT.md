# NEIS Support — public snapshot

**Captured:** 2026-12-04  
**Source:** https://polls.neis.ng/support  
**Archive status:** Public search-index transcription.

## Support categories listed

- Results not showing / charts or data missing or outdated.
- Login and account access.
- Subscription and payment.
- Data, API and webhooks.
- General enquiries.

## Public troubleshooting guidance displayed

The page says public results may be delayed by 15 minutes during elections to protect agent operations. If data remains stale after 30 minutes, it recommends refreshing, trying another browser, clearing cache, and checking the status indicator.

For login problems, it recommends the password-reset flow and waiting after account lockout. For subscriptions, it describes checking the plan and billing section.

For webhook troubleshooting, it says the receiving endpoint should accept HTTP POST with JSON and validate an `X-NEIS-Signature` HMAC-SHA256 header. This is documentation of the public support page, not verification that a particular deployed endpoint or signing implementation is secure.

## Discrepancy handling

The page describes a discrepancy as a variance between agent submissions and official IReV data that is flagged for human review. It cautions that a flag does not itself prove a result is wrong.

## Contact

Consult the live page for current support channels.

## Limits

No private support tickets, customer details, account information, API keys, webhook secrets, or internal support-system records are included.