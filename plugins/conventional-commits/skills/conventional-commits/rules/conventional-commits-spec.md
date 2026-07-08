# Conventional Commits — format spec, type taxonomy, and splitting heuristics

Reference for the `conventional-commits` skill. Source of truth for the format:
<https://www.conventionalcommits.org/en/v1.0.0/>.

## 1. Message format (Conventional Commits v1.0.0)

```
<type>[optional scope][optional !]: <description>

[optional body]

[optional footer(s)]
```

- **type** — REQUIRED. A lowercase noun from the taxonomy in §2. Immediately
  followed by an optional scope, an optional `!`, then a REQUIRED `: `
  (colon + space).
- **scope** — OPTIONAL. A noun in parentheses naming the affected section of the
  codebase, e.g. `fix(parser):`. Keep it short and consistent with scopes
  already used in the repo. Omit it rather than invent one.
- **description** — REQUIRED. A short summary in the **imperative mood** ("add",
  not "added" / "adds"). No trailing period. Aim ≤ 50 chars; hard cap 72.
- **body** — OPTIONAL. Begins one blank line after the description. Free-form
  paragraphs explaining *what* changed and *why* (not *how*). Wrap ~72 cols. Add
  a body only when the change isn't self-explanatory from the subject.
- **footer(s)** — OPTIONAL. One blank line after the body. Each footer is
  `Token: value` or `Token #value` (git-trailer style). The token uses `-` for
  spaces (e.g. `Reviewed-by`, `Refs`), EXCEPT the literal `BREAKING CHANGE`.

**Breaking changes** MUST be signalled in at least one of two ways:
- a `!` immediately before the `:` in the prefix, e.g. `feat(api)!: …`, and/or
- a footer `BREAKING CHANGE: <description>` (uppercase; `BREAKING-CHANGE` is an
  accepted synonym as a footer token).

SemVer mapping: `fix:` → **PATCH**, `feat:` → **MINOR**, any breaking change →
**MAJOR**.

## 2. Type taxonomy

| type | use for |
|------|---------|
| `feat` | a new user-facing feature (→ MINOR) |
| `fix` | a bug fix (→ PATCH) |
| `docs` | documentation only |
| `style` | formatting / whitespace; no change in code behavior |
| `refactor` | code change that neither fixes a bug nor adds a feature |
| `perf` | a performance improvement |
| `test` | adding or correcting tests |
| `build` | build system or external dependencies (npm, cargo, gradle, …) |
| `ci` | CI configuration and scripts |
| `chore` | maintenance that touches neither src nor tests (tooling config) |
| `revert` | reverts a prior commit (body references it: `Refs: <sha>`) |

If the repo already uses a narrower or different set (see §5), follow the repo.

## 3. Splitting heuristics — one concern per commit

Goal: each commit is **atomic** — it builds/passes on its own and expresses a
single logical change. Split the pending diff by *concern*, not by file.

**Group** changes together when they:
- serve the same logical change (a feature plus the code it directly needs), or
- must land together to keep the tree building/passing.

**Split** changes apart when they differ in:
- **type** — a `fix` bundled with a `feat`; a `refactor` bundled with the `feat`
  that uses it → separate commits.
- **scope** — unrelated modules/areas edited in the same session.
- **intent** — incidental cleanup (formatting, a rename, a typo fix) riding
  along with feature work → its own `style` / `refactor` / `docs` commit.

**Order** so prerequisites land first: a `refactor` or `build` change that a
later `feat` depends on comes earlier, so every commit builds.

Guidance:
- A single file may be split across commits (stage specific hunks) when it holds
  two concerns.
- Don't over-split: trivial, inseparable edits belong together. Aim for the
  fewest commits that keep each one atomic and single-purpose.
- Never bundle a mechanical wide change (mass rename, format-all, generated
  output) with substantive logic — give the mechanical change its own commit so
  review stays legible.

## 4. Examples

```
feat(auth): add passwordless email login
```

```
fix(api): reject negative page sizes

Requests with pageSize < 0 returned the whole table. Clamp to [1, 100]
and return 400 on invalid input.

Refs: #482
```

```
refactor(billing)!: replace cents integers with a Money type

BREAKING CHANGE: Invoice.total is now a Money value object, not a number.
```

## 5. Respect the host repo's existing convention

Before proposing messages, detect and follow what the repo already does — the
repo's convention overrides the generic defaults above on any conflict:

- **Config files** — `commitlint.config.*`, `.commitlintrc*`, `.czrc`,
  `cz.json`, `.cz.toml`, `.gitmessage`, a `commitlint` / `config.commitizen` key
  in `package.json`, or commit rules in a `CONTRIBUTING` / `CLAUDE` / `AGENTS`
  doc.
- **No config** — infer the allowed types, scope style, and casing from
  `git log`.
- **Required trailers** — preserve any trailer the environment or repo mandates
  (e.g. a `Co-Authored-By:` line). Append it to each commit's footer.
