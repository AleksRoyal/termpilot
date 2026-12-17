# Changelog

## 1.0.1
- Fix: saving a post could drop its categories (it ended up in Uncategorized). Cached term queries with fields => ids / tt_ids returned 1 instead of term IDs because the plugin added a column to the SELECT. The position is now read by a scalar subquery and the SELECT is left untouched.
- Multisite: settings, the term_order column check and the term tree memory are kept per site (correct after switch_to_blog()).

## 1.0.0
- First public release: drag-and-drop term order applied in SQL, level-by-level ordering, import from Custom Taxonomy Order and Category Order and Taxonomy Terms Order, conflict warning, bulk writes; translation-ready.
