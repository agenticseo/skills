---
name: chatgpt-sites
description: Deploy, fix, or migrate a site on ChatGPT Sites (*.chatgpt.site, OpenAI's hosting platform driven by Codex). Use when a chatgpt.site deployment returns 404 despite reporting "succeeded", when a project contains .openai/hosting.json, when converting a static or iframe-wrapped site to the supported structure, or when publishing headlessly through Codex's sites_* connector tools.
---

# Deploying to ChatGPT Sites

ChatGPT Sites does **not** host static files, and it will happily report
`deployment succeeded` for a project it will never serve. Both facts are
non-obvious and both will burn you.

## What the platform actually runs

Every site is a **Cloudflare Worker** built from a **Vinext** project —
OpenAI's Vite-based re-implementation of the Next.js App Router. You write
Next-style code (`app/page.tsx`, `app/layout.tsx`, metadata API,
`next/font`), and the `sites()` Vite plugin compiles it to ESM Worker
output.

Hand the pipeline plain HTML/CSS/JS and the packaging checks can pass, the
version can save, and the deployment can report `succeeded` — but the
Cloudflare route 404s because no valid Worker exists. **Always curl the
live URL after deploying; never trust the status alone.**

A related failure mode: agents (including Codex itself) "fix" the 404 by
generating a Vinext wrapper whose root page is a full-screen iframe around
the original static file. That works visually but ships a nearly empty
document — indexing, social previews, anchor links, history, and
accessibility all break. Port the markup to real components instead; it is
mostly mechanical (markup → JSX, stylesheet → `app/globals.css`, small
scripts → state in a `"use client"` component).

## Required project shape

```
your-site/
├── .openai/hosting.json      # { "project_id": "appgprj_..." } — the site's identity
├── app/
│   ├── layout.tsx            # metadata, fonts, global CSS import
│   ├── page.tsx              # the page as React components
│   └── globals.css
├── worker/index.ts           # CF Worker entry from the starter — keep it
├── build/sites-vite-plugin.ts
├── vite.config.ts            # vinext() + sites() + cloudflare() plugins
└── package.json              # "build": "vinext build"
```

`npm run build` must emit `dist/server/index.js` (the Worker) and
`dist/.openai/hosting.json`. Get the starter from the bundled Sites
plugin: `~/.codex/plugins/cache/openai-bundled/sites/<version>/scripts/init-site.sh <target-dir>`.
The Sites skill docs live next to it under `skills/`.

Check `.openai/hosting.json` early: if Codex previously created multiple
Sites projects, the workspace may point at an abandoned `project_id` while
a different project serves the live URL. Confirm with `sites_get_site`
(compare `current_live_url`).

## The publish pipeline

The deploy tools are connector tools that only exist inside Codex's agent
environment, on the `codex_apps` MCP server (`sites_create_site`,
`sites_save_site_version`, `sites_deploy_site_version`, ...). The sequence:

1. `sites_create_source_repository_write_credential {project_id}` →
   returns `remote_url`, `branch`, and a short-lived bearer token
2. Push HEAD, keeping the credential out of git config:
   `git -c http.extraHeader="Authorization: Bearer <token>" push <remote_url> HEAD:<branch>`
   (use `--force` if the artifact repo's history has diverged from the
   workspace; record `git rev-parse HEAD`)
3. Build, then package:
   `~/.codex/plugins/cache/openai-bundled/sites/<version>/scripts/package-site.sh <project-dir> <archive>.tar.gz`
4. `sites_save_site_version {project_id, commit_sha, archive}`
5. `sites_deploy_site_version {project_id, version_id}` (public) or
   `sites_deploy_private_site_version` (private)
6. Poll `sites_get_deployment_status {project_id, version_id, deployment_id}`
   until `succeeded` or `failed`
7. Curl the live URL and confirm your actual content is in the HTML

## Driving it from outside the ChatGPT app

Other agents (Claude Code included) cannot call `sites_*` directly, but
can script Codex non-interactively as a deploy pipe:

```sh
codex exec --dangerously-bypass-approvals-and-sandbox \
  "<the numbered pipeline steps above, written as exact instructions>" < /dev/null
```

Two gotchas that present as silent hangs:

- `codex exec` waits on **stdin** when run non-interactively — always
  redirect `< /dev/null`.
- `-s danger-full-access` alone stalls on a confirmation that never
  comes in headless mode — use `--dangerously-bypass-approvals-and-sandbox`
  for scripted runs (the push needs network, so a sandbox that blocks
  network also fails).

Give Codex a fully scripted prompt (exact tool names, exact arguments,
"do not modify files, do not rebuild") so it executes rather than
improvises. In code mode the tools appear as
`tools.mcp__codex_apps__sites_*`; enumerate them with
`ALL_TOOLS.filter(x => /sites/.test(x.name))` if names have drifted.

## Verification checklist

- [ ] `dist/server/index.js` and `dist/.openai/hosting.json` exist after build
- [ ] `.openai/hosting.json` project_id matches the project serving the live URL
- [ ] Rendered-HTML test: import `dist/server/index.js`, call `worker.fetch()`
      with a stub `ASSETS` env, assert title and real content in the response
- [ ] Root page is real JSX — no iframe, no `/legacy.html`
- [ ] Live URL returns your content (curl it; "succeeded" is not proof)
