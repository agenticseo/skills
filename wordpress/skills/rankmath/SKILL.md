---
name: rankmath
description: Edit Rank Math SEO data on a WordPress site. Covers the postmeta keys for titles, descriptions, canonicals, and robots, and how to manage redirects, which Rank Math stores as PHP-serialized rows in its own table with no WP-CLI command and a silent-failure trap. Use when setting SEO meta or redirects on a site running Rank Math.
---

# Rank Math

Rank Math keeps its data in two very different places. Per-post SEO fields are
plain postmeta and easy to set. Redirects are not: they live in a custom table
as PHP-serialized rows with a trap that fails silently if you get it wrong.

## SEO meta fields (postmeta)

Per-post SEO settings are postmeta on the post. Set them however you edit meta
(the REST API `meta` field, `wp post meta set`, or SQL):

- `rank_math_title` — SEO title, supports variables like `%title% %sep% %sitename%`
- `rank_math_description` — meta description
- `rank_math_focus_keyword` — focus keyword
- `rank_math_canonical_url` — canonical URL
- `rank_math_robots` — serialized array, e.g. `["index","follow"]`
- `rank_math_facebook_title` / `rank_math_facebook_description` / `rank_math_facebook_image` — Open Graph
- `rank_math_twitter_title` — Twitter card title
- `rank_math_rich_snippet` — schema type (`article`, `product`, etc.)

Rank Math's template variables use single percent signs (`%title%`), unlike
Yoast's double (`%%title%%`).

## Redirects (the part that bites)

Rank Math stores redirects in `{prefix}rank_math_redirections`. There is no
`wp rankmath` subcommand for redirects (only `wp rankmath sitemap`) and no
official API, so bulk redirect work means writing rows directly.

The `sources` column is a PHP-serialized array of match rules. A single
exact-match rule looks like this:

    a:1:{i:0;a:3:{s:6:"ignore";s:0:"";s:7:"pattern";s:14:"old-page-slug/";s:10:"comparison";s:5:"exact";}}

Inside each rule:

- `pattern` — the relative URL, no leading slash, keep the trailing slash
- `comparison` — one of `exact`, `contains`, `regex`, `start`, `end`
- `ignore` — empty, or `case` for case-insensitive matching

**The trap:** the `s:N:` prefixes encode the byte length of the string that
follows. If `N` does not match the actual byte length, PHP's `unserialize()`
returns false and Rank Math silently ignores the row. No error, just a redirect
that does nothing. Never hand-count these. Build the serialized value on the
server, where PHP computes the length for you:

    wp eval 'echo serialize([["ignore"=>"","pattern"=>"old-page-slug/","comparison"=>"exact"]]);'

Then insert the row with that value:

    INSERT INTO {prefix}rank_math_redirections
      (sources, url_to, header_code, hits, status, created, updated, last_accessed)
    VALUES (
      '<serialized sources from wp eval>',
      'https://example.com/new-page/',
      301, 0, 'active', NOW(), NOW(), '0000-00-00 00:00:00'
    );

`url_to` is the absolute destination, `header_code` is the redirect type
(301, 302, 307, 410, 451), and `status` is `active` or `inactive`. After
inserting, flush so the redirects take effect:

    wp rewrite flush
    wp cache flush
