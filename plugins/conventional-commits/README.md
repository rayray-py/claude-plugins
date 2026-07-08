# conventional-commits (Claude Code plugin)

Split a pile of pending changes into a sequence of **atomic, single-purpose
commits**, each with a message that follows the
[Conventional Commits v1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)
spec. Project-agnostic: the skill ships the generic spec and splitting
heuristics and adapts to whatever commit convention the host repo already uses.

## Install

```
/plugin marketplace add https://github.com/rayray-py/claude-plugins
/plugin install conventional-commits@ray-plugins
```

Invoke (plugin skills are namespaced):

```
/conventional-commits:conventional-commits [path-or-scope-to-limit-to]
```

You usually don't need to invoke it by name — the skill triggers whenever you
ask to commit your work or to break changes into clean commits.

## What it does

1. Surveys the pending diff (staged, unstaged, and untracked).
2. Groups changes **by concern, not by file**, so each commit is atomic — it
   builds on its own and expresses a single logical change.
3. Orders the commits so prerequisites land first.
4. Writes a spec-valid Conventional Commits message for each (`type`, optional
   `scope`, imperative description, body/footers, breaking-change flags).
5. Confirms the plan, then stages and commits each group in order. It commits
   locally and never pushes unless asked.

## Respects your repo

Before proposing messages it detects and follows what the repo already does —
`commitlint` / `commitizen` config, a `.gitmessage`, `CONTRIBUTING`/`CLAUDE`/
`AGENTS` commit rules, or, failing that, the conventions inferred from
`git log`. The repo's convention overrides the generic defaults on any conflict,
and required trailers (e.g. `Co-Authored-By`) are preserved on every commit.

## What it does NOT do
- It does not push, tag, or open PRs.
- It does not rewrite existing history — it only creates new commits from the
  current pending changes.

## Layout

```
conventional-commits/
├── .claude-plugin/plugin.json
├── skills/conventional-commits/
│   ├── SKILL.md                                   # the commit protocol
│   └── rules/conventional-commits-spec.md         # format spec + type taxonomy + splitting heuristics
└── README.md
```
