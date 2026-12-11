# TermPilot – Category & Taxonomy Order

WordPress plugin: drag-and-drop order for categories, tags and custom taxonomies.

- The order is applied in the SQL query itself (`terms_clauses`), so it holds everywhere and survives caching, including persistent object caches.
- Ordering screen under **Posts → Term Order**: drag and drop, ↑ ↓, position field, "Sort A–Z", level-by-level ordering of hierarchical taxonomies.
- Imports the order from Custom Taxonomy Order and Category Order and Taxonomy Terms Order on activation.
- Bulk writes: a handful of queries per save even with thousands of terms.
- Translations: English, Russian, Spanish, German, French, Brazilian Portuguese, Simplified Chinese, Japanese.

## Install

1. Download the latest release zip from the Releases page.
2. In WordPress go to Plugins → Add New → Upload Plugin, choose the zip, install and activate.
3. Open Posts → Term Order.

## Requirements

WordPress 6.0+, PHP 7.4+.

## Developers

- `get_terms( array( 'termpilot' => false, … ) )` — skip the manual order for one query.
- `'orderby' => 'termpilot'` — explicit manual order.
- Filters `termpilot_apply` ( bool, $taxonomies, $args ), `termpilot_exclude_taxonomies` ( string[] ).
- Action `termpilot_order_updated` ( $taxonomy, $changed ).
- Storage: term meta `_termpilot_order` — the term's index in a depth-first walk of the taxonomy tree; options `termpilot_settings`, `termpilot_imported`, `termpilot_version`.

## License

GPL-2.0-or-later. © Alexandr Polyakov.
