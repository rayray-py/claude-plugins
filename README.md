# catnap-plugins

Catnap's internal Claude Code plugin marketplace — reusable, project-agnostic
skills that can be installed into any repo (nami, hq, future projects) instead
of being copied per project.

## Plugins

- **ux-spec-review** — evidence-based UX review of a feature/product spec's
  flows, screens, and states before implementation. See
  [plugins/ux-spec-review/README.md](plugins/ux-spec-review/README.md).

## Use it

```
# add this marketplace (local path works; a git URL works once pushed)
/plugin marketplace add /Users/ray/projects/catnap/claude-plugins

# install a plugin from it
/plugin install ux-spec-review@catnap-plugins

# update later
/plugin marketplace update catnap-plugins
/plugin update ux-spec-review@catnap-plugins
```

## Layout

```
claude-plugins/
├── .claude-plugin/
│   └── marketplace.json          # catalog: name, owner, plugins[]
├── plugins/
│   └── ux-spec-review/
│       ├── .claude-plugin/plugin.json
│       ├── skills/ux-spec-review/{SKILL.md, rules/…}
│       └── README.md
└── README.md
```

## Adding a plugin
1. Create `plugins/<name>/.claude-plugin/plugin.json` (only `name` is required).
2. Put skills under `plugins/<name>/skills/<skill>/SKILL.md`.
3. Add an entry to `.claude-plugin/marketplace.json` `plugins[]` with `name` +
   `source: "./plugins/<name>"`.
4. Bump the plugin's `version` when you want installed copies to update.

## Sharing beyond this machine
This directory is a standalone marketplace. `git init` here and push to a repo,
then teammates add it with `/plugin marketplace add <git-url>` — no dependency on
the nami or hq repos.
