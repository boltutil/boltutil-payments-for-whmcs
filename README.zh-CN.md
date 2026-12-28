# BoltUtil WHMCS USDT 与 USDC 支付网关

[English](README.md) · 简体中文

[**加入 BoltUtil Telegram 开发者社区**](https://t.me/boltutil_developers) · [WHMCS 商城](https://marketplace.whmcs.com/product/9331-boltutil-usdt-usdc-payments-for-whmcs)

BoltUtil WHMCS 插件面向 VPS、主机、域名、软件许可、在线订阅等数字服务商户。客户在 WHMCS 账单中选择 USDT 或 USDC 及网络，进入 BoltUtil 托管收银台支付；资金直接到达商户配置的收款钱包。经链上验证及签名回调确认后，插件通过 WHMCS 原生账单支付接口记录入账，后续开通和续费由 WHMCS 原有自动化流程处理。

[**下载 1.0.0 正式版**](https://github.com/boltutil/boltutil-payments-for-whmcs/releases/download/v1.0.0/boltutil-whmcs-1.0.0.zip) · [版本说明](https://github.com/boltutil/boltutil-payments-for-whmcs/releases/tag/v1.0.0) · [官网](https://boltutil.com) · [接入文档](https://boltutil.com/developer-docs) · [价格](https://boltutil.com/pricing)

**1.0.0 正式版：**已在授权 WHMCS 9.1.3 / PHP 8.3.38 环境完成真实 Polygon 1 USDC 付款、签名回调及原生账单入账验证，并完成基础下单、API 能力查询与定时补查测试。其他版本、主题及商户开通流程仍需独立验证。

## 支付体验

<p align="center">
<img src="docs/screenshots/checkout-usdt.jpg" alt="WHMCS USDT 六条链付款选择" width="44%">
<img src="docs/screenshots/checkout-usdc.jpg" alt="WHMCS USDC 五条链付款选择" width="44%">
</p>

可使用受支持的钱包快捷支付、扫码或手动转账方式。快捷支付可自动填入交易信息，客户自行确认签名。扫码支持程度取决于钱包，仍须核对链、币种和精确金额。

<p align="center">
<img src="docs/screenshots/hosted-wallet.jpg" alt="钱包快捷支付演示" width="47%">
<img src="docs/screenshots/hosted-qr.jpg" alt="扫码与手动转账演示" width="47%">
</p>

上述托管收银台截图为演示画面，不是真实支付请求，不要扫描截图付款。

## 管理后台

![四步接入配置指引](docs/screenshots/setup-guide.jpg)

![网关配置与链开关](docs/screenshots/gateway-settings.jpg)

![连接诊断](docs/screenshots/connection-diagnostics.jpg)

![支付记录与状态筛选](docs/screenshots/payment-records.jpg)

![自动对账监控](docs/screenshots/automatic-reconciliation.jpg)

<p align="center"><img src="docs/screenshots/invoice-paid-simulation.jpg" alt="模拟入账后的 WHMCS 已支付账单" width="65%"></p>

后台截图来自私有授权测试环境，账单数据均用于测试，已隐藏内部回调地址和密钥。最后一张为模拟入账结果，不表示完成真实链上付款。

## 支持网络

| 网络 | USDT | USDC |
| --- | --- | --- |
| TRON (TRC20) | 支持 | 不支持 |
| Ethereum (ERC20) | 支持 | 原生 USDC |
| BNB Smart Chain (BEP20) | 支持 | Binance-Peg USDC |
| Polygon PoS | 支持 | 原生 USDC |
| Solana | 支持 | 原生 USDC |
| Base | Bridged USDT | 原生 USDC |

实际可用网络取决于商户钱包与平台路由配置。初次接入可优先考虑 BEP20，网络手续费通常较低；ERC20 适合已持有该链稳定币的客户。

## 安装和配置

1. 备份测试站和数据库，下载上述版本 ZIP，解压后将模块内的 `modules/` 与 `includes/` 合并至 WHMCS 根目录。
2. 系统设置 → 附加模块，启用 **BoltUtil Payment Records**，为适当的管理员角色授权。
3. 支付网关中启用 **BoltUtil — USDT & USDC**。
4. 注册 BoltUtil 商户账号，在 [API Keys](https://boltutil.com/dashboard/api-keys) 创建 LIVE API Key，并在 [Wallets](https://boltutil.com/dashboard/wallets) 配置收款地址。
5. 复制插件自动生成的回调地址，在 [Webhooks](https://boltutil.com/dashboard/webhooks) 注册同一商户的有效签名回调，填写 `bt_live_` 和 `whsec_` 密钥。回调地址示例：`https://billing.example.com/modules/gateways/callback/boltutil.php`。
6. 选择币种和网络、关闭 WHMCS 币种转换、保存，运行连接诊断。共享商户账号时，注意当前有效回调配置可能影响其他集成（例如 WooCommerce）；建议独立安排。
7. 确保 WHMCS 系统 cron 正常运行（建议每五分钟）。正式收款前验证真实支付、签名回调、单次入账及正常的服务开通流程。

要求：64 位 PHP 8.2+（与 WHMCS 官方兼容要求一致）、cURL、JSON、PDO MySQL、InnoDB 与 HTTPS。仅支持 USD 账单，最低待付 USD 1.00，账单精确至美分。

## 支付可靠性

下单采用持久化支付意图及幂等键；签名回调与独立 API 核验、账单锁、事件和交易去重保障账务处理。浏览器跳转或钱包提交交易哈希并不代表已收款。付款请以收银台显示的链上精确金额为准；账单记录的是原始 USD 待付余额。

已创建的订单绑定原付款网络，逾期后仍可能检测到有效期内的转账。不要重复付款；先由商户核对，再安排新的付款。续费仍需要用户授权，不支持自动扣款、自动退款或外汇换算。

模块免费开源，平台服务费用与链上手续费独立，具体见官网价格页。更多技术和运维细节见 [英文完整介绍](README.md) 与 [状态说明](docs/OPERATIONS.md)。

## 联系我们

[GitHub Issues](https://github.com/boltutil/boltutil-payments-for-whmcs/issues) · [开发者讨论](https://github.com/boltutil/boltutil/discussions) · [support@boltutil.com](mailto:support@boltutil.com)

不要公开 API Key、回调密钥、钱包私钥、助记词或用户账务信息。许可证：[GPL-2.0-or-later](LICENSE)。
