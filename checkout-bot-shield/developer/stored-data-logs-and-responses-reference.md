---
title: Stored data, logs, and responses reference
category: Checkout Bot Shield
type: reference
audience: developers
---

# Stored data, logs, and responses reference

This page lists the data that Checkout Bot Shield stores, the log entries that it writes, and the responses that a blocked shopper gets.

## Constants

| Constant | Value |
| --- | --- |
| `CBSHIELD_VERSION` | `2.0.0` |
| `CBSHIELD_PLUGIN_FILE` | Full path to `checkout-bot-shield.php` |
| `VelocityDetector::WINDOW` | `300` |
| `VelocityDetector::PREFIX` | `cbshield_velocity_window_` |
| `VelocityDetector::GENERATION` | `cbshield_velocity_generation` |

## Stored data

| Item | Type | Name | Value |
| --- | --- | --- | --- |
| Attempt window | Transient | `cbshield_velocity_window_{generation}_{session_hash}` | Array of `int` Unix timestamps. Expiry 300 seconds from the last recorded attempt. |
| Generation token | Option | `cbshield_velocity_generation` | 16-character hex string. Not set until the first "unblock everyone" request, so the default is an empty string. |
| Lock | MySQL named lock | `pxshield_` followed by 40 hex characters | Held for the read and the write of one window. Timeout 1 second. |

Before the first "unblock everyone" request, the generation is empty. Then a key looks like `cbshield_velocity_window__9f2c...` with two underscores.

`session_hash` is `hash( 'sha256', substr( inet_pton( $ip ), 0, 8 ) . wp_salt() )`. For an IPv4-mapped IPv6 address, the plugin uses the IPv4 part.

## Log entries

The plugin writes through `wc_get_logger()` with the source `cbshield`.

| Message | Level | Context keys |
| --- | --- | --- |
| `CBShield: Session blocked due to velocity threshold` | warning | `source`, `session_hash`, `attempt_count`, `limit` |
| `CBShield: Unblock request completed` | notice | `source`, `user_id`, `all`, `session_hash`, `cleared` |
| `CBShield: Unblock request failed` | warning | `source`, `user_id`, `all`, `session_hash`, `error` |

`attempt_count` is the number of counted attempts at the time of the block. It can be lower than `limit` when the limiter denied the attempt because a parallel request held the lock for more than 1 second.

In the unblock entries, `session_hash` is `null` when the request had no valid `ip` or `session_hash`, for example a request with only `all: true`. `error` is the `WP_Error` code.

## Responses to a blocked shopper

All checkout types use the message `Too many checkout attempts. Please try again later.` from the `checkout-bot-shield` text domain.

| Checkout type | Hook | Response |
| --- | --- | --- |
| Store API (`POST /wc/store/checkout`, `/wc/store/v1/checkout`, and the same routes with `/{id}`) | `rest_pre_dispatch` | HTTP 429 with the JSON body below. |
| Classic checkout (`wc-ajax=checkout` and form post) | `woocommerce_before_checkout_process` | `Exception`. WooCommerce shows the message as an error notice. |
| Classic order-pay | `woocommerce_before_pay_action` | `wc_add_notice()` with type `error`. WooCommerce stops before payment. |

The Store API response body:

```json
{
  "code": "blocked_by_cbshield",
  "message": "Too many checkout attempts. Please try again later.",
  "data": {
    "status": 429
  }
}
```
