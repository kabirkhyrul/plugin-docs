---
title: How Pluximo Sell Post checkout and fulfillment work
category: Pluximo Sell Post
type: explanation
audience: developers
---

# How Pluximo Sell Post checkout and fulfillment work

This page explains how Pluximo Sell Post checkout and fulfillment work from the moment a visitor clicks a Buy Now button until they receive a license key and protected download.

## How does Pluximo Sell Post checkout and fulfillment run end to end?

1. `SellPostServiceProvider::init()` registers the `pluximo-sell-post-paddle` script (`https://cdn.paddle.com/paddle/v2/paddle.js`, loaded in the footer) with an inline script that calls `Paddle.Environment.set("sandbox")` when `pluximo_sell_post_sandbox` is truthy, then `Paddle.Initialize({ token, eventCallback })`.
2. The `eventCallback` dispatches every Paddle.js event as a `pluximo-paddle` `CustomEvent` on `document` with `detail` set to the Paddle event object.
3. `blocks/buy-now/render.php` enqueues `pluximo-sell-post-paddle` only when the block renders with a valid `pri_[a-z\d]{26}` price ID and a non-empty `pluximo_sell_post_token` option. It renders an `<a class="paddle_button wp-element-button">` carrying `data-items` (`[{"priceId":"pri_…","quantity":1}]`) and `data-custom-data` (`{"post_id":123,"user_id":4}`).
4. On `wp_enqueue_scripts`, `SellPostServiceProvider::payment_link()` also enqueues `pluximo-sell-post-paddle` on any front-end URL that carries `?_ptxn=` when a token is saved, so Paddle's default payment link can open invoice and payment-retry checkouts.
5. When checkout finishes, Paddle sends a `transaction.completed` webhook and fires `checkout.completed` in the browser.

## How are Paddle webhooks verified and processed?

`Webhook::handle()` serves `POST /wp-json/pluximo-sell-post/v1/webhook`:

1. `Webhook::verify()` validates the `Paddle-Signature` header (`ts=<unix>;h1=<hex>`) against `Webhook::env( 'PADDLE_WEBHOOK_SECRET' )`. It rejects requests with an empty secret, missing timestamp, timestamp drift greater than `5` seconds (`abs( time() - $ts ) > 5`), or no matching `hash_hmac( 'sha256', $ts . ':' . $body, $secret )` digest, returning `401` (`invalid_signature`).
2. After signature verification passes, `Setup::record_webhook()` records the event type and UTC timestamp in `pluximo_sell_post_webhook`, scoped to a `wp_hash()` of the current environment and webhook secret.
3. Event routing:
   - `transaction.completed` calls `Webhook::completed()`.
   - `adjustment.created` and `adjustment.updated` call `Webhook::adjusted()`.
   - All other event types return `200` with a `null` body.

### License issuance on `transaction.completed`

`Webhook::completed()` never trusts `custom_data` on its own because `data-custom-data` originates in the browser:

- It checks that `$txn['items'][0]['price']['id']` is in `Licenses::prices( $post_id )` (the post's `paddle_price_id` meta plus every `pluximo-sell-post/buy-now` block price on that post, including inner blocks). A mismatch logs an `error_log()` line and returns `200` without issuing a license.
- If a row with the same `transaction_id` already exists, it returns `200` (idempotent retries).
- It fetches the customer email from Paddle (`GET customers/{customer_id}`). If the lookup fails or returns no email, it returns `500` (`customer_email`) so Paddle retries.
- It links a WordPress user once at purchase time: first by `custom_data.user_id` (`get_userdata()`), falling back to `get_user_by( 'email', $email )`, or `0` if none matches. Later, `Licenses::for_user()` queries by `user_id` only so registering a new account with a buyer's email cannot claim an earlier license.
- `Licenses::issue()` generates `PLX-XXXXX-XXXXX-XXXXX-XXXXX` (80 random bits from `random_bytes( 10 )`), copies `pluximo_max_activations` (minimum `1`) onto the row, inserts into `{prefix}pluximo_licenses`, and calls `Licenses::send()` to email the key and download URL via `wp_mail()`, saving `email_status` (`sent` or `failed`) and `emailed_at`.

## How does post-checkout browser polling work?

`blocks/buy-now/view.js` listens for `pluximo-paddle` with `event.detail.name === 'checkout.completed'`:

- It replaces the clicked Buy Now block's text with `Preparing your license key…` and polls `GET /wp-json/pluximo-sell-post/v1/purchase/{transaction_id}` every 2 seconds, up to 30 attempts (60 seconds).
- `RestController::purchase()` looks up the transaction in `{prefix}pluximo_licenses`. If no row exists yet (for example, a delayed or misconfigured webhook), it calls `Webhook::fulfill( $txn_id )`.
- `Webhook::fulfill()` rate-limits Paddle API lookups in fixed 1-minute transient windows (`pluximo_sell_post_lookup_{bucket}_{minute}`):
  - `30` per minute per IP (`REMOTE_ADDR`, normalized to a `/64` prefix for IPv6)
  - `6` per minute per `txn_id`
  - `120` per minute across the whole site
  Nothing is written if any bucket is at its cap.
- When allowed, `Webhook::fulfill()` fetches `transactions/{txn_id}?include=adjustments_totals` from Paddle. If `status` is `paid` or `completed` and `Webhook::refunded()` is false, it calls `Webhook::completed()`.
- `RestController::purchase()` only returns `{ "html": ... }` (`Licenses::owned_html()`) for an `active` license created within the last 24 hours (`DAY_IN_SECONDS`); otherwise it returns `404` (`not_found`).

## How are refunds and chargebacks handled?

`Webhook::adjusted()` ignores adjustments unless `action` is `refund` or `chargeback` and `status` is `approved`:

- If `type === 'full'`, it revokes the license immediately via `Licenses::revoke( $txn_id )`.
- Otherwise, `Webhook::fully_refunded()` fetches `transactions/{txn_id}?include=adjustments_totals` from Paddle (returning `500` `transaction_lookup` on API failure so Paddle retries).
- `Webhook::refunded()` compares `max( $adjustment_total, refund_breakdown + chargeback_breakdown )` against `details.totals.grand_total`, requiring the refunded total to be `> 0` (so `$0` / 100%-discount orders are never treated as refunded). When approved refunds and chargebacks cover `grand_total`, the license status is updated to `revoked`.

## How are paid downloads protected and served?

- `Installer::store()` writes uploaded ZIPs to `wp-content/uploads/pluximo-sell-post/<32-hex>-<sanitized-name>.zip.php`, prepending `Installer::GUARD` (`<?php http_response_code( 404 ); __halt_compiler();`). Any direct HTTP request executes the 404 guard (or receives 403 on hosts blocking PHP in uploads).
- On `admin_init`, `Installer::guard_existing()` scans the folder and re-saves any unguarded file behind `Installer::GUARD`, updating `pluximo_asset_file` on all posts referencing it and deleting the old file.
- `Licenses::download()` hooks into `template_redirect` for `?pluximo_download=<license_key>`. It requires an `active` license and an existing file, otherwise responds with `403`. For `.php` guarded files, it seeks past `strlen( Installer::GUARD )`, strips the 32-hex prefix and `.php` suffix from `Content-Disposition`, and streams the ZIP with `fpassthru()`.

## How does license activation prevent race conditions?

In `RestController::license()`, activating a new site checks `Licenses::activations( $license ) >= $license->max_activations`, inserts the `(license_id, site)` row into `{prefix}pluximo_activations`, and then recounts total activations. If parallel requests pushed the count over `max_activations`, the newly inserted row is deleted and the route fails closed with `409` (`activation_limit`).

## Related

- [Pluximo Sell Post REST API reference](rest-api-reference.md)
- [How to integrate the Pluximo Sell Post license API](how-to-integrate-the-license-api.md)
- [Pluximo Sell Post blocks and stored data reference](blocks-and-stored-data-reference.md)
