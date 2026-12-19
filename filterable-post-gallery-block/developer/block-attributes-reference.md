---
title: Block attributes reference
category: Filterable Post Gallery Block
type: reference
audience: developers
---

# Block attributes reference

## Gallery block

Name: `pluximo/filterable-post-gallery-block`. Category: `widgets`. Supports: `align` (all values), `html: false`. Allowed inner block: `pluximo/filterable-post-gallery-card`.

| Attribute | Type | Default | Runtime rule |
| --- | --- | --- | --- |
| `postType` | string | `post` | Any value other than `product` becomes `post`. |
| `taxonomy` | string | `category` | Passed through `sanitize_key()`. An empty value becomes `product_cat` for products and `category` for posts. Must belong to `postType`. |
| `postsPerTaxonomy` | number | `12` | Cast to int and clamped to 2 to 16. |
| `showContent` | boolean | `true` | Classic card only. |
| `showPlaceholder` | boolean | `true` | Classic card only. |
| `showAllFilter` | boolean | `true` | |
| `defaultActiveFilter` | string | `all` | `all`, `term-none`, or `term-{term_id}`. Falls back to `all` when the value is not an available filter. |
| `filtersAlignment` | string | `left` | `left`, `center`, or `right`. Other values become `left`. |
| `openImageInLightbox` | boolean | `false` | Classic card only. Loads Thickbox. |
| `buttonBackgroundColor` | string | `transparent` | CSS variable `--btn-bg-color` |
| `buttonTextColor` | string | `#1e1e1e` | CSS variable `--btn-text-color` |
| `buttonHoverBackgroundColor` | string | `#f0f0f0` | CSS variable `--btn-hover-bg-color` |
| `buttonHoverTextColor` | string | `#1e1e1e` | CSS variable `--btn-hover-text-color` |
| `buttonActiveBackgroundColor` | string | `#111827` | CSS variable `--btn-active-bg-color` |
| `buttonActiveTextColor` | string | `#ffffff` | CSS variable `--btn-active-text-color` |
| `cardBackgroundColor` | string | `#ffffff` | CSS variable `--card-bg-color` |
| `cardTitleColor` | string | `#0f172a` | CSS variable `--card-title-color` |
| `cardExcerptColor` | string | `#475569` | CSS variable `--card-excerpt-color` |
| `emptyBackgroundColor` | string | `#f8fafc` | CSS variable `--empty-bg-color` |
| `emptyBorderColor` | string | `#cbd5e1` | CSS variable `--empty-border-color` |
| `emptyTextColor` | string | `#475569` | CSS variable `--empty-text-color` |
| `emptyAccentColor` | string | `#111827` | CSS variable `--empty-accent-color` |

The editor lists only `category` and `post_tag` for posts, and `product_cat` and `product_tag` for products. If the saved taxonomy is not in that list, the editor resets it to the default. The server render accepts any taxonomy that belongs to the post type.

A color value that is not a string, or that contains `;`, `{`, `}`, or `\`, falls back to its default. The map from attribute to CSS variable is in `backend/Gallery/css-vars.json`. The editor and the server both read it.

## Gallery Card block

Name: `pluximo/filterable-post-gallery-card`. Parent: `pluximo/filterable-post-gallery-block`. It has no attributes of its own. It is hidden from the inserter and cannot be reusable.

Supports: text and link color, padding, block gap, font size, line height. The default layout is a vertical flex.

Each card renders with the block context `postId` and `postType`. The editor script also adds the gallery block to the `ancestor` list of each `woocommerce/*` block that allows `core/post-template`. This lets you use WooCommerce product blocks inside the card.

## Insert a gallery in PHP

This snippet renders a product gallery with the classic card:

```php
echo render_block(
	array(
		'blockName'    => 'pluximo/filterable-post-gallery-block',
		'attrs'        => array(
			'postType'         => 'product',
			'taxonomy'         => 'product_tag',
			'postsPerTaxonomy' => 8,
			'showAllFilter'    => false,
		),
		'innerBlocks'  => array(),
		'innerHTML'    => '',
		'innerContent' => array(),
	)
);
```

## Front-end markup

| Element | Selector or attribute | Notes |
| --- | --- | --- |
| Wrapper | `.filterable-post-gallery-block.gallery-container` | Has `data-grid-target`, `data-items-per-category`, and `data-default-filter`. Holds the CSS variables in its `style` attribute. |
| Button group | `.filter-buttons.filter-buttons-align-{left,center,right}` | `role="group"` |
| Button | `.filter-button` with `.filter-button-active` or `.filter-button-inactive` | `data-filter` holds `all`, `term-none`, or `term-{id}`. |
| Grid | `.gallery-grid` | `aria-live="polite"`. Gets `.is-filtering` and `aria-busy` while it filters. |
| Card | `article.gallery-card.group.term-{id}` | One `term-*` class for each matching term, or `term-none`. |
| Per-filter empty notice | `.gallery-empty-notice` | Hidden until no card matches. |
| Empty state | `.gallery-empty-state` | Replaces the gallery when there are no items or the source is not valid. |

The classic card also uses `.card-image-wrapper`, `.card-image`, `.card-category-badge`, `.card-content`, `.card-title`, `.card-price`, and `.card-description`. A placeholder has `.card-image-wrapper.placeholder`.
