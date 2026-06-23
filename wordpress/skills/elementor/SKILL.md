---
name: elementor
description: Edit content on a WordPress page built with Elementor. Elementor stores content in the _elementor_data postmeta as JSON, not in post_content, so editing post_content has no effect. Use when changing content on an Elementor page programmatically.
---

# Elementor

Elementor uses dual storage, and this is the thing that wastes a whole session
if you don't know it:

- `_elementor_data` postmeta holds the real content as serialized JSON. This is
  what Elementor renders.
- `post_content` holds a rendered HTML copy for search engines. Elementor
  overwrites it on every save, so editing `post_content` directly has no visible
  effect.

To change Elementor content programmatically, you edit `_elementor_data`.

## The data shape

`_elementor_data` is a nested JSON array of sections, columns, and widgets:

    [
      { "elType": "section", "elements": [
        { "elType": "column", "elements": [
          { "elType": "widget", "widgetType": "text-editor",
            "settings": { "editor": "<p>The actual content</p>" } }
        ]}
      ]}
    ]

The text lives in widget `settings`:

- `widgetType: "text-editor"` → `settings.editor` (HTML)
- `widgetType: "heading"` → `settings.title`

## Safe edit pattern

1. Read `_elementor_data` and `json_decode` it.
2. Walk the tree and change only the text in widget `settings`. Do not touch
   `elType`, `widgetType`, `id`, or any layout or style settings.
3. Re-encode and save with `wp_slash()`, or WordPress strips the escaped quotes
   Elementor relies on:

       update_post_meta($post_id, '_elementor_data', wp_slash($updated_json));

4. Clear Elementor's CSS cache so the change shows: regenerate CSS from
   Elementor > Tools, or delete the post's `_elementor_css` meta.
