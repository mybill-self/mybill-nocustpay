# NoCustPay for MyBill

Non-custodial crypto payments (USDT, USDC, BTC, ETH) paid straight to your own wallet, confirmed by signed webhook and a status check.

This is the official NoCustPay payment gateway for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- NoCustPay website: https://nocustpay.com
- NoCustPay API documentation: https://nocustpay.com/docs/api/

## What it does

- Signed webhook notifications

## Supported currencies

USD, EUR, GBP, CAD, AUD, JPY, CNY, KRW, INR, BDT, PKR, LKR, NPR, IDR, MYR, SGD, THB, PHP, VND, AED, SAR, TRY, EGP, NGN, KES, GHS, ZAR, BRL, MXN, ARS and COP

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **NoCustPay** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the NoCustPay credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| API Key | password | Yes |
| Webhook Signing Secret | password | Yes |
| Lock to network | select | No |
| Lock to coin | select | No |

- **API Key** — Created on the API Keys page. Needs the payments:read and payments:write permissions.
- **Webhook Signing Secret** — From the Webhooks page in your NoCustPay dashboard.
- **Lock to network** — Optional. Your active wallets must accept it.
- **Lock to coin** — Only used when a network is set above.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-nocustpay/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
