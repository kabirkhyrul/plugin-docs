---
title: Pluximo Sell Post blocks and stored data reference
category: Pluximo Sell Post
type: reference
audience: developers
---

# Pluximo Sell Post blocks and stored data reference

This reference lists all Pluximo Sell Post blocks and stored data, including options, constants, post meta, transients, database tables, protected files, and WordPress hooks.

## What are the Pluximo Sell Post blocks and stored data?

Pluximo Sell Post registers two dynamic blocks, stores settings and setup state in WordPress options, attaches product metadata to posts, and keeps licenses and site activations in two custom tables.

## Blocks

### `pluximo-sell-post/buy-now`

Dynamic block (`blocks/buy-now/render.php`, `viewScript` `blocks/buy-now/view.js`).

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `priceId` | `string` | `""` | Paddle price ID (`pri_[a-z\d]{26}`). Falls back to post meta `paddle_price_id`. |
| `label` | `string` | `"Buy now"` | Button label markup (escaped with `wp_kses_post()`). |

Example block markup:

```html
<!-- wp:pluximo-sell-post/buy-now {"priceId":"pri_01h1234567890abcdefghijklm","label":"Buy plugin"} /-->
```

### `pluximo-sell-post/my-purchases`

Dynamic block (`blocks/my-purchases/render.php`) with no attributes. Renders a login link (`wp_login_url( get_permalink() )`) when logged out, or the current user's licenses from `Licenses::for_user( wp_get_current_user() )`.

## Front-end script, events, and query parameters

| Surface | Name | Purpose |
| --- | --- | --- |
| Script handle | `pluximo-sell-post-paddle` | Loads `https://cdn.paddle.com/paddle/v2/paddle.js` in footer with inline `Paddle.Initialize()` |
| DOM event | `pluximo-paddle` | `CustomEvent` dispatched on `document` with `detail` set to each Paddle.js event |
| Query parameter | `_ptxn` | Enqueues `pluximo-sell-post-paddle` on any page so Paddle's default payment link can open checkout |
| Query parameter | `pluximo_download` | Streams the product ZIP on `template_redirect` for an `active` license key (`/?pluximo_download=PLX-…`) |

## Secrets precedence (`Webhook::env()`)

For `PADDLE_API_KEY` and `PADDLE_WEBHOOK_SECRET`, the plugin checks in order:

1. Environment variable (`getenv( $name )`)
2. PHP constant in `wp-config.php` (`defined( $name )`)
3. WordPress option (`pluximo_sell_post_api_key` or `pluximo_sell_post_webhook_secret`)

Example `wp-config.php` configuration:

```php
define( 'PADDLE_API_KEY', 'pdl_live_apikey_...' );
define( 'PADDLE_WEBHOOK_SECRET', 'pdl_ntfset_...' );
```

## WordPress options

| Option | Type | Default | Autoload | Purpose |
| --- | --- | --- | --- | --- |
| `pluximo_sell_post_token` | `string` | `""` | Yes | Paddle client-side token (`show_in_rest: true`) |
| `pluximo_sell_post_sandbox` | `boolean` | `false` | Yes | Whether to target Paddle Sandbox (`show_in_rest: true`) |
| `pluximo_sell_post_api_key` | `string` | `""` | No | Fallback Paddle API key saved via `/admin/secrets` |
| `pluximo_sell_post_webhook_secret` | `string` | `""` | No | Fallback webhook secret saved via `/admin/secrets` or `/admin/auto-setup` |
| `pluximo_sell_post_setup` | `array` | `[]` | No | `{ closed: bool, done: string[] }` for Getting Started checklist |
| `pluximo_sell_post_connection` | `array` | — | No | Last `test_connection()` result with salted `scope` hash |
| `pluximo_sell_post_webhook` | `array` | — | No | Last verified webhook `{ type, at, scope }` |
| `pluximo_sell_post_db` | `string` | `"2"` | Yes | Installed schema version (`Installer::DB_VERSION`) |

## Post meta

| Meta key | Type | Default | `show_in_rest` | Purpose |
| --- | --- | --- | --- | --- |
| `paddle_price_id` | `string` | `""` | No (unregistered custom field) | Fallback Paddle price ID when a Buy Now block has no `priceId` |
| `pluximo_asset_file` | `string` | `""` | No | Stored filename in `wp-content/uploads/pluximo-sell-post/` (`sanitize_file_name`) |
| `pluximo_max_activations` | `integer` | `1` | Yes | Site limit copied onto each new license for this post (`absint`, clamped to `>= 1`) |

## Transients

| Key pattern | Expiry | Purpose |
| --- | --- | --- |
| `pluximo_sell_post_lookup_ip_{md5(ip)}_{minute}` | `60` seconds | Per-IP (IPv6 `/64`) lookup cap (`30`/min) for `Webhook::fulfill()` |
| `pluximo_sell_post_lookup_txn_{txn_id}_{minute}` | `60` seconds | Per-transaction lookup cap (`6`/min) for `Webhook::fulfill()` |
| `pluximo_sell_post_lookup_all_{minute}` | `60` seconds | Site-wide lookup cap (`120`/min) for `Webhook::fulfill()` |

## Database tables

Created on activation by `Installer::install()` and upgraded on `init` by `Installer::upgrade()` when `pluximo_sell_post_db !== '2'`.

### `{prefix}pluximo_licenses`

| Column | Type | Default / Constraints |
| --- | --- | --- |
| `id` | `BIGINT` | Primary key, auto-increment |
| `license_key` | `VARCHAR(32)` | Unique (`license_key`), format `PLX-XXXXX-XXXXX-XXXXX-XXXXX` |
| `transaction_id` | `VARCHAR(64)` | Unique (`transaction_id`), Paddle `txn_…` |
| `post_id` | `BIGINT` | Post ID sold |
| `price_id` | `VARCHAR(64)` | Paddle `pri_…` |
| `customer_id` | `VARCHAR(64)` | Paddle `ctm_…` |
| `email` | `VARCHAR(100)` | Indexed (`email`) |
| `user_id` | `BIGINT` | Default `0`, indexed (`user_id`) |
| `status` | `VARCHAR(20)` | Default `'active'` (`active` or `revoked`) |
| `max_activations` | `INT` | Default `1` |
| `created_at` | `DATETIME` | UTC `Y-m-d H:i:s` |
| `email_status` | `VARCHAR(20)` | Default `''` (`sent`, `failed`, or `''`) |
| `emailed_at` | `DATETIME` | Nullable, UTC `Y-m-d H:i:s` |

### `{prefix}pluximo_activations`

| Column | Type | Default / Constraints |
| --- | --- | --- |
| `id` | `BIGINT` | Primary key, auto-increment |
| `license_id` | `BIGINT` | References `pluximo_licenses.id` |
| `site` | `VARCHAR(191)` | Lowercase host without `www.` |
| `created_at` | `DATETIME` | UTC `Y-m-d H:i:s` |

Unique composite index `license_site` on `(license_id, site)`.

## Protected uploads folder

- Path: `wp-content/uploads/pluximo-sell-post/` (`Installer::dir()`)
- Guarded filename regex (`Installer::GUARDED`): `/^[a-f\d]{32}-.+\.php$/`
- Guard header (`Installer::GUARD`): `<?php http_response_code( 404 ); __halt_compiler();`
- Reserved filenames (`Installer::RESERVED`): `.`, `..`, `.htaccess`, `index.php`, `pluximo-probe.zip`

## Core WordPress hooks registered

`SellPostServiceProvider::register()` attaches callbacks to: `init` (settings, post meta, blocks, script, `Installer::upgrade`), `wp_enqueue_scripts` (`payment_link`), `rest_api_init` (`RestController::register`), `template_redirect` (`Licenses::download`), `admin_init` (`Installer::guard_existing`), `update_option_pluximo_sell_post_sandbox` (`Setup::environment_changed`), `admin_menu`, and `admin_enqueue_scripts`.

Pluximo Sell Post does not fire custom PHP actions or filters, does not register AI abilities, WP-CLI commands, or shortcodes, and does not delete its options, tables, or uploads folder on uninstall.

## Related

- [How Pluximo Sell Post checkout and fulfillment work](how-checkout-and-fulfillment-work.md)
- [Pluximo Sell Post REST API reference](rest-api-reference.md)
- [How to integrate the Pluximo Sell Post license API](how-to-integrate-the-license-api.md)
