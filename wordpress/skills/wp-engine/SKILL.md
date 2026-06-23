---
name: wp-engine
description: Operate a WordPress site hosted on WP Engine. Covers SSH gateway access, the PHP-write and shell_exec restrictions and their workarounds, file transfer when scp fails, cache purging, staging vs production, and resource limits. Use when working on a site identified as hosted on WP Engine.
---

# Operating WordPress on WP Engine

WP Engine is a managed WordPress host that runs NGINX and locks down the PHP
runtime for security. Most of what trips up an agent here comes from those
locks. Connect over SSH and use WP-CLI for anything the web layer won't allow.

## Connecting over SSH

- Host: `{install}.ssh.wpengine.net` (legacy `ssh.gateway.wpengine.com` still works)
- Port: 22, username is the install name (not your account email)
- RSA keys only. Ed25519 is not supported. Add keys in the WP Engine portal
  under Users > SSH Keys.
- Install root is `~/sites/{install}/`. The session may not start there, so
  `cd sites/{install}` before running WP-CLI.

WP-CLI and git are available in the SSH session immediately.

## The restrictions that break things, and the workarounds

**PHP file writes are blocked.** `file_put_contents()` and friends fail for
`.php` files at the server level. Non-PHP files are fine. To write a PHP file,
go around PHP and write at the OS level over SSH:

    ssh {install}@{install}.ssh.wpengine.net "cat > sites/{install}/wp-content/themes/{theme}/functions.php" < /tmp/functions.php

Back up first: `ssh ... "cp file.php file.php.bak"`, and verify with `head`.

**shell_exec is disabled in web PHP.** Anything that shells out from a web
request fails. It is enabled inside the SSH session, so run WP-CLI over SSH:

    ssh {install}@{install}.ssh.wpengine.net "wp plugin list --format=json"

**scp fails with "subsystem request failed on channel 0."** WP Engine does not
expose the sftp subsystem, so default scp and rsync-over-sftp break. This is not
your key or your path. Use scp legacy mode or a cat pipe:

    scp -O /tmp/style.css {install}@{install}.ssh.wpengine.net:sites/{install}/wp-content/themes/{theme}/style.css
    cat /tmp/style.css | ssh {install}@{install}.ssh.wpengine.net 'cat > sites/{install}/wp-content/themes/{theme}/style.css'

**No .htaccess.** It runs NGINX, so `.htaccess` is ignored. Redirects go in the
WP Engine portal under Web Rules, or a redirect plugin.

## Large uploads and remote edits

**Large POST bodies get blocked by the WAF.** WP Engine's firewall rejects big
POST payloads from some HTTP clients (a Python `requests` upload may 403 or time
out). `curl` streams the body and is usually let through, so send large uploads
and content payloads with it:

    curl -X POST -H "Content-Type: application/json" -d @payload.json https://site.com/wp-json/endpoint
    curl -X POST -F "file=@large-upload.zip" https://site.com/wp-json/wp/v2/media

**Remote find-and-replace.** `sed -i` behaves inconsistently across platforms and
breaks over SSH on complex patterns. Use `perl -pi -e` with hash delimiters so
the slashes in URLs and paths don't need escaping:

    ssh {install}@{install}.ssh.wpengine.net "perl -pi -e 's#https://old-site.com#https://new-site.com#g' wp-config.php"

## Cache

Three layers: Varnish page cache, Memcached object cache, and CDN. Page cache
TTL is about 10 minutes and purging is site-wide. After any content change on
production, purge all caches (portal > Caching, or the WP Engine admin menu).
`wp cache flush` over SSH only clears the object cache.

## Staging and production

Each install has separate staging and production environments with their own
databases. Push/pull copies the database including `wp_options`, so any secrets,
tokens, or environment-specific option values copy with it. Re-check anything
environment-specific after a push.

## Resource limits

- Memory defaults to 40MB (64MB multisite), max 512MB. Set in wp-config.php via
  SSH: `wp config set WP_MEMORY_LIMIT 256M --raw`.
- Upload limit defaults to 50MB, max 256MB, and you cannot raise it yourself.
  It requires WP Engine support. For large files, transfer over SSH instead.
