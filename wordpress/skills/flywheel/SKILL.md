---
name: flywheel
description: Operate a WordPress site hosted on Flywheel. Covers the interactive SSH gateway and automating it, the shared WP Engine restrictions (PHP writes and shell_exec blocked), and the file-transfer trap where base64-piping whole files through the SSH menu silently corrupts them. Use when working on a site identified as hosted on Flywheel.
---

# Operating WordPress on Flywheel

Flywheel is owned by WP Engine and inherits most of its restrictions, but the
way you connect is different and more awkward, and there is one file-transfer
trap that will silently corrupt files if you hit it.

## Connecting over SSH

Flywheel uses an interactive gateway, not a direct host:

    ssh ssh.getflywheel.com

It prints a numbered menu of every site on the account; pick the site by number.
A few things to know:

- The list is account-wide, so all sites under the account show up together.
- Staging sites may not appear in the menu even when they are live on the web.
- To automate it, drive the menu with an `expect` script: spawn the ssh command,
  expect the menu, send the site's number.

SFTP credentials for direct file access are in the Flywheel dashboard.

## Shared WP Engine restrictions

Because it is WP Engine infrastructure underneath:

- PHP file writes are blocked for `.php` files.
- shell_exec is disabled in web PHP, so run WP-CLI inside the SSH session.
- It runs NGINX, so there is no `.htaccess`; redirects go in the dashboard.
- No root or sudo.

## File transfer: the corruption trap

Do not base64-encode a whole file, pipe it down through the interactive SSH menu,
and re-upload it. Parsing the interactive terminal output mangles the data
(stripped headers, encoding damage) and you will quietly break the file. This is
the one that bit us and broke a child theme.

What works instead:

- Keep the local copy as your source of truth and edit there.
- For small additive changes like appending CSS, send a small base64 block,
  decode it on the server, and append with `>>`. One block at a time: append,
  verify, then the next. Don't rapid-fire several appends or you'll create
  duplicate, conflicting rules.
- For any real rewrite or cleanup, edit locally and move the file with SFTP from
  the dashboard rather than fighting it through the SSH pipeline.

## WP-CLI through the gateway

Editing post content through the interactive session needs care with special
characters. Heredocs don't survive it. Base64-encode the content locally, decode
it to a temp file on the server, then point WP-CLI at the file:

    wp post update {id} /tmp/content.html --post_content
