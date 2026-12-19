---
title: AI abilities reference
category: Checkout Bot Shield
type: reference
audience: developers
---

# AI abilities reference

Checkout Bot Shield registers three AI abilities with the WordPress Abilities API. The source is `includes/Mcp/ShieldAbilities.php`.

## Common details

| Item | Value |
| --- | --- |
| Requirement | WordPress 6.9 or later. On older versions, the Abilities API hooks do not fire and the plugin registers nothing. |
| Category | `checkout-bot-shield`, label "Checkout Bot Shield" |
| Registration hooks | `wp_abilities_api_categories_init`, `wp_abilities_api_init` |
| Permission | `current_user_can( 'manage_woocommerce' ) \|\| current_user_can( 'manage_options' )` |
| Meta | `show_in_rest: true`, `mcp.public: true`, `mcp.type: tool` |

With the MCP Adapter plugin active, the default MCP server at `/wp-json/mcp/mcp-adapter-default-server` exposes these abilities to AI apps.

The Abilities API validates the input against the input schema before the callback runs. The errors in the tables below come from the callbacks. Every error has an HTTP status in its `data`.

## How do AI abilities authenticate?

Connections created from `Pluximo > Extensions & Support` (Connect AI tab) use WordPress Application Passwords managed by `Pluximo\Foundation\AiConnection` (`modules/foundation/src/AiConnection.php`).

- Application Password name format: `Pluximo AI YYYY-MM-DD HH:MM` (matched by `AiConnection::owns()` with `/^Pluximo AI \d{4}-\d{2}-\d{2} \d{2}:\d{2}$/` so passwords from other products sharing the prefix are not claimed).
- REST route restriction (`rest_pre_dispatch`, `AiConnection::limit_to_mcp()`): any non-MCP REST request authenticated with one of these Application Passwords fails with `WP_Error` code `pluximo_ai_route_forbidden` (HTTP `403`, message `This AI connection can only use the MCP route.`).
- XML-RPC restriction (`wp_authenticate_application_password_errors`, `AiConnection::block_xmlrpc()`): XML-RPC authentication fails with `WP_Error` code `pluximo_ai_xmlrpc_forbidden` (message `This AI connection can only use the MCP route.`).

## Shared input fields

The `get-status` and `clear-blocks` abilities name one visitor with one of these fields. Pass one field, not both.

| Field | Type | Rules | Description |
| --- | --- | --- | --- |
| `ip` | `string` | 2 to 45 characters, valid IPv4 or IPv6 | Shopper IP address. An IPv6 address selects its whole /64 network. |
| `session_hash` | `string` | Pattern `^[a-f0-9]{64}$` | Shopper ID from a Checkout Bot Shield log entry. |

The schema sets `additionalProperties: false` and `default: {}`.

## checkout-bot-shield/list-blocks

Lists the visitors that are blocked now, with the seconds until each can try again.

| Item | Value |
| --- | --- |
| Label | List Blocked Visitors |
| Input | Empty object. No fields. |
| Annotations | `readonly: true`, `destructive: false`, `idempotent: true` |

Output:

| Field | Type | Description |
| --- | --- | --- |
| `blocked` | `array` | One object per blocked visitor. |
| `blocked[].session_hash` | `string` | Visitor ID. |
| `blocked[].retry_after_seconds` | `integer` | Seconds until the visitor can try again. |

```json
{
  "blocked": [
    {
      "session_hash": "9f2c4e7a1b3d5f6e8a0c2e4b6d8f0a1c3e5b7d9f1a3c5e7b9d1f3a5c7e9b1d3f",
      "retry_after_seconds": 187
    }
  ]
}
```

Errors:

| Code | Status | Message |
| --- | --- | --- |
| `cbshield_list_unavailable` | 501 | This site keeps blocks in an object cache, which WordPress cannot list. Check one visitor at a time. |
| `cbshield_list_failed` | 500 | Could not read blocked visitors. Try again. |

The ability reads transient names from the options table. It returns `cbshield_list_unavailable` when `wp_using_ext_object_cache()` is true.

## checkout-bot-shield/get-status

Shows whether one visitor is blocked and how many seconds remain.

| Item | Value |
| --- | --- |
| Label | Check Shopper Block |
| Input | One of `ip` or `session_hash`. See [Shared input fields](#shared-input-fields). |
| Annotations | `readonly: true`, `destructive: false`, `idempotent: true` |

Output:

| Field | Type | Description |
| --- | --- | --- |
| `blocked` | `boolean` | `true` when the counted attempts are equal to or more than the limit. |
| `retry_after_seconds` | `integer` | `0` when the visitor can check out now. |

```json
{
  "blocked": true,
  "retry_after_seconds": 187
}
```

A visitor with no stored attempts returns `{"blocked": false, "retry_after_seconds": 0}`.

Errors:

| Code | Status | Message |
| --- | --- | --- |
| `cbshield_missing_visitor` | 400 | Pass ip or session_hash. |
| `cbshield_ambiguous_visitor` | 400 | Pass either ip or session_hash, not both. |
| `cbshield_invalid_ip` | 400 | Enter a valid IP address. |
| `cbshield_invalid_session_hash` | 400 | Enter the session_hash exactly as shown in the log. |

## checkout-bot-shield/clear-blocks

Clears the counted attempts of one visitor or of all visitors.

| Item | Value |
| --- | --- |
| Label | Clear Checkout Blocks |
| Input | Exactly one of `ip`, `session_hash`, or `all: true`. |
| Annotations | `readonly: false`, `destructive: true`, `idempotent: true` |

The input has the shared fields and one more field:

| Field | Type | Description |
| --- | --- | --- |
| `all` | `boolean` | Set to `true` to unblock every visitor. `false` is the same as no value. |

Output:

| Field | Type | Description |
| --- | --- | --- |
| `cleared` | `boolean` | For one visitor, `false` when no stored attempts existed. For all visitors, always `true` on success. |

```json
{
  "cleared": true
}
```

Errors:

| Code | Status | Message |
| --- | --- | --- |
| `cbshield_invalid_target` | 400 | Pass one of: ip, session_hash, or all: true. |
| `cbshield_ambiguous_visitor` | 400 | Pass either ip or session_hash, not both. |
| `cbshield_invalid_ip` | 400 | Enter a valid IP address. |
| `cbshield_invalid_session_hash` | 400 | Enter the session_hash exactly as shown in the log. |
| `cbshield_blocks_not_cleared` | 500 | Could not unblock shoppers. Try again. |

Each request writes a log entry, also a failed one. See [Stored data, logs, and responses reference](stored-data-logs-and-responses-reference.md#log-entries).

## Call an ability from PHP

You can run an ability in your own code with the core Abilities API. The current user must have the permission above.

```php
$ability = wp_get_ability( 'checkout-bot-shield/get-status' );
$result  = $ability ? $ability->execute( array( 'ip' => '203.0.113.10' ) ) : null;

if ( is_wp_error( $result ) ) {
	error_log( $result->get_error_message() );
}
```
