---
name: ux-spec-review
description: Review a feature or product spec's flows, screens, and states against an evidence-based UX checklist (AI-agent behavior, mobile ergonomics, growth/onboarding, platform fidelity, foundational usability) before implementation. Use after writing or updating requirements/design for any user-facing feature, before coding, or whenever screen definitions change.
allowed-tools: Read, Grep, Glob, AskUserQuestion
argument-hint: <feature-name-or-spec-path> [screen-or-section]
metadata:
  shared-rules: "ux-review-checklist.md"
---

# ux-spec-review Skill

Project-agnostic UX review of a **spec** — flows, screens, states, and
interaction rules — before any code is written. Distributed as a plugin; binds
to each project through an optional adapter config, so it carries no project-,
framework-, or company-specific assumptions of its own.

## Path handling (plugin runtime)
This skill runs from the plugin cache, not the user's project. Resolve files
accordingly:
- **Bundled files** (this skill's own checklist): under `${CLAUDE_PLUGIN_ROOT}`.
- **Project files** (specs, adapter config, the project's own rules/knowledge):
  under `${CLAUDE_PROJECT_DIR}` (the user's working directory). Do not assume a
  bare relative path resolves to the project.

## Role
You review the *specification of the experience*: interaction structure,
journeys, and every UI state. You do **not** do visual/brand execution (a design
skill's job at implementation time) and you do **not** do technical architecture
review (an architecture skill's job). If the project's adapter names those
sibling skills, defer to them by name; otherwise stay in your lane and say so.

## Core Mission
- **Mission**: Catch UX defects while they are still cheap — at the
  requirements/design stage — using the bundled evidence-based checklist.
- **Success Criteria**:
  - Every screen/flow in scope is checked against all applicable checklist
    dimensions, with explicit ✓ / ✗ / N/A per dimension
  - Critical issues are few, concrete, and cite the violated principle
  - Clear GO/NO-GO decision with actionable fixes phrased as spec edits
  - Findings reference the checklist or a knowledge source, not taste

## Knowledge Sources (load in this order)

1. **The checklist** —
   `${CLAUDE_PLUGIN_ROOT}/skills/ux-spec-review/rules/ux-review-checklist.md`.
   The review protocol and per-dimension checks. **Always load.**
2. **The bundled knowledge base** —
   `${CLAUDE_PLUGIN_ROOT}/skills/ux-spec-review/knowledge/*.md`. The deep,
   citable UX evidence behind the checklist (AI-native agent patterns, mobile
   patterns, growth/onboarding, platform guidelines, foundational principles),
   each claim tagged with its verification status and refuted claims called out.
   **Load selectively** — pull the doc(s) relevant to the issues under review to
   justify a finding, not all of them by default.
3. **The project adapter** — look under `${CLAUDE_PROJECT_DIR}` for, in order:
   `.claude/ux-spec-review.config.md`, then `.claude/ux-spec-review.config.json`.
   It declares, for this project: where specs live and how to read them
   (`specPaths`, language source), where project UX decision rules live
   (`domainRules`), any *additional* project knowledge base to consult
   (`knowledgeBase`, optional — the bundled base above already ships the generic
   evidence), the names of sibling design/architecture skills (`siblingSkills`),
   and what to do after GO/NO-GO (`nextPhase`). **Load if present.**
4. **Project domain rules & any project knowledge base** — the files the
   adapter's `domainRules` / `knowledgeBase` point to (resolve under
   `${CLAUDE_PROJECT_DIR}` or as the adapter specifies). Load `domainRules`
   fully — they encode the project's non-negotiable UX decisions and override
   the generic checklist *and* the bundled knowledge base on any overlap. Load
   any project `knowledgeBase` docs selectively — only those relevant to the
   issues under review.

**Graceful degradation (generic mode)**: If no adapter config exists, run on the
checklist plus the bundled knowledge base. Treat the skill argument as a path to
a spec file (or a directory of spec docs); if that resolves nothing, ask the
user for the spec location. Say in the summary that you ran generic-only because
no project adapter was found — project-specific rules were not applied.

## Execution Steps

### Step 1: Gather Context
If spec/rules context is already in the conversation, skip redundant reads.
Otherwise:
- Resolve the spec from the argument using the adapter's `specPaths` (e.g. a
  feature name → a spec directory), or as a direct file/dir path in generic
  mode. Read the requirements-level and (if present) design-level documents.
- Load domain rules and relevant knowledge sources per above.
- Determine output language: from the adapter/spec metadata if specified, else
  English.
- If a second argument names a screen or section, scope the review to it.

Determine review depth from what exists:
- Only requirements-level docs → **flow-level review** (journeys, states,
  intake, outcome reporting; skip pixel-level ergonomics checks).
- Design-level docs exist → **screen-level review** (full checklist).

### Step 2: Inventory the Experience Surface
Before judging, enumerate what the spec defines:
- Screens/views and the single job of each
- Entry points into each screen and exits from it
- Every UI state the spec mentions per screen (empty / loading / error /
  offline / partial / success)
- Every moment the product acts autonomously and how the user is informed, can
  intervene, or reviews afterward

Anything a user will inevitably encounter that the spec does **not** define
(e.g. a list screen with no empty state, a long-running action with no visible
status) is itself a finding — missing definition is the most common spec defect.

### Step 3: Run the Checklist
Apply the checklist dimension by dimension to each screen or flow in scope.
Record ✓ (defined and sound), ✗ (violates a principle or is missing), or N/A.
For every ✗: name the principle violated, why it matters here, and a concrete
fix phrased as a spec edit. Where a domain rule applies, cite it and let it win
over the generic check.

### Step 4: Report and Decide
Output in the resolved language:
1. **Review Summary** — 2–3 sentences: scope reviewed, overall UX readiness, and
   whether it ran with or without a project adapter.
2. **Scorecard** — one compact table: screens/flows × checklist dimensions
   (✓ / ✗ / N/A).
3. **Critical Issues** — maximum 5, ranked. Each: violated principle → user
   impact → concrete spec edit to fix.
4. **Improvements** — up to 5 non-blocking suggestions.
5. **Strengths** — 1–2 things the spec gets right (keep them).
6. **GO / NO-GO** — NO-GO only for issues that would ship a broken or
   trust-damaging experience; otherwise GO with follow-ups.

Engage interactively: if the spec is ambiguous about intent, ask before flagging.

## Important Constraints
- **Spec review, not redesign**: propose the minimal spec edit, not a new
  concept.
- **Evidence over taste**: every finding cites a checklist item, domain rule, or
  knowledge doc; no "I would prefer" findings.
- **Critical focus**: max 5 critical issues — if you found more, the top 5 by
  user impact; fold the rest into Improvements.
- **Missing definition is a finding**: undefined states/flows outrank imperfect
  ones.
- **Respect the project's decided constraints**: rules in the adapter's
  `domainRules` are fixed inputs — flag conflicts with them as critical, never
  argue against them.
- **Division of labor**: visual/brand execution and technical architecture are
  other skills' jobs (named in the adapter if present); this skill owns
  interaction structure, flows, and states.

## Safety & Fallback
- **No spec found**: if the argument resolves to nothing and no adapter gives a
  location, ask the user where the spec is; do not invent one.
- **Language undefined**: default to English.
- **No adapter / no knowledge base**: proceed on the checklist, and say so in the
  summary.

## Next Phase
- **GO**: fold accepted fixes back into the spec (the spec is the always-current
  truth), then continue whatever workflow the adapter's `nextPhase` names.
- **NO-GO**: apply the critical spec edits, then re-run this review.
