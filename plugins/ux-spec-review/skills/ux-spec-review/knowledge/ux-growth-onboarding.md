# UX Knowledge Base: Growth, Onboarding & Monetization Moments

Evidence-verified growth/onboarding patterns for spec review. Part of the
`ux-spec-review` knowledge base — the deep, citable evidence behind the review
checklist; load selectively by the issue under review. Claims survived
adversarial source verification (deep-research passes); refuted claims and
transferability caveats are flagged inline.

---

## 1. Upfront tutorial carousels don't work — invest in the UI instead

**Pattern**: Do not spec swipe-through ("deck-of-cards") intro tutorials.
Spend the effort making the core UI self-evident; where help is needed, use
**contextual, in-the-moment help** surfaced at first use of a feature.

**Evidence**: NN/g quantitative between-subjects study (70 participants,
4 iPhone apps): tutorials produced **no improvement in task success** (91%
with vs 94% without, p=0.443) or speed, and tutorial readers rated tasks
significantly **harder** (SEQ 4.92 vs 5.49, p=0.047). NN/g's resulting
recommendation, verbatim: "avoid creating app onboarding whenever possible
and instead spend your resources making the UI more usable"; "Highlight
features while the user is in the app, through contextual help."
Sources: nngroup.com/articles/mobile-tutorials/,
nngroup.com/articles/mobile-app-onboarding/

**Caveats to carry**: sample was 4 relatively simple apps; borderline p on
the difficulty effect; NN/g allows tutorials may matter for genuinely novel
gestures/workflows; the growth industry actively favors onboarding flows —
this is a contested area, and the evidence here sides with NN/g.

**Spec check**: any upfront tutorial carousel in a spec is a finding. Each
"teachable moment" is attached to the first occurrence of the thing it
teaches; first-run empty states double as demonstration (example content)
rather than description.

## 2. Monetization decisions concentrate at the very start

**Pattern**: Users decide whether to pay early — surface the value → price
story in the first session rather than deferring it deep into the app.

**Evidence** (RevenueCat, 115,000+ apps, State of Subscription Apps 2026):
- Hard-paywall apps convert downloads→paying ~5× better than freemium
  (10.7% vs 2.1% median, D35) — **correlational**: hard-paywall apps attract
  higher-intent downloads; this is not a causal lever to copy blindly.
- Nearly all trial starts happen on Day 0; >60% of conversions happen within
  the first week.
- RevenueCat's framing: "If you don't deliver an aha! moment in the first
  60 minutes, the subscriber is already gone" (interpretive framing of the
  Day-0 cancellation spike in 3-day trials, not a measured hour threshold).
Sources: revenuecat.com/state-of-subscription-apps/,
revenuecat.com/blog/growth/subscription-app-trends-benchmarks-2026/

**Transferability caveat (important)**: the dataset is *subscription* apps.
For prepaid-credit / consumable models — outside the benchmark's core dataset
— treat all figures as directional; a claim quantifying hybrid/consumable
prevalence was refuted (1-2), and no credit-specific paywall benchmark exists
yet (open gap).

**Spec check**: count steps from install to the first initiated core action —
every one must justify itself. Because conversion attention concentrates
early, the price/value story should be visible early too — but price framing
attaches to *value moments* (after a successful outcome, at low balance) and
never interrupts an in-flight task (see ux-ai-native-patterns.md and the
checklist's cost-transparency rule). The spec defines where any balance is
visible, the low-balance moment, the exhaustion moment, and what each says
(price per outcome in plain terms).

## 3. Onboarding = the product working, fast

Synthesis of 1+2 with the verified AI-trust guidance
(ux-ai-native-patterns.md §1): onboarding is not a flow, it is the first
request→action→outcome loop completing quickly and honestly. Trust-calibration
copy (what the product can/can't do) belongs *inside* that loop — at request
confirmation and outcome report — not in an intro carousel.

---

## Refuted in verification — never cite

- "Only ~10% of apps run true hybrid monetization; hybrid is ~4× concentrated
  in gaming." (1-2)
- Standalone trial-cancellation statistics ("55% of all trial cancellations
  on Day 0, 84% by Day 1") as evidence that first sessions decide
  monetization. (0-3 as framed; the Day-0 concentration survives only in the
  §2 framing above.)

## Open gaps

Credit/consumable-specific paywall and low-balance/exhaustion UX benchmarks;
activation-metric case studies for non-subscription consumer apps. Until
researched, spec these from first principles (cost transparency, value-moment
timing) and mark assumptions.
