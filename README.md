# Pho Menu Grid

A WordPress plugin that shows a restaurant menu in category tabs, as a grid or as detailed rows, for sites built with the [Flatsome](https://uxthemes.com) theme.

## Features

- **Menu Items** in the WordPress admin, grouped by **Menu Categories**. Each item can have a photo, Vietnamese name, description, regular and sale price, sticker, star rating, review text, dietary guide and two button links.
- **Pho Menu Grid** element: a grid with photo, name, rating and review text. Tabs can change automatically.
- **Pho Menu Showcase** element: one row per item with the full details, a dietary guide that opens on click, and order buttons. A floating button lets visitors change category while scrolling a long list.
- Tab icons from an icon class or inline SVG. SVG code is filtered on save and on output.
- Primary and accent colors, CSS class and visibility options.
- Tabs work with the left and right arrow keys.
- No requests to third-party servers: all scripts and styles ship with the plugin.

## Requirements

- WordPress 6.0 or later
- PHP 7.4 or later
- Flatsome theme for the UX Builder elements

## Installation

1. Download this repository and place it in `wp-content/plugins/pho-menu-grid`.
2. Activate **Pho Menu Grid** from the Plugins screen.

## Usage

1. Go to **Menu Items > Menu Category** and add the categories. Each category becomes a tab. The tab icon is set here.
2. Go to **Menu Items > Add New**, fill in the details, set the featured image and choose a category.
3. Open a page in the UX Builder and add **Pho Menu Grid** or **Pho Menu Showcase** from the Content category.

### Shortcodes

```
[pho_menu_grid categories="12,15" posts_per_category="9" auto_play_tabs="0"]
[pho_menu_showcase default_tab="2" order_btn_text="Order now"]
```

| Attribute | Default | Description |
| --- | --- | --- |
| `categories` | all categories with items | Category IDs separated by commas, in display order |
| `posts_per_category` | `10` | Items per tab, up to 100 |
| `default_tab` | `1` | Tab that is open first |
| `show_icon` | `true` | Show the tab icons |
| `primary_color` | `#0e603b` | Hex or `rgb()`/`rgba()` color |
| `accent_color` | `#f39c12` | Hex or `rgb()`/`rgba()` color |
| `class` | | Extra CSS class |
| `visibility` | | A Flatsome visibility class such as `hide-for-small` |
| `auto_play_tabs` | `3000` | Grid only. Time per tab in milliseconds, `0` turns it off |
| `order_btn_text` | `ORDER` | Showcase only. Label of the order button |

### Image sizes

The `sizes` attribute of the item images can be changed to match the theme layout:

```php
add_filter( 'pho_menu_grid_image_sizes', function ( $sizes, $context ) {
	return 'showcase' === $context ? '(max-width: 767px) 100vw, 640px' : $sizes;
}, 10, 2 );
```

`$context` is `grid` or `showcase`.

### Good to know

- Menu items have no page of their own. The photo and name in the grid are linked only if the item has a link, and the order button in the showcase appears only then.
- The showcase leaves room for a decorative ring behind each photo. The artwork for it comes from the theme.
- **Deleting the plugin from the Plugins screen permanently deletes all menu items.** Deactivating it keeps them. Menu categories stay in the database in both cases.

## Changelog

### 3.2.0

- Set the `sizes` attribute of item images to match their layout, and add the `pho_menu_grid_image_sizes` filter.

### 3.1.4

- Add the floating category button to the showcase.
- Scroll back to the start of the list after changing tabs.

### 3.0.1

- Fix the layout of descriptions with more than one paragraph.

### 3.0.0

- Rebuild the plugin code. Shortcodes, menu items and categories stay the same.
- Filter SVG icons and validate colors.
- Remove the external GSAP and Flickity scripts.
- Add keyboard navigation for tabs.
- Add removal of plugin data on uninstall.

### 2.2.0

- Add an option to show or hide the tab icons.

### 2.1.0

- Use responsive images.
- Add an optional second button to menu items.

### 2.0.0

- Add CSS class and visibility options to both elements.

### 1.0.0

- Initial release.

## Author

Hoang Nam (https://github.com/vannamhh)

## License

GPL-2.0-or-later. See [LICENSE](LICENSE).
