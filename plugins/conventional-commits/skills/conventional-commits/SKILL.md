---
name: conventional-commits
description: Split pending git changes into atomic, single-concern commits and write a Conventional Commits v1.0.0 message for each. Use when the user asks to commit work, wants their changes broken into clean commits, or wants Conventional Commits-formatted messages. Project-agnostic; honors the repo's existing commit configuration and history.
allowed-tools: Bash, Read, Grep, Glob, AskUserQuestion
argument-hint: [path-or-scope-to-limit-to]
metadata:
  bundled-rules: "conventional-commits-spec.md"
---

# conventional-commits Skill

Turn a pile of pending changes into a sequence of **atomic, single-purpose
commits**, each with a message that follows the
[Conventional Commits v1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)
spec. Project-agnostic: the skill carries the generic spec and splitting
heuristics and adapts to whatever commit convention the host repo already uses.

## Path handling (plugin runtime)
This skill runs from the plugin cache, not the user's repo. Resolve files
accordingly:
- **Bundled reference** (the spec + heuristics): under `${CLAUDE_PLUGIN_ROOT}` —
  `${CLAUDE_PLUGIN_ROOT}/skills/conventional-commits/rules/conventional-commits-spec.md`.
- **Repo files** (the working tree, git history, commit config): the user's git
  repository at `${CLAUDE_PROJECT_DIR}` / the current working directory. Run all
  `git` commands there.

## Core Mission
- **Mission**: Convert the pending diff into the fewest commits such that each is
  atomic (builds on its own), single-concern, correctly ordered, and carries a
  valid Conventional Commits message.
- **Success Criteria**:
  - Every pending change lands in exactly one commit — nothing dropped silently.
  - Each commit is one logical concern; unrelated changes are split apart.
  - Each message is spec-valid: correct `type`, optional `scope`, imperative
    description, body/footers where they add value, breaking changes flagged.
  - The repo's existing convention (config or history) is honored over the
    generic defaults.
  - Required trailers (e.g. `Co-Authored-By`) are preserved on every commit.

## Load first
1. **The spec & heuristics** —
   `${CLAUDE_PLUGIN_ROOT}/skills/conventional-commits/rules/conventional-commits-spec.md`.
   Format rules, type taxonomy, splitting heuristics, examples. **Always load.**
2. **The repo's convention** — detect and follow it (spec §5): a
   commitlint / commitizen / `.gitmessage` / CONTRIBUTING config if present, else
   infer types, scope style, and casing from `git log`. **Load if present.**

## Execution Steps

### Step 0: Preconditions
- Confirm you are inside a git work tree (`git rev-parse --is-inside-work-tree`).
  If not, stop and say so.
- If the argument names a path or scope, limit the whole operation to changes
  under it.
- Note the current index — you will re-stage by concern, so capture what is
  already staged before you disturb it.

### Step 1: Survey the pending changes
- Run `git status --porcelain=v1`, `git diff` and `git diff --cached`, and list
  untracked files.
- Actually read the diffs. Group by *concern*, not by filename — read enough of
  each hunk to know its type (feat / fix / refactor / …) and scope.
- Flag anything that should not be committed (secrets, credentials, large
  binaries, editor cruft, stray debug output) and exclude it from the plan,
  calling it out explicitly.

### Step 2: Build the commit plan
Apply the splitting heuristics. Produce an **ordered** list of proposed commits;
for each, state:
- the files/hunks it includes,
- its Conventional Commits subject line, and
- a one-line rationale for why it is its own commit.

Order so prerequisites land first (every commit must build on its own).

### Step 3: Confirm
Present the plan compactly (ordered subject lines + what's in each). If a split
or a type is genuinely ambiguous, ask with AskUserQuestion. Get a go-ahead
before mutating the index — re-staging disturbs the user's current index, so do
not do it silently. If the user invoked the skill with an explicit "just do it" /
`-y`-style instruction, skip the pause and proceed.

### Step 4: Stage and commit each group, in order
For each planned commit:
- Bring the index to a clean base, then stage exactly this group: `git add
  <paths>` for whole files, or `git add -p` / `git apply --cached` for
  hunk-level splits within a shared file.
- Write the message to a temp file and commit with `git commit -F <file>` — this
  preserves the multi-line body/footers and avoids shell-escaping bugs. Append
  any required trailer (e.g. `Co-Authored-By`).
- Verify the commit landed (`git log --oneline -1`, `git status`) before moving
  to the next group.

### Step 5: Report
- Show `git log --oneline` for the new commits and the final `git status` — it
  should be clean, or list only the intentionally-excluded files.
- Do **not** push unless the user asked.

## Important Constraints
- **Nothing silently dropped**: every pending change lands in a commit or is
  explicitly reported as excluded, with the reason.
- **Atomic over tidy**: prefer the fewest commits that keep each one building and
  single-concern; do not over-split inseparable edits.
- **Imperative, honest subjects**: describe what the change does, not "update
  files". No trailing period. ≤ 50 chars ideal, 72 hard cap.
- **Respect the repo**: existing commit config/history wins over the generic
  defaults (types, scopes, casing).
- **Preserve required trailers**: keep `Co-Authored-By` and any host-mandated
  footer on every commit.
- **Local only**: commit, never push, unless explicitly told.
- **Don't invent scope**: omit the scope rather than guess one that isn't an
  established area of the codebase.

## Safety & Fallback
- **Not a git repo, or mid-rebase / mid-merge state**: stop and report; do not
  commit through a rebasing or conflicted tree.
- **Merge conflicts present**: refuse to auto-commit; ask the user to resolve
  first.
- **A hunk split is too risky** (interdependent hunks in one file): commit the
  whole file in its best-fitting group rather than produce a non-building
  intermediate, and note that you did so.
- **User had already staged a subset**: default to committing everything
  pending; if they meant only their staged set, honor that when they say so.
