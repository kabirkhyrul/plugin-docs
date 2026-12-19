---
title: How a gallery is built
category: Filterable Post Gallery Block
type: explanation
audience: developers
---

# How a gallery is built

This page explains what happens between a page request and a working filter button. It covers the boot, the server render, the query and its cache, and the front-end script.

## Boot

The main file loads `autoload.php` and, on `plugins_loaded`, boots `Pluximo\FilterablePostGallery\Plugin`. That class is a Pluximo Foundation product definition. Its one service provider, `GalleryServiceProvider`, registers all runtime hooks:

- On `init`, it registers the two blocks from `build/blocks-manifest.php`.
- On five content hooks, it clears the query cache.
- On `elementor/widgets/register`, it registers the Elementor widget.
- On `elementor/preview/enqueue_scripts`, it loads the block style and view script in the Elementor preview.
- Through the Foundation `Abilities` class, it registers three abilities for the Abilities API.

The plugin has no settings page and stores no settings. All configuration lives in block attributes or Elementor widget settings.

## Two blocks

`pluximo/filterable-post-gallery-block` is the gallery. It is a dynamic block: `render.php` builds the HTML on each request, and `save.js` saves only the inner blocks.

`pluximo/filterable-post-gallery-card` is the card template. It can only sit inside the gallery and is hidden from the inserter. Its saved inner blocks, for example `core/post-title`, describe one card.

The block variations in `variations.php` add a Gallery Card with a default template. The posts variation is the default. The products variation registers only when the `WooCommerce` class exists.

A gallery with no inner block uses the classic card. `CardRenderer` writes that card as fixed HTML. The Elementor widget and the `create-shop-page` ability always produce a gallery with no inner block.

## Server render

`render.php` runs for each gallery block:

1. It enqueues the block style and view script. Pages without a gallery do not load them.
2. `RenderHelper` reads the attributes. It allows only `post` or `product` as the post type and clamps `postsPerTaxonomy` to 2 to 16.
3. If the post type does not exist, or the taxonomy does not belong to it, it returns an empty state.
4. `QueryHandler` loads the items, from the cache or from the database.
5. If there are no items, it returns the "No items found." empty state.
6. It builds the filter buttons and validates the default filter.
7. `CardRenderer` writes each card. Cards that do not match the default filter get `display: none` and `aria-hidden="true"`.

For a Gallery Card, `CardRenderer` sets the global `$post` to each item and renders the card with `WP_Block` and the context `postId` and `postType`. Core post blocks inside the card read that context. After the loop, it restores the previous global post. For WooCommerce product blocks, it calls `wc_interactivity_api_load_product()` and adds the `woocommerce/products` interactivity context to the card.

## Query

`QueryHandler::get()` runs one SQL `UNION` query instead of one `WP_Query` for each term:

1. It gets the terms of the taxonomy with `hide_empty` and `childless`. Parent terms never become buttons.
2. For each term, it selects the newest published items of the post type, up to the limit.
3. It adds one more part for published items that are in none of those terms, up to the limit. These items get the `term-none` class.
4. For products, it excludes the `exclude-from-catalog` visibility term. If the WooCommerce option `woocommerce_hide_out_of_stock_items` is `yes`, it also excludes the `outofstock` term.
5. It loads all term relationships for the items in one more query.

`UNION` removes duplicate rows. An item in two terms shows one time and carries both term classes.

The design trades exact ordering for few queries. Each part of the `UNION` is sorted by date, but the full result has no outer `ORDER BY`.

## Cache

The result is stored in a transient for one hour. The key is `fpg_query_v2_` plus an MD5 hash of the option `fpg_query_cache_version`, the post type, the taxonomy, and the limit.

`QueryCache::clear_all()` runs on `save_post`, `deleted_post`, `set_object_terms`, `edited_term`, and `delete_term`. It writes a new value to `fpg_query_cache_version`, so every old key stops matching. Then it deletes the old transient rows from the options table. The version change also covers a persistent object cache, where the delete query cannot reach. The `clear-cache` ability calls the same method.

Only the item rows and terms are cached. Prices, images, permalinks, and add to cart buttons are rendered fresh on each request.

## Front-end filter

`view.js` finds each `.filterable-post-gallery-block` element on the page. It reads the `term-*` classes of each card into an index one time. On a button click, it schedules the filter for the next animation frame, then shows or hides each card and updates `aria-pressed`. If no card matches, it shows the `.gallery-empty-notice` element.

The script does not request new data. All items for all buttons are in the page HTML. This is why the limit is for each term and not for each page.

On load, the script activates the button that matches `data-default-filter`. If no button matches, for example when the All button is hidden, it activates the first button.

In Elementor, the script also listens for `frontend/element_ready/pluximo-filterable-post-gallery.default`, so a widget that Elementor adds later also works.

## Editor preview

For a gallery with a Gallery Card, `edit.js` calls the `preview-gallery` ability through `/wp-abilities/v1/abilities/filterable-post-gallery-block/preview-gallery/run` and draws the cards with `useBlockPreview`. Only the card that you click is a real, editable inner block list. If the request fails, the editor falls back to `ServerSideRender`.

## Related pages

- [Block attributes reference](block-attributes-reference.md)
- [AI abilities reference](ai-abilities-reference.md)
- [Hooks reference](hooks-reference.md)
