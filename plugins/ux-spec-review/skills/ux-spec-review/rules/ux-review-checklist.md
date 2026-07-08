# UX Spec Review Checklist

Review protocol for `ux-spec-review`. Apply each dimension to every screen or
flow in scope; record ✓ / ✗ / N/A. This checklist is the project-agnostic
operational core — the condensed, spec-checkable form of established UX
evidence (Google PAIR, Microsoft HAX, NN/g, Nielsen's heuristics, the Laws of
UX, Apple HIG / Material). When a check overlaps a project's own decision rule
(supplied via the adapter's `domainRules`), **the project rule wins** — cite it.

Checks marked **[flow]** apply at requirements-level review; **[screen]** checks
need a design-level doc. Unmarked checks apply at both depths.

---

## 1. Task Efficiency
- **Operation count** — count taps/inputs from intent to done on the happy path.
  Is every step load-bearing? Could a default, a remembered prior answer, or
  reordering remove one? [flow]
- **Time to outcome** — is the user's primary job reachable from app/screen open
  in as few navigational steps as the task allows? (Jakob's Law: match habits
  from products users already know.)
- **No dead ends** — every screen defines at least one forward action and a way
  back. [flow]
- **Reuse what's known** — does the spec use what the product already knows
  (past actions, saved details) instead of re-asking? (Recognition over recall.)

## 2. Cognitive Load
- **Choice count** — any decision point offering more than a handful of
  simultaneous options needs grouping, a default, or progressive disclosure
  (Hick's Law).
- **Chunking** — information presented in groups a user can hold at once; long
  content summarized before detail (working-memory limits).
- **Progressive disclosure** — advanced/rare options are behind an explicit
  affordance, not mixed with primary ones.
- **One job per screen** — each screen has a single primary action; the spec
  names it. Two competing primary actions is a finding.
- **Plain language** — labels use the user's words, not domain or internal
  jargon.

## 3. State Completeness
Every screen must define all applicable states — an undefined state is a
critical finding, not a nitpick:
- **Empty** — first-run and cleared-out variants; empty states teach or offer
  the next action, never just "No data".
- **Loading** — what the user sees, whether it blocks input, skeleton vs
  spinner vs staged progress; anything over ~1s shows activity.
- **Error** — per failure class: what the user is told (plain language, no
  codes), what they can do next, what is preserved.
- **Offline / poor connectivity** — network loss mid-flow: what is queued, what
  is blocked, how the user is told. (A primary state for mobile, not an edge.)
- **Partial / in-progress** — long-running work survives backgrounding, app
  kill, and re-entry; the spec says how state is restored.
- **Success** — the outcome moment is explicit and answers "what happened and
  what next", not just a toast. (Peak-end rule: the end is disproportionately
  remembered — design it.)

## 4. Mobile Ergonomics [screen]
- **Thumb zone** — primary actions in the comfortable bottom reach zone;
  destructive actions out of it.
- **Touch targets** — interactive elements meet platform minimums (iOS 44pt /
  Android 48dp; ~1cm physical is the research optimum); spacing prevents
  mis-taps on adjacent actions. Size before spacing.
- **Safe areas** — content and controls respect notch / home indicator / gesture
  bars; nothing critical under the keyboard.
- **Keyboard** — the spec says what happens when the keyboard opens: what
  scrolls, what stays visible (submit, validation), how it dismisses.
- **One-handed** — the core loop is completable one-handed.

## 5. Forms & Input
- **Ask minimum** — every requested field is justified by the immediate task;
  anything deferrable is deferred. (Tesler's Law: absorb complexity into the
  system, not the user.)
- **Smart defaults** — locale, language, prior answers prefilled; the most
  common choice is the default.
- **Right keyboard & autofill** — input types specified (phone, email, date);
  OS autofill/suggestions enabled where applicable. [screen]
- **Inline validation** — validate on field exit, not while typing and not
  before; once an error shows, clear it on keystroke the moment input is valid
  ("punish late, reward early"). Errors appear next to the field and say how to
  fix.
- **Error prevention over messages** — constrain input (pickers, chips,
  suggestions) rather than validating free text where possible.
- **Nothing lost** — user input survives errors, navigation, and backgrounding.

## 6. Autonomous / AI Agent Behavior
For any product that acts in the real world on the user's behalf (sends, books,
pays, calls, posts, changes external state). These outrank visual polish:
- **Proposal before commit** — before any irreversible or costly real-world
  action, the user sees exactly what the system understood and will do, and
  explicitly confirms. The system never silently finalizes. (HAX G8/G10; PAIR
  user control.) [flow]
- **Editable understanding** — the structured request the system derived is
  correctable before execution, without retyping everything. (HAX G9.)
- **Status visibility** — while the system works autonomously, the user can
  always see that it is working, what stage it is in, and roughly how long is
  left. Silence reads as failure. (Nielsen H1.) [flow]
- **Interruptibility** — the spec defines whether/how the user can cancel
  mid-execution and what a cancel costs. If cancel is impossible mid-action, the
  spec says so *before* commit. (Nielsen H3; HAX G8.) [flow]
- **Honest uncertainty** — outputs distinguish confirmed facts from the system's
  interpretation; no promised certainty the system can't guarantee. Show
  uncertainty categorically or as alternatives, never as raw percentages.
  (PAIR confidence guidance.)
- **Failure is a first-class outcome** — each failure mode has a designed
  experience (explanation + alternatives + what it cost), not error styling; a
  failure is a context-rich handoff to the user, never a dead end. (PAIR errors;
  HAX G11.) [flow]
- **Post-hoc review** — the user can revisit what the system did at any later
  time. (HAX G11.) [flow]
- **Scope control** — the system asks when a request is ambiguous about
  something consequential instead of guessing. (HAX G10.)

## 7. Error Prevention & Recovery
- **Undo over confirm** — for reversible in-app actions, prefer undo to "Are you
  sure?" dialogs; reserve confirmation for irreversible or costly actions
  (see 6).
- **Destructive distance** — destructive actions are visually and spatially
  separated from primary ones, and named by consequence ("Delete X", not
  "Remove").
- **Recovery path** — every error state names the next best action; the user is
  never told only what went wrong.
- **Cost transparency** — anything that consumes a limited resource (money,
  credits, quota) says so before the action, in the same view as the trigger.

## 8. Onboarding & Activation
- **Time to first value** — the spec minimizes everything between entry and the
  first successful outcome (the aha moment). Count the steps; challenge each.
  [flow]
- **Show, don't tour** — no upfront tutorial carousels; teach in context at the
  moment a feature is first relevant. (NN/g: upfront tutorials don't improve
  task success and raise perceived difficulty.)
- **Empty state as onboarding** — first-run empty states demonstrate the product
  (examples, sample output) rather than describing it.
- **Permission timing** — OS permission prompts (notifications, contacts, mic)
  are requested in context at the first value moment, with a preceding in-app
  explanation of the benefit, never batched at launch. [flow]
- **Paywall / upgrade moments** — purchase/upgrade prompts appear at moments of
  demonstrated value, state price and what it buys plainly, and never interrupt
  an in-flight task. [flow]

## 9. Platform Fidelity [screen]
- **Navigation idiom** — back behavior, gestures, and navigation structure match
  each platform (iOS swipe-back; Android system/predictive back); the spec
  doesn't invent navigation.
- **Native components where expected** — pickers, share sheets, purchase flows
  use platform-native surfaces; custom chrome is justified per case.
- **Platform text conventions** — alerts, buttons, and capitalization follow
  each platform's writing conventions.
- **Respect user settings** — dark mode, dynamic type / font scale, reduced
  motion are honored or the spec states the exception.

## 10. Accessibility & Localization
- **Contrast & size** — text meets WCAG AA contrast; body text scales with system
  settings. [screen]
- **Screen readers** — interactive elements have labels; dynamic status is
  announced, not only animated. [screen]
- **Not color-alone** — success/failure/status distinguishable without color.
- **Localization-ready** — copy is written for translation (no
  concatenation-dependent sentences); layouts tolerate ~2× string length.
- **Motor & situational** — usable in real context (bright light, walking, one
  hand, shaky connectivity).

---

## Severity Guide
- **Critical (blocks GO)**: violates dimension 6 (acts without consent, no
  status during a long action, dishonest output), an undefined state the user
  will inevitably hit, resource/money spend without prior transparency, or a
  conflict with a project-decided constraint (from the adapter's `domainRules`).
- **Major**: measurable friction on the core loop (extra steps, recall where
  recognition was possible, missing recovery path).
- **Minor**: polish and convention deviations with a workaround.

Report at most 5 critical issues; fold the rest into Improvements.
