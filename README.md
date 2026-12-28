# BoltUtil USDT & USDC Payments for WHMCS

[English](README.md) · [简体中文](README.zh-CN.md)

[**Join the BoltUtil Developers community on Telegram**](https://t.me/boltutil_developers) · [WHMCS Marketplace](https://marketplace.whmcs.com/product/9331-boltutil-usdt-usdc-payments-for-whmcs)

**Accept USDT and USDC payments for WHMCS invoices with a non-custodial stablecoin payment gateway for web hosting, VPS, domains, software licences and digital subscriptions.**

BoltUtil Payments for WHMCS is a free, open-source payment gateway module that connects WHMCS billing to [BoltUtil Hosted Checkout](https://boltutil.com/). It offers a branded stablecoin checkout, verified invoice settlement, payment records and reconciliation tools. Funds are sent directly to the merchant's configured wallet rather than held in a gateway balance.

Customers choose a stablecoin and blockchain network, then pay with a supported connected wallet or use QR/manual transfer. BoltUtil monitors blockchain transactions and sends signed webhooks; the module independently verifies payment status before recording payment through WHMCS's native invoice-payment helper.

[![Version](https://img.shields.io/badge/release-1.0.0-green)](https://github.com/boltutil/boltutil-payments-for-whmcs/releases/tag/v1.0.0)
[![License](https://img.shields.io/badge/license-GPL--2.0--or--later-green)](LICENSE)
[![Tokens](https://img.shields.io/badge/stablecoins-USDT%20%7C%20USDC-teal)](#supported-stablecoins-and-networks)

[**Download v1.0.0**](https://github.com/boltutil/boltutil-payments-for-whmcs/releases/download/v1.0.0/boltutil-whmcs-1.0.0.zip) · [Release notes](https://github.com/boltutil/boltutil-payments-for-whmcs/releases/tag/v1.0.0) · [Developer documentation](https://boltutil.com/developer-docs) · [Plans and pricing](https://boltutil.com/pricing) · [Support](mailto:support@boltutil.com)

> **Stable release 1.0.0:** verified on licensed WHMCS 9.1.3 / PHP 8.3.38, including a real 1 USDC Polygon payment, signed webhook delivery and native invoice settlement. Other WHMCS versions, themes and merchant-specific automation need separate staging validation.

## Why BoltUtil?

| Feature | Benefit for hosting and digital-service businesses |
| --- | --- |
| Non-custodial stablecoin payments | Receive payments directly in your own configured wallet; no wallet private key or recovery phrase required by this module. |
| USDT & USDC | Offer familiar dollar-denominated stablecoins on six blockchain networks and up to eleven routes. |
| Hosted crypto checkout | Customers choose their currency and network, then confirm payment with a supported wallet or transfer manually. |
| Automatic invoice reconciliation | Verified payment updates the native WHMCS invoice; normal configured WHMCS provisioning and renewal logic stays in WHMCS. |
| Branded merchant experience | Consistent checkout, four-step setup guide, network toggles, payment records and scoped billing-page styling. |
| Connection diagnostics | Check saved gateway settings, API access, wallet routes and the installed webhook handler without creating an order. |
| Payment records & recovery | Search, filter, inspect and recheck attempts; view bounded cron reconciliation and backlog. |
| Free module | GPL-2.0-or-later software, versioned install ZIP and source. BoltUtil service and blockchain fees are separate. |

## Checkout screenshots

**USDT and USDC network selection** — the actual checkout template with synthetic payment data. No payment is created by this preview.

<p align="center">
  <img src="docs/screenshots/checkout-usdt.jpg" alt="WHMCS USDT payment gateway: TRC20, ERC20, BEP20, Polygon, Solana and Base" width="44%">
  <img src="docs/screenshots/checkout-usdc.jpg" alt="WHMCS USDC payment gateway: Ethereum, BNB Smart Chain, Polygon, Solana and Base" width="44%">
</p>

### BoltUtil Hosted Checkout

Customers review the exact token amount and receiving network. On supported devices and wallets, the quick-payment option fills the transaction details before the customer reviews and signs. Alternatively, customers may scan a QR code or copy the receiving address and amount. QR capabilities differ by wallet; always check token, network and exact amount before sending.

<p align="center">
  <img src="docs/screenshots/hosted-wallet.jpg" alt="Illustrative BoltUtil hosted checkout with connected-wallet payment" width="47%">
  <img src="docs/screenshots/hosted-qr.jpg" alt="Illustrative BoltUtil hosted checkout with QR and manual transfer instructions" width="47%">
</p>

<p align="center">
  <img src="docs/screenshots/hosted-confirming.jpg" alt="Illustrative crypto payment confirmation in progress" width="47%">
  <img src="docs/screenshots/hosted-confirmed.jpg" alt="Illustrative stablecoin payment confirmed screen" width="47%">
</p>

The Hosted Checkout images are **illustrative demo states**, with fictional amounts, identifiers and receiving information. They are not live payment requests, real transactions or proof of the WHMCS webhook test. Do not scan or pay a screenshot.

## Merchant administration

### Guided setup and network settings

The plugin adds a guided configuration experience to WHMCS's native gateway settings. Set up your API credentials, receiving wallets and signed callback, then enable the desired networks. The interface preserves native WHMCS settings and payment logic.

![BoltUtil WHMCS setup guide in the development installation](docs/screenshots/setup-guide.jpg)

![WHMCS gateway settings and network toggles, credentials masked](docs/screenshots/gateway-settings.jpg)

### Connection diagnostics

A read-only test verifies saved settings and authenticated BoltUtil capabilities, lists eligible token/network routes and checks the local callback handler. It does not create payments or verify inbound webhook reachability.

![BoltUtil connection diagnostics showing eleven available routes and private webhook reachability warning](docs/screenshots/connection-diagnostics.jpg)

### Payment records and automatic reconciliation

Search by invoice, attempt, payment or external order ID; filter by local status, inspect attempt details and recheck remote status. Scheduled recovery uses the normal WHMCS system cron and reports its latest run and backlog.

![WHMCS BoltUtil payment records with payment statuses, search and filters](docs/screenshots/payment-records.jpg)

![BoltUtil automatic reconciliation status and backlog](docs/screenshots/automatic-reconciliation.jpg)

### Native WHMCS invoice settlement

After verified settlement, WHMCS records a normal invoice transaction. The simulated development case below shows a paid invoice and zero remaining USD balance; it does not represent a real blockchain payment or completed live callback.

<p align="center"><img src="docs/screenshots/invoice-paid-simulation.jpg" alt="Simulated WHMCS invoice with Paid status and native USD ledger" width="65%"></p>

All admin screenshots were captured on December 26, 2026 from the private licensed WHMCS 9.1.3 development environment. Test invoices and simulated data only. Credentials are masked and internal callback addresses are omitted from screenshots.

## Supported stablecoins and networks

| Blockchain network | USDT (Tether) | USDC |
| --- | --- | --- |
| TRON (TRC20) | USDT | Not supported |
| Ethereum (ERC20) | USDT | Native USDC |
| BNB Smart Chain (BEP20) | USDT | Binance-Peg USDC |
| Polygon PoS | USDT | Native USDC |
| Solana | USDT | Native USDC |
| Base | Bridged USDT | Native USDC |

The available routes depend on BoltUtil service availability, active merchant wallet configuration and your gateway settings. Token variants are not interchangeable. For new integrations, BNB Smart Chain (BEP20) is often a practical starting point for low network fees; Ethereum (ERC20) is useful for customers already holding stablecoins there. Actual blockchain fees depend on network conditions and the payment method.

## Install the WHMCS module

1. Download the [versioned installation package](https://github.com/boltutil/boltutil-payments-for-whmcs/releases/download/v1.0.0/boltutil-whmcs-1.0.0.zip). Do **not** use GitHub's automatically generated source archive as an installation ZIP. [SHA-256 manifest](https://github.com/boltutil/boltutil-payments-for-whmcs/releases/download/v1.0.0/SHA256SUMS).
2. Back up your staging WHMCS filesystem and database. Extract the ZIP and merge its `modules/` and `includes/` directories into the WHMCS root. Do not overwrite entire core directories.
3. Open **System Settings → Addon Modules**, activate **BoltUtil Payment Records**, and grant the appropriate administrator roles access. The addon creates three dedicated tables without modifying core schemas.
4. Open **System Settings → Payment Gateways** (or Apps & Integrations in your WHMCS version) and activate **BoltUtil — USDT & USDC**.
5. Configure the gateway as described below. Use staging and one dedicated merchant configuration for testing.

### System requirements

- 64-bit PHP 8.2 or newer, supported by your WHMCS release; PHP cURL with verified TLS, JSON and PDO MySQL.
- Transactional InnoDB tables and MySQL advisory locks on the primary database connection.
- A properly configured HTTPS WHMCS System URL, normally reachable from BoltUtil for live callback delivery.
- A BoltUtil merchant account and active receiving wallet(s).
- **USD** client accounts and invoices, minimum remaining balance USD 1.00, with cent precision. Disable **Convert To For Processing**.
- WHMCS 9.1.3 / PHP 8.3.38 was tested end-to-end, including real Polygon USDC payment and signed webhook settlement. Earlier versions and other 9.x builds have not completed the full acceptance matrix.

## Configure in five steps

1. **Register a BoltUtil merchant account** at [boltutil.com](https://boltutil.com/).
2. **Configure receiving wallets and API access.** Create a LIVE key beginning with `bt_live_` in [API Keys](https://boltutil.com/dashboard/api-keys). Add active receiving addresses for each chain under [Wallets](https://boltutil.com/dashboard/wallets). Never enter your private keys or mnemonic recovery words.
3. **Set up a signed callback.** Copy the automatically generated webhook URL from the gateway settings and register it in [Webhooks](https://boltutil.com/dashboard/webhooks). Its format is:

   ```text
   https://billing.example.com/modules/gateways/callback/boltutil.php
   ```

   Include the WHMCS installation subdirectory if applicable. Save the latest active signing secret (`whsec_`) for the same merchant. Use a dedicated merchant/webhook arrangement if another integration, such as WooCommerce, uses the account: changing the merchant's active webhook can affect future orders on that integration.
4. **Save the WHMCS settings.** Enter both credentials into the masked password fields, enable the desired token/network combinations, display the gateway on the order form and save. Use USD invoices and disable currency conversion.
5. **Verify the integration.** Run the read-only connection diagnostic. Make sure the official WHMCS system cron runs regularly (five minutes recommended). On authorised staging, verify a small real payment, signed webhook, single USD invoice transaction, final Paid status and any intended WHMCS provisioning or renewal behavior before live sales.

## How a WHMCS crypto payment works

```text
Customer opens unpaid USD invoice
             ↓
Selects USDT or USDC and network
             ↓
BoltUtil Hosted Checkout (exact token amount and receiving address)
             ↓
Wallet signature / QR or manual transfer → on-chain verification
             ↓
Signed webhook + independent merchant API status check
             ↓
Native WHMCS invoice transaction and Paid status
             ↓
Normal configured WHMCS service provisioning / renewal
```

The exact checkout token amount may differ from the USD invoice amount due to matching offsets. Always pay the exact displayed stablecoin amount on the specified network; do not round it or subtract a withdrawal fee. The module records the saved USD invoice balance, not the raw token transfer amount. A wallet transaction ID or browser return alone is **not** evidence of a completed payment.

### Reliability and security

- Immutable payment intents and stable idempotency keys reduce duplicate checkout creation.
- Timestamped raw-body HMAC verification and independently authenticated payment lookup bind the payment to its invoice, token, network and amount.
- Durable event/transaction deduplication and per-invoice MySQL locks help prevent duplicate native invoice accounting.
- Pending attempts are rechecked through bounded WHMCS cron recovery. Irregular amounts, conflicts, uncertain native side effects and other exceptions require review; no forced paid action is provided.
- API keys and webhook secrets are stored through native WHMCS gateway settings. No wallet seed phrase or private key is requested. Logs exclude raw signed requests and secrets.
- For operations and review states, read [Payment states and operations](docs/OPERATIONS.md).

## FAQ

**Can I accept USDT for VPS hosting, domains, VPN subscriptions or digital products?**

Yes, for supported USD-denominated WHMCS invoices. The module records payment; provisioning remains the responsibility of the merchant's configured WHMCS products and automation.

**Are recurring invoices supported?**

Customers can pay renewal invoices with stablecoins. This is not an automatic recurring wallet debit; every payment requires customer authorization.

**Does the module hold my customers' funds?**

No. Payments go directly to the receiving wallet configured by the merchant in BoltUtil.

**Does the plugin support automatic refunds or other currencies?**

No. This module does not initiate refunds, FX quotes, automatic wallet debits or testnet payments. Only USD invoices are supported.

**Can customers switch network after creating a payment?**

A created payment is bound to its selected route. Do not pay again if a transfer was already sent. An expired order can still have a previously on-time transfer detected; contact the merchant and reconcile it before arranging a replacement payment.

**Is the module free?**

The module is free and open-source under GPL-2.0-or-later. BoltUtil service allowances, subscription options and fees depend on your plan and payment route. Network and exchange withdrawal fees are separate. See [current pricing](https://boltutil.com/pricing).

**What about a lost or delayed callback?**

Check the payment record, verify the merchant payment and use the protected recheck function or normal scheduled reconciliation. Do not mark invoices paid solely because the customer returned from checkout.

**Is it production-certified by WHMCS?**

No. This is an independent third-party stable release, tested end-to-end on licensed WHMCS 9.1.3 / PHP 8.3.38. It is not a WHMCS certification; test your own version, theme and provisioning configuration before production use.

## Support and development

- [BoltUtil website](https://boltutil.com)
- [Payment API and developer documentation](https://boltutil.com/developer-docs)
- [GitHub Issues](https://github.com/boltutil/boltutil-payments-for-whmcs/issues) for module feedback
- [Developer discussions](https://github.com/boltutil/boltutil/discussions)
- Email [support@boltutil.com](mailto:support@boltutil.com) for integration assistance.

Never include secrets, private keys, customer data or full signed request headers in a public issue. Report security concerns privately by email.

The installable ZIP contains the module's source, installation documentation and licence. The repository homepage documents the module and links to these versioned packages. See [CHANGELOG](CHANGELOG.md) and [LICENSE](LICENSE). WHMCS and token/network names identify compatible third-party integrations; no endorsement is implied.
