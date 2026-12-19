---
title: How Checkout Bot Shield checks a checkout request
category: Checkout Bot Shield
type: explanation
audience: developers
---

# How Checkout Bot Shield checks a checkout request

This page explains the path of one checkout request through the plugin, and the reasons for the main design choices.

## Boot

On `plugins_loaded`, `checkout-bot-shield.php` boots `Pluximo\CheckoutBotShield\Plugin` through the shared Pluximo `PluginKernel`. The kernel boots the shared `admin-shell` module, which adds the `Pluximo` admin menu. Then it runs `ShieldServiceProvider::register()`.

The service provider does four things:

1. It registers the AI abilities through `Mcp\ShieldAbilities::register()`.
2. It declares compatibility with WooCommerce High-Performance Order Storage on `before_woocommerce_init`.
3. It hooks `SessionController::block_store_api_checkout()` to `rest_pre_dispatch` at priority 10.
4. It hooks the classic checkout handlers to `woocommerce_before_checkout_process` and `woocommerce_before_pay_action`.

## Where the check runs

The plugin checks the request before WooCommerce processes the order. Each checkout type uses a different hook, because each stops in a different way.

The block checkout sends a `POST` request to the Store API. On `rest_pre_dispatch`, the plugin matches the route against `#^/wc/store(/v1)?/checkout(/\d+)?$#i`. That pattern covers both Store API namespaces and the order-pay route `checkout/{id}`. When the visitor is over the limit, the plugin returns a `WP_REST_Response` with status 429. It returns a response object, not a `WP_Error`, because batch requests pass the raw value to typed `rest_post_dispatch` callbacks.

The classic checkout fires `woocommerce_before_checkout_process` inside the try block of `WC_Checkout::process_checkout()`. The plugin throws an `Exception`, and WooCommerce shows the message as an error notice. This covers `wc-ajax=checkout` and the form post without JavaScript.

The classic order-pay form fires `woocommerce_before_pay_action` outside a try block. There, the plugin adds an error notice with `wc_add_notice()`. WooCommerce then stops before `process_payment()`.

## How the plugin tells visitors apart

`Pluximo\Shield\V1\Ip::resolve()` reads `$_SERVER['REMOTE_ADDR']` and validates it. The plugin passes no trusted proxies, so it never reads `X-Forwarded-For`. Forwarded headers come from the client, and a bot can send any value. Behind a CDN, the server itself must write the visitor address into `REMOTE_ADDR`.

`Ip::bucket()` turns the address into a 64-character SHA-256 hash, the `session_hash`. It hashes the first 8 bytes of the packed address with `wp_salt()`. For IPv4, that is the full address. For IPv6, that is the /64 network, because one household or device often gets a full /64. The bucket treats an IPv4-mapped IPv6 address as IPv4. The salt keeps raw IP addresses out of the database and the logs.

If `REMOTE_ADDR` is missing or invalid, the bucket is `null` and the plugin skips the limit. One shared counter for all such requests would block unrelated shoppers together.

## How attempts are counted

`VelocityDetector::hit()` asks `Pluximo\Shield\V1\RateLimiter` to record one attempt. The limiter keeps a list of Unix timestamps in one transient per visitor. It drops timestamps older than 300 seconds each time it reads the list. This gives a sliding window, not a fixed 5-minute period.

The limiter wraps the read and the write in a MySQL `GET_LOCK()` with a 1-second timeout. Without the lock, parallel requests from one bot can all read "2 attempts" and all pass. If a parallel request holds the lock past the timeout, the limiter denies the attempt. On databases without `GET_LOCK()`, such as SQLite, the call returns `null` and the limiter runs without a lock.

A blocked attempt is not recorded. A bot that keeps sending requests during the block does not push the end of the block later.

The limit comes from the [`cbshield_checkout_attempt_limit`](hooks-reference.md#cbshield_checkout_attempt_limit) filter on each call. The window length is the `VelocityDetector::WINDOW` constant and has no filter.

## How unblocking works

The transient key has three parts: the `cbshield_velocity_window_` prefix, a generation token, and the `session_hash`. The token is in the `cbshield_velocity_generation` option. It is an empty string until the first "unblock everyone" request.

To unblock one visitor, the plugin deletes that transient. To unblock everyone, it saves a new random token. All old keys stop matching, and their transients expire within 5 minutes. This works with any persistent object cache, where WordPress cannot delete transients by prefix. The token is random, not a counter, because two parallel increments can write back an older value and bring old blocks back.

For the same reason, listing blocked visitors reads the options table. With a persistent object cache, the transients are not in that table, so the list ability returns an error. See [AI abilities reference](ai-abilities-reference.md#checkout-bot-shieldlist-blocks).

A change to the WordPress salts also changes every `session_hash`. It has the same effect as "unblock everyone".

## Uninstall

`uninstall.php` deletes the rows in the options table that start with `_transient_cbshield_velocity_window_` and `_transient_timeout_cbshield_velocity_window_`. It also deletes the `cbshield_velocity_generation` option. With a persistent object cache, the transients stay in the cache until they expire. The plugin keeps its WooCommerce log files.

## Related pages

- [Stored data, logs, and responses reference](stored-data-logs-and-responses-reference.md)
- [How to set up the plugin behind a CDN or proxy](../user/how-to-set-up-the-plugin-behind-a-cdn-or-proxy.md)
- [How to unblock a shopper](../user/how-to-unblock-a-shopper.md)
