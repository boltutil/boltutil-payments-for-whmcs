# Changelog

## 1.0.0 — 2026-12-28 (stable release)

First stable release. Licensed WHMCS 9.1.3 / PHP 8.3.38 end-to-end verification included real Polygon USDC checkout, on-chain confirmation, successful signed webhook delivery and native invoice settlement.

- Non-custodial USDT and USDC payments across six networks and eleven available token/network combinations.
- Unified gateway configuration, invoice payment selection, hosted checkout and payment-record addon styling without replacing WHMCS native controls.
- Support contact, read-only connection diagnostics, searchable and paginated payment records, and local cron reconciliation status.
- Authenticated checkout, signed callbacks, durable idempotency, exact USD balance snapshots, duplicate-payment safeguards, review guards and bounded cron recovery.
- Retains unresolved or expired intents to avoid potentially duplicate payments; no automatic refund, debit or currency conversion.
- Accessible token tabs, consistent brand artwork and mobile layout; single-asset and JavaScript-free fallback flows remain available.

Other WHMCS versions and merchant-specific fulfillment remain subject to separate staging validation.
