---
title: How a form submission works
category: Pluximo Form Blocks
type: explanation
audience: developers
---

# How a form submission works

This page explains what the plugin does between the click on the submit button and the saved entry. It also explains where each hook runs. For hook signatures, see the [hooks reference](hooks-reference.md).

## Rendering

All Pluximo blocks are dynamic blocks. The plugin renders their HTML on the server with a `render_callback`, which it adds through the `block_type_metadata_settings` filter. Because of this, a design change in a plugin update shows on every form without a new save of each page.

On the front end, the plugin prints a `window.pluximoFormsAjax` object and the same data as Interactivity API configuration for the `pluximo/form` store. The object holds the submit URL, a `wp_rest` nonce, the Turnstile site key, and default error messages. You can change it with the `pluximo_form_block_frontend_payload` filter. The script of the Form Wrapper block validates fields in the browser and sends the form with `fetch`.

The Elementor widget `pluximo-form` maps its settings to the same block tree and renders it with the same code. Its form ID has the shape `plx-elementor-{post_id}-{widget_id}`.

## The submission pipeline

The browser sends a `POST` request to `/wp-json/pluximo-form-blocks/v1/submit`. The `FormSubmissionController` class then runs these steps in this order. A step that fails stops the pipeline and returns an error response.

1. Nonce. The permission callback accepts the request only with a valid `wp_rest` nonce in the `X-WP-Nonce` header or the `_wpnonce` parameter. Logged-out visitors also need it.
2. Honeypot. If a trap field (`_plx_hp` or `website_hp`) has a value, the request fails with status 400. The plugin then removes the trap fields from the data.
3. Rate limit. The plugin counts one try for the client IP and fails with status 429 when the IP is over the limit. This step runs before validation, so failed tries also count.
4. Turnstile. If Turnstile is on and both keys are set, the plugin sends the `cf-turnstile-response` token to Cloudflare. A missing or rejected token fails with status 400.
5. Validation. The `FormValidator` class checks the data against the saved form. Errors return with status 400 and an `errors` object keyed by field ID.
6. Sanitization. The `FormDataSanitizer` class cleans each value. The `pluximo_form_block_before_submission` action runs next.
7. Storage. The plugin inserts a row in the `{prefix}pluximo_form_entries` table with the status `unread`.
8. Email. The `EmailNotifier` class sends the alert. A mail failure does not fail the request.
9. The `pluximo_form_block_after_submission` action runs with the new entry ID. The response returns status 200.

## How validation finds the form

The request sends `form_id` and `post_id`. For a block editor form, the plugin parses the content of that post and finds the `pluximo-form-blocks/wrapper` block with the same `formId`. A wrapper with no `formId` matches the IDs `default` and `form-wrapper`. The plugin reads each field block in that wrapper and uses its `required` attribute.

The plugin then checks each submitted key. A field ID must match `^[a-zA-Z0-9_-]+$`. For block editor forms, the rules for each value come from the `FieldConfig` class, not from the block attributes. `FieldConfig` guesses the rules from the field ID:

- An ID that contains `email` gets the email check.
- An ID that contains `url`, `website`, or `link` gets the URL check.
- An ID that contains `phone`, `tel`, or `telephone` gets the phone check.
- An ID that contains `name` or `email` is required.

You can change these rules with the `pluximo_form_block_field_type_mapping`, `pluximo_form_block_required_field_patterns`, and `pluximo_form_block_field_config` filters. By default, the server does not check `pattern`, `minLength`, or `maxLength` of a block editor field. The browser checks them.

Elementor forms use strict mode. The plugin rebuilds the field list from the `_elementor_data` post meta. It rejects keys that are not in the form, values that are not in the option list, and values outside `minLength` and `maxLength`. The post must be a published `post` or `page`, without a password, in Elementor builder mode.

## Limits

| Limit | Value | Filter |
| --- | --- | --- |
| Fields in one submission | 50 | `pluximo_form_block_max_fields` |
| Characters in one value | 10000 | `pluximo_form_block_max_field_length` |
| Choices in one checkbox value | 50 | `pluximo_form_block_max_option_selections` |
| Lines in a textarea value | 100 | `pluximo_form_block_textarea_max_lines` |
| Length of a regex pattern | 200 | None |

## Rate limit design

The limit is a sliding window per IP address. The default is 10 tries in 3600 seconds. The plugin stores tries in transients with the prefix `pluximo_form_block_throttle_`.

The plugin does not limit private or reserved IP addresses. The plugin treats an IP address as shared in two cases. The address sent with three or more user agents, or with two user agents over two hours or more. A shared IP gets the limit times 3.

The **Max Submissions Per Hour (Per IP)** setting changes the limit. The **Smart IP Rate Limiting** setting does not turn off the limit in version 1.5.0. To turn off the limit, use the `pluximo_form_block_enable_throttling` filter.

The plugin counts tries for each IPv4 address or each IPv6 /64 network. The client IP comes from `REMOTE_ADDR`. The plugin reads the `X-Forwarded-For` header only when `REMOTE_ADDR` is in the list of the `pluximo_form_block_trusted_proxies` filter.

If your site runs behind a proxy or a CDN, add the proxy addresses to that filter. If you do not, all visitors share the IP of the proxy and reach the limit together. If the proxy has a private address, the plugin does not limit any visitor.

## Entry storage and cleanup

Each entry stores `form_id`, `user_id`, the sanitized `fields` as JSON, `ip_address`, `user_agent`, `status`, `created_at`, and `updated_at`. Times are UTC. The statuses are `unread`, `read`, `spam`, and `trash`.

A daily WP-Cron event, `pluximo_form_blocks_retention_cleanup`, deletes up to 500 entries older than the retention period. When you delete the plugin, `uninstall.php` drops the entries table and deletes the rate limit transients. It does not delete the `pluximo_form_blocks_settings` option.

## Related

- [Hooks reference](hooks-reference.md)
- [REST API reference](rest-api-reference.md)
