---
title: AI abilities reference
category: Filterable Post Gallery Block
type: reference
audience: developers
---

# AI abilities reference

Filterable Post Gallery Block registers three AI abilities with the WordPress Abilities API (WordPress 6.9 and newer). Each ability is in the category `filterable-post-gallery-block` (label: Filterable Post Gallery). Each ability has `show_in_rest` set to `true` and is a public MCP tool, so the MCP Adapter plugin exposes it to AI apps.

## How do AI abilities authenticate?

The plugin does not register REST routes of its own. You run an ability through the core route:

```text
/wp-json/wp-abilities/v1/abilities/{ability-name}/run
```

Core picks the HTTP method from the ability annotations. A read-only ability needs `GET`, with the input in the `input` query parameter. Other abilities here need `POST`, with `input` in the JSON body.

Application Passwords created from the Connect AI tab (`Pluximo AI YYYY-MM-DD HH:MM`, managed by `Pluximo\Foundation\AiConnection`) are restricted to `/wp-json/mcp/mcp-adapter-default-server`:
- Other REST routes return `WP_Error` code `pluximo_ai_route_forbidden` (HTTP `403`, message `This AI connection can only use the MCP route.`).
- XML-RPC requests fail with `WP_Error` code `pluximo_ai_xmlrpc_forbidden` (message `This AI connection can only use the MCP route.`).

| Ability | Method | Capability |
| --- | --- | --- |
| `filterable-post-gallery-block/preview-gallery` | `GET` | `edit_posts` |
| `filterable-post-gallery-block/clear-cache` | `POST` | `edit_posts` |
| `filterable-post-gallery-block/create-shop-page` | `POST` | `edit_pages` |

## `filterable-post-gallery-block/preview-gallery`

Returns the filter buttons and the items that a gallery shows. It uses the same query and the same one-hour cache as the block. Annotations: `readonly`, `idempotent`.

Input:

| Property | Type | Values | Default |
| --- | --- | --- | --- |
| `post_type` | string | `post`, `product` | `post` |
| `taxonomy` | string | `category`, `post_tag`, `product_cat`, `product_tag` | `category` for posts, `product_cat` for products |
| `posts_per_taxonomy` | integer | 2 to 16 | `12` |
| `max_items` | integer | 1 to 100 | `50` |

Output:

| Property | Type | Description |
| --- | --- | --- |
| `filters` | array of `{label, value}` | All available filters. It always includes `all`, and includes `term-none` when an item has no filter term. It ignores the All button setting of a block. |
| `total` | integer | The number of items that the query found, before `max_items`. |
| `items` | array | Up to `max_items` items. Each has `id` (integer), `title`, `url`, `image_url` (empty when there is no featured image), `filters` (term classes), and `terms` (term names). |

Errors:

| Code | Status | Cause |
| --- | --- | --- |
| `fpg_invalid_source` | 400 | The taxonomy does not belong to the post type, or WooCommerce is not active for `product`. |

Request with a normal application password. A password made by the Connect AI tab works only on the MCP route and gets a `pluximo_ai_route_forbidden` error here.

```bash
curl -u admin:APPLICATION_PASSWORD \
  "https://example.com/wp-json/wp-abilities/v1/abilities/filterable-post-gallery-block/preview-gallery/run?input%5Bpost_type%5D=post&input%5Bmax_items%5D=2"
```

Sample response:

```json
{
  "filters": [
    { "label": "All", "value": "all" },
    { "label": "Design", "value": "term-4" },
    { "label": "Uncategorized", "value": "term-none" }
  ],
  "total": 7,
  "items": [
    {
      "id": 41,
      "title": "New office",
      "url": "https://example.com/new-office/",
      "image_url": "https://example.com/wp-content/uploads/office-1024x683.jpg",
      "filters": [ "term-4" ],
      "terms": [ "Design" ]
    },
    {
      "id": 38,
      "title": "Hello world",
      "url": "https://example.com/hello-world/",
      "image_url": "",
      "filters": [ "term-none" ],
      "terms": [ "Uncategorized" ]
    }
  ]
}
```

The `label` and `title` values are site content. The output schema marks them as untrusted data for AI clients.

## `filterable-post-gallery-block/clear-cache`

Clears every cached gallery result. It calls `QueryCache::clear_all()`, the same method that runs when a post is saved. It has no input. Annotations: `idempotent`.

Output:

| Property | Type | Description |
| --- | --- | --- |
| `deleted_rows` | integer | The number of transient rows deleted from the options table. With a persistent object cache, this can be `0` and the cache is still cleared. |

Errors:

| Code | Status | Cause |
| --- | --- | --- |
| `fpg_cache_not_cleared` | 500 | The delete query failed. |

Sample response:

```json
{ "deleted_rows": 6 }
```

## `filterable-post-gallery-block/create-shop-page`

Creates a new draft page with a product gallery. It never changes an existing page. It is not idempotent: each call makes a new page.

Input:

| Property | Type | Values | Default |
| --- | --- | --- | --- |
| `title` | string | 1 to 200 characters | `Shop` |
| `builder` | string | `block`, `elementor` | `block` |
| `taxonomy` | string | `product_cat`, `product_tag` | `product_cat` |
| `posts_per_taxonomy` | integer | 2 to 16 | `12` |

With `block`, the page content is one gallery block with `postType: product`, the taxonomy, the limit, and `align: wide`. It has no Gallery Card, so it uses the classic card. With `elementor`, the page is an Elementor `wp-page` document with one section, one column, and the widget.

Output:

| Property | Type | Description |
| --- | --- | --- |
| `page_id` | integer | ID of the new draft page. |
| `builder` | string | `block` or `elementor`. |
| `edit_url` | string | The block editor link, or the Elementor editor link. |
| `preview_url` | string | The preview link of the draft. |

Errors:

| Code | Status | Cause |
| --- | --- | --- |
| `fpg_woocommerce_missing` | 400 | The `product` post type does not use the taxonomy. WooCommerce is usually not active. |
| `fpg_elementor_missing` | 400 | `builder` is `elementor`, but Elementor is not loaded. |
| `fpg_page_not_created` | 500 | WordPress or Elementor did not create the page. |
| `fpg_elementor_not_saved` | 403 | Elementor did not save the widget data. The empty draft stays, and the error data has its `page_id`. |

Sample response:

```json
{
  "page_id": 112,
  "builder": "block",
  "edit_url": "https://example.com/wp-admin/post.php?post=112&action=edit",
  "preview_url": "https://example.com/?page_id=112&preview=true"
}
```
