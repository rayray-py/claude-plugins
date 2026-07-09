# UX Knowledge Base: Platform Guidelines (2025–2026)

What a cross-platform Expo/React Native app must respect on each platform as
of iOS 26 / Android 16. Part of the `ux-spec-review` knowledge base — the deep,
citable evidence behind the review checklist; load selectively by the issue
under review.

**All platform claims below are ✅ verified** — they survived adversarial
source verification (3-0, one 2-1 noted inline) against Apple, Google, Android,
and Expo primary docs (deep-research). **Time-scoped**: these are tied to the
2025–2026 window (iOS 26 / Xcode 26, Android 16 / API 36, Expo SDK 54) —
several facts have explicit expiry dates, noted inline.

---

## A. Apple — Liquid Glass (iOS 26, WWDC 2025) ✅

**What it is**: a new dynamic translucent material across iOS 26 / iPadOS 26 /
macOS Tahoe 26 combining "the optical properties of glass with a sense of
fluidity"; Apple positions it as unifying its design language. It forms a
**distinct functional layer for controls and navigation** (tab bars, sidebars,
toolbars) that floats *above* the content layer, with content scrolling and
peeking through beneath.
Sources: developer.apple.com/design/human-interface-guidelines/materials,
developer.apple.com/documentation/TechnologyOverviews/liquid-glass,
apple.com/newsroom/2025/06/…new-software-design/

**The core rules** (directly relevant to any screen that styles its own
chrome):
- **Do not use Liquid Glass in the content layer.** Only exception: transient
  interactive controls (sliders, toggles) that take on the material during
  activation.
- **Reduce/remove custom backgrounds** on controls and navigation elements
  (tab bars, toolbars, split views) — they interfere with the effect.
- **Apply custom glass sparingly**, limited to the most important functional
  elements.

**Two variants**:
- **Regular** — blurs and adjusts luminosity to keep text legible; used by most
  system components; recommended for text-heavy surfaces (alerts, sidebars,
  popovers).
- **Clear** — highly translucent; only for controls over visually rich media.

**Concrete behavior changes**:
- Sheets: increased corner radius; **half sheets inset from the display edge so
  content peeks through**; sheets become opaque at full/large detent.
- **Action sheets now originate from the triggering element**, not the bottom
  edge. Re-anchor action menus in specs accordingly.

**Adoption is incremental — but the opt-out is temporary**:
- "Adopting Liquid Glass doesn't mean reinventing your app… Start by building
  in the latest version of Xcode." Standard components adopt automatically on
  rebuild against the iOS 26 SDK.
- Apps can keep the pre-Liquid-Glass look via the `UIDesignRequiresCompatibility`
  Info.plist key — **⚠️ but Apple removes this opt-out in Xcode 27**, after which
  Liquid Glass applies automatically when building against the iOS 27 SDK. Treat
  the compatibility flag as a one-release grace period, not a permanent choice.

**⚠️ React Native nuance (2-1 vote)**: automatic adoption applies to *genuinely
native-wrapped* navigation/controls (e.g. `react-native-screens` native-stack) —
**not** to JS-drawn UI like React Navigation's JS surfaces. An app inherits
Liquid Glass for native chrome for free, but any JS-drawn bar/sheet needs
explicit work (see B).

## B. Expo / React Native adoption ✅ (baseline: Expo SDK 54)

- **`expo-glass-effect`** (first-party opt-in package): exposes Liquid Glass to
  RN via native `UIVisualEffectView`/`UIGlassEffect`, with `<GlassView>` and
  `<GlassContainer>` — no Swift needed. **iOS 26+ only; iOS/tvOS only, no
  Android/web**; falls back to a regular `View` on unsupported platforms. Check
  `isLiquidGlassAvailable()` / `isGlassEffectAPIAvailable()` at runtime.
- **`@expo/ui/swift-ui/modifiers`**: SwiftUI `glassEffect` works out of the box
  on Xcode 26 / iOS 26+, including `GlassEffectContainer` transition animations.
- **Expo SDK 54** (released 2025-09-10, React Native 0.81) is the platform
  baseline: Liquid Glass **app icons** via Icon Composer (`ios.icon` in
  `app.json`); **beta native tabs** (iOS + Android) that get Liquid Glass tab-bar
  styling and native behaviors (scroll-to-top on tab press).
- ⚠️ Building iOS 26 features needs Xcode 26. Expo UI for iOS is **beta**; a
  third-party report noted a Liquid Glass regression in SDK 55 — these findings
  are scoped to SDK 54, re-check on SDK upgrade.

**Takeaway**: on iOS 26, use native tabs + native-stack and drop custom bar
backgrounds to inherit Liquid Glass with minimal work. **Every glass surface
needs an explicit Android fallback**, and the design must never depend on glass
for legibility or meaning (Android and older iOS won't have it). Coordinate
visual execution with the project's design/brand layer.

## C. Google — Material 3 Expressive (announced 2025-05-13) ✅

- An **evolution of Material 3, not a new major version**, positioned by Google
  as one of its biggest Android design updates in years.
- Adds **natural springy animations** (e.g. notifications physically respond to
  drag with haptic feedback), **updated dynamic color themes**, **responsive
  components**, and **emphasized typography** — building on Material You
  (Android 12).
- **Rollout**: Pixel-first (late 2025), broader availability tied to Android 16
  / Wear OS 6 — most Android users did not see it at announcement; this has
  widened since, so treat "Pixel-first" as a May-2025 snapshot.
Source: blog.google/products-and-platforms/platforms/android/material-3-expressive-android-wearos-launch/

**Relevant**: Android's springy/expressive motion and dynamic-color theming are
the Android-side counterpart to iOS Liquid Glass — plan a coherent but
platform-native look on each, not one skin forced across both.

## D. Cross-platform break to plan for: Android 16 back handling ✅

**This is a concrete gotcha, not a style note.** For apps targeting API 36 on
Android 16+ devices, **predictive back system animations (back-to-home,
cross-task, cross-activity) are enabled by default, and `onBackPressed` is no
longer called nor `KEYCODE_BACK` dispatched.** React Native `BackHandler` /
hardware-back interception **breaks** unless migrated to supported back APIs, or
temporarily opted out via `android:enableOnBackInvokedCallback="false"`.

Expo SDK 54's stance: **Android edge-to-edge is forced on in all apps (cannot be
disabled)** — handle system-bar insets; **predictive back is left disabled by
default** (opt in via `android.predictiveBackGestureEnabled`) because
`react-native-screens` does not yet fully support it.
Sources: developer.android.com/about/versions/16/behavior-changes-16,
expo.dev/changelog/sdk-54

**Takeaway**: navigation specs must define back behavior explicitly for both
platforms (iOS swipe-back; Android predictive back), and any screen that
intercepts hardware back (e.g. a "cancel this action?" confirmation) must be
built on a supported back API, not `BackHandler`/`onBackPressed`. Open
engineering question: the concrete Expo Router migration path beyond the
temporary opt-out (react-native-screens predictive-back support signaled for a
later SDK).

**Not yet covered here**: platform alert button order/wording and sheet/dialog
behavioral deltas produced no verified claim — spec these from Apple HIG
"Alerts" and Material dialog docs directly when a feature needs them.

---

## Confirmed gaps — no published evidence exists (not a research-retry issue)

This area was researched **twice** (including a full re-run) and produced
**zero** claims that survived verification. This is now understood as a genuine
absence of published primary sources, not a transient failure — close it by
other means, and treat the underlying product decision as **open design risk**,
not settled:

- **Live in-call UX state of the art** for autonomous voice/phone-call
  products: what shipping AI-phone-call products (Google "Ask for Me", Pixel
  Hold for Me / Talk to a Live Rep, iOS 26 Hold Assist, DoorDash/OpenTable/Yelp
  AI calls, Bland/Retell/Vapi apps) show *during* an autonomous call — staged
  status vs streaming transcript vs live-listen, mid-call input, cancel, result
  delivery. **No verifiable teardown or first-party doc surfaced.** → Close with
  a **hands-on competitive teardown** (install and record the products), not
  literature. Until then, design from first principles: H1 continuous status +
  named stages (ux-foundational-principles.md), agent status visibility +
  interruptibility (ux-ai-native-patterns.md §7–8), staged progress for a
  minute-scale wait (ux-mobile-patterns.md §3).
