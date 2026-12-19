---
title: Pluximo Sell Post REST API reference
category: Pluximo Sell Post
type: reference
audience: developers
---

# Pluximo Sell Post REST API reference

This reference documents every endpoint in the Pluximo Sell Post REST API under namespace `pluximo-sell-post/v1` (`https://example.com/wp-json/pluximo-sell-post/v1`).

## What routes are in the Pluximo Sell Post REST API?

| Route | Method | Auth / Permission | Purpose |
| --- | --- | --- | --- |
| `/webhook` | `POST` | `Paddle-Signature` HMAC | Receive Paddle transaction and adjustment webhooks |
| `/purchase/{txn}` | `GET` | Public (`txn_[a-z\d]{26}`) | Poll for license HTML within 24 hours of purchase |
| `/license/{action}` | `POST` | Public (license key) | Activate, deactivate, or check a license |
| `/admin/licenses` | `GET` | `manage_options` | List or search the newest 100 licenses |
| `/admin/licenses/{id}` | `POST` | `manage_options` | Revoke or restore a license |
| `/admin/licenses/{id}/resend` | `POST` | `manage_options` | Resend an active license's email |
| `/admin/secrets` | `POST` | `manage_options` | Write-only save for API key and webhook secret |
| `/admin/products/{id}/file` | `POST` | `manage_options` | Upload or replace a product's ZIP file |
| `/admin/setup` | `GET` | `manage_options` | Read Getting Started checklist state |
| `/admin/setup` | `POST` | `manage_options` | Save manual checklist steps and closed state |
| `/admin/test-connection` | `POST` | `manage_options` | Test Paddle API key permissions and default payment link |
| `/admin/auto-setup` | `POST` | `manage_options` | Create token, webhook destination, and default payment link in Paddle |
| `/admin/test-email` | `POST` | `manage_options` | Send a test email to the current admin |

Admin routes require a logged-in administrator (`manage_options`) with a `wp_rest` nonce in `X-WP-Nonce` or an application password. Client-side token and sandbox mode are saved through core WordPress `POST /wp-json/wp/v2/settings` (`pluximo_sell_post_token`, `pluximo_sell_post_sandbox`).

## Public routes

### POST /webhook

Receives Paddle v2 webhooks. Requires the `Paddle-Signature` header (`ts=<unix>;h1=<sha256_hex>`) signed with `PADDLE_WEBHOOK_SECRET` within 5 seconds of server time.

Handled `event_type` values: `transaction.completed`, `adjustment.created`, `adjustment.updated`. Other signed events return `200` with `null`.

```bash
curl -X POST https://example.com/wp-json/pluximo-sell-post/v1/webhook \
  -H 'Content-Type: application/json' \
  -H 'Paddle-Signature: ts=1760000000;h1=<64-hex-hmac>' \
  --data '{"event_type":"transaction.completed","data":{"id":"txn_01h..."}}'
```

| Status | Error code | Cause |
| --- | --- | --- |
| `200` | — | Processed, duplicate, ignored event, or price/post mismatch |
| `401` | `invalid_signature` | Missing, expired (>5s), or invalid `Paddle-Signature` |
| `500` | `customer_email` | Paddle customer email lookup failed (Paddle retries) |
| `500` | `transaction_lookup` | Paddle transaction lookup failed during refund check (Paddle retries) |

### GET /purchase/{txn}

Returns license key and download button markup for a transaction from the last 24 hours. Path regex: `txn_[a-z\d]{26}`. If the license row does not exist yet, calls `Webhook::fulfill()` (rate-limited to 30/min per IP or IPv6 `/64`, 6/min per `txn`, 120/min site-wide).

```bash
curl https://example.com/wp-json/pluximo-sell-post/v1/purchase/txn_01h1234567890abcdefghijklm
```

Success (`200`):

```json
{
  "html": "<p>Your license key: <code>PLX-ABCDE-12345-FGHIJ-67890</code></p><p><a class=\"wp-element-button\" href=\"https://example.com/?pluximo_download=PLX-ABCDE-12345-FGHIJ-67890\">Download</a></p>"
}
```

Error: `404` `not_found` when the transaction is unpaid, revoked, older than 24 hours, or rate-limited before fulfillment.

### POST /license/{action}

`{action}` must be `activate`, `deactivate`, or `check`.

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `key` | `string` | Yes | — | License key (trimmed and uppercased) |
| `site` | `string` | For `activate` and `deactivate` | `""` | Full site URL, e.g. `https://example.com` (normalized to lowercase host without `www.`) |

```bash
curl -X POST https://example.com/wp-json/pluximo-sell-post/v1/license/activate \
  -H 'Content-Type: application/json' \
  -d '{"key":"PLX-ABCDE-12345-FGHIJ-67890","site":"https://client.example.com"}'
```

Success (`200`):

```json
{
  "valid": true,
  "status": "active",
  "activations": 1,
  "max_activations": 1
}
```

| Status | Error code | Cause |
| --- | --- | --- |
| `400` | `invalid_site` | `site` missing or has no parseable host (for `activate` or `deactivate`) |
| `403` | `license_revoked` | Attempted to `activate` a revoked license |
| `404` | `invalid_key` | License key not found |
| `409` | `activation_limit` | License already active on `max_activations` other sites |

For full client examples, see [How to integrate the Pluximo Sell Post license API](how-to-integrate-the-license-api.md).

## Admin routes

### GET /admin/licenses

Lists up to 100 newest licenses. Optional query parameter `search` (`string`, default `""`) matches `email`, `license_key`, or `transaction_id` with `LIKE %term%`.

```bash
curl -H 'X-WP-Nonce: <nonce>' \
  'https://example.com/wp-json/pluximo-sell-post/v1/admin/licenses?search=buyer@example.com'
```

Response (`200`): array of license objects with `id`, `key`, `email`, `status`, `postTitle`, `editUrl`, `transactionId`, `maxActivations`, `createdAt`, `emailStatus`, `emailedAt`, and `sites` (`string[]`).

### POST /admin/licenses/{id}

Updates a license's status.

| Parameter | Type | Required | Allowed values |
| --- | --- | --- | --- |
| `status` | `string` | Yes | `active`, `revoked` |

```bash
curl -X POST https://example.com/wp-json/pluximo-sell-post/v1/admin/licenses/12 \
  -H 'Content-Type: application/json' \
  -H 'X-WP-Nonce: <nonce>' \
  -d '{"status":"revoked"}'
```

Response (`200`): `{ "status": "revoked" }`.

### POST /admin/licenses/{id}/resend

Resends the license email for an `active` license.

```bash
curl -X POST https://example.com/wp-json/pluximo-sell-post/v1/admin/licenses/12/resend \
  -H 'X-WP-Nonce: <nonce>'
```

Response (`200`): `{ "emailStatus": "sent", "emailedAt": "2026-12-19 17:00:00" }`.
Error: `400` `not_active` if the license is missing or revoked.

### POST /admin/secrets

Write-only endpoint to store the Paddle API key and/or webhook secret in options (`pluximo_sell_post_api_key`, `pluximo_sell_post_webhook_secret`, `autoload = false`). Empty strings leave existing values unchanged; environment variables and `wp-config.php` constants still take precedence.

| Parameter | Type | Default | Validation |
| --- | --- | --- | --- |
| `api_key` | `string` | `""` | Empty, or `/^pdl_(live\|sdbx)_apikey_[a-z\d]{26}_[a-zA-Z\d]{22}_[a-zA-Z\d]{3}$\|^[a-z\d]{50}$/` |
| `webhook_secret` | `string` | `""` | Up to 200 chars, no whitespace (`/^\S*$/`) |

```bash
curl -X POST https://example.com/wp-json/pluximo-sell-post/v1/admin/secrets \
  -H 'Content-Type: application/json' \
  -H 'X-WP-Nonce: <nonce>' \
  -d '{"api_key":"pdl_sdbx_apikey_..."}'
```

Response (`200`): `{ "apiKey": true, "webhookSecret": true }`.
Errors: `400` `invalid_api_key`, `400` `invalid_webhook_secret`.

### POST /admin/products/{id}/file

Uploads a multipart `.zip` file (`file` field) for post `{id}`, saves it behind `Installer::GUARD`, updates `pluximo_asset_file`, and deletes the replaced file if no other post uses it.

```bash
curl -X POST https://example.com/wp-json/pluximo-sell-post/v1/admin/products/42/file \
  -H 'X-WP-Nonce: <nonce>' \
  -F 'file=@my-plugin.zip'
```

Response (`200`): `{ "file": "<32-hex>-my-plugin.zip.php", "fileExists": true, "folder": "protected" }`.
Errors: `404` `not_found`, `400` `upload_failed`, `400` `not_zip`, `500` `move_failed`.

### GET /admin/setup and POST /admin/setup

Reads or saves Getting Started checklist state (`pluximo_sell_post_setup`).

`POST` parameters:

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `done` | `string[]` | `[]` | Allowed keys (`Setup::MANUAL`): `email`, `preview`, `sandbox_email`, `sandbox_download`, `live_price` |
| `closed` | `boolean` | `false` | Whether the checklist card is collapsed |

```bash
curl -X POST https://example.com/wp-json/pluximo-sell-post/v1/admin/setup \
  -H 'Content-Type: application/json' \
  -H 'X-WP-Nonce: <nonce>' \
  -d '{"done":["email","preview"],"closed":false}'
```

Response (`200`): `{ "guide", "newPost", "closed", "done", "licenses", "test", "webhook" }`.

### POST /admin/test-connection

Checks the saved API key against Paddle (`customers?per_page=1`, `transactions?per_page=1`, `settings/checkout-url`) and saves the scoped result in `pluximo_sell_post_connection`.

```bash
curl -X POST https://example.com/wp-json/pluximo-sell-post/v1/admin/test-connection \
  -H 'X-WP-Nonce: <nonce>'
```

Response (`200`): `{ "ok": true, "customer": true, "transaction": true, "paymentLink": "https://example.com/", "checkedAt": "2026-12-19 17:00:00" }` (`paymentLink` is `null` if the key lacks `checkout_settings.read`, or `""` if unset in Paddle).
Errors: `400` `no_api_key`, `400` `wrong_environment`, `400` `invalid_api_key`, `502` `paddle_unreachable`.

### POST /admin/auto-setup

Uses the saved API key to create missing Paddle resources in the selected environment: client-side token (`POST client-tokens`), webhook destination (`POST notification-settings` if none is active for `/webhook` and `PADDLE_WEBHOOK_SECRET` is not locked by env/constant), and default payment link (`PATCH settings/checkout-url` to `home_url( '/' )` only when unset).

```bash
curl -X POST https://example.com/wp-json/pluximo-sell-post/v1/admin/auto-setup \
  -H 'X-WP-Nonce: <nonce>'
```

Response (`200`): `{ "token": true, "webhook": true, "paymentLink": true, "clientToken": "test_...", "webhookSecret": true }`. Any step that failed returns Paddle's error detail string instead of `true`.
Errors: `400` `no_api_key`, `400` `wrong_environment`.

### POST /admin/test-email

Sends a test email via `wp_mail()` to `wp_get_current_user()->user_email`.

```bash
curl -X POST https://example.com/wp-json/pluximo-sell-post/v1/admin/test-email \
  -H 'X-WP-Nonce: <nonce>'
```

Response (`200`): `{ "sent": true, "to": "admin@example.com" }`.

## Related

- [How Pluximo Sell Post checkout and fulfillment work](how-checkout-and-fulfillment-work.md)
- [How to integrate the Pluximo Sell Post license API](how-to-integrate-the-license-api.md)
- [Pluximo Sell Post blocks and stored data reference](blocks-and-stored-data-reference.md)
