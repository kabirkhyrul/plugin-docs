# Pluximo AI Editor REST API reference

This is the reference for the Pluximo AI Editor REST API. All routes live under `/wp-json/ai-bridge/v1/`, use `POST`, and take a JSON body. Authenticate with the Application Password from the key file using HTTP Basic auth. If your host strips `Authorization`, send the same value in `X-AI-Authorization`.

For permissions per route, see [How it works](12-developer-how-it-works.md#permissions-on-the-site). Errors use the standard WordPress REST error shape `{"code": "...", "message": "...", "data": {"status": N}}`.

Keys made by this plugin can only call `ai-bridge/v1/*`. Any other REST route returns `pluximo_agent_route` with HTTP 403. Without an active license or trial, routes return `pluximo_license_required` with HTTP 403.

## Pairing and settings

| Route | Auth | Body | Result |
|-------|------|------|--------|
| `connect` | Admin browser session only, active license | None | `{"code": "<32 chars>"}`, valid once for 10 minutes |
| `pair` | None, requires a valid code and active license | Form field `code` | `text/plain` curl config with a new Application Password |
| `disconnect` | Admin browser session only | None | `{"revoked": N}`, counting only keys this plugin made |
| `settings/commerce` | Admin browser session only | `enabled` | `{"enabled": bool}`, the Orders and customers switch |

`pair` returns HTTP 403 with `bad_code` when a code is invalid, used, or expired, `unavailable` when Application Passwords are not available, usually without HTTPS, `not_allowed` when the user lost `manage_options` or `unfiltered_html`, or `pluximo_license_required`.

## `me`, `content/find`, and `content/read`

| Route | Body | Result |
|-------|------|--------|
| `me` | None | `{"id", "name"}` of the connected user. On multisite, also `sites`: home URLs without a trailing slash. Super admins get every active site, up to 100; other users get the sites they belong to. |
| `content/find` | `search`, `type` as a REST base or post type defaulting to `pages`, and `per_page` from 1 to 100 defaulting to 10 | List of `{id, type, slug, title, link, status, content}`, including drafts |
| `content/find` with `url` | `url`, a permalink on this site | A list with the one post at that address, any type |
| `content/read` | `id`, `type` | One item with the same fields |

- The route returns only items the user can edit.
- The route refuses order types until the site owner turns on **Orders and customers**.
- With `url`, the plugin resolves the address with `url_to_postid()` and reads that post with its own type. `search`, `type`, and `per_page` are ignored.
- Possible errors are `invalid_post_type` with HTTP 400, `cannot_edit` with HTTP 403, and `not_found` with HTTP 404 when no post has that address. The `invalid_post_type` message lists the public types the site has, for example `Unknown type "nope". Public types here: posts, pages, media.`

## Data rules

These rules apply to every route below and to admin-ajax calls made with the key.

- Values whose key or column looks like a credential, such as a password, token, API key, license key, salt, or two-factor secret, show as `[redacted]`. The plugin blocks reading or writing payment gateway and SMTP settings, Freemius accounts, user roles and capabilities, session tokens, Application Passwords, and pairing records.
- Option names and meta keys you write must use plain printable ASCII.
- Until **Orders and customers** is on, the plugin hides and blocks writing WooCommerce orders, refunds, and subscriptions, order tables, order notes, customer meta matching `billing_*` or `shipping_*`, and users with the `customer` role. It also refuses order and customer admin-ajax actions.
- The plugin always refuses `woocommerce_update_api_key` on admin-ajax.
- The plugin refuses the key on XML-RPC with `pluximo_xmlrpc_key`.
- Available filters are `pluximo_ai_editor_commerce_access`, `pluximo_ai_editor_db_secret`, `pluximo_ai_editor_db_blocked_rows`, `pluximo_ai_editor_blocked_ajax`, and `pluximo_ai_editor_block_xmlrpc`. See [Support workaround filters](#support-workaround-filters).

## `content/edit`

Replaces exact text in a post field, a post meta value, or an option.

| Field | Notes |
|-------|-------|
| `target_type` | `post` by default, `meta`, or `option` |
| `post_id` | Required for `post` and `meta` |
| `field` | `post_content` by default, `post_title`, or `post_excerpt`, also accepting `content`, `title`, or `excerpt` |
| `meta_key` | Required for `meta`. The value must be a string. |
| `option_name` | Required for `option`. The value must be a string. |
| `old_content` | Exact text to find. Omit to overwrite the whole value. |
| `new_content` | Replacement text |
| `replace_all` | Set to `true` to replace every match |

- Matching tries the raw text, then block-attribute JSON escaping, then plain JSON escaping, so visible text matches inside Gutenberg attributes and `_elementor_data`.
- Editing `_elementor_data` or `_elementor_page_settings` clears the Elementor CSS and element cache for that post.
- Blocked options are `siteurl`, `home`, `active_plugins`, `users_can_register`, `default_role`, `admin_email`, `pluximo_ai_editor_commerce_access`, and the always-hidden rows in [Data rules](#data-rules).
- Possible errors are `no_match`, `multiple_matches`, `broken_blocks`, `broken_json`, and `not_text` with HTTP 422, `empty_old`, `bad_target`, and `invalid_target` with HTTP 400, and `cannot_edit`, `blocked_option`, and `blocked_meta` with HTTP 403.
- The response shape is `{"status": "edited", "replaced": N, "bytes": N, ...}`.

## `post/create` and `post/update`

| Field | Notes |
|-------|-------|
| `post_id` | Required for `post/update` |
| `post_type` | Used on create only. Defaults to `page`. |
| `title` | Required when creating a post |
| `status` | `draft` by default on create, `publish`, `pending`, or `private`. Any other value becomes `draft`. |
| `blocks` | Block spec array, described below |
| `content` | Raw block markup. Wins over `blocks`. |
| `excerpt`, `slug`, `parent`, `menu_order`, `date`, `template` | Standard post fields |
| `terms` | Taxonomy map such as `{"category": ["News"], "post_tag": ["a"]}`, using names or IDs |
| `meta` | Key-value map such as `{"key": "scalar value"}`. Protected keys return `blocked_meta` with HTTP 403, as in `content/edit`. |
| `featured_image` | Attachment ID or a public image URL imported into Media |
| `css` | CSS for this page only |

- `post/update` only changes the fields you send.
- Order types return `cannot_edit` until **Orders and customers** is on.
- The response shape is `{"status": "created"|"updated", "post_id", "post_type", "state", "link", "edit_link"}`.
- Possible errors are `missing_title`, `invalid_post_type`, `invalid_target`, `bad_taxonomy`, `bad_meta`, `bad_block`, `broken_blocks`, `not_found` with HTTP 404, `cannot_edit`, `cannot_publish`, and `blocked_meta` with HTTP 403, `bad_attachment`, and `sideload_failed`.

## `post/bulk`

Send `{"items": [spec, ...]}` with 1 to 50 specs. Each item returns its own result or `{code, message}`. One failure does not stop the rest. Invalid input returns `bad_items`.

## Block spec

```json
{
  "post_type": "page",
  "title": "Services",
  "blocks": [
    { "type": "heading", "level": 2, "text": "What we do", "text_align": "center", "color": "contrast" },
    { "type": "paragraph", "html": "We <strong>design</strong> and build." },
    { "type": "columns", "columns": [
      { "width": "50%", "blocks": [ { "type": "image", "url": "https://example.com/a.jpg", "alt": "Team" } ] },
      { "width": "50%", "background": "base", "padding": "2rem", "blocks": [
        { "type": "list", "items": ["Design", "Build", "Support"] },
        { "type": "buttons", "items": [ { "text": "Contact", "url": "/contact", "background": "accent-1" } ] }
      ] }
    ] }
  ]
}
```

Block types:

| Type | Fields |
|------|--------|
| `heading` | `level` from 1 to 6 defaulting to 2, plus `text` or `html` |
| `paragraph`, `quote` | `text` or `html`. `quote` also takes inner `blocks`. |
| `list` | `items`, `ordered` |
| `image` | `id` or `url`, `alt`, `caption`, `href`, and `size` defaulting to `large` |
| `buttons` | `items`, holding button specs with `text`, `url`, and style keys |
| `columns` and `column` | `columns`, holding column specs with `width` and `blocks` |
| `group` | `blocks` and `layout`, which can be `constrained` by default, `flex`, `grid`, or `default` |
| `spacer` | `height`, defaulting to `100px` |
| `separator` | None |
| `html` | Raw HTML |

- The plugin escapes `text` and filters `html` with `wp_kses_post`.
- Supported style keys on heading, paragraph, list, quote, group, columns, column, and button are `color`, `background`, `font_size` as a theme preset slug or CSS value, `padding` and `margin` as a string or `{top, right, bottom, left}`, `text_align` on heading and paragraph, `align` as `left`, `center`, `right`, `wide`, or `full`, and `class`.
- For blocks not listed here, such as cover, embeds, and galleries, send `content` with raw block markup instead.

## `builder/save` for Elementor

| Field | Notes |
|-------|-------|
| `builder` | Must be `elementor` |
| `id` | Updates this document. Omit to create a new one. |
| `title`, `post_type`, `template_type` | Used on create. `post_type` defaults to `page` and `template_type` defaults to `wp-page`. |
| `status` | Defaults to `publish`, unlike `post/create` |
| `data` | Required Elementor elements array |

This route returns `{id, builder, url}`. Possible errors are `unknown_builder`, `invalid_data`, and `invalid_post_type` with HTTP 400, `inactive` when Elementor is not active and `not_found` with HTTP 404, `cannot_edit` and `cannot_publish` with HTTP 403, including order types before opt-in, and `no_document` with HTTP 422.

## `style/css`

| Field | Notes |
|-------|-------|
| `action` | `read`, `append`, `replace`, or `edit` |
| `css` | Used for `append` and `replace`. The max size is 200 KB, returning `too_large` with HTTP 413 if exceeded. The plugin strips HTML tags. |
| `old_content`, `new_content`, `replace_all` | Used for `edit` |
| `post_id` | Targets one page's CSS instead of the site's Additional CSS. A missing, uneditable, or order post returns `invalid_target` with HTTP 400. |

Per-page CSS prints in `wp_head` as `<style id="ai-bridge-page-css">` on that page.

## `style/global` for block themes

| `action` | Result |
|----------|--------|
| `presets` by default | `{colors, font_sizes, spacing}` slug maps |
| `read` | The user global styles `styles` and `settings` |
| `patch` | Deep-merges `patch` into `styles` and `settings`. Setting a key to `null` deletes it, and lists are replaced whole. |

Possible errors are `not_block_theme` and `bad_action` with HTTP 400, and `no_global_styles` with HTTP 404.

## `db`

| Field | Notes |
|-------|-------|
| `action` | `tables`, `describe`, `select`, `count`, `insert`, `update`, or `delete` |
| `table` | Short or full name. Only tables with the site prefix are allowed. On multisite, this requires `manage_network`. |
| `where` | `{col: value}` for `=`, a list for `IN`, `null` for `IS NULL`, or `{op, value}` for other operators |
| `columns`, `order_by`, `desc`, `limit`, `offset`, `full` | Used for `select`. `limit` accepts 1 to 500 and defaults to 50. |
| `data` or `rows` | Used for `insert` and `update`, up to 100 rows |
| `dry_run` | Used for `update` and `delete`. Returns the match count and 5 sample rows. |
| `max_rows` | Defaults to 100, with a maximum of 1000 |

- `update` and `delete` require `where`, returning `where_required` if omitted. Matching more rows than allowed returns `too_many_rows` with HTTP 422.
- In `select`, the plugin cuts each value at 2048 bytes, or 64 KB with `full`. A response stops at 2 MB with `"truncated": true` and `next_offset`.
- The plugin applies [Data rules](#data-rules) to every query. It omits hidden tables and returns `unknown_table` with HTTP 404 when queried. Hidden columns return `unknown_column`. A write that would create a hidden row returns `blocked_column` with HTTP 403.
- `insert` checks every row before writing any. If one fails, `db_error` with HTTP 422 includes `inserted_ids`.
- Writes flush the object cache. SQL errors return `db_error` with HTTP 422. Other errors are `bad_action`, `bad_where`, and `bad_data` with HTTP 400.

## `theme/file`

| Field | Notes |
|-------|-------|
| `action` | `read` by default, `edit`, or `write` |
| `path` | Relative to the active or child theme folder. The plugin refuses `..`. |
| `old_content`, `new_content`, `replace_all` | Used for `edit` |
| `content` | Used for `write`. Creates folders as needed. |

- Allowed extensions are `php`, `css`, `js`, `json`, `html`, `txt`, and `svg`. Any other extension returns `forbidden_ext` with HTTP 403.
- The plugin syntax-checks PHP before saving and returns `php_syntax` with HTTP 422 on errors. After saving, it loads the home page. On HTTP 500 or higher, it restores the old file and returns `fatal_reverted` with HTTP 422.
- `loopback_status` in the response is `null` for non-PHP files and `0` when the home page check could not run.
- Possible errors are `bad_action`, `bad_path`, `no_theme`, `not_found`, `path_traversal` with HTTP 403, `file_edit_disabled` with HTTP 403, `mkdir_failed`, and `write_failed`.

## Request encoding for firewalls

To get past firewalls that block HTML or PHP in request bodies, base64-encode the blocked fields and list them in `_armor`:

```json
{ "post_id": 12, "old_content": "PGgxPk9sZDwvaDE+", "new_content": "PGgxPk5ldzwvaDE+", "_armor": "old_content,new_content" }
```

The plugin decodes only `content`, `old_content`, `new_content`, `code`, and `css`. Invalid armor input returns `bad_armor_param` or `bad_base64` with HTTP 400.

## Support workaround filters

When a site breaks in a way the plugin cannot fix on its own, support can add a filter in an mu-plugin. Put the code in `wp-content/mu-plugins/pluximo-ai-editor-fix.php`, start the file with `<?php`, and delete the file once the real cause is fixed.

| Problem | Filter | Example |
|---------|--------|---------|
| Something on the site needs the agent key on XML-RPC | `pluximo_ai_editor_block_xmlrpc`, defaulting to `true`; only `false` lifts the block | `add_filter( 'pluximo_ai_editor_block_xmlrpc', '__return_false' );` |
| A plugin's ajax action fails its nonce check because it reads another param name | `pluximo_ai_editor_nonce_keys`, list of param names | `add_filter( 'pluximo_ai_editor_nonce_keys', fn( $k ) => array_merge( $k, array( 'security' ) ) );` |
| A firewall blocks a field that cannot be armored and returns `bad_armor_param` | `pluximo_ai_editor_armor_fields`, list of field names | `add_filter( 'pluximo_ai_editor_armor_fields', fn( $f ) => array_merge( $f, array( 'html' ) ) );` |
| Good theme PHP edits revert with `fatal_reverted` because the home page check fails from HTTP auth on staging, a slow host, or a CDN 5xx | `pluximo_ai_editor_loopback_url` and `pluximo_ai_editor_loopback_args` | `add_filter( 'pluximo_ai_editor_loopback_args', fn( $a ) => $a + array( 'headers' => array( 'Authorization' => 'Basic ' . base64_encode( 'user:pass' ) ) ) );` |
| Large CSS fails with `too_large` | `pluximo_ai_editor_css_max_bytes`, defaulting to 204800 | `add_filter( 'pluximo_ai_editor_css_max_bytes', fn() => 512 * KB_IN_BYTES );` |
| Valid content from a third-party block fails with `broken_blocks` | `pluximo_ai_editor_valid_blocks`, receiving a bool and markup | `add_filter( 'pluximo_ai_editor_valid_blocks', '__return_true' );` |
| A `db` update or delete needs more than 1000 rows and fails with `too_many_rows` | `pluximo_ai_editor_db_max_rows`, defaulting to 1000 | `add_filter( 'pluximo_ai_editor_db_max_rows', fn() => 5000 );` |
| A secret or private row is shown, or a harmless one is hidden | `pluximo_ai_editor_db_secret` and `pluximo_ai_editor_db_blocked_rows` regexes | `add_filter( 'pluximo_ai_editor_db_secret', fn( $p ) => $p . '\|my_plugin_pin' );` |
| An admin-ajax action must be refused for the agent | `pluximo_ai_editor_blocked_ajax`, list of actions | `add_filter( 'pluximo_ai_editor_blocked_ajax', fn( $a ) => array_merge( $a, array( 'my_action' ) ) );` |

Use core's `application_password_is_api_request` filter at a priority above 10 to change Application Password detection on odd URLs.
