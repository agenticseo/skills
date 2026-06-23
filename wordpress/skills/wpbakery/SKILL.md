---
name: wpbakery
description: Edit content on a WordPress page built with WPBakery (Visual Composer) without breaking the layout. Content is stored as shortcodes in post_content, and only the text inside certain shortcodes is safe to change. Use when editing or rewriting content on a WPBakery page.
---

# WPBakery (Visual Composer)

WPBakery stores the whole page as shortcodes in `post_content`, with the layout
structure and the human-readable text interleaved:

    [vc_row][vc_column width="2/3"]
    [vc_column_text]
    The actual text a visitor reads.
    [/vc_column_text]
    [vc_single_image image="123" img_size="full"]
    [/vc_column][/vc_row]

## The one rule

Never send the raw shortcode markup to a model to rewrite. It will mangle the
shortcode structure, break the layout, and can corrupt the page. Only the text
inside specific shortcodes is yours to change. Everything else is structural and
must survive byte-for-byte.

## What holds editable text

- `[vc_column_text]...[/vc_column_text]` — main rich-text blocks (text between the tags)
- `[vc_custom_heading text="..."]` — heading text in the `text` attribute
- `[vc_btn title="..."]` — button label in the `title` attribute
- `[vc_cta]` — text between the tags plus its `heading` attribute

Everything else is layout: `[vc_row]`, `[vc_column]`, `[vc_single_image]`,
`[vc_separator]`, `[vc_empty_space]`, `[vc_tta_tabs]`, `[vc_widget_sidebar]`, and
the rest. Leave it untouched.

## Safe edit pattern

1. Pull the text out of the editable blocks, not the whole content. For the text
   blocks:

       preg_match_all('/\[vc_column_text[^\]]*\](.*?)\[\/vc_column_text\]/s', $post_content, $matches);

2. Rewrite only the extracted text.
3. Put each rewritten block back by exact replacement:

       foreach ($matches[1] as $i => $original) {
         $post_content = str_replace($original, $rewritten[$i], $post_content);
       }

Because you only swap the inner text and never touch the shortcodes, the layout,
images, buttons, and widgets render exactly as before, with new copy.
