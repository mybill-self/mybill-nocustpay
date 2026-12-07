# NoCustPay integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: payment gateway
- Slug: `nocustpay`
- Class: `Modules\PaymentGateways\Nocustpay\NocustpayGateway`
- Installed path: `modules/payment-gateways/nocustpay/NocustpayGateway.php`

## Features

- `webhooks` — signed webhook notifications

## Settings

- `api_key` (password), required — API Key. Created on the API Keys page. Needs the payments:read and payments:write permissions.
- `webhook_secret` (password), required — Webhook Signing Secret. From the Webhooks page in your NoCustPay dashboard.
- `network` (select) — Lock to network. Optional. Your active wallets must accept it.
- `coin` (select) — Lock to coin. Only used when a network is set above.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
