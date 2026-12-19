---
title: Show your posts in a filterable gallery
category: Filterable Post Gallery Block
type: tutorial
audience: site owners
---

# Show your posts in a filterable gallery

In this tutorial, you show your posts in a filterable gallery on a new page so visitors can click a category button to view matching posts. It takes about 5 minutes.

## What do you need to show posts in a filterable gallery?

You need these things:

- WordPress 6.9 or newer and PHP 8.2.35 or newer, with the plugin installed and active.
- At least two published posts in two different categories.
- A featured image on each post. Posts without one show no image in the default card.

## Step 1: Add the block to a page

1. In your WordPress admin, go to `Pages > Add New Page`.
2. Type a title, for example "Our work".
3. Click the + button at the top left of the editor.
4. Type "Filterable Post Gallery" in the search field.
5. Click the Filterable Post Gallery block.

![The block inserter with the Filterable Post Gallery and Filterable Product Gallery blocks in the search results](../images/block-inserter-search.png)

The editor shows a preview of the gallery. Above the grid, you see one button for each category that has posts, and an All button.

![The block editor with the new gallery block, its filter buttons, and the Content panel in the sidebar](../images/editor-gallery-block.png)

## Step 2: Look at the settings

1. Click the gallery block to select it.
2. In the right sidebar, click the Settings tab (the gear icon).

The Content panel shows the default values:

- Source: Posts.
- Filter Taxonomy: Categories.
- Items per filter: 12.

![The Content panel with Source set to Posts, Filter Taxonomy set to Categories, and Items per filter set to 12](../images/settings-content-panel.png)

You do not have to change these values for this tutorial.

## Step 3: Publish the page

1. Click Publish at the top right of the editor.
2. Click Publish again to confirm.
3. Click View Page.

![The published gallery with the All button active and six post cards](../images/front-end-gallery.png)

## Step 4: Try the filter buttons

1. On the page, click one of the category buttons.
2. Click All.

When you click a category button, the grid shows only the posts in that category. When you click All, the grid shows all the posts again.

![The published gallery after a click on the Photography button, with two Photography posts](../images/front-end-gallery-filtered.png)

## What you did

You added a gallery that gets its items from your posts. When you publish a new post in a category, the gallery shows it. You do not have to edit the page.

## Next steps

- [How to choose the filter buttons](how-to-choose-the-filter-buttons.md)
- [How to change what each card shows](how-to-change-what-each-card-shows.md)
- [How to show products in a filterable gallery](how-to-show-products-in-a-filterable-gallery.md)
