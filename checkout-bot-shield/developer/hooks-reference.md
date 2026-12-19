---
title: Hooks reference
category: Checkout Bot Shield
type: reference
audience: developers
---

# Hooks reference

Checkout Bot Shield has one hook of its own. The shared Pluximo modules that ship with the plugin add more hooks. They are listed in the second part of this page. No hook is deprecated.

## Checkout Bot Shield hooks

### cbshield_checkout_attempt_limit

Filters the number of checkout attempts that one visitor can make in 300 seconds.

| Item | Value |
| --- | --- |
| Type | Filter |
| Source | `includes/VelocityDetector.php`, `VelocityDetector::limit()` |
| Return | `int`. The plugin casts the value with `(int)`. |

| Parameter | Type | Description |
| --- | --- | --- |
| `$limit` | `int` | Attempts allowed per window. Default `3`. |
| `$session_hash` | `string` | 64-character hex hash of the visitor IPv4 address or IPv6 /64 network. |

The plugin applies the filter on each checkout attempt. It also applies it on each status request from the AI abilities, and once per stored visitor when the list ability runs. A value below `1` blocks every checkout attempt.

This example allows 10 attempts:

```php
add_filter( 'cbshield_checkout_attempt_limit', function ( int $limit, string $session_hash ): int {
	return 10;
}, 10, 2 );
```

This example allows 20 attempts for one office IP address. `Ip::bucket()` builds the same hash that the plugin compares.

```php
add_filter( 'cbshield_checkout_attempt_limit', function ( int $limit, string $session_hash ): int {
	if ( \Pluximo\Shield\V1\Ip::bucket( '203.0.113.10' ) === $session_hash ) {
		return 20;
	}

	return $limit;
}, 10, 2 );
```

## Shared Pluximo hooks

These hooks come from the `foundation` and `admin-shell` modules in `modules/`. Other Pluximo plugins ship the same modules and the same hooks.

### pluximo_product_registered

Fires when a Pluximo product registers with the shared runtime, during `plugins_loaded`.

| Parameter | Type | Description |
| --- | --- | --- |
| `$product` | `Pluximo\Foundation\Product` | The product. For this plugin, the slug is `checkout-bot-shield`. |

Return: none.

```php
add_action( 'pluximo_product_registered', function ( \Pluximo\Foundation\Product $product ): void {
	if ( 'checkout-bot-shield' === $product->get_slug() ) {
		error_log( 'Checkout Bot Shield registered.' );
	}
} );
```

### pluximo_foundation_initialized

Declared in `Foundation::init()` with one parameter, `string $version`. In this plugin, no code calls `Foundation::init()`, so the action does not fire.

```php
add_action( 'pluximo_foundation_initialized', function ( string $version ): void {
	error_log( 'Pluximo Foundation ' . $version );
} );
```

### pluximo_admin_home_render

Fires when WordPress renders the `Pluximo > Extensions & Support` page. If any callback is attached, the default app mount point (`#pluximo-home-app`) does not print. Your callback must print the whole page.

Parameters: none. Return: none.

```php
add_action( 'pluximo_admin_home_render', function (): void {
	echo '<div class="wrap"><h1>Custom Pluximo page</h1></div>';
} );
```

### pluximo_support_submit_url

Filters the URL that the support form posts tickets to. The plugin also builds the ticket status URL from this value. It replaces `/support/submit` with `/support/status`.

| Parameter | Type | Description |
| --- | --- | --- |
| `$url` | `string` | Default `https://pluximo.com/support/wp-json/pluximo/v1/support/submit`. |

Return: `string`.

```php
add_filter( 'pluximo_support_submit_url', function ( string $url ): string {
	return 'https://staging.example.com/support/wp-json/pluximo/v1/support/submit';
} );
```

### pluximo_support_ticket_submitted

Fires before the support form sends a ticket to the remote URL.

| Parameter | Type | Description |
| --- | --- | --- |
| `$data` | `array` | Keys: `ticket_id` (int), `category` (string), `email` (string), `message` (string), `system_info` (array, empty when the user did not include it), `site_url` (string), `submitted_at` (string, GMT `Y-m-d H:i:s`). |

Return: none.

```php
add_action( 'pluximo_support_ticket_submitted', function ( array $data ): void {
	error_log( 'Pluximo support ticket #' . $data['ticket_id'] );
} );
```

### pluximo_addons_feed_url

Filters the URL of the add-ons feed on the Add-ons & Integrations tab. If the value is empty, the tab shows a built-in list. The plugin caches the feed in the `pluximo_addons_feed_v2` transient for one day.

| Parameter | Type | Description |
| --- | --- | --- |
| `$url` | `string` | Default `https://pluximo.com/wp-json/wp/v2/posts?categories=11,1&per_page=100&_embed=wp:featuredmedia&_fields=slug,link,title,excerpt,categories,_links,_embedded`. |

Return: `string`.

```php
add_filter( 'pluximo_addons_feed_url', '__return_empty_string' );
```
