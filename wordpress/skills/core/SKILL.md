---
name: core
description: Edit core WordPress data directly and safely. Covers building and reordering nav menus, restructuring page URLs via slug and parent, and the line-ending and rewrite-flush traps. Use when working with nav menus, page hierarchy, or surgical content and meta edits on any WordPress site.
---

# Core WordPress operations

Things that are true on every WordPress site, regardless of host, builder, or
plugins, and that an agent gets wrong by editing the database naively.

## Nav menus are three tables

A menu is not one object. It spans:

- the menu itself: a term in `wp_terms` with `taxonomy = 'nav_menu'`
- each item: a post with `post_type = 'nav_menu_item'`, ordered by `wp_posts.menu_order`
- the link between them: `wp_term_relationships`
- each item's config: `wp_postmeta`, with required keys

Every `nav_menu_item` needs these meta keys or it will not render:
`_menu_item_type` (`post_type` | `taxonomy` | `custom`), `_menu_item_object`
(e.g. `page`), `_menu_item_object_id` (target ID, 0 for custom URLs),
`_menu_item_menu_item_parent` (`0` for top level, or a sibling item's ID to
nest), `_menu_item_target`, `_menu_item_classes` (a serialized array; the empty
form is `a:1:{i:0;s:0:"";}`), `_menu_item_xfn`, and `_menu_item_url` (set only
for custom links).

Don't hand-roll all of that. The reliable way to add an item is:

    wp menu item add-post {menu} {post_id}

It writes every meta key and the term relationship in one call. Fall back to SQL
only when WP-CLI isn't available. To reorder, update `menu_order` with a single
CASE statement.

## Slugs are unique per parent, not site-wide

`post_name` uniqueness is scoped to post_type + post_parent + post_status. Two
published pages can share a slug if their parents differ, because WordPress
builds the URL from the parent chain. So in a city/state hierarchy you can keep
the same descriptive slug at every level:

- `/drone-surveys/` (parent 0)
- `/tx/drone-surveys/` (under the state page)
- `/tx/san-antonio/drone-surveys/` (under the city page)

All three carry `post_name = 'drone-surveys'` and all three resolve.

After any change to `post_name` or `post_parent`, flush:

    wp rewrite flush

Without it the new URLs 404 until WordPress regenerates rewrite rules on its
own, which may not happen until the next admin load.

## Line endings: post_content is normalized, postmeta is not

`wp_update_post()` converts `\r\n` to `\n` in `post_content` before saving, but
leaves `postmeta` values byte-for-byte. Two consequences:

- Round-tripping `post_content` shows line-ending diffs even when nothing else
  changed. Normalize to `\n` locally before saving to keep diffs clean.
- For a surgical change inside a multi-line meta value (a JSON-LD schema block,
  serialized options), don't rebuild the whole value; you risk flipping line
  endings and corrupting it. Change just the bytes you mean to with SQL:

      UPDATE {prefix}postmeta
      SET meta_value = REPLACE(meta_value, 'OldName', 'NewName')
      WHERE post_id = {id} AND meta_key = 'rank_math_schema_LocalBusiness';

  That preserves everything else in the value exactly.
