# BoltUtil USDT & USDC Payments for WHMCS

Non-custodial USDT (Tether) and USDC (USD Coin) payment gateway for WHMCS, built for web hosting, VPS providers, domain registrars and SaaS. Customers choose a supported stablecoin and network, pay directly to the merchant’s configured wallet through BoltUtil Hosted Checkout, and WHMCS records verified payments automatically using native invoice accounting.

[WHMCS Marketplace](https://marketplace.whmcs.com/product/9331-boltutil-usdt-usdc-payments-for-whmcs) · [Step-by-step integration guide](https://boltutil.com/insights/whmcs-usdt-usdc-payment-gateway-guide)

**Version 1.0.0 — stable release.** Installation, checkout, a real 1 USDC Polygon payment, signed webhook processing and native invoice settlement were verified on licensed WHMCS 9.1.3 / PHP 8.3.38. Other versions and the full theme/provisioning matrix have not been certified; test your own staging configuration before live use. See [acceptance gates](docs/ACCEPTANCE.md). [简体中文](README.zh-CN.md).

## What is implemented

- USD outstanding invoice balances, including existing partial payments and applied invoice credit. Minimum remaining balance: USD 1.00; amounts must have cent precision.
- Merchant capabilities intersected with module network settings. USDT on up to six networks and USDC on up to five; the merchant must configure those wallets in BoltUtil. USDC is not offered on TRON. Base USDT is labelled **Bridged USDT** and BNB Smart Chain USDC **Binance-Peg USDC**.
- An authenticated, responsive English/Chinese payment chooser with no template override or external JavaScript dependency. A small local script switches USDT/USDC network panels; without JavaScript all enabled routes remain available. Invoice views, email/PDF rendering and checkout GETs never create or settle payments.
- The chooser follows Hosted Checkout's 520px light card, dark lightning-brand header, amount typography and neutral controls, including under a dark system preference. Its eight network/token image files are byte-identical copies of the current frontend checkout assets, bundled locally with their original provenance notices.
- Immutable payment intents, stable create idempotency keys, interrupted-create recovery and per-invoice MySQL locks.
- Timestamped raw-body HMAC verification, independent merchant-authenticated payment lookup, amount/asset/network binding, durable event deduplication and native WHMCS receipt checks.
- Native `addInvoicePayment()` integration; WHMCS remains responsible for its configured service provisioning and renewals. Provider fees and token matching offsets never change the saved USD ledger amount.
- A companion administrator addon with searchable, filtered, paginated payment attempts, safe payment references and protected rechecks. A read-only connection test checks saved credentials and available routes, not end-to-end webhook delivery. Local cron recovery status reports recent runs and due attempts.
- Branded checkout, gateway settings, payment records and scoped native billing pages. Native controls and financial logic remain owned by WHMCS.

## Deliberate limits

This is an invoice gateway, not a server provisioning module. Every invoice, including renewals, requires a customer-authorised payment. There is no automatic debit, saved wallet mandate, automatic refund, FX conversion, testnet mode or card processing. Non-USD client accounts and WHMCS gateway currency conversion are unsupported. This version supports `bt_live_` credentials and the latest active `whsec_` webhook secret; `btint_` integration credentials are unsupported.

Cancelled/failed, exceptional, changed or uncertain payments require manual investigation. A REVIEW attempt cannot be forced paid from this addon. If core payment hooks may have run but no native receipt is visible, automatic replay is stopped to avoid duplicate provisioning. This trades automatic recovery for safe manual review in uncertain cases; it is not an exactly-once guarantee for external provisioning side effects.

## Requirements and installation

- Tested live payment environment: **WHMCS 9.1.3 / PHP 8.3.38**. WHMCS 8.13 and other 9.x versions are not claimed as tested.
- 64-bit PHP 8.2+, cURL with working TLS verification, JSON, PDO MySQL; InnoDB for invoice, transaction, client, currency and module tables; MySQL advisory-lock support on the same primary database connection.
- A configured HTTPS WHMCS System URL, an active BoltUtil merchant account, a LIVE API key and active merchant webhook. Module source is free under GPL-2.0-or-later; BoltUtil service fees/quotas and blockchain fees remain separate and depend on the merchant's plan and payment route. No fixed service pricing is promised by this module.

1. Back up your staging installation and database. Unzip the release package and copy `modules/` and `includes/` into the WHMCS root. It adds only module-specific files; do not replace the entire directories.
2. Under **System Settings → Addon Modules**, activate **BoltUtil Payment Records**, and grant access only to the appropriate administrator roles. Activation creates three `mod_boltutil_*` tables. It checks transactional core tables but never changes them.
3. Under **System Settings → Payment Gateways**, activate **BoltUtil — USDT & USDC**. Save the `bt_live_` API key and the signing secret of your **latest ACTIVE webhook configuration**, using WHMCS's password fields. Never put credentials in a downloadable ZIP, URL or source file.
4. Register this public HTTPS callback in the BoltUtil merchant dashboard, replacing the example base URL with the configured WHMCS System URL, including any installation subdirectory:

   `https://billing.example.com/modules/gateways/callback/boltutil.php`

   Public Payment API creation binds the merchant's active webhook; this module cannot override it per request. The API and callback use that configuration's secret. **Use a dedicated merchant/webhook configuration if the same account also serves WooCommerce or another integration: changing the active webhook can redirect their future notifications.**
5. Enable the required networks (and USDC if needed). Make sure the corresponding merchant wallets and global routes are active. Disable **Convert To For Processing** for this gateway. Create/use a USD client account and invoice. In the gateway settings, open the connection test in BoltUtil Payment Records and verify the saved credentials and enabled routes. A valid callback URL does not prove that BoltUtil can reach it; test delivery separately.
6. Ensure the normal WHMCS system cron is running, preferably every five minutes. View the last run and due backlog in BoltUtil Payment Records. `AfterCronJob` checks at most five due attempts per invocation, stopping between attempts after a 90-second budget. A single in-progress recovery may finish after that budget; individual API calls time out after 15 seconds. This is recovery, not a replacement for signed callbacks.
7. Complete [licensed staging acceptance](docs/ACCEPTANCE.md) before any production use. This project does not contain WHMCS, its licence, or its encrypted core.

If this merchant currently has only one active webhook shared across sites, resolve that routing arrangement before enabling this module. Do not change existing production webhook settings merely to run isolated tests.

## Operations, privacy and removal

The addon shows invoice/attempt and payment references, saved USD balance, checkout token amount (not funds received), selected asset/network, remote/local status, timestamps and a controlled review reason. Search/filter and pagination do not change any payment state. It does not display API secrets or hosted-checkout URLs. `Recheck` verifies remote status and all invoice checks; it cannot override a REVIEW state without a matching native receipt. See [operations](docs/OPERATIONS.md).

Only payment identifiers, selected route, USD amount and a success URL containing the invoice ID are sent to BoltUtil by the module. It does not send WHMCS names, addresses or email. BoltUtil and network providers can observe the request IP and the hosted checkout session; your site's normal analytics and WHMCS logs are outside this module. Local tables store identifiers, amount snapshots, checkout URLs and create payloads for recovery; treat database backups as confidential. HMAC secrets stay in WHMCS gateway settings. Module transaction logs use an explicit allowlist and exclude raw requests, headers and credentials.

Deactivate the companion addon to pause **new payments and scheduled recovery**. Existing callbacks still work while gateway files, settings, native helpers and ledger remain present. Resolve pending payments first, then deactivate the gateway and remove module files. Deactivation never drops tables. Archive payment/accounting records according to your own retention policy; the module does not automatically delete financial history. No front-end build or external JavaScript CDN is required.

## Local tests and packaging

```sh
docker run --rm --network none -v "$PWD:/work:ro" -w /work php:8.3-cli-alpine php tests/run.php
docker build -t boltutil-whmcs-tests:php83 -f tools/Dockerfile.tests .
sh tools/test-mysql.sh
python3 tools/build.py
python3 tools/check.py
```

See [local testing](docs/LOCAL_TESTING.md) for the full offline suite, adapter stubs and local preview workflow. `dist/boltutil-whmcs-1.0.0.zip` is the stable installation package, with a SHA-256 manifest. Tests use fake transport and a disposable SQLite/MySQL ledger, not live payment endpoints. A distribution check and source-based listing check do not replace real WHMCS testing.

Marketplace description and metadata drafts are under `marketplace/`. Complete the licensed compatibility checks, set up the support group and verify the public direct ZIP download before submitting. The listing can include up to three optional screenshots from Six or Twenty-One.

Copyright 2026 BoltUtil. WHMCS, token and network names belong to their respective owners; no endorsement is implied.
