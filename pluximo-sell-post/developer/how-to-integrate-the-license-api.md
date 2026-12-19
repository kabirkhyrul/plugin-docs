---
title: How to integrate the Pluximo Sell Post license API
category: Pluximo Sell Post
type: how-to
audience: developers
---

# How to integrate the Pluximo Sell Post license API

Follow this guide to integrate the Pluximo Sell Post license API into a WordPress plugin, theme, or app so your software can activate, check, and deactivate customer license keys.

## How do I integrate the Pluximo Sell Post license API?

Send JSON `POST` requests to `https://<your-store>/wp-json/pluximo-sell-post/v1/license/{action}` where `{action}` is `activate`, `check`, or `deactivate`. No WordPress authentication header is needed; the license key is the credential.

### 1. Activate a key on a customer's site

Call `/license/activate` when a user enters their key. Pass the full URL in `site` (for example `home_url()`). The server normalizes `site` with `wp_parse_url( $site, PHP_URL_HOST )`, lowercases it, and strips a leading `www.`. Activating the same site again succeeds (`200`) without consuming another slot.

```php
$response = wp_remote_post(
	'https://your-store.example.com/wp-json/pluximo-sell-post/v1/license/activate',
	array(
		'timeout' => 10,
		'headers' => array( 'Content-Type' => 'application/json' ),
		'body'    => wp_json_encode(
			array(
				'key'  => $license_key,
				'site' => home_url(),
			)
		),
	)
);

$code = wp_remote_retrieve_response_code( $response );
$body = json_decode( wp_remote_retrieve_body( $response ), true );

if ( 200 === $code && ! empty( $body['valid'] ) ) {
	// Store the active license locally.
}
```

### 2. Check a license periodically

Call `/license/check` to confirm a key has not been revoked (for example after a Paddle refund). `site` is optional on `check`.

```php
$response = wp_remote_post(
	'https://your-store.example.com/wp-json/pluximo-sell-post/v1/license/check',
	array(
		'timeout' => 10,
		'headers' => array( 'Content-Type' => 'application/json' ),
		'body'    => wp_json_encode( array( 'key' => $license_key ) ),
	)
);
```

A revoked license still returns HTTP `200` on `check`, with `"valid": false` and `"status": "revoked"`:

```json
{
  "valid": false,
  "status": "revoked",
  "activations": 1,
  "max_activations": 1
}
```

### 3. Deactivate a site to free an activation slot

Call `/license/deactivate` when a customer clicks "Deactivate license" so they can move the key to another site.

```php
$response = wp_remote_post(
	'https://your-store.example.com/wp-json/pluximo-sell-post/v1/license/deactivate',
	array(
		'timeout' => 10,
		'headers' => array( 'Content-Type' => 'application/json' ),
		'body'    => wp_json_encode(
			array(
				'key'  => $license_key,
				'site' => home_url(),
			)
		),
	)
);
```

## How should my client handle error responses?

| HTTP status | `code` | When it happens | Recommended client behavior |
| --- | --- | --- | --- |
| `400` | `invalid_site` | `site` is empty or has no valid host on `activate` or `deactivate` | Ensure `site` includes a scheme and host, such as `https://example.com`. |
| `403` | `license_revoked` | Key was revoked (refunded or manually revoked) on `activate` | Inform the user the license is no longer active. |
| `404` | `invalid_key` | Key does not exist | Ask the user to check the key for typos (`PLX-…`). |
| `409` | `activation_limit` | Key is already active on `max_activations` other sites | Tell the user to deactivate an older site first. |

## Notes for client implementations

- **Site limits per product:** By default, each license allows `1` site (`pluximo_max_activations` post meta on the product post, copied to the license at purchase time).
- **Rate limiting:** The license API currently has no built-in rate limit; cache check results locally (for example, in a daily transient) instead of calling `/license/check` on every page load.
- **Case sensitivity:** `key` is trimmed and uppercased by the server, and `www.example.com` and `example.com` count as the same site.

## Related

- [Pluximo Sell Post REST API reference](rest-api-reference.md)
- [How Pluximo Sell Post checkout and fulfillment work](how-checkout-and-fulfillment-work.md)
- [Pluximo Sell Post blocks and stored data reference](blocks-and-stored-data-reference.md)
