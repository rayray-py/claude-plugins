# ux-spec-review (Claude Code plugin)

Evidence-based UX review of a feature/product **spec** — flows, screens, and
states — before any code is written. Project-agnostic: the skill ships a generic
review engine + checklist and binds to each project through an optional adapter
config, so nothing about a specific app, framework, or company is baked in.

The checklist condenses established UX evidence into spec-checkable rules:
Google PAIR, Microsoft HAX, NN/g research, Nielsen's 10 heuristics, the Laws of
UX, and current Apple HIG / Material guidance. The plugin also ships a **bundled
knowledge base** (`skills/ux-spec-review/knowledge/`) holding the deep, citable
evidence behind those rules — AI-native agent patterns, mobile patterns,
growth/onboarding, platform guidelines (iOS 26 / Android 16 / Expo), and
foundational principles — loaded selectively to justify a finding.

## Install

```
/plugin marketplace add https://github.com/rayray-py/claude-plugins
/plugin install ux-spec-review@ray-plugins
```

Invoke (plugin skills are namespaced):

```
/ux-spec-review:ux-spec-review <feature-name-or-spec-path> [screen-or-section]
```

## Using it in a project

Works with **zero config** in "generic mode": pass a path to a spec file/dir and
it reviews against the checklist alone.

To make it project-aware, add an adapter at
`.claude/ux-spec-review.config.md` in your project root. The skill reads it to
learn where your specs and UX decision rules live. Example:

```markdown
# ux-spec-review adapter

- specPaths: docs/specs/{feature}/ (read requirements.md, then design.md;
  language from spec.json `language`, default en)
- domainRules: docs/steering/ux-patterns.md   # project's non-negotiable UX rules
- knowledgeBase: ../shared/ux-*.md            # optional: extra project-specific
                                              # evidence beyond the bundled base
- siblingSkills: visual → frontend-design; architecture → your-arch-review-skill
- nextPhase: on GO continue your spec workflow; on NO-GO fix and re-run
```

`domainRules` override the generic checklist on any overlap. Anything the
adapter omits falls back to generic behavior.

## What it does NOT do
- Visual/brand execution — that's a design skill's job at implementation time.
- Technical architecture review — that's an architecture skill's job.

This skill owns **interaction structure, flows, and states** only.

## Layers
This skill is the portable engine and ships its own deep evidence (the bundled
knowledge base). A project supplies two thin layers: its **adapter config**
(where things live) and its **domain rules** (what its non-negotiable UX
decisions are). A project may optionally point the adapter at an *additional*
knowledge base for evidence specific to it, but that is no longer required —
the generic evidence travels with the plugin.
