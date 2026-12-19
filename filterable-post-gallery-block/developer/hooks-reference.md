---
title: Hooks reference
category: Filterable Post Gallery Block
type: reference
audience: developers
---

# Hooks reference

Use this hooks reference to see which WordPress hooks Filterable Post Gallery Block uses and which shared Pluximo hooks ship with it. The gallery code does not fire any action or filter of its own. The bundled Pluximo modules in `modules/foundation` and `modules/admin-shell` provide the hooks below. Other Pluximo plugins ship the same hooks.

## Which WordPress hooks does the plugin use?

| Hook | Type | Callback |
| --- | --- | --- |
| `plugins_loaded` | action | Boots `Pluximo\FilterablePostGallery\Plugin`. |
| `init` | action | `GalleryServiceProvider::register_blocks()` |
| `save_post`, `deleted_post`, `set_object_terms`, `edited_term`, `delete_term` | action | `QueryCache::clear_all()` |
| `elementor/widgets/register` | action | Registers `GalleryWidget`. |
| `elementor/preview/enqueue_scripts` | action | Enqueues the block style and view script. |
| `wp_abilities_api_categories_init` | action | Registers the `filterable-post-gallery-block` ability category. |
| `wp_abilities_api_init` | action | Registers the three abilities. |

JavaScript hooks:

| Hook | Where | Purpose |
| --- | --- | --- |
| `blocks.registerBlockType` filter, namespace `pluximo/filterable-post-gallery/product-blocks` | Editor | Adds the gallery block to the `ancestor` list of WooCommerce blocks. |
| `frontend/element_ready/pluximo-filterable-post-gallery.default` | Elementor front end | Starts the filter script for a widget. |

To clear the gallery cache from your own code, call the public method:

```php
\Pluximo\FilterablePostGallery\Gallery\QueryCache::clear_all();
```

## Shared Pluximo hooks reference (actions)

### `pluximo_foundation_initialized`

Declared in `Foundation::init()` with one parameter (`string $version`, for example `1.0.0`). In this plugin, no code calls `Foundation::init()`, so the action does not fire.

```php
add_action( 'pluximo_foundation_initialized', function ( string $version ): void {
	error_log( 'Pluximo Foundation ' . $version . ' is ready.' );
} );
```

### `pluximo_product_registered`

Fires when a Pluximo plugin registers in the product registry.

| Parameter | Type | Description |
| --- | --- | --- |
| `$product` | `Pluximo\Foundation\Product` | The registered product. This plugin uses the slug `filterable-post-gallery-block`. |

```php
add_action( 'pluximo_product_registered', function ( \Pluximo\Foundation\Product $product ): void {
	if ( 'filterable-post-gallery-block' === $product->get_slug() ) {
		error_log( 'Gallery version ' . $product->get_version() );
	}
} );
```

### `pluximo_admin_home_render`

Fires when the `Pluximo > Extensions & Support` page renders. It has no parameters. If any callback is attached, the default React mount point (`#pluximo-home-app`) is not printed.

```php
add_action( 'pluximo_admin_home_render', function (): void {
	echo '<div class="wrap"><h1>My Pluximo home</h1></div>';
} );
```

### `pluximo_support_ticket_submitted`

Fires before the Support form sends a ticket to pluximo.com.

| Parameter | Type | Description |
| --- | --- | --- |
| `$data` | array | Keys: `ticket_id` (int), `category`, `email`, `message`, `system_info` (array, empty when not included), `site_url`, `submitted_at` (UTC, `Y-m-d H:i:s`). |

```php
add_action( 'pluximo_support_ticket_submitted', function ( array $data ): void {
	error_log( 'Support ticket #' . $data['ticket_id'] . ' sent.' );
} );
```

## Filters

### `pluximo_support_submit_url`

Filters the URL that receives support tickets. The plugin also builds the ticket status URL from it: it replaces `/support/submit` with `/support/status`.

| Parameter | Type | Description |
| --- | --- | --- |
| `$url` | string | Default `https://pluximo.com/support/wp-json/pluximo/v1/support/submit`. |

Returns: string.

```php
add_filter( 'pluximo_support_submit_url', function ( string $url ): string {
	return 'https://staging.example.com/support/wp-json/pluximo/v1/support/submit';
} );
```

### `pluximo_addons_feed_url`

Filters the URL of the add-ons list on the Add-ons & Integrations tab.

| Parameter | Type | Description |
| --- | --- | --- |
| `$url` | string | Default `https://api.wordpress.org/plugins/info/1.2/?action=query_plugins&request[author]=pluximo`. |

Returns: string. Return an empty string to stop the remote request. The tab then shows the built-in add-on list. The list is cached for one day in the `pluximo_addons_feed` transient. Delete that transient to see a change at once.

```php
add_filter( 'pluximo_addons_feed_url', '__return_empty_string' );
```
