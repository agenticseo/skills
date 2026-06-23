# Agentic SEO Skills

A collection of [Claude Code](https://code.claude.com) skills for agentic SEO work: the full stack of getting a business found online and converting the people who find it. WordPress and site building, content, performance, local presence, tracking, and the SERP data behind it all.

This repo is a Claude Code plugin marketplace. Each plugin groups a set of related skills you can install and use from Claude Code.

## Install

```
/plugin marketplace add agenticseo/skills
/plugin install <plugin-name>@agenticseo
```

Browse what's available after adding the marketplace:

```
/plugin
```

## How this repo is organized

The marketplace manifest lives at [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json) and lists every plugin in this repo. Each plugin is a top-level folder:

```
skills/
├── .claude-plugin/
│   └── marketplace.json        # lists all plugins below
└── <plugin-name>/
    ├── .claude-plugin/
    │   └── plugin.json          # this plugin's manifest
    └── skills/
        └── <skill-name>/
            └── SKILL.md          # the skill itself
```

A skill is just a `SKILL.md` with YAML frontmatter (a `description` that tells Claude when to use it) and instructions in the body. Supporting files such as checklists or scripts live alongside it in the same folder.

## Adding a skill

1. Pick or create the plugin folder it belongs in (for example `wordpress/`).
2. Add `skills/<skill-name>/SKILL.md` inside that plugin.
3. If the plugin is new, give it a `.claude-plugin/plugin.json` and add an entry to the marketplace manifest.

That's it. Commit and push, and the skill is installable.
