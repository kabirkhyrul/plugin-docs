---
title: Troubleshooting
category: Filterable Post Gallery Block
type: how-to
audience: site owners
---

# Troubleshooting

## The gallery shows "This content type is unavailable."

The Source is Products, but WooCommerce is not active.

1. Activate WooCommerce, or set Source to Posts.
2. Save the page.

## The gallery shows "This filter cannot be used here."

The taxonomy does not belong to the source. For example, the source is Posts and the taxonomy is a product taxonomy.

1. Select the gallery block.
2. In the Content panel, choose a value in Filter Taxonomy.
3. Save the page.

## The gallery shows "No items found."

The source has no published items. Publish at least one post or product, and the gallery shows it.

## A category has no button

The gallery makes buttons only for categories or tags that have no child categories and that have published items.

- If the category is a parent, assign the posts to one of its child categories.
- If the category has only draft or private posts, publish a post in it.

## A post shows under Uncategorized

The post is not in any category or tag that has a button. For example, the post is only in a parent category. Assign the post to a category that has no child categories.

For posts, WordPress also has a real category called Uncategorized. That category gets its own button, so you can see two Uncategorized buttons.

## The gallery does not show my latest change

The plugin saves gallery results for one hour. It removes them when you save or delete a post, or change a category or tag. Some changes do not remove them, for example a change to the "Hide out of stock items from the catalog" setting in WooCommerce.

1. Save any post, or ask a connected AI assistant to clear the gallery cache.
2. If you use a page caching plugin or a host cache, clear that cache too.
3. Reload the page.

## A product does not show in the gallery

The gallery hides products that the shop catalog hides.

1. Open the product.
2. Make sure that Catalog visibility is not "Search results only" or "Hidden".
3. If the product is out of stock, look at `WooCommerce > Settings > Products > Inventory`. When "Hide out of stock items from the catalog" is on, the gallery hides the product.

## The filter buttons do nothing

The front-end script of the gallery did not load or did not run.

1. Open the page and open the browser console. Look for a JavaScript error.
2. If you use a plugin that combines or delays scripts, exclude the gallery script from it.
3. Clear your page cache and reload the page.

## The editor shows the gallery, but I cannot click the cards

The editor preview of the Gallery Card uses the WordPress Abilities API. Your user account must be able to edit posts. If the preview request fails, the editor shows a static preview, and you cannot select the cards.

Make sure that your site runs WordPress 6.9 or newer and that no security plugin blocks the `/wp-json/wp-abilities/v1/` REST route.
