# Changelog

## 1.0.0 — 2026-12-28 (stable release)

First stable release, promoting the tested 0.2.0 payment workflow without changing payment logic. Licensed WHMCS 9.1.3 / PHP 8.3.38 end-to-end verification included real Polygon USDC checkout, on-chain confirmation, successful signed webhook delivery and native invoice settlement. Includes the hosted checkout, 11 token/network routes, payment-record addon, connection diagnostics, signed callbacks, duplicate-payment safeguards and bounded cron recovery. Other WHMCS versions and merchant-specific fulfilment remain subject to separate staging validation.

## 0.2.0 — 2026-12-26 (development preview)

Unified BoltUtil visual style on gateway configuration, invoice payment selection, payment records, and related native WHMCS billing views without replacing native controls. Added support contact, read-only connection diagnostics, searchable/paginated payment records and local cron reconciliation status. Hardened the account-owner/delegated-user authorization and checkout redirect, and retained expired payment intents rather than creating potentially duplicate payments. The development preview has basic WHMCS 9.1.3 smoke-test evidence; full compatibility and provider delivery acceptance are pending.

## 0.1.0 — 2026-11-18 (local preview)

Initial third-party gateway, authenticated bilingual checkout, companion payment-record addon, signed callbacks, durable idempotency, exact USD balance snapshots, native receipt checks, review guards and bounded cron recovery. Isolated fixtures and native MySQL tests, preview packaging and Marketplace drafts included. Licensed WHMCS integration and Marketplace submission remain pending. No automatic refunds, debits or currency conversion.

The customer chooser now follows Hosted Checkout: a 520px light card, 28px corners, dark lightning-brand header, centred amount, black primary action and matching neutral route/notice panels. It reuses the current frontend checkout's eight original token/network image files and stacked icon presentation; no substitute artwork is bundled. A local progressive script adds accessible USDT/USDC tabs, disables hidden routes and clears the old network on asset changes. Single-asset and JavaScript-free fallback flows remain available. The page retains Hosted Checkout's light palette under a dark system preference. Server-side payment logic is unchanged.
