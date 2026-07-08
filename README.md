# ray-plugins

A Claude Code plugin marketplace of reusable, project-agnostic skills — install
them into any repo instead of copying a skill per project. Nothing here is tied
to a particular app, company, or framework; each plugin binds to a project
through an optional adapter config (or runs generically without one).

## Plugins

- **ux-spec-review** — evidence-based UX review of a feature/product spec's
  flows, screens, and states before implementation. See
  [plugins/ux-spec-review/README.md](plugins/ux-spec-review/README.md).
- **conventional-commits** — split pending changes into atomic, single-concern
  commits and write a Conventional Commits v1.0.0 message for each. See
  [plugins/conventional-commits/README.md](plugins/conventional-commits/README.md).

## Use it

```
# add this marketplace (git URL, or a local path to a clone)
/plugin marketplace add https://github.com/rayray-py/claude-plugins

# install a plugin from it
/plugin install ux-spec-review@ray-plugins

# update later
/plugin marketplace update ray-plugins
/plugin update ux-spec-review@ray-plugins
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

## Sharing
This directory is a standalone marketplace repo, published at
https://github.com/rayray-py/claude-plugins. Anyone can add it with
`/plugin marketplace add https://github.com/rayray-py/claude-plugins` — it has no
dependency on any other repo.
