---
title: Hooks reference
category: Pluximo Form Blocks
type: reference
audience: developers
---

# Hooks reference

Pluximo Form Blocks 1.5.0 has 48 hooks. All classes of the plugin are `final`. To change the behavior, use these hooks.

Put the snippets in a custom plugin or in the `functions.php` file of your theme. For the order in which the hooks run, see [How a form submission works](how-form-submission-works.md).

No hook is deprecated in this version.

## Contents

- [Submission](#submission)
- [Validation](#validation)
- [Sanitization](#sanitization)
- [Spam protection](#spam-protection)
- [Email alerts](#email-alerts)
- [Settings](#settings)
- [Entries REST API](#entries-rest-api)
- [Entry retention](#entry-retention)
- [Assets](#assets)

## Submission

### `pluximo_form_block_before_submission`

Action. Runs after validation and sanitization, before the plugin saves the entry.

| Parameter | Type | Description |
| --- | --- | --- |
| `$fields` | `array<string, mixed>` | Sanitized field values, keyed by field ID. |
| `$form_id` | `string` | The form ID. |

```php
add_action( 'pluximo_form_block_before_submission', function ( array $fields, string $form_id ): void {
	error_log( "Pluximo form {$form_id} received " . count( $fields ) . ' fields.' );
}, 10, 2 );
```

### `pluximo_form_block_after_submission`

Action. Runs after the plugin saves the entry and sends the email alert.

| Parameter | Type | Description |
| --- | --- | --- |
| `$fields` | `array<string, mixed>` | Sanitized field values, keyed by field ID. |
| `$form_id` | `string` | The form ID. |
| `$entry_id` | `int` | The ID of the new entry. |

```php
add_action( 'pluximo_form_block_after_submission', function ( array $fields, string $form_id, int $entry_id ): void {
	if ( 'newsletter' !== $form_id || empty( $fields['email'] ) ) {
		return;
	}

	wp_remote_post( 'https://crm.example.com/api/leads', array(
		'body' => array( 'email' => $fields['email'], 'entry' => $entry_id ),
	) );
}, 10, 3 );
```

## Validation

### `pluximo_form_block_custom_validation`

Filter. Adds your own rules after the built-in rules pass. Return a `WP_Error` to reject the submission. The error data becomes the `errors` object of the response, so key it by field ID.

| Parameter | Type | Description |
| --- | --- | --- |
| `$result` | `true\|WP_Error` | Default `true`. |
| `$form_data` | `array<string, mixed>` | Raw field values, keyed by field ID. |
| `$form_id` | `string` | The form ID. |

Returns: `true|WP_Error`.

```php
add_filter( 'pluximo_form_block_custom_validation', function ( $result, array $form_data, string $form_id ) {
	$email = (string) ( $form_data['email'] ?? '' );
	if ( str_ends_with( $email, '@example.org' ) ) {
		return new WP_Error(
			'blocked_domain',
			'Please correct the errors below.',
			array( 'email' => 'Please use a different email address.' )
		);
	}

	return $result;
}, 10, 3 );
```

### `pluximo_form_block_expected_fields`

Filter. Changes the field list that the plugin reads from a block editor form. The plugin uses the `required` key of each field. This filter does not run for Elementor forms.

| Parameter | Type | Description |
| --- | --- | --- |
| `$fields` | `array<string, array{type: string, required: bool}>` | Fields keyed by field ID. |
| `$form_id` | `string` | The form ID. |
| `$post_id` | `int` | The ID of the post that holds the form. |

Returns: `array<string, array<string, mixed>>`.

```php
add_filter( 'pluximo_form_block_expected_fields', function ( array $fields, string $form_id, int $post_id ): array {
	if ( isset( $fields['phone'] ) ) {
		$fields['phone']['required'] = true;
	}

	return $fields;
}, 10, 3 );
```

### `pluximo_form_block_field_config`

Filter. Changes the rules for one field of a block editor form. The configuration array has the keys `type`, `required`, `minLength`, `maxLength`, `pattern`, and `invalidMessage`.

| Parameter | Type | Description |
| --- | --- | --- |
| `$config` | `array<string, mixed>` | The rules that the plugin guessed from the field ID. |
| `$field_id` | `string` | The field ID. |

Returns: `array<string, mixed>`.

```php
add_filter( 'pluximo_form_block_field_config', function ( array $config, string $field_id ): array {
	if ( 'zip' === $field_id ) {
		$config['pattern']        = '^[0-9]{5}$';
		$config['invalidMessage'] = 'Please enter a 5-digit ZIP code.';
	}

	return $config;
}, 10, 2 );
```

### `pluximo_form_block_field_type_mapping`

Filter. Changes the words in a field ID that select a field type.

| Parameter | Type | Description |
| --- | --- | --- |
| `$mapping` | `array<string, string[]>` | Type to list of words. Default keys: `email`, `url`, `tel`, `textarea`, `checkbox`, `radio`, `select`. |

Returns: `array<string, string[]>`.

```php
add_filter( 'pluximo_form_block_field_type_mapping', function ( array $mapping ): array {
	$mapping['url'] = array( 'url', 'website' ); // Remove "link".

	return $mapping;
} );
```

### `pluximo_form_block_required_field_patterns`

Filter. Changes the words in a field ID that make the field required on the server.

| Parameter | Type | Description |
| --- | --- | --- |
| `$patterns` | `string[]` | Default `array( 'email', 'name' )`. |

Returns: `string[]`.

```php
add_filter( 'pluximo_form_block_required_field_patterns', function (): array {
	return array(); // Use only the Required setting of each block.
} );
```

### `pluximo_form_block_max_fields`

Filter. Changes the maximum number of fields in one submission. The plugin reads this filter at `rest_api_init`, so add it before that hook.

| Parameter | Type | Description |
| --- | --- | --- |
| `$max_fields` | `int` | Default `50`. |

Returns: `int`.

```php
add_filter( 'pluximo_form_block_max_fields', fn (): int => 80 );
```

### `pluximo_form_block_max_field_length`

Filter. Changes the maximum number of characters in one value. The plugin reads this filter at `rest_api_init`.

| Parameter | Type | Description |
| --- | --- | --- |
| `$max_length` | `int` | Default `10000`. |

Returns: `int`.

```php
add_filter( 'pluximo_form_block_max_field_length', fn (): int => 5000 );
```

### `pluximo_form_block_max_option_selections`

Filter. Changes the maximum number of choices in one checkbox or multi-select value. The plugin reads this filter at `rest_api_init`.

| Parameter | Type | Description |
| --- | --- | --- |
| `$max_selections` | `int` | Default `50`. |

Returns: `int`.

```php
add_filter( 'pluximo_form_block_max_option_selections', fn (): int => 10 );
```

### `pluximo_form_block_textarea_max_lines`

Filter. Changes the maximum number of lines in a textarea value.

| Parameter | Type | Description |
| --- | --- | --- |
| `$max_lines` | `int` | Default `100`. |

Returns: `int`.

```php
add_filter( 'pluximo_form_block_textarea_max_lines', fn (): int => 300 );
```

### `pluximo_form_block_allowed_url_protocols`

Filter. Changes the URL schemes that a URL field accepts.

| Parameter | Type | Description |
| --- | --- | --- |
| `$protocols` | `string[]` | Default `array( 'http', 'https' )`. |

Returns: `string[]`.

```php
add_filter( 'pluximo_form_block_allowed_url_protocols', fn (): array => array( 'https' ) );
```

### `pluximo_form_block_dangerous_regex_patterns`

Filter. Changes the regex fragments that make the plugin reject a `pattern` rule. A rejected pattern fails the field with "Invalid validation pattern."

| Parameter | Type | Description |
| --- | --- | --- |
| `$fragments` | `string[]` | Default `(?:`, `(?=`, `(?!`, `(?<=`, `(?<!`, `\x`, `\u`, `\p`. |

Returns: `string[]`.

```php
add_filter( 'pluximo_form_block_dangerous_regex_patterns', function ( array $fragments ): array {
	return array_values( array_diff( $fragments, array( '(?:' ) ) );
} );
```

## Sanitization

### `pluximo_form_block_sanitize_field_value`

Filter. Changes one value after the plugin sanitizes it.

| Parameter | Type | Description |
| --- | --- | --- |
| `$result` | `mixed` | The sanitized value. A string, or an array of strings for checkboxes. |
| `$value` | `mixed` | The raw value. |
| `$field_id` | `string` | The field ID, after `sanitize_key()`. |

Returns: `mixed`.

```php
add_filter( 'pluximo_form_block_sanitize_field_value', function ( $result, $value, string $field_id ) {
	return 'phone' === $field_id && is_string( $result )
		? preg_replace( '/[^0-9+]/', '', $result )
		: $result;
}, 10, 3 );
```

## Spam protection

### `pluximo_form_block_enable_honeypot`

Filter. Turns the honeypot check on or off.

| Parameter | Type | Description |
| --- | --- | --- |
| `$enabled` | `bool` | The `enable_honeypot` key of the stored option. `false` when no one saved the settings yet. |

Returns: `bool`.

```php
add_filter( 'pluximo_form_block_enable_honeypot', '__return_true' );
```

### `pluximo_form_block_honeypot_fields`

Filter. Changes the names of the trap fields. The plugin renders only `_plx_hp`. If you add a name, you must also add a hidden field with that name to your form.

| Parameter | Type | Description |
| --- | --- | --- |
| `$fields` | `string[]` | Default `array( '_plx_hp', 'website_hp' )`. |

Returns: `string[]`.

```php
add_filter( 'pluximo_form_block_honeypot_fields', function ( array $fields ): array {
	$fields[] = 'fax_number';

	return $fields;
} );
```

### `pluximo_form_block_enable_throttling`

Filter. Turns the rate limit on or off.

| Parameter | Type | Description |
| --- | --- | --- |
| `$enabled` | `bool` | The value of the `PLUXIMO_FORM_BLOCK_ENABLE_SMART_THROTTLING` constant. Default `true`. |

Returns: `bool`.

```php
add_filter( 'pluximo_form_block_enable_throttling', '__return_false' );
```

### `pluximo_form_block_max_submissions_per_hour`

Filter. Changes the base number of tries for one IP in one time window.

| Parameter | Type | Description |
| --- | --- | --- |
| `$max` | `int` | The `max_submissions_per_hour` setting. Default `10`. |

Returns: `int`.

```php
add_filter( 'pluximo_form_block_max_submissions_per_hour', fn (): int => 25 );
```

### `pluximo_form_block_throttle_time_window`

Filter. Changes the length of the time window in seconds.

| Parameter | Type | Description |
| --- | --- | --- |
| `$seconds` | `int` | Default `HOUR_IN_SECONDS` (3600). |

Returns: `int`.

```php
add_filter( 'pluximo_form_block_throttle_time_window', fn (): int => 30 * MINUTE_IN_SECONDS );
```

### `pluximo_form_block_shared_ip_multiplier`

Filter. Changes the multiplier for an IP that the plugin thinks is shared.

| Parameter | Type | Description |
| --- | --- | --- |
| `$multiplier` | `int` | Default `3`. Values below 1 count as 1. |

Returns: `int`.

```php
add_filter( 'pluximo_form_block_shared_ip_multiplier', fn (): int => 5 );
```

### `pluximo_form_block_adjusted_throttle_limit`

Filter. Changes the final limit for one IP, after the shared IP multiplier.

| Parameter | Type | Description |
| --- | --- | --- |
| `$limit` | `int` | The limit after the multiplier. |
| `$ip_address` | `string` | The client IP. |
| `$base_limit` | `int` | The limit before the multiplier. |

Returns: `int`.

```php
add_filter( 'pluximo_form_block_adjusted_throttle_limit', function ( int $limit, string $ip_address, int $base_limit ): int {
	return min( $limit, 30 );
}, 10, 3 );
```

### `pluximo_form_block_throttle_whitelist`

Filter. Lists IP addresses that the rate limit skips.

| Parameter | Type | Description |
| --- | --- | --- |
| `$ips` | `string[]` | Default empty array. |

Returns: `string[]`.

```php
add_filter( 'pluximo_form_block_throttle_whitelist', fn (): array => array( '203.0.113.10' ) );
```

### `pluximo_form_block_trusted_proxies`

Filter. Lists proxy addresses. When `REMOTE_ADDR` is in this list, the plugin reads the client IP from `X-Forwarded-For`.

| Parameter | Type | Description |
| --- | --- | --- |
| `$proxies` | `string[]` | Default empty array. |

Returns: `string[]`.

```php
add_filter( 'pluximo_form_block_trusted_proxies', fn (): array => array( '198.51.100.7', '198.51.100.8' ) );
```

### `pluximo_form_block_client_ip`

Filter. Changes the client IP after the plugin resolves it. The plugin uses this IP for the rate limit, Turnstile, the entry, and the email alert.

| Parameter | Type | Description |
| --- | --- | --- |
| `$ip` | `string` | The resolved IP, or `0.0.0.0`. The plugin changes `::1` to `127.0.0.1`. |

Returns: `string`.

```php
add_filter( 'pluximo_form_block_client_ip', function ( string $ip ): string {
	$cf_ip = isset( $_SERVER['HTTP_CF_CONNECTING_IP'] ) ? sanitize_text_field( wp_unslash( $_SERVER['HTTP_CF_CONNECTING_IP'] ) ) : '';

	return filter_var( $cf_ip, FILTER_VALIDATE_IP ) ? $cf_ip : $ip;
} );
```

Use this snippet only when all traffic comes through Cloudflare. Otherwise, a visitor can send a fake header.

### `pluximo_form_block_turnstile_verify_url`

Filter. Changes the Cloudflare siteverify URL. It runs for submissions and for the **Test & Verify Keys** button.

| Parameter | Type | Description |
| --- | --- | --- |
| `$url` | `string` | Default `https://challenges.cloudflare.com/turnstile/v0/siteverify`. |

Returns: `string`.

```php
add_filter( 'pluximo_form_block_turnstile_verify_url', fn (): string => 'https://turnstile-proxy.example.com/siteverify' );
```

### `pluximo_form_block_turnstile_timeout`

Filter. Changes the timeout of the siteverify request in seconds.

| Parameter | Type | Description |
| --- | --- | --- |
| `$seconds` | `int` | Default `8` for submissions, `12` for **Test & Verify Keys**. |

Returns: `int`.

```php
add_filter( 'pluximo_form_block_turnstile_timeout', fn (): int => 15 );
```

## Email alerts

### `pluximo_form_block_send_email_notifications`

Filter. Stops the alert for one submission. It runs only when the **Enable Email Notifications** setting is on.

| Parameter | Type | Description |
| --- | --- | --- |
| `$send` | `bool` | Default `true`. |
| `$form_data` | `array<string, mixed>` | Sanitized field values. |
| `$form_id` | `string` | The form ID. |

Returns: `bool`.

```php
add_filter( 'pluximo_form_block_send_email_notifications', function ( bool $send, array $form_data, string $form_id ): bool {
	return 'newsletter' === $form_id ? false : $send;
}, 10, 3 );
```

### `pluximo_form_block_email_recipients`

Filter. Changes who gets the alert. The plugin drops each address that fails `is_email()`. If no address is left, it does not send.

| Parameter | Type | Description |
| --- | --- | --- |
| `$recipients` | `string` | Comma-separated addresses. Default: the `notification_email` setting. |
| `$form_data` | `array<string, mixed>` | Sanitized field values. |
| `$form_id` | `string` | The form ID. |

Returns: `string`.

```php
add_filter( 'pluximo_form_block_email_recipients', function ( string $recipients, array $form_data, string $form_id ): string {
	return 'support' === ( $form_data['department'] ?? '' )
		? 'support@example.com'
		: $recipients;
}, 10, 3 );
```

### `pluximo_form_block_email_subject`

Filter. Changes the subject. The plugin runs `sanitize_text_field()` on the result.

| Parameter | Type | Description |
| --- | --- | --- |
| `$subject` | `string` | The `email_subject` setting. If it is empty: `[Site name] New Form Submission`. |
| `$form_data` | `array<string, mixed>` | Sanitized field values. |
| `$form_id` | `string` | The form ID. |

Returns: `string`.

```php
add_filter( 'pluximo_form_block_email_subject', function ( string $subject, array $form_data, string $form_id ): string {
	return sprintf( '%s (%s)', $subject, $form_id );
}, 10, 3 );
```

### `pluximo_form_block_email_placeholders`

Filter. Changes the values for the `{{key}}` placeholders of the template in `views/email-notification.php`. All values are HTML. Escape any value that you add.

Default keys: `email_subject`, `site_name`, `intro_text`, `field_rows`, `form_id_label`, `form_id`, `time_label`, `submitted_at`, `ip_label`, `ip_address`, `footer_text`.

| Parameter | Type | Description |
| --- | --- | --- |
| `$placeholders` | `array<string, string>` | Placeholder key to HTML value. |
| `$form_data` | `array<string, mixed>` | Sanitized field values. |
| `$form_id` | `string` | The form ID. |

Returns: `array<string, string>`.

```php
add_filter( 'pluximo_form_block_email_placeholders', function ( array $placeholders ): array {
	$placeholders['ip_address']  = esc_html__( 'Hidden', 'my-plugin' );
	$placeholders['footer_text'] = esc_html( get_bloginfo( 'name' ) );

	return $placeholders;
} );
```

### `pluximo_form_block_email_message`

Filter. Changes the final HTML body of the alert.

| Parameter | Type | Description |
| --- | --- | --- |
| `$message` | `string` | The rendered HTML. |
| `$form_data` | `array<string, mixed>` | Sanitized field values. |
| `$form_id` | `string` | The form ID. |

Returns: `string`.

```php
add_filter( 'pluximo_form_block_email_message', function ( string $message, array $form_data ): string {
	$reply = isset( $form_data['email'] ) ? sprintf( '<p>Reply to: %s</p>', esc_html( $form_data['email'] ) ) : '';

	return $reply . $message;
}, 10, 2 );
```

### `pluximo_form_block_email_headers`

Filter. Changes the headers that go to `wp_mail()`.

| Parameter | Type | Description |
| --- | --- | --- |
| `$headers` | `string[]` | Default `array( 'Content-Type: text/html; charset=UTF-8' )`. |
| `$form_data` | `array<string, mixed>` | Sanitized field values. |
| `$form_id` | `string` | The form ID. |

Returns: `string[]`.

```php
add_filter( 'pluximo_form_block_email_headers', function ( array $headers, array $form_data ): array {
	if ( ! empty( $form_data['email'] ) && is_email( $form_data['email'] ) ) {
		$headers[] = 'Reply-To: ' . $form_data['email'];
	}

	return $headers;
}, 10, 2 );
```

## Settings

The plugin stores all settings in one option, `pluximo_form_blocks_settings`.

| Key | Type | Default |
| --- | --- | --- |
| `notification_email` | `string` | The `admin_email` option |
| `enable_email_notification` | `bool` | `true` |
| `email_subject` | `string` | `New Form Submission` |
| `max_submissions_per_hour` | `int` | `10` |
| `enable_smart_throttling` | `bool` | `true` |
| `enable_honeypot` | `bool` | `true`. The honeypot check reads the stored option, not this default, so the check is off until the first save. |
| `retention_period` | `string` | `forever`. Other values: `30`, `90`, `180`, `365`. |
| `turnstile_enabled` | `bool` | `true` |
| `turnstile_site_key` | `string` | Empty |
| `turnstile_secret` | `string` | Empty |

### `pluximo_form_block_default_settings`

Filter. Changes the defaults. The plugin merges the stored option over the defaults.

| Parameter | Type | Description |
| --- | --- | --- |
| `$defaults` | `array<string, mixed>` | The default settings. |

Returns: `array<string, mixed>`.

```php
add_filter( 'pluximo_form_block_default_settings', function ( array $defaults ): array {
	$defaults['retention_period'] = '365';

	return $defaults;
} );
```

### `pluximo_form_block_sanitized_settings`

Filter. Changes the settings after sanitization, before the plugin saves them.

| Parameter | Type | Description |
| --- | --- | --- |
| `$sanitized` | `array<string, mixed>` | The sanitized settings. |
| `$raw` | `array<string, mixed>` | The raw input. |

Returns: `array<string, mixed>`.

```php
add_filter( 'pluximo_form_block_sanitized_settings', function ( array $sanitized, array $raw ): array {
	$sanitized['max_submissions_per_hour'] = min( 100, (int) $sanitized['max_submissions_per_hour'] );

	return $sanitized;
}, 10, 2 );
```

### `pluximo_form_block_settings_saved`

Action. Runs after a save through `POST /settings`.

| Parameter | Type | Description |
| --- | --- | --- |
| `$settings` | `array<string, mixed>` | The saved settings. |
| `$raw` | `array<string, mixed>` | The raw input. |

```php
add_action( 'pluximo_form_block_settings_saved', function ( array $settings ): void {
	wp_cache_delete( 'my_plugin_form_settings' );
} );
```

## Entries REST API

These hooks run only for the routes of the admin REST API. The AI abilities do not run them. See the [REST API reference](rest-api-reference.md).

### `pluximo_form_block_rest_entries_args`

Filter. Changes the query for `GET /entries`. Supported keys: `limit`, `offset`, `order_by`, `order`, `form_id`, `status`, and `columns`. `status` can be a string or an array.

| Parameter | Type | Description |
| --- | --- | --- |
| `$args` | `array<string, mixed>` | The query arguments. |
| `$request` | `WP_REST_Request` | The request. |

Returns: `array<string, mixed>`.

```php
add_filter( 'pluximo_form_block_rest_entries_args', function ( array $args, WP_REST_Request $request ): array {
	if ( empty( $args['status'] ) ) {
		$args['status'] = array( 'unread', 'read' ); // Hide spam and trash.
	}

	return $args;
}, 10, 2 );
```

### `pluximo_form_block_rest_entries_response`

Filter. Changes the response of `GET /entries`.

| Parameter | Type | Description |
| --- | --- | --- |
| `$response` | `WP_REST_Response` | The response. |
| `$entries` | `object[]` | The entry rows. |
| `$request` | `WP_REST_Request` | The request. |

Returns: `WP_REST_Response`.

```php
add_filter( 'pluximo_form_block_rest_entries_response', function ( WP_REST_Response $response ): WP_REST_Response {
	$response->header( 'Cache-Control', 'no-store' );

	return $response;
} );
```

### `pluximo_form_block_rest_entry_data`

Filter. Changes the entry that `GET /entries/{id}` returns.

| Parameter | Type | Description |
| --- | --- | --- |
| `$entry` | `object` | The entry row, with `fields_decoded`. |
| `$request` | `WP_REST_Request` | The request. |

Returns: `object`.

```php
add_filter( 'pluximo_form_block_rest_entry_data', function ( object $entry ): object {
	unset( $entry->ip_address, $entry->user_agent );

	return $entry;
} );
```

### `pluximo_form_block_entry_deleted`

Action. Runs after `DELETE /entries/{id}`.

| Parameter | Type | Description |
| --- | --- | --- |
| `$id` | `int` | The deleted entry ID. |
| `$request` | `WP_REST_Request` | The request. |

```php
add_action( 'pluximo_form_block_entry_deleted', function ( int $id ): void {
	error_log( "Pluximo entry {$id} deleted by user " . get_current_user_id() );
} );
```

### `pluximo_form_block_entry_status_updated`

Action. Runs after `POST /entries/{id}/status`.

| Parameter | Type | Description |
| --- | --- | --- |
| `$id` | `int` | The entry ID. |
| `$status` | `string` | The new status. |
| `$request` | `WP_REST_Request` | The request. |

```php
add_action( 'pluximo_form_block_entry_status_updated', function ( int $id, string $status ): void {
	if ( 'spam' === $status ) {
		do_action( 'my_plugin_report_spam', $id );
	}
}, 10, 2 );
```

### `pluximo_form_block_entries_batch_deleted`

Action. Runs after `POST /entries/batch` with `action` set to `delete`.

| Parameter | Type | Description |
| --- | --- | --- |
| `$ids` | `int[]` | The deleted entry IDs. |
| `$request` | `WP_REST_Request` | The request. |

```php
add_action( 'pluximo_form_block_entries_batch_deleted', function ( array $ids ): void {
	error_log( 'Pluximo entries deleted: ' . implode( ', ', $ids ) );
} );
```

### `pluximo_form_block_entries_batch_status_updated`

Action. Runs after `POST /entries/batch` with `action` set to `status`.

| Parameter | Type | Description |
| --- | --- | --- |
| `$ids` | `int[]` | The entry IDs. |
| `$status` | `string` | The new status. |
| `$request` | `WP_REST_Request` | The request. |

```php
add_action( 'pluximo_form_block_entries_batch_status_updated', function ( array $ids, string $status ): void {
	error_log( sprintf( 'Pluximo: %d entries marked %s', count( $ids ), $status ) );
}, 10, 2 );
```

## Entry retention

### `pluximo_form_block_retention_days`

Filter. Changes the retention period in days. It runs only when the `retention_period` setting is a number of days, not `forever`.

| Parameter | Type | Description |
| --- | --- | --- |
| `$days` | `int` | The `retention_period` setting as an integer. |

Returns: `int`.

```php
add_filter( 'pluximo_form_block_retention_days', fn ( int $days ): int => max( $days, 60 ) );
```

### `pluximo_form_block_after_cleanup`

Action. Runs after each daily cleanup run.

| Parameter | Type | Description |
| --- | --- | --- |
| `$count` | `int` | The number of deleted entries. |
| `$cutoff_date` | `string` | The cutoff in `Y-m-d H:i:s` format, UTC. |

```php
add_action( 'pluximo_form_block_after_cleanup', function ( int $count, string $cutoff_date ): void {
	if ( $count > 0 ) {
		error_log( "Pluximo removed {$count} entries older than {$cutoff_date} UTC." );
	}
}, 10, 2 );
```

## Assets

### `pluximo_form_block_frontend_payload`

Filter. Changes the data that the front end gets as `window.pluximoFormsAjax` and as Interactivity API configuration for `pluximo/form`. Keys: `apiUrl`, `nonce`, `turnstileSiteKey`, `turnstileEnabled`, `messages`. The `messages` array has the keys `required`, `email`, and `error`.

| Parameter | Type | Description |
| --- | --- | --- |
| `$payload` | `array<string, mixed>` | The front-end data. |
| `$settings` | `array<string, mixed>` | The plugin settings. |

Returns: `array<string, mixed>`.

```php
add_filter( 'pluximo_form_block_frontend_payload', function ( array $payload ): array {
	$payload['messages']['required'] = __( 'Please fill in this field.', 'my-plugin' );

	return $payload;
} );
```

### `pluximo_form_block_frontend_assets_enqueued`

Action. Runs after the plugin enqueues its front-end data. It does not run in the Elementor editor or preview.

| Parameter | Type | Description |
| --- | --- | --- |
| `$payload` | `array<string, mixed>` | The front-end data. |

```php
add_action( 'pluximo_form_block_frontend_assets_enqueued', function ( array $payload ): void {
	wp_enqueue_style( 'my-form-styles', plugins_url( 'forms.css', __FILE__ ), array(), '1.0.0' );
} );
```

### `pluximo_form_block_admin_preload_data`

Filter. Changes the data that the **Pluximo > Form Blocks** screen gets as `window.pluximoFormBlocksAdmin`. Keys: `entries` (the newest 100), `total_entries`, `settings`, `rest_url`, `nonce`.

| Parameter | Type | Description |
| --- | --- | --- |
| `$payload` | `array<string, mixed>` | The admin data. |

Returns: `array<string, mixed>`.

```php
add_filter( 'pluximo_form_block_admin_preload_data', function ( array $payload ): array {
	foreach ( $payload['entries'] as $entry ) {
		unset( $entry->ip_address, $entry->user_agent );
	}

	return $payload;
} );
```

Do not remove `turnstile_secret` from `settings`. The settings screen sends it back on save. When Turnstile is on and the secret is empty, `POST /settings` fails with status 400.

### `pluximo_form_block_admin_assets_enqueued`

Action. Runs after the plugin enqueues the scripts of the **Pluximo > Form Blocks** screen.

| Parameter | Type | Description |
| --- | --- | --- |
| `$hook` | `string` | The admin page hook suffix. |
| `$preload_data` | `array<string, mixed>` | The admin data. |

```php
add_action( 'pluximo_form_block_admin_assets_enqueued', function ( string $hook ): void {
	wp_enqueue_style( 'my-admin-tweaks', plugins_url( 'admin.css', __FILE__ ), array(), '1.0.0' );
} );
```
