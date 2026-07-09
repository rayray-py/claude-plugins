# UX Knowledge Base: AI-Native Agent Patterns

Evidence-verified patterns for products where an AI acts in the real world on
the user's behalf (sends, books, pays, calls, posts, changes external state).
Part of the `ux-spec-review` knowledge base — the deep, citable evidence behind
the review checklist; load selectively by the issue under review. Every claim
below survived adversarial source verification (3-0 votes against refutation,
deep-research pass); caveats are noted inline.

**Primary sources**: Google PAIR People + AI Guidebook, Microsoft HAX Toolkit
(Amershi et al., CHI 2019), Google Duplex (research blog + reporting),
OpenAI ChatGPT agent (help center + launch announcement).

**Normative force**: PAIR and HAX are evidence-based *recommendations*, not
mandates — specs should say "calls for", not "requires". HAX predates the
agentic-LLM era, so its coverage of long-running autonomous tasks is thinner
than newer product guidance; PAIR core chapters date to ~2019 but remain
Google's live guidance.

---

## 1. Calibrated trust, not maximal trust

**Pattern**: Design so users trust the AI the *right amount*, not as much as
possible. State plainly what the agent can and cannot reliably do — up front,
during onboarding, and continuously as outcomes accumulate.

**Evidence**: PAIR: users "shouldn't implicitly trust your AI system in all
circumstances, but rather calibrate their trust correctly"; explanations
should teach users when to rely on the system and when to apply their own
judgement. Calibration is a whole-lifecycle activity, not a first-run
disclosure. HAX G2: "Make clear how well the system can do what it can do" —
grounded in research on automation bias (over-trust) and algorithm aversion
(under-trust).
Sources: pair.withgoogle.com/chapter/explainability-trust/ (v1 & v2),
microsoft.com/en-us/haxtoolkit/ai-guidelines/

**Spec check**: Does any copy overpromise reliability? Is capability/limit
communication present at first use *and* reinforced by ongoing outcome
reporting rather than a one-time disclosure?

## 2. Confidence display is conditional — and never raw percentages

**Pattern**: Show confidence only when it changes what the user would decide.
When shown, use categorical labels (High/Medium/Low) or N-best alternatives
("This might be A, B, or C"), not numeric probabilities.

**Evidence**: PAIR: "If it doesn't make an impact on user decision making,
consider not showing it"; misleadingly high confidence causes blind
acceptance; percentages "presume your users have a good baseline
understanding of probability". PAIR explicitly says to user-test any
confidence display before shipping.
Source: pair.withgoogle.com/chapter/explainability-trust/

**Spec check**: Any numeric confidence in a spec is a finding. Any uncertain
outcome must specify its categorical or alternative framing (e.g. "the answer
was unclear — likely confirmed, please double-check"), never a percentage.

## 3. Partial explanations + on-demand "why"

**Pattern**: Explain what is useful, omit what is unknown/complex/useless,
and let users pull deeper explanation on demand rather than pushing full
transparency.

**Evidence**: PAIR: partial explanations "intentionally leave out parts of
the system's function that are unknown, highly complex, or simply not
useful"; enumerated forms include system-level explanations, specific-output
explanations, data sources, examples, explanation-via-interaction, and
confidence displays. HAX G11: users can "access an explanation of why the AI
system behaved as it did". Caveat from HAX itself: explanations can *increase*
over-reliance — apply judiciously.
Sources: pair.withgoogle.com/chapter/explainability-trust/,
microsoft.com/en-us/haxtoolkit/guideline/make-clear-why-the-system-did-what-it-did/

**Spec check**: Every autonomous action has a one-level-deeper "why / what
happened" view. The default view is a curated summary, not raw output; full
detail sits one tap deeper, on demand.

## 4. Failure is a context-rich handoff, never a dead end

**Pattern**: When the AI fails, hand the task to the user *with full
situational context*: what happened, why the result couldn't be delivered,
concrete alternative paths forward, and a feedback channel.

**Evidence**: PAIR (Errors + Graceful Failure): "When an AI system fails,
often the easiest path forward is to let the user take over" — valid only
with awareness of what happened and what to do next; the UI must "explain why
a certain result couldn't be given and provide alternative paths forward" and
"allow the user to provide feedback".
Source: pair.withgoogle.com/chapter/errors-failing/

**Spec check**: Enumerate failure classes per flow; each defines (a) what
happened, (b) concrete next actions (retry, edit request, alternative, or take
over manually), and (c) a feedback affordance. A failure state that only
reports failure is a critical finding — failure modes are designed outcomes,
not error styling.

## 5. The user-control triplet: dismiss, correct, disambiguate (HAX G8/G9/G10)

**Pattern**: (G8) undesired AI actions are efficiently dismissible; (G9) AI
output is efficiently correctable — published sub-patterns include "Undo
automated actions" and "Rich and detailed edits"; (G10) when the agent is
unsure of intent, it disambiguates or gracefully degrades instead of
guessing. HAX's own canonical G10 example is a voice assistant asking "Do you
mean Bill G. or Bill C.?" *before* placing a call — clarifying is cheaper than
calling the wrong person.

**Evidence**: All three guideline texts verified on HAX Toolkit pages;
peer-reviewed basis Amershi et al. CHI 2019 (150+ recommendations validated
in user studies).
Sources: microsoft.com/en-us/haxtoolkit/guideline/support-efficient-dismissal/,
…/support-efficient-correction/, …/scope-services-when-in-doubt/

**Spec check**: Before any irreversible or resource-consuming action: is the
derived request visible, editable field-by-field (not retype-everything), and
explicitly confirmed? Does the spec name which slots are "consequential = ask,
don't guess"?

## 6. HAX pattern IDs are citable review currency

Microsoft positions the HAX patterns as "flexible and actionable solutions to
recurring human-AI interaction problems", derived from hundreds of shipped
examples and validated with UX designers. Spec reviews can cite guideline IDs
(G1–G18, e.g. G9-C "Undo automated actions") as external justification
instead of arguing from taste. Caveats: an academic critique (arXiv
2307.00756) notes the guidelines are general, not operationalized per feature
type; the toolkit predates agentic LLMs.
Source: microsoft.com/en-us/haxtoolkit/design-patterns/

## 7. Duplex: the canonical delegated phone-agent precedent (historical)

**Pattern set** (Google Duplex, 2018; *discontinued Dec 2022 — cite as
historical precedent, not current product*):

1. **Fully delegated, asynchronous execution** — "the user simply interacts
   with the Google Assistant, and the call happens completely in the
   background"; requests can be made any time, execution happens when
   appropriate (asynchronous *requesting*, not calls to closed businesses).
2. **Self-monitoring with human escalation** — "the system has a
   self-monitoring capability, which allows it to recognize the tasks it
   cannot complete autonomously" and hand off to a human operator. In
   production, ~15% of AI-placed calls had human intervention and ~25% were
   human-initiated (2019 NYT reporting) — full autonomy was not assumed even
   by Google.
3. **Disclosure to the called party as a design principle** — Google
   committed to being "clear about the intent of the call"; after the May
   2018 backlash it added explicit automated-nature disclosure ("Hi, I'm the
   Google Assistant… This automated call will be recorded" — June 2018
   rollout; reportedly applied inconsistently, BGR Nov 2018).

Source: research.google/blog/google-duplex-an-ai-system-for-accomplishing-real-world-tasks-over-the-phone/

**Takeaway**: background execution must be paired with agent status visibility
(see §8); for any product that calls a third party on the user's behalf,
callee disclosure is a launch requirement, not polish, and the
human-escalation path should be planned as part of the UX, not purely ops.

## 8. ChatGPT agent: current best-in-class tiered human-in-the-loop model

**Pattern set** (OpenAI, shipped July 2025, live as of mid-2026):

1. **Tiered consequence handling** — explicit user confirmation before
   high-impact real-world actions (purchases); outright refusal of
   disallowed high-risk tasks (bank transfers); "watch mode" requiring
   active supervision on sensitive sites (pauses if the user navigates
   away); prompt-injection monitoring.
2. **Interruptible and steerable mid-task** — "It will pause for
   clarification or confirmation when needed… can be guided or interrupted
   mid-task."
3. **Privacy-preserving human takeover** — for sensitive steps (logins), the
   human takes over; during takeover "screenshots are not captured"; the
   agent then attempts to resume from prior state (explicitly best-effort).

Sources: help.openai.com/en/articles/11752874-chatgpt-agent,
openai.com/index/introducing-chatgpt-agent
Caveat: first-party design-intent statements; third parties report pause/
confirm can fail on edge cases.

**Takeaway**: map the tiers to any delegated-action product — confirm before
consequential actions; refuse out-of-scope or abusive requests with a clear
message; allow user guidance/cancel during a live action where technically
possible, and where impossible, say so before commit; if a human takes over
any segment, define what recording/transcription pauses.

## 9. Known refuted claim — do not cite

The widely recirculated Tan et al. permission grant-rate numbers ("12% more
likely to grant with a reason; 81% lift for the best rationale") failed
adversarial verification 0-3 (the 12% figure is real but the 81% is a derived
misreading of the paper). Cite the *directional* effect of rationale in
permission prompts only, never those numbers. See ux-mobile-patterns.md for
the verified permission-request guidance.

---

## Open questions (confirmed gaps — no published evidence)

Researched twice with zero verified results; close by other means, not more
literature search (see ux-platform-guidelines.md "Confirmed gaps"):

- **Live in-call status UI** for autonomous voice/phone agents (streaming
  transcript vs staged status vs live-listen; mid-call steering) from shipping
  products → needs a hands-on competitive teardown. Design from first
  principles meanwhile.
