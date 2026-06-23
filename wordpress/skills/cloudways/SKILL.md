---
name: cloudways
description: Operate a WordPress site hosted on Cloudways. Covers SSH access as the master user, the strict 2048-bit RSA key requirement, the FPM-vs-CLI permission split that breaks web-context writes and WP-CLI, where PHP settings and cache live, and the MariaDB collation trap on database imports. Use when working on a site identified as hosted on Cloudways.
---

# Operating WordPress on Cloudways

Cloudways is a managed host that gives you a `master` SSH user with full access
to the application directory but no root. The things that trip up an agent here
are the SSH key format it demands and the split between the web PHP process and
the CLI.

## Connecting over SSH

- User and host: `master_{id}@{host}`, port 22. Both come from the Cloudways
  dashboard under the server's Master Credentials.
- Key format is strict: Cloudways accepts only a 2048-bit RSA key. It rejects
  ed25519 and even 4096-bit RSA. If you get "permission denied (publickey)"
  with a key that works everywhere else, this is almost always why. Generate one
  with `ssh-keygen -t rsa -b 2048` and add the public key in the dashboard.
- One key works across every app on the account. The key is server-level, not
  per-app.
- Application root: `~/applications/{app_name}/public_html/`.

WP-CLI runs fine inside the SSH session.

## The FPM-vs-CLI split

Cloudways runs two PHP contexts with different permissions, and this is the
single most common source of "it works over SSH but not from the app":

- CLI (your SSH session): shell_exec enabled, full filesystem access.
- FPM (web requests, the REST API, any plugin acting over HTTP): shell_exec
  disabled, and file writes may fail because the FPM worker's effective user
  differs from the directory owner, especially under `mu-plugins/`.

Anything that needs to shell out or write files should run from SSH, not from a
web request. Reads over HTTP are fine.

## PHP and server settings

You cannot edit php.ini, NGINX, or Apache config directly, even over SSH. Change
memory_limit, upload_max_filesize, and max_execution_time in the dashboard under
Application Settings > PHP Settings. System packages (`apt`, `yum`) are not
available.

## Cache

Cloudways stacks Varnish (page cache), Memcached or Redis (object cache), and on
some servers an NGINX FastCGI cache. The built-in Breeze plugin manages page
cache rules. Purge from the dashboard or via Breeze after content changes. If a
change still won't show, the NGINX FastCGI layer is the one most likely missed
by plugin-level purges; clear it from the dashboard.

## Database imports run on MariaDB

Cloudways uses MariaDB, not MySQL. A dump taken from MySQL 8 carries the
collation `utf8mb4_0900_ai_ci`, which MariaDB rejects on import with
`ERROR 1273`. Rewrite it before importing:

    sed 's/utf8mb4_0900_ai_ci/utf8mb4_unicode_ci/g' dump.sql > dump-fixed.sql
