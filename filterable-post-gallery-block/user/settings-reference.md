---
title: Settings reference
category: Filterable Post Gallery Block
type: reference
audience: site owners
---

# Settings reference

Use this settings reference to check every option and default value in the Filterable Post Gallery block and Elementor widget.

## Block editor settings reference

### Settings tab, Content panel

| Setting | Values | Default |
| --- | --- | --- |
| Source | Posts, Products (WooCommerce) | Posts |
| Filter Taxonomy | Posts: Categories, Tags. Products: Product Categories, Product Tags | Categories, or Product Categories for products |
| Items per filter | 2 to 16 | 12 |
| Show content | On, off. Classic card only | On |
| Show placeholder when no image | On, off. Classic card only | On |
| Open image in lightbox | On, off. Classic card only | Off |

### Settings tab, Filters panel

| Setting | Values | Default |
| --- | --- | --- |
| Show "All" filter button | On, off | On |
| Default active filter | All, a category or tag, Uncategorized | All |
| Filter buttons alignment | Left, Center, Right | Left |

When Show "All" filter button is off, the first item in Default active filter shows as "All (button hidden)".

### Styles tab, Button colors panel

| Setting | Default |
| --- | --- |
| Background | `transparent` |
| Text | `#1e1e1e` |
| Hover background | `#f0f0f0` |
| Hover text | `#1e1e1e` |
| Active background | `#111827` |
| Active text | `#ffffff` |

### Styles tab, Card colors panel

| Setting | Default |
| --- | --- |
| Background | `#ffffff` |
| Title (classic card only) | `#0f172a` |
| Excerpt (classic card only) | `#475569` |

### Styles tab, Empty state colors panel

| Setting | Default |
| --- | --- |
| Background | `#f8fafc` |
| Border | `#cbd5e1` |
| Text | `#475569` |
| Accent | `#111827` |

## Elementor widget

### Content tab

| Setting | Values | Default |
| --- | --- | --- |
| Source | Posts, Products | Posts |
| Filter by | Default, or any taxonomy of the source that shows in the admin | Default |
| Items per filter | 2 to 16 | 12 |
| Show content | On, off | On |
| Show placeholder image | On, off | On |
| Show "All" filter | On, off | On |
| Open image in lightbox | On, off | Off |
| Default filter | `all`, `term-none`, or `term-` and a term ID | `all` |
| Filter alignment | Left, Center, Right | Left |

Default in Filter by uses categories for posts and product categories for products.

### Style tab

| Section | Settings |
| --- | --- |
| Card | Background colour, Box Shadow, Content padding, Border, Border radius |
| Image | Border, Border radius, Height, Image fit |
| Title | Typography, Text colour, Margin |
| Price (products only) | Typography, Text colour, Margin |
| Button (products only) | Typography, Text colour, Margin, Background colour, Box Shadow, Padding, Border, Border radius, Hover text colour, Hover background colour, Hover border colour |

## Fixed behavior

These values have no setting:

- The plugin saves the gallery results for one hour. It removes the saved results when you save or delete a post, or change a category or tag.
- The grid has one column on small screens, two columns from 768 pixels wide, and three columns from 1024 pixels wide.
