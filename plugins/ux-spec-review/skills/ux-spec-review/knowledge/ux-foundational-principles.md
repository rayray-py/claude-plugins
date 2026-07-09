# UX Knowledge Base: Foundational Principles

Foundational usability principles restated as spec-review checks. Part of the
`ux-spec-review` knowledge base — the deep, citable evidence behind the review
checklist; load selectively by the issue under review. Claims in the
**Verified** section survived adversarial source verification (deep-research
passes). The **Standard reference** section lists widely used principles whose
primary sources were *not* re-verified in these passes — treat them as
conventional wisdom with the caveats given, not as evidence-backed mandates.

---

## Verified

### Nielsen's 10 usability heuristics — how to apply them

The heuristics (Nielsen & Molich 1990, refined 1994 via factor analysis of
249 usability problems) have been unchanged since 1994 and remain NN/g's
live guidance (explanations last updated Jan 2024). NN/g explicitly frames
them as "broad rules of thumb and not specific usability guidelines" —
**evaluation lenses, not checklist rules**. A spec review should use them to
ask questions of a design, and cite them as recommendations ("H1 calls
for…"), not laws.
Source: nngroup.com/articles/ten-usability-heuristics/

The full list for reference: (1) visibility of system status, (2) match
between system and real world, (3) user control and freedom, (4) consistency
and standards, (5) error prevention, (6) recognition rather than recall,
(7) flexibility and efficiency of use, (8) aesthetic and minimalist design,
(9) help users recognize/diagnose/recover from errors, (10) help and
documentation.

### H1 and H3 applied to a long-running autonomous action

Two heuristics translate directly into checkable requirements for any
long-running autonomous action (a task the system performs on the user's
behalf while they wait):

- **H1 Visibility of system status** — "The design should always keep users
  informed about what is going on, through appropriate feedback within a
  reasonable amount of time… Build trust through open and continuous
  communication." Feedback should come "as quickly as possible (ideally,
  immediately)". → The in-progress screen must show live status stages
  continuously; a silent screen during a long autonomous action is a critical
  spec finding.
- **H3 User control and freedom** — users "need a clearly marked emergency
  exit to leave the unwanted action without having to go through an extended
  process… Show a clear way to exit the current interaction, like a Cancel
  button." → One-tap, clearly visible cancel for any in-flight agent action
  (with its consequences stated — see ux-ai-native-patterns.md §5, §8).

Wording caveat: "immediately"/"continuous" come from NN/g's tips section;
these are recommendations, so specs should say "calls for", not "requires".
Source: nngroup.com/articles/ten-usability-heuristics/

---

## Standard reference (not source-verified in these passes)

Commonly cited principles these research passes did not (yet) verify against
primary sources. Useful as review lenses; do not cite specific numbers or
strong causal claims from them without checking the primary source first.

- **Hick's Law** — decision time grows with the number and complexity of
  choices. Review lens: any decision point with many simultaneous options
  wants grouping, defaults, or progressive disclosure. Caution: the
  underlying experiments used simple stimulus-response tasks; treat as
  directional for UI, not a formula.
- **Fitts's Law** — pointing time depends on target distance and size.
  Review lens: important/frequent targets should be large and near the
  thumb; tiny distant targets are slow and error-prone. (The verified
  touch-target minimums in ux-mobile-patterns.md are the operational form.)
- **Miller's "7±2" / chunking** — working memory is limited; group
  information into meaningful chunks. Caution: "7±2" as a UI item-count rule
  is a documented over-reading of Miller (1956); the defensible form is
  "chunk information, keep simultaneous holdings small", not "max 7 menu
  items".
- **Jakob's Law** — users spend most of their time in other products, so
  they expect yours to work the same way. Review lens: match established
  patterns (e.g. a conversational intake should feel like a messaging app)
  unless deviation buys something the user values.
- **Tesler's Law (conservation of complexity)** — irreducible task
  complexity must live somewhere; good design moves it into the system, not
  the user. Review lens: every field the user must fill is complexity the
  system failed to absorb — justify it. (A chat-first intake with AI
  slot-filling is this principle applied.)
- **Peak-end rule** — experiences are judged by their peak moment and their
  end. Review lens: the outcome-report moment is a flow's "end" — design it as
  the emotional high point of the loop; a flat toast wastes it.
- **Doherty threshold (~400ms)** — widely cited target for system response
  keeping users in flow. Caution: originates in 1982 mainframe research and
  is frequently overstated; the verified, citable wait-time rules are in
  ux-mobile-patterns.md §3.
- **Progressive disclosure** (NN/g concept) — show only what the current
  step needs; reveal advanced options on demand.
- **Recognition over recall** (= H6) — show options and remembered context
  instead of asking users to reproduce information. Review lens: anything
  the app already knows (past choices, saved details) must be offered, not
  re-asked.
- **NN/g's cognitive-load reduction principles** — avoid visual clutter,
  build on existing mental models, offload tasks (calculations, memory,
  reading) from user to system, and avoid unnecessary decision points.

---

## Spec-review usage

For each screen/flow ask, in order: (1) Does the user always know what the
system is doing? (H1) (2) Can they always get out? (H3) (3) Is anything asked
of them that the system could know or absorb? (Tesler, recognition-over-
recall) (4) Is any choice point overloaded? (Hick's) (5) Does the flow end on
its best moment? (peak-end). Cite the principle by name in findings.
