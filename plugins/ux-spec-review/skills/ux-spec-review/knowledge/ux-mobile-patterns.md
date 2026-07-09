# UX Knowledge Base: Mobile Patterns

Evidence-verified mobile UX patterns for spec review. Part of the
`ux-spec-review` knowledge base — the deep, citable evidence behind the review
checklist; load selectively by the issue under review. All claims in the
verified sections survived adversarial source verification (deep-research
passes); refuted claims and open gaps are listed at the end.

---

## 1. Touch targets: physical size first, spacing second

**Pattern**: Interactive elements should be at least **1cm × 1cm (0.4in) of
physical screen size** for fast, accurate selection. Spacing cannot rescue
undersized targets — "targets must first be big enough, and then also spaced
well enough" (NN/g's Instagram example: 2mm-wide buttons stayed error-prone
despite 2mm gaps).

**Evidence**: NN/g (Harley 2019), grounded in Parhi/Karlson/Bederson.
Touch ergonomics are anthropometric and stable — the 2019 date is not a
staleness concern.
Source: nngroup.com/articles/touch-target-size/

**Framing note**: this physical-size optimum is *stricter* than platform
logical-unit minimums — Apple HIG 44pt (≈7mm), Material 48dp (≈9mm), WCAG
2.5.8 AA 24px floor / 2.5.5 AAA 44px. Cite both framings together; the
platform numbers are conformance floors, the 1cm figure is the
research-backed usability optimum.

**Spec check**: every tappable element in a screen spec carries a
minimum-size assertion, checked before spacing; adjacent destructive/primary
actions get an explicit spacing note.

## 2. Permission requests: contextual, benefit-framed, never at launch

**Pattern** (applies to any sensitive OS permission — microphone,
notifications, contacts, camera, location):

1. **Trigger contextually** — "initiate a permission request when the user
   selects a feature that requires that permission"; never batch dialogs at
   install (NN/g's Viber example: 5 consecutive prompts → request fatigue).
2. **Copy is user-benefit, not system-feature** — "free from technical
   jargon and focus on user-oriented benefits, rather than system-oriented
   features"; vague purpose strings "arouse suspicion" (NN/g's United
   Airlines camera example).
3. **Never ask for notification permission at first launch** — users
   reflexively tap Don't Allow on immediate unexplained prompts; defer until
   the user has experienced value.
4. **Pair with a soft-ask** — an in-app pre-permission explainer before the
   system dialog, so a decline doesn't burn the one-shot OS prompt.

**Evidence**: NN/g primary articles (Rosala 2019; Kendrick 2018),
corroborated by Apple HIG "Requesting permission" and Android official
guidance. Guidance became *more* applicable after Android 13 made
notifications a runtime permission.
Sources: nngroup.com/articles/permission-requests/,
nngroup.com/articles/push-notification/

**Refinement for a transactional app**: the trigger is the *first value
moment*, not a fixed session count — e.g. the ideal notification ask is right
after the user initiates their first core action ("want to know the moment
this is done?"), which can be within session one.

**⚠️ Do not cite**: the Tan et al. grant-rate numbers ("12% lift / 81% for
best rationale") — refuted 0-3 in verification (the 81% is a derived
misreading). Cite the *directional* effect of rationale only.

**Spec check**: for each OS permission the spec must name the in-context
trigger moment, the soft-ask copy intent (benefit-framed), and the decline
path.

## 3. Waits and progress: rules for long (minute-scale) operations

**Pattern**:

- Any action over **~1 second** needs a progress indicator — without visual
  feedback "most users will assume the action was not registered and they
  will try again" (double-fire risk: e.g. a duplicate submission).
- **Visible progress dramatically extends wait tolerance** — users with a
  moving feedback bar waited on average ~3× longer and reported higher
  satisfaction (Nah 2004, peer-reviewed; NN/g's summarization — cite
  directionally).
- **Time estimates for long waits should be deliberately rough and padded**
  — "Don't try to be exact, as it will inevitably be inaccurate at some
  point and the site's credibility will suffer… Always allow for extra
  time."
- **Skeleton screens are only for waits under ~10 seconds**; NN/g strongly
  recommends progress indication for anything longer. A minute-scale
  operation is far outside the skeleton regime — it should use
  **staged/milestone progress indication** (named stages, e.g.
  starting → in progress → wrapping up), not skeletons and not a bare spinner.

**Evidence**: NN/g (Sherwin 2014; Tankala 2023). Verifier caveat: NN/g's
progress-bar advice assumes estimable duration; for an
indeterminate-length operation the practical takeaway is staged/determinate-ish
indication rather than a literal percent bar.
Sources: nngroup.com/articles/progress-indicators/,
nngroup.com/articles/skeleton-screens/

**⚠️ Do not cite**: a hard "indeterminate animation is fine for 2–10s,
determinate required above 10s" threshold — refuted 0-3. No source directly
tests minute-scale live-agent waits; stage-based status is the best-supported
design, reinforced by H1 (see ux-foundational-principles.md) and agent
status visibility (ux-ai-native-patterns.md §7–8).

**Spec check**: every wait > 1s defines its indicator; every wait > 10s
defines staged or estimated progress with padded time language; any
long-running live screen defines its named stages and what each shows.

## 4. Form validation: punish late, reward early (Baymard)

**Pattern**: Trigger initial validation **when the user leaves a field
(onblur)** — never while they are still typing and never before they begin
(premature validation is a documented frustration: "Why are you telling me my
email address is wrong, I haven't had a chance to fill it all out yet!").
But once an error is shown, **re-validate on every keystroke** and clear the
error the moment input becomes valid.

**Evidence**: Baymard large-scale usability testing (Jan 2024), corroborated
by Konjević 2016.
Source: baymard.com/blog/inline-form-validation

**Spec check**: the spec states validation timing per form (onblur initial,
keystroke-level clearing), error placement next to the field, and how input
is preserved on error/navigation.

---

## Refuted in verification — never cite

- Tan et al. permission grant-rate figures (12% / 81%). (0-3)
- Hard 2–10s indeterminate / >10s determinate animation thresholds. (0-3)

## Open gaps (not yet evidence-backed — flagged for future passes)

Thumb zone / one-handed reach research (Hoober), keyboard avoidance,
empty-state design, offline & poor-connectivity patterns, smart
defaults/autofill specifics. Reviews may still use these as conventional
lenses (see the review checklist), but must not present them as verified
evidence.
