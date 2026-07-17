# Studio motion language

How things move in Studio: quickly, softly, and with one earned moment of delight. All values below are lifted from the app.

## Scale

| Tier | Duration | Use |
|---|---|---|
| Micro | 80–160ms | press feedback (`:active` scale 0.98) |
| Fast | 120–180ms | hover color/bg, tooltips, small fades, popup enter |
| Standard | 200–250ms | modals, entrances, slide-ins, dropdowns, tab slider (240ms) |
| Deliberate | 300–500ms | choreographed entrances, expand/collapse, springs |
| Ambient | 1.2–3s loops | spinners, shimmer, breathing dots |

**Hard cap: interactive UI stays under 300ms.** A 180ms dropdown *feels* more responsive than a 400ms one; a faster spinner makes the same load feel shorter. Perceived speed is a feature. Only choreography, reveals, and marketing moments may run longer.

**Animate by frequency, not by ability.** How often will the user see it? Constantly (typing, keyboard-triggered actions, rapid toggles) → no animation at all. Often (hovers, list navigation) → minimal and fast. Occasionally (modals, toasts) → standard. Once (onboarding, hero, celebration) → this is where delight belongs.

## Easings

| Name | Curve | Use |
|---|---|---|
| Productive | `cubic-bezier(0.3, 0, 0, 1)` | UI movement: tab underline, layout shifts |
| Decelerate | `cubic-bezier(0, 0, 0.2, 1)` | things arriving |
| Accelerate | `cubic-bezier(0.8, 0, 1, 1)` | things leaving |
| Soft landing | `cubic-bezier(0.22, 1, 0.36, 1)` | popups, reveals |
| In-out | `cubic-bezier(0.77, 0, 0.175, 1)` | elements moving/morphing on screen |
| Dramatic decel | `cubic-bezier(0.16, 1, 0.3, 1)` | hero/brand moments |
| **The spring** | `cubic-bezier(0.34, 1.56, 0.64, 1)` | ONE delight per view: banner, bounce, landing |
| Anticipation exit | `cubic-bezier(0.36, 0, 0.66, -0.56)` | cards dismissing (dip back, then leave) |

Choosing: entering or exiting → an ease-out · moving/morphing in place → in-out · hover/color → plain `ease` · constant motion (ticker, progress) → `linear`. **Never `ease-in` on UI** — it delays the initial movement at the exact moment the user is watching, so the same duration feels slower. Built-in CSS easings are weak; prefer the tokens above.

## House patterns

**Content enters low and fades in** — the default for anything appearing:

```css
@keyframes slide-in {
  from { opacity: 0; transform: translateY(8px); }
  to   { opacity: 1; transform: translateY(0); }
}
/* animation: slide-in 250ms ease-out both; */
```

**Modal open**: scrim fades in 200ms (blur is instant, don't animate `backdrop-filter`); dialog runs `opacity 0→1` + `scale(.95→1)` 200ms ease-out. Close reverses. Popovers anchored to a trigger enter faster: 180ms, `scale(.985→1)`, soft-landing curve.

**Entrance choreography** (first load of an app view): stagger, don't dump. Studio's chat opens with: transcript slides down from -16px over 350ms, composer rises from +32px over 500ms, text fades in 300ms after a 600ms delay — whole sequence done at 1s. Adapt the idea: structure first, content a beat later.

**Buttons**: hover `scale(1.02)` (big CTAs) with `transition: transform .3s ease-out`; active returns to `scale(1)`. Never bounce buttons.

**Expand/collapse**: animate `max-height` + opacity + padding over ~150–200ms, decelerate in, accelerate out.

## Signature: shimmer

Working/thinking states use a gradient sweeping through gray text (not a spinner):

```css
.shimmer-text {
  background: linear-gradient(90deg,
    rgba(18,18,18,.24) 0%, rgba(18,18,18,.7) 40%,
    rgba(18,18,18,.92) 50%, rgba(18,18,18,.7) 60%, rgba(18,18,18,.24) 100%);
  background-size: 200% auto;
  background-clip: text; -webkit-background-clip: text;
  color: transparent; -webkit-text-fill-color: transparent;
  animation: shimmer-sweep 2s linear infinite;
}
@keyframes shimmer-sweep {
  0% { background-position: 200% center; }
  100% { background-position: -200% center; }
}
```

Enter with a 300ms ease-out rise; exit with a quick 180ms fade. Skeleton blocks use the same idea on backgrounds: 3-stop gray gradient, `background-size: 200% 100%`, 1.5s ease-in-out loop.

## Delight library (pick at most one per view)

```css
/* Check bounces in after an action completes (0.4s, often delayed ~0.25s) */
@keyframes check-bounce {
  0% { transform: scale(0); } 50% { transform: scale(1.25); }
  75% { transform: scale(.9); } 100% { transform: scale(1); }
}

/* Banner springs up from an edge — 400ms cubic-bezier(.34,1.56,.64,1);
   exit dips 15% the other way first, then leaves (350ms ease-in) */
@keyframes slide-up { from { transform: translateY(100%); } to { transform: translateY(0); } }
@keyframes slide-down-anticipate {
  0% { transform: translateY(0); } 20% { transform: translateY(-15%); }
  100% { transform: translateY(100%); }
}

/* Attention shake for a blocked/repeated action — 400ms ease-out */
@keyframes shake {
  0%, 100% { transform: translateX(0); }
  10%, 50%, 90% { transform: translateX(-4px); }
  30%, 70% { transform: translateX(4px); }
}

/* Breathing presence dot — a ghost ring behind the dot, 3s loop */
@keyframes pulse {
  0%, 100% { opacity: 0; transform: scale(1); }
  50% { opacity: .24; transform: scale(1.8); }
}

/* Success: SVG stroke draw — circle then check, staggered */
@keyframes draw { to { stroke-dashoffset: 0; } }
/* circle: dasharray 66, .5s ease-out at .15s; check: dasharray 16, .35s at .55s */

/* Periodic nudge (arrow, hint): double-bounce, then a long rest —
   4px excursion twice over ~0.7s, loop period ~7s */
@keyframes nudge {
  0% { transform: translateX(0); } 2% { transform: translateX(4px); }
  4% { transform: translateX(0); } 5% { transform: translateX(0); }
  7% { transform: translateX(4px); } 9%, 100% { transform: translateX(0); }
}

/* Element lands into place from off-side (header avatar, chip) —
   500ms cubic-bezier(.34,1.56,.64,1) */
@keyframes land {
  from { transform: translateX(40px) scale(.8); opacity: 0; }
  to   { transform: translateX(0) scale(1); opacity: 1; }
}
```

Streaming/typing: three trailing dots stepping on/off with `steps(1, end)` over 1.2s (dot 1 solid, dots 2 and 3 phase-shifted) — not smooth fades.

## Storytelling moments (splash/onboarding tier)

For a first-run or hero screen, Studio goes bigger: typewriter text at ~45ms/char with a blinking caret (`blink 0.6s step-end infinite`), elements scaling in from 0.85 over 0.7s with the dramatic-decel curve, and one flourish (Studio flies a greeting bubble along a bezier arc into the header). Use this tier only for openings and one-time moments — never for recurring UI.

## Crafted details

The difference between "animated" and "crafted" — apply these everywhere:

- **Press feedback**: every pressable element dips to `scale(0.98)` on `:active` with a fast snap (~80ms) and eases back on release. Slow where the user decides, fast where the system responds — exits and releases run at ~⅔ of the enter duration.
- **Never enter from `scale(0)`.** Nothing real appears from nothing — start at `scale(0.95)` + `opacity: 0`. (Already the `scale-in` default.)
- **Popovers and menus scale from their trigger** (`transform-origin` toward the anchor); modals stay center-origin — they belong to the viewport, not a trigger.
- **Transitions over keyframes for anything re-triggered rapidly** (toggles, stacking toasts): transitions retarget smoothly mid-flight; keyframes restart from zero. `@starting-style` gives JS-free entry with transition interruptibility:

```css
.toast {
  opacity: 1; translate: 0 0;
  transition: opacity 250ms ease-out, translate 250ms ease-out;
  @starting-style { opacity: 0; translate: 0 8px; }
}
```

- **Mask an awkward crossfade with blur**: when two states swap and it reads as two overlapping objects, add `filter: blur(2px)` + slight opacity dip during the swap. Keep blur tiny — it's expensive.
- **Clip-path reveals** for one crafted scroll moment: start `clip-path: inset(0 0 100% 0)`, transition to `inset(0 0 0 0)` (500–700ms, soft-landing curve) when `[data-reveal]` intersects. Also the tool for comparison sliders and fill-on-hold effects.
- For programmatic one-offs without keyframe soup, the Web Animations API (`element.animate(...)`) is hardware-accelerated and needs no library.

## Rules

- Animate `transform` and `opacity` only; never `transition: all` — name the exact properties. Layout properties (`height`, `padding`) only for deliberate expand/collapse.
- Hovers are instant-feeling (150ms), and hover *motion* is gated for touch: `@media (hover: hover) and (pointer: fine)` — taps on phones fire `:hover` and cause stuck-scaled elements (studio.css already guards its own hovers).
- Ambient loops must be subtle enough to ignore: low contrast, slow (≥1.2s), no large movement.
- One spring, one shimmer focus, one glow per view. Restraint is the aesthetic.
- Always ship the reduced-motion kill switch:

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: .01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: .01ms !important;
  }
}
```
