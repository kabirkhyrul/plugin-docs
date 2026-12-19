---
title: Elementor widget reference
category: Filterable Post Gallery Block
type: reference
audience: developers
---

# Elementor widget reference

Class: `Pluximo\FilterablePostGallery\Integration\Elementor\GalleryWidget`. Name: `pluximo-filterable-post-gallery`. Title: Filterable Post Gallery. Icon: `eicon-gallery-grid`. Category: `general`.

The widget renders the gallery block with `render_block()` and no inner block, so it always uses the classic card. `is_dynamic_content()` returns `true`, so Elementor does not cache the widget output. When `wc_get_product()` exists, the widget depends on the `wc-add-to-cart` script.

## Content settings

| Setting key | Label | Type | Default | Block attribute |
| --- | --- | --- | --- | --- |
| `post_type` | Source | select: `post`, `product` | `post` | `postType` |
| `taxonomy_post` | Filter by | select | `''` | `taxonomy` when the source is `post` |
| `taxonomy_product` | Filter by | select | `''` | `taxonomy` when the source is `product` |
| `posts_per_taxonomy` | Items per filter | number, 2 to 16 | `12` | `postsPerTaxonomy` |
| `show_content` | Show content | switcher | `yes` | `showContent` |
| `show_placeholder` | Show placeholder image | switcher | `yes` | `showPlaceholder` |
| `show_all_filter` | Show "All" filter | switcher | `yes` | `showAllFilter` |
| `open_image_in_lightbox` | Open image in lightbox | switcher | `''` | `openImageInLightbox` |
| `default_active_filter` | Default filter | text | `all` | `defaultActiveFilter` |
| `filters_alignment` | Filter alignment | select: `left`, `center`, `right` | `left` | `filtersAlignment` |

The Filter by options are an empty Default value plus each taxonomy of the post type with `show_ui` set to `true`. An empty value makes the block use `category` or `product_cat`.

A switcher sends `true` to the block only when its value is `yes`.

The widget does not pass color attributes. The block uses its default colors.

## Style settings

Each selector starts with `{{WRAPPER}} .filterable-post-gallery-block`.

| Section | Selector | Controls |
| --- | --- | --- |
| `style_card` | `.gallery-card` | `card_background`, `card_shadow`, `card_padding` (applies to `.card-content`), `card_border`, `card_radius` |
| `style_image` | `.card-image-wrapper` | `image_border`, `image_radius`, `image_height`, `image_fit` (applies to `.card-image`) |
| `style_title` | `.card-title a` | `title_typography`, `title_color`, `title_margin` |
| `style_price` | `.card-price` | `price_typography`, `price_color`, `price_margin` |
| `style_button` | `.card-content .button` | `button_typography`, `button_color`, `button_margin`, `button_background`, `button_shadow`, `button_padding`, `button_border`, `button_radius`, `button_hover_color`, `button_hover_background`, `button_hover_border_color` |

The Price and Button sections show only when `post_type` is `product`. The hover controls apply to `:hover` and `:focus-visible`.

## Example widget data

The `create-shop-page` ability saves the widget with this data:

```php
array(
	'elType'     => 'widget',
	'widgetType' => 'pluximo-filterable-post-gallery',
	'settings'   => array(
		'post_type'          => 'product',
		'taxonomy_product'   => 'product_cat',
		'posts_per_taxonomy' => 12,
	),
	'elements'   => array(),
)
```
