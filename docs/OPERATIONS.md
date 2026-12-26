# Payment states and operations

## Local and remote states

| Local state | Meaning | Next action |
| --- | --- | --- |
| CREATING | Immutable, authorised intent saved; remote result may be unknown | Recover by external ID, then retry the same idempotent payload only after a definite not-found and unchanged invoice |
| PENDING | Bound remote payment, pending or confirming | Continue the same hosted checkout; signed callback or bounded cron verifies completion |
| APPLYING | Saved before entering the native WHMCS payment helper | Receipt recovery if present; otherwise manual review after interruption |
| APPLIED | Matching native receipt exists | Never call the payment helper again for that payment |
| EXPIRED | Remote expiry recorded without a nonzero reported received amount | An on-time transfer can still be detected later. Recheck and arrange a new payment through the merchant if no funds were sent; do not automatically replace the old intent. |
| REVIEW | Changed invoice, exceptional funds, terminal failure or uncertain application | Inspect both systems and resolve through normal WHMCS accounting; no force-paid button |

An API lookup reports `COMPLETED` when BoltUtil core considers the payment confirmed or its callback delivered. That status alone does not prove WHMCS has provisioned a service. The plugin also checks merchant ownership, external ID, saved invoice USD amount, payable token amount, asset, network and optional LIVE environment. A browser return is never evidence of payment. Received token amounts, merchant net proceeds and platform fees are not invoice ledger amounts.

## Connection and reconciliation monitor

The configuration page links to the payment-record addon connection test. It validates saved settings and authenticated capabilities, and lists the configured eligible routes. It never creates a payment, transmits credentials to the browser, or tests callback reachability. A callback may have valid HTTPS syntax while being inaccessible from BoltUtil; independently verify the installed endpoint and a signed delivery in an authorized environment.

The local cron status card shows recent run and due-backlog counters. These are local observations, not a provider uptime test or evidence of funds received. Use the official WHMCS system cron (recommended every five minutes); if no recent run is recorded, check the host scheduler, PHP runtime and WHMCS Automation Status. The card can show paused, deferred or unavailable even if the public API is healthy.

Records are searchable and filterable, with bounded pagination. UTC creation/update/next-check timestamps are local record timestamps, not on-chain confirmation times. The checkout token amount is the amount requested, not the actual amount received.

## Investigating REVIEW

1. Record invoice ID, addon attempt ID and reason. Do not paste API keys, webhook secrets or raw signed headers into support tickets.
2. Check the corresponding BoltUtil payment, network, asset, amount and finality. Check WHMCS **Transactions** for `bu_` followed by the 32-character payment ID. Do not substitute a chain hash as this module's native transaction ID.
3. Compare the saved invoice balance with its current balance, credit, client currency and payment method. Determine whether the customer also paid through another gateway.
4. If a matching native transaction exists, a protected recheck can recover the local APPLIED marker without rerunning the helper. A mismatched receipt is not accepted.
5. If core hooks might already have run but no receipt exists, investigate the WHMCS module queue/service history before manually recording or refunding any money. This module intentionally will not repeat the potentially executed hook. Do not edit local state rows to bypass this guard.
6. Handle exceptional funds or refunds using an agreed merchant accounting process. This module does not initiate an on-chain transfer or expose a refund function.

Review reasons include `invoice_changed`, `transaction_conflict`, `received_amount_mismatch`, `application_uncertain`, `expired_with_funds`, `failed`, `cancelled`, `underpaid` and `overpaid`. Only a bounded allowlist is written to native gateway logs. The current backend normally uses FAILED/CANCELLED rather than UNDERPAID/OVERPAID; those additional statuses are handled defensively if reported by a compatible API.

## Recovery and callback responses

- HTTP 200 `{"status":"SUCCESS"}` acknowledges a durably applied, duplicate or retained-for-review event. It does not mean service provisioning necessarily succeeded.
- Bad signatures/stale timestamps fail with 401; malformed or mismatched events fail with 400/422; transient lookup/lock/database failures use 503. The sender must retry transient failures with a fresh timestamp/signature and stable event identity.
- Event deduplication stores a hash of the financial identity, not the entire raw payload: a legitimate retry can change nonfinancial status or delivery metadata. Financial identity collisions are rejected.
- Unknown external IDs are not attached to arbitrary invoices. External references encode this installation's System URL hash and invoice ID plus random suffix. Changing System URL after payments exist preserves their stored references; finish outstanding invoices before migration where possible.
- Cron checks at most five due attempts, with a time budget checked between attempts. Retry failures are deferred ten minutes; normal pending checks are five minutes. REVIEW, EXPIRED and APPLIED are excluded from automated polling.

## Database and lifecycle

Custom tables are `mod_boltutil_state`, `mod_boltutil_payments`, `mod_boltutil_events`. Unique payment/external/event identifiers and session-scoped MySQL advisory locks protect cross-request state. Native settlement participates in the existing Illuminate database connection/transaction and locks invoice, client and currency rows. Core invoice/transaction/client/currency tables must use InnoDB; activation refuses incompatible engines and never modifies core schema.

This version has no data-erasing deactivation. Deactivate the addon to pause new attempts and cron, resolve in-flight callbacks while the gateway remains active, then disable/remove the gateway. Keep accounting records and backups according to your retention policy. No cron secret or public reconciliation endpoint is needed.

WHMCS native helper behaviour, account balance semantics and external provisioning side effects still require the licensed acceptance matrix. SQL fixture transactions do not prove those behaviours.
