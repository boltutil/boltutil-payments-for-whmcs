# BoltUtil Payments for WHMCS

Accept USDT and USDC for USD invoices through non-custodial BoltUtil Hosted Checkout. The package includes the payment gateway, payment records addon, module source and installation instructions.

## Current beta release

**0.2.0-preview** adds branded gateway settings and billing pages, connection diagnostics, searchable payment records, and automatic reconciliation monitoring.

- [Download the installation ZIP](https://github.com/boltutil/boltutil-payments-for-whmcs/releases/download/v0.2.0-preview/boltutil-whmcs-0.2.0-preview.zip)
- [Release notes](https://github.com/boltutil/boltutil-payments-for-whmcs/releases/tag/v0.2.0-preview)
- [SHA-256 checksum](https://github.com/boltutil/boltutil-payments-for-whmcs/releases/download/v0.2.0-preview/SHA256SUMS)

68 isolated core scenarios passed on PHP 8.2 and 8.3, plus additional diagnostics and reconciliation tests; disposable MySQL 8.4 tests passed. Basic checkout, simulated invoice settlement, authenticated capabilities and scheduled reconciliation were exercised on licensed WHMCS 9.1.3 development software. **Live signed callback delivery and full compatibility acceptance remain pending.** Use a private staging installation first.

The module is free under GPL-2.0-or-later. A configured BoltUtil merchant account is required. Service fees and blockchain fees depend on your configuration and payment route.

[Integration support](https://github.com/boltutil/boltutil/discussions) · [BoltUtil website](https://boltutil.com)
