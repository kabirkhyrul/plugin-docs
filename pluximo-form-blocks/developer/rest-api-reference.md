---
title: REST API reference
category: Pluximo Form Blocks
type: reference
audience: developers
---

# REST API reference

All routes use the namespace `pluximo-form-blocks/v1`. The base URL is `https://example.com/wp-json/pluximo-form-blocks/v1`.

| Route | Method | Authentication |
| --- | --- | --- |
| `/submit` | `POST` | A `wp_rest` nonce |
| `/entries` | `GET` | `manage_options` |
| `/entries/{id}` | `GET`, `DELETE` | `manage_options` |
| `/entries/{id}/status` | `POST` | `manage_options` |
| `/entries/batch` | `POST` | `manage_options` |
| `/settings` | `GET`, `POST` | `manage_options` |
| `/settings/verify-turnstile` | `POST` | `manage_options` |

For the admin routes, use a logged-in cookie with a `wp_rest` nonce in the `X-WP-Nonce` header, or an application password.

## POST /submit

Sends one form submission. The front-end script of the plugin calls this route. For the order of the checks, see [How a form submission works](how-form-submission-works.md#the-submission-pipeline).

Authentication: a nonce from `wp_create_nonce( 'wp_rest' )` in the `X-WP-Nonce` header or the `_wpnonce` parameter. Logged-out visitors need it too. The plugin prints the nonce as `window.pluximoFormsAjax.nonce`.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `form_data` | `object` | Yes | Field values keyed by field ID. Checkbox values are arrays of strings. |
| `form_id` | `string` | No | The form ID. Default `default`. |
| `post_id` | `integer` | No | The ID of the post that holds the form. Without it, the plugin cannot read the required fields of a block editor form. |
| `success_message` | `string` | No | The `message` of a success response. |
| `error_message` | `string` | No | Accepted. The server does not use it. |
| `cf-turnstile-response` | `string` | No | The Turnstile token. The plugin also reads it from `form_data` or from a header with the same name. |

Example request:

```bash
curl -X POST https://example.com/wp-json/pluximo-form-blocks/v1/submit \
  -H 'Content-Type: application/json' \
  -H 'X-WP-Nonce: 1a2b3c4d5e' \
  -d '{"form_id":"contact","post_id":12,"form_data":{"name":"Ana","email":"ana@example.com","message":"Hello"}}'
```

Success response, status 200:

```json
{
  "success": true,
  "message": "Form submitted successfully.",
  "entry_id": 42
}
```

Validation error, status 400:

```json
{
  "success": false,
  "message": "Please correct the errors below.",
  "errors": {
    "email": "Please enter a valid email address."
  }
}
```

Rate limit error, status 429. `retry_after` is in seconds:

```json
{
  "success": false,
  "message": "Too many submissions. Please wait 42 minutes before submitting again.",
  "throttled": true,
  "retry_after": 2520
}
```

Other error statuses:

| Status | Cause |
| --- | --- |
| 400 | No `form_data`, a filled honeypot field, a failed Turnstile check, or a validation error. A Turnstile error has the key `_turnstile` in `errors`. |
| 401 or 403 | A missing or wrong nonce. |
| 500 | The plugin did not save the entry. |

## GET /entries

Returns a page of entries, newest first.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `page` | `integer` | `1` | The page number. |
| `per_page` | `integer` | `10` | Entries per page. Maximum `100`. |
| `order_by` | `string` | `created_at` | One of `id`, `form_id`, `status`, `created_at`, `updated_at`. |
| `order` | `string` | `DESC` | `ASC` or `DESC`. |
| `form_id` | `string` | None | Only entries of this form. |
| `status` | `string` | None | `unread`, `read`, `spam`, or `trash`. `all` shows all. |

The `search` parameter of WordPress is accepted, but the plugin does not use it. The response has the headers `X-WP-Total` and `X-WP-TotalPages`.

Response, status 200:

```json
{
  "entries": [
    {
      "id": "42",
      "form_id": "contact",
      "user_id": "0",
      "fields": "{\"name\":\"Ana\",\"email\":\"ana@example.com\",\"message\":\"Hello\"}",
      "ip_address": "203.0.113.5",
      "user_agent": "Mozilla/5.0",
      "status": "unread",
      "created_at": "2026-11-20 09:14:02",
      "updated_at": "2026-11-20 09:14:02",
      "fields_decoded": {
        "name": "Ana",
        "email": "ana@example.com",
        "message": "Hello"
      }
    }
  ],
  "total_entries": 1
}
```

Times are UTC. The database returns numbers as strings.

## GET /entries/{id}

Returns one entry in the same shape as one item of `entries`. If the entry does not exist, the route returns status 404 with the code `not_found`.

## DELETE /entries/{id}

Deletes one entry. You cannot restore it.

```json
{
  "deleted": true,
  "id": 42
}
```

## POST /entries/{id}/status

Changes the status of one entry.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `status` | `string` | Yes | The new status. Use `unread`, `read`, `spam`, or `trash`. The route does not reject other values. |

```json
{
  "updated": true,
  "id": 42,
  "status": "read"
}
```

## POST /entries/batch

Deletes or changes many entries.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | `string` | Yes | `delete` or `status`. |
| `ids` | `integer[]` | Yes | Entry IDs. IDs of 0 or less are dropped. |
| `status` | `string` | If `action` is `status` | The new status. |

```json
{
  "success": true,
  "action": "status",
  "status": "read",
  "ids": [41, 42]
}
```

Errors: `invalid_ids` (400) when no ID is valid, `invalid_action` (400) for any other `action`.

## GET /settings

Returns all keys of the `pluximo_form_blocks_settings` option, merged over the defaults. The response includes `turnstile_secret`. For the keys, see the [settings table](hooks-reference.md#settings).

## POST /settings

Saves the settings.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `settings` | `object` | Yes | The settings to save. |
| `settings.turnstile_secret_clear` | `boolean` | No | `true` deletes the stored secret. |

Send all keys. A boolean key that you leave out becomes `false`. An empty `turnstile_secret` keeps the stored secret.

If `turnstile_enabled` is `true` and only one of `turnstile_site_key` and `turnstile_secret` has a value, the route returns status 400.

```json
{
  "success": true,
  "message": "Settings saved successfully.",
  "settings": {
    "notification_email": "owner@example.com",
    "enable_email_notification": true,
    "email_subject": "New Form Submission",
    "max_submissions_per_hour": 10,
    "enable_smart_throttling": true,
    "enable_honeypot": true,
    "retention_period": "forever",
    "turnstile_enabled": false,
    "turnstile_site_key": "",
    "turnstile_secret": ""
  }
}
```

The route runs the `pluximo_form_block_settings_saved` action.

## POST /settings/verify-turnstile

Tests Turnstile keys against Cloudflare.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `turnstile_secret` | `string` | No | The secret to test. If it is empty, the route uses the stored secret. |
| `turnstile_site_key` | `string` | No | Accepted. The route does not send it to Cloudflare. |
| `turnstile_token` | `string` | No | A token from a Turnstile widget. Without it, the route checks only that Cloudflare accepts the secret. |

```json
{
  "success": true,
  "message": "Cloudflare Turnstile verified successfully! Site Key and Secret Key are valid and working.",
  "hostname": "example.com"
}
```

A failure returns status 400 or 500 with `success: false`, a `message`, and an `error` or `error_codes` key.
