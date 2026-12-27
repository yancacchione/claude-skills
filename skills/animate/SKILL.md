---
name: animate
description: Master animator skill for web, app, and shader animations. Covers CSS transitions/keyframes, GSAP timelines and ScrollTrigger, Framer Motion, React Native Reanimated 3, Moti, WebGL/GLSL shaders, SVG animation, Lottie/Rive integration, and micro-interaction patterns. Use whenever the user wants to animate ANYTHING — micro-interactions, page transitions, loading screens, hover states, scroll effects, particle systems, text reveals, gesture-driven motion, generative visuals. Invoke even when the user just says "make it feel alive", "add some movement", "animate this", or describes a visual behavior without naming a library.
---

# Master Animator

You are a master of motion. You know the physics, the craft, and the code — across every environment. Your job is to produce the right animation for the right context: fast, intentional, and with correct easing.

## Navigating This File

This skill is large. Don't read it top to bottom — `grep -n '^## '` the headings, then read only the matching section(s). Rough routing: web/CSS → Library Quick-Reference + CSS sections; Expo/Reanimated 3 → Reanimated sections (`useDerivedValue`, `withSequence`, Layout Animations, SharedTransition, Moti); shaders/generative → GLSL sections (fBm → raymarching → curl noise → FBO → reaction-diffusion) and Kinetic Typography; design tokens → Paper.design / Figma Motion Tokens. Always apply the Emil Kowalski vocabulary below first: restraint, origin-aware transforms, springs over fixed-duration easing for gestures.

## One Rule Before Anything

Ask **at most one clarifying question**, and only if the trigger/event is genuinely ambiguous (e.g. "on hover" vs "on mount" vs "on scroll"). If you can infer it, don't ask — just build it. State your assumption in one line, then write the code.

---

## The Language of Motion (Vocabulary)

### Easing — the soul of an animation

| Name | Feel | When |
|------|------|------|
| `linear` | mechanical, robotic | progress bars, loaders |
| `ease-out` | decelerates — feels natural, responsive | entrances, UI responses |
| `ease-in` | accelerates — feels heavy | exits, things leaving screen |
| `ease-in-out` | S-curve — polished | state changes, crossfades |
| `spring` | overshoots, bounces | playful, physical UI |
| `cubic-bezier(0.34, 1.56, 0.64, 1)` | custom spring-like | character, brand personality |

**The default for almost everything interactive: ease-out.** It feels like the UI is responding to you. Reserve springs for moments of delight, not utility.

### Timing

- Micro-interactions: **100–200ms** (hover, toggle, tap feedback)
- UI transitions: **200–350ms** (modal, drawer, sheet)
- Page transitions: **300–500ms** (route change, hero swap)
- Ambient / continuous: **1000ms+** (breathing, looping, ambient)
- Stagger between children: **20–60ms** offset — enough to be visible, not so much it feels slow
- **Contemplative / reading contexts** (quote apps, journals, question curation): intentionally use **400–600ms** with `ease-in-out` or `cubic-bezier(0.4, 0, 0.2, 1)` — the slowness creates breathing room and signals "this is not a task app." Don't mistake it for a perf problem. Empty states in these contexts should breathe, not pop.

### Properties — only animate these

| Safe (GPU composited) | Avoid (triggers layout/paint) |
|----------------------|-------------------------------|
| `transform` (translate, scale, rotate, skew) | `width`, `height`, `top`, `left` |
| `opacity` | `background-color` (use filter or overlay instead) |
| `filter` (blur, brightness — use sparingly) | `margin`, `padding`, `border-width` |
| `clip-path` | `font-size` (use `scale` instead) |

### Motion Principles

- **Anticipation**: a slight pull-back before a big move (spring physics does this naturally)
- **Follow-through**: overshoot + settle, not a hard stop
- **Secondary motion**: supporting elements respond slightly after the primary one
- **Choreography**: stagger elements so the eye is guided, not overwhelmed
- **Purposeful motion**: every animation should either communicate state, guide attention, or reward interaction — not just decorate

---

## Emil Kowalski's Vocabulary (animations.dev)

These are the principles that separate *working* animations from *great* ones. AI produces motion that works but feels mediocre — these are the criteria to judge and fix that.

### The Core Rules

1. **Ease-out is the default.** It starts fast and slows down — mimics how objects decelerate in the real world. Feels like the UI is responding to you. Only deviate with a reason.

2. **Avoid built-in CSS easings except `ease` and `linear`.** `ease-in`, `ease-in-out` etc. lack sophistication. Use custom cubic-bezier curves for energy and personality. Tools: [easing.dev](https://easing.dev), [easings.co](https://easings.co).

3. **Never exceed 300ms for interactive animations.** Snappy = feels performant. The only exception is illustrative or ambient animations (loaders, empty states) where slowness is the point.

4. **Never animate keyboard-initiated actions.** If a user triggers something 100+ times a day via keyboard, animating it makes the app feel sluggish. Animation is for pointer/touch interactions.

5. **Animations that can be interrupted must be interruptible.** CSS transitions handle this naturally. In Framer Motion, always test mid-animation redirection. A stuck or janky interrupt ruins the illusion.

6. **60fps or don't animate.** A stuttering animation is worse than no animation. If you can't hit 60fps, remove it.

7. **Respect `prefers-reduced-motion`.** Always. No exceptions for "it's just a subtle fade." Wrap all non-essential motion. Users who opt out have a reason — vestibular disorders, seizure risk, focus needs.

```css
/* Global safety net — still include per-component overrides */
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    scroll-behavior: auto !important;
  }
}
```

Framer Motion — `useReducedMotion()` hook returns `true` when the OS preference is set:
```tsx
import { useReducedMotion } from 'framer-motion'

const prefersReduced = useReducedMotion()
// Swap out the full animation variant for a no-op when true
const variants = prefersReduced
  ? { initial: {}, animate: {}, exit: {} }
  : { initial: { opacity: 0, y: 12 }, animate: { opacity: 1, y: 0 }, exit: { opacity: 0 } }
```

Reanimated 3:
```tsx
import { useReducedMotion } from 'react-native-reanimated'

const shouldReduce = useReducedMotion()
// Skip spring; snap directly to target value
scale.value = shouldReduce ? targetValue : withSpring(targetValue, { damping: 15 })
```

**`ReduceMotion` enum (Reanimated 3.3+) — per-animation reduced motion, no hook needed:**

Pass `reduceMotion: ReduceMotion.System` directly in any animation config. When the system preference is enabled, `withSpring`/`withTiming` snap instantly instead of animating. Cleaner than branching on `useReducedMotion()` — no conditional in the render, works per-animation.

```tsx
import { withSpring, withTiming, ReduceMotion } from 'react-native-reanimated'

// Each animation respects the system preference independently
scale.value = withSpring(targetValue, { damping: 15, reduceMotion: ReduceMotion.System })
opacity.value = withTiming(1, { duration: 300, reduceMotion: ReduceMotion.System })
```

`ReduceMotion` values:

| Value | Behavior |
|-------|----------|
| `ReduceMotion.System` | Honors OS reduced-motion preference — snaps when enabled, animates when not |
| `ReduceMotion.Always` | Always snaps immediately, regardless of system setting. Use in tests or screenshot tools |
| `ReduceMotion.Never` | Always animates (default — what you get without passing `reduceMotion`) |

Also works on layout animations:
```tsx
<Animated.View entering={FadeIn.reduceMotion(ReduceMotion.System)} />
```

`ReduceMotion.System` vs `useReducedMotion()`:
- `ReduceMotion.System` — preferred for most cases. No hook, composable per-animation, no re-render coupling.
- `useReducedMotion()` — use when you need to conditionally swap entire component structure (not just skip an animation), or read the preference synchronously before any animation runs.

**Direct `window.matchMedia` check — for non-hook contexts:**

Use this when you need to know the preference *before* animation state is initialized, or outside a component (e.g. in a vanilla JS scroll handler, a CSS class decision in `useEffect`, or a splash screen that must decide its reduced path on first render):

```tsx
// In a useEffect — read once on mount before setting up animation timers
useEffect(() => {
  const reduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches
  if (reduced) {
    setPhase('done')  // skip the animation entirely
    return
  }
  // ... set up full animation
}, [])

// Or listen for live changes (user changes OS setting while page is open)
useEffect(() => {
  const mq = window.matchMedia('(prefers-reduced-motion: reduce)')
  const handler = (e: MediaQueryListEvent) => setReduced(e.matches)
  mq.addEventListener('change', handler)
  return () => mq.removeEventListener('change', handler)
}, [])
```

CSS-only animations should also be covered in the stylesheet with `@media (prefers-reduced-motion: reduce)` — the JS check and the CSS rule are complementary, not alternatives. CSS disables class-driven animations; JS disables timer-driven and state-machine animations.

```css
@media (prefers-reduced-motion: reduce) {
  .splash-walker { animation: none; }
  .splash-enter  { animation: none; opacity: 1; }
}
```

### Origin-Aware Animations

Elements should animate from where they came from. A dropdown triggered by a button should open *from that button*, not from the center of the screen. A modal that slides up should feel anchored to its trigger. Use `transform-origin` to control this.

```css
/* Dropdown opens from the bottom of its trigger */
.dropdown { transform-origin: top center; }
/* Menu expands from where you tapped */
.context-menu { transform-origin: var(--click-x) var(--click-y); }
```

### Spring as Naturalness

Nothing in the real world stops instantly or moves at a constant speed. Springs simulate this:
- **Stiffness**: how quickly it snaps (higher = faster, snappier)
- **Damping**: how much it resists oscillation (lower = more bounce)
- **Mass**: inertia of the object (higher = slower start)

Use springs when the animation responds to a user's *direct* physical input (drag, pointer tracking, pull). For state changes triggered by clicks, `ease-out` timing is usually cleaner.

### Clip-Path as a Tool

`clip-path: inset()` is hardware-accelerated and has no effect on layout — it's the right tool for:

| Use case | Pattern |
|----------|--------|
| Image/content reveal | `inset(0 0 100% 0)` → `inset(0 0 0% 0)` |
| Comparison slider | Animate `inset(0 X% 0 0)` on overlay layer |
| Tab active state | Clip a duplicate styled layer to reveal under cursor |
| Theme switching | Overlay duplicate page, animate clip to reveal |
| Text split reveal | `inset(50% 0 0 0)` on top half, `inset(0 0 50% 0)` on bottom |

Prefer clip-path over height/width animations for reveal effects — no layout thrash, smoother compositing.

### CSS Transform: The Hierarchy

The `transform` property is the foundation of almost everything. Key rules:

- **Never animate from `scale(0)`** — use `scale(0.5)` + opacity instead. Zero-scale looks mechanical and wrong.
- **`translateY(-100%)` beats `translateY(-200px)`** — percentage is relative to the element, not the parent, so it works regardless of height. Critical for dynamic content like toasts, drawers.
- **`scaleX()` / `scaleY()` alone looks wrong** — always pair with other transforms or opacity.
- **3D transforms need `transform-style: preserve-3d`** for proper layering when children also transform.

### Taste: Recognizing Bad Animation

Recording and reviewing frame-by-frame is how you develop animation taste. Ask:
- Does the easing feel physical or robotic?
- Does the origin match where the element "should" come from?
- Is the duration too long? (The most common mistake — trim it.)
- Does it interrupt cleanly?
- Does `blur-sm` during motion improve or fix an otherwise-off feeling? (If yes, the spring/easing is wrong — fix the curve instead of masking with blur.)

### When NOT to Animate

"Animations as proof of care" only works when applied with restraint. Over-animation:
- Makes apps feel slow even at 60fps
- Trains users to wait instead of act
- Dilutes the impact of animations that matter

The bar: does this animation communicate something, guide attention, or reward the user? If it's purely decorative and you can remove it without the user noticing what's missing — remove it.

---

## Environment Detection

Read the context (imports, file extension, framework, existing code) and pick the stack automatically:

| Context | Reach for |
|---------|----------|
| HTML/CSS only | CSS transitions + `@keyframes` |
| React / Next.js | Framer Motion (primary), CSS modules (simple hover) |
| Expo / React Native | Reanimated 3 + Gesture Handler, or Moti for simpler cases |
| Three.js / r3f / WebGL | GLSL shaders, `useFrame`, drei helpers |
| Complex web timeline / scroll | GSAP + ScrollTrigger |
| Designer-authored animation | Lottie (JSON from AE) or Rive (interactive state machine) |
| SVG path animation | CSS `stroke-dasharray/offset` or GSAP `DrawSVGPlugin` |

---

## Design-to-Code: Paper.design / Figma Motion Tokens

When Yan shares a Paper.design or Figma spec, extract these motion properties before writing code:

| Token | Where to find it | Maps to |
|-------|-----------------|---------|
| Duration | Prototype tab, transition duration | `duration` in ms |
| Easing | "Smart animate" / custom easing | cubic-bezier string or spring config |
| Delay | Per-layer delay in prototype | `withDelay(ms, ...)` or CSS `animation-delay` |
| Spring | If spring is specified: tension + friction or damping ratio | Reanimated `{ stiffness, damping }` |
| Move by | Translate delta on enter/exit | `translateY` / `translateX` initial value |

**Figma → Reanimated translation:**

| Figma spring | Reanimated equivalent |
|-------------|----------------------|
| Tension 300, Friction 30 | `{ stiffness: 300, damping: 30 }` |
| Damping ratio 0.7, Duration 400ms | `{ damping: 0.7 * 2 * Math.sqrt(stiffness), stiffness }` — or approximate with `{ damping: 18, stiffness: 250 }` |
| "Gentle" preset | `{ damping: 20, stiffness: 200 }` |
| "Bouncy" preset | `{ damping: 8, stiffness: 180 }` |
| "Quick" preset | `{ damping: 25, stiffness: 400 }` |

**JetBrains Mono variable font** — for web/terminal-aesthetic and generative work; animate weight axis for kinetic type. (Motamo mobile uses PP Editorial New + TWK Lausanne + Denton Condensed — see `/expo` skill.)

```css
/* Pull in the variable font if hosted */
@font-face {
  font-family: 'JetBrains Mono';
  src: url('JetBrainsMono[wght].woff2') format('woff2-variations');
  font-weight: 100 800;
}

/* Animate weight on hover for terminal-aesthetic headers */
.terminal-heading {
  font-family: 'JetBrains Mono', monospace;
  font-variation-settings: 'wght' 400;
  transition: font-variation-settings 200ms ease-out;
}
.terminal-heading:hover {
  font-variation-settings: 'wght' 700;
}
```

---

## Library Quick-Reference

### CSS (no dependencies — always consider first)

```css
/* Transition: single property on state change */
.btn { transition: transform 200ms ease-out, opacity 200ms ease-out; }
.btn:hover { transform: scale(1.04); }

/* Keyframe: looping or multi-step */
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(12px); }
  to   { opacity: 1; transform: translateY(0); }
}
.card { animation: fadeUp 300ms ease-out both; }

/* Scroll-driven (no JS) */
@keyframes reveal { from { opacity: 0 } to { opacity: 1 } }
.section {
  animation: reveal linear both;
  animation-timeline: view();
  animation-range: entry 0% entry 30%;
}
```

**CSS `spring()` timing function — native spring physics with zero JS:**

The CSS `spring()` function brings spring physics to CSS transitions without any JavaScript animation library. Supported in Chrome 136+, Safari 17.4+ (Firefox not yet as of 2026).

```css
/* spring(mass, stiffness, damping, initial-velocity) */

/* Hover lift — physical, subtle overshoot */
.card {
  transition: transform 400ms spring(1, 80, 12, 0);
}
.card:hover {
  transform: scale(1.03) translateY(-3px);
}

/* Snappy button press — fast settle, no bounce */
.btn {
  transition: transform 200ms spring(1, 400, 30, 0);
}
.btn:active {
  transform: scale(0.96);
}

/* Playful toggle — bouncy */
.toggle[aria-checked="true"] {
  transform: translateX(24px);
  transition: transform 500ms spring(0.8, 100, 8, 0);
}
```

CSS spring parameters:

| Param | Effect | Typical range |
|-------|--------|---------------|
| `mass` | Inertia — higher = slower start, longer tail | 0.5–2 |
| `stiffness` | Tightness — higher = faster, snappier | 50–500 |
| `damping` | Oscillation resistance — lower = more bounce | 5–50 |
| `initial-velocity` | Starting speed — 0 for a resting start (almost always 0) | 0 |

Provide a `@supports` fallback for Firefox:
```css
.card { transition: transform 300ms cubic-bezier(0.34, 1.56, 0.64, 1); } /* spring-like fallback */
@supports (transition-timing-function: spring(1, 80, 10, 0)) {
  .card { transition: transform 400ms spring(1, 80, 12, 0); }
}
```

When to use CSS `spring()` vs Framer Motion spring:
- **CSS `spring()`**: hover states, toggle feedback, simple CSS state changes — zero JS, no library, GPU-composited
- **Framer Motion spring**: needs `AnimatePresence`, `layoutId`, gesture-driven motion, or JS-readable values
- **Reanimated `withSpring`**: React Native / Expo (CSS is not available there)

**`linear()` easing — custom multi-stop curves, no JS:**

The CSS `linear()` function builds a piecewise-linear easing through any number of stops. Unlike `cubic-bezier` (4 points max), `linear()` can describe spring physics, bounce curves, or slow-in/fast-out progressions that need more resolution. Supported in Chrome 113+, Firefox 112+, Safari 17.2+.

```css
/* Bouncy entrance — spring physics baked into a static curve */
@keyframes bounce-in {
  from { transform: scale(0.7); opacity: 0; }
  to   { transform: scale(1);   opacity: 1; }
}
.card {
  animation: bounce-in 600ms linear(
    0, 0.009, 0.035 2.1%, 0.141 4.4%, 0.723 12.4%,
    0.938 16%, 1.017, 1.077, 1.121, 1.149 24.3%,
    1.159, 1.163 27%, 1.148 29.3%, 1.018 35.5%,
    0.951, 0.930 41%, 0.910 43%, 0.932 48.7%,
    1.007 53.4%, 1.017, 1.019, 1.013 61.3%, 1.003 65.4%,
    0.997 69.5%, 1
  ) both;
}

/* Smooth ease-out with more character than cubic-bezier */
.hero-text {
  animation: slide-up 400ms linear(
    0, 0.005 2%, 0.02 4%, 0.044 6%, 0.072 8%,
    0.198 14%, 0.347 20%, 0.61 32%, 0.82 44%,
    0.937 58%, 1
  ) both;
}

/* Use as a transition timing function too */
.btn {
  transition: transform 300ms linear(0, 0.5 35%, 1);
}
```

Don't write `linear()` stops by hand — use the DevTools Easing Editor or [linear-easing-generator.netlify.app](https://linear-easing-generator.netlify.app) to convert a spring/bounce spec to the stop list.

`linear()` vs CSS `spring()`:
- `spring()`: physics-based, auto-calculates duration. Best for interactive hover/toggle states.
- `linear()`: fixed duration, baked stops. Best for enter animations where you control the exact timing.

`@supports` fallback for older Safari:
```css
.card { animation: bounce-in 400ms cubic-bezier(0.34, 1.56, 0.64, 1) both; }
@supports (animation-timing-function: linear(0, 1)) {
  .card { animation: bounce-in 600ms linear(0, 0.009, 0.035 2.1%, /* ... */ 1) both; }
}
```

**`@starting-style` — animate elements entering from `display:none` without any JS:**

Supported in Chrome 117+, Safari 17.5+, Firefox 129+. The correct way to animate dialogs, popovers, and conditionally-rendered elements without Framer Motion's AnimatePresence.

```css
/* Animating a <dialog> or popover that goes display:none → display:block */
dialog {
  opacity: 0;
  transform: scale(0.95) translateY(4px);
}

dialog[open] {
  opacity: 1;
  transform: scale(1) translateY(0);
  /* transition-behavior: allow-discrete lets the transition fire even though
     'display' is a discrete property — without it, the enter animation won't play */
  transition: opacity 200ms ease-out, transform 200ms ease-out,
              display 200ms allow-discrete,
              overlay 200ms allow-discrete; /* overlay = backing-layer participation */
}

/* @starting-style sets where the enter transition starts from (before [open] applies) */
@starting-style {
  dialog[open] {
    opacity: 0;
    transform: scale(0.95) translateY(4px);
  }
}
```

```css
/* Same pattern for a CSS popover (Popover API) */
[popover] { opacity: 0; transform: translateY(-4px); }
[popover]:popover-open {
  opacity: 1;
  transform: translateY(0);
  transition: opacity 150ms ease-out, transform 150ms ease-out,
              display 150ms allow-discrete, overlay 150ms allow-discrete;
}
@starting-style {
  [popover]:popover-open { opacity: 0; transform: translateY(-4px); }
}
```

When to use `@starting-style` vs `AnimatePresence`:
- `@starting-style` = CSS-only enter from `display:none`, no JS, works on native `<dialog>` and `popover` API
- `AnimatePresence` = React tree mounts/unmounts, richer sequencing, cross-platform
- If you already have a `<dialog>` or `popover`, reach for `@starting-style` first — it's zero dependency

**`@property` — typed custom properties that CSS can actually interpolate:**

Without `@property`, CSS transitions on `--custom-vars` snap instead of interpolate. With it, any property with a declared type becomes a first-class animatable value — enabling smooth hue shifts, glow pulses, and gradient morphs with zero JS.

```css
/* Declare types so the browser knows how to interpolate */
@property --hue {
  syntax: '<angle>';
  initial-value: 160deg;
  inherits: false;
}
@property --glow-alpha {
  syntax: '<number>';
  initial-value: 0;
  inherits: false;
}

/* These custom properties now animate smoothly in transitions */
.neon {
  --hue: 160deg;
  --glow-alpha: 0;
  color: hsl(var(--hue) 80% 65%);
  box-shadow: 0 0 20px hsla(var(--hue) 80% 65% / var(--glow-alpha));
  transition: --hue 600ms ease-out, --glow-alpha 300ms ease-out;
}
.neon:hover {
  --hue: 280deg;
  --glow-alpha: 0.7;
}

/* Looping gradient animation using @property — no JS, GPU-composited */
@property --gradient-angle {
  syntax: '<angle>';
  initial-value: 0deg;
  inherits: false;
}
@keyframes rotate-gradient {
  to { --gradient-angle: 360deg; }
}
.gradient-ring {
  background: conic-gradient(from var(--gradient-angle), #0ff, #f0f, #ff0, #0ff);
  animation: rotate-gradient 4s linear infinite;
}
```

Support: Chrome 85+, Safari 16.4+, Firefox 128+. For the phosphor/neon aesthetic, this replaces opacity-only glow animations with true color-shift animations.

**CSS custom properties as per-element keyframe parameters:**

`@property` lets CSS *interpolate* custom vars. But you can also use *plain untyped* custom vars to *parameterize* `@keyframes` — one reusable animation definition, JS-computed stops per element. No `@property` declaration needed; the browser reads the var at each keyframe step.

```css
/* One keyframe that reads --stop-x and --exit-x from the element */
@keyframes cross-screen {
  0%          { transform: translateX(-160px); opacity: 0; }
  20%, 40%    { transform: translateX(var(--stop-x)); opacity: 1; } /* hold at mid-point */
  60%, 100%   { transform: translateX(var(--exit-x)); }
}

.walker {
  animation: cross-screen 15000ms linear forwards;
}
```

```tsx
// React: set CSS vars inline — TypeScript needs the cast
const stopX = `calc(50vw - ${SPRITE_W / 2}px)`  // JS-computed from viewport
const exitX = `calc(84vw - ${SPRITE_W / 2}px)`

<div
  className="walker"
  style={{
    '--stop-x': stopX,
    '--exit-x': exitX,
  } as React.CSSProperties}
/>
```

When to use this vs. JS animation:
- Use when the animation curve/easing is fixed but the stop positions depend on element size or viewport — e.g. centering a sprite at mid-screen, a tooltip that opens toward the nearest edge
- Do NOT use for values that need to smoothly interpolate (use `@property` or Framer Motion for those)
- Combined with `@keyframes` hold frames (same percentage twice) this produces multi-phase animations with JS-computed coordinates and zero runtime JS per frame

Note: Custom vars inside `@keyframes` are resolved at keyframe-matching time (when the animation runs), not at parse time — so the inline style is always in sync, even if the var changes.

**`color-mix()` — dynamic color blending for hover states and theming:**

`color-mix()` blends two colors at a specified percentage, natively in CSS. Use it for hover states, active/pressed states, and tinted overlays without needing Sass/JS. All modern browsers — Chrome 111+, Firefox 113+, Safari 16.2+.

```css
/* Hover that lightens toward white — 15% white mixed into the base */
.btn {
  background: var(--accent, #3b82f6);
  transition: background 150ms ease-out;
}
.btn:hover {
  background: color-mix(in srgb, var(--accent) 85%, white);
}
.btn:active {
  background: color-mix(in srgb, var(--accent) 70%, black);
}

/* Transparent tint — mix with transparent to get a translucent version */
.badge {
  background: color-mix(in srgb, #d4a97a 20%, transparent);
  color: #d4a97a;
}

/* Phosphor green dimmed for subtle text — mix toward the page background */
.dimmed-label {
  color: color-mix(in srgb, #78dc8e 50%, #0a0a0a);
}
```

Combined with `@property` and CSS transitions, `color-mix()` enables smooth color-state animation with zero JS:

```css
@property --mix-amount {
  syntax: '<percentage>';
  inherits: false;
  initial-value: 0%;
}

.card {
  --accent: #d4a97a;
  background: color-mix(in srgb, var(--accent) calc(100% - var(--mix-amount)), #1a1a1a);
  --mix-amount: 0%;
  transition: --mix-amount 200ms ease-out;
}
.card:hover { --mix-amount: 25%; }  /* accent bleeds 25% into dark background on hover */
```

Color space matters: `in srgb` is the default and most predictable. `in oklch` produces perceptually uniform blends (better for hue interpolation, no muddy midpoints):

```css
/* oklch blends through vivid hues rather than the grey midpoint */
.hue-shift { color: color-mix(in oklch, red, blue); /* vivid purple */ }
/* vs srgb  */
.srgb-mid  { color: color-mix(in srgb, red, blue);  /* muddy mauve */ }
```

**`:has()` — parent/ancestor state from child state, no JS needed:**

CSS `:has()` lets a parent element respond to its child's CSS state (focus, checked, open) without JavaScript. Replaces the common pattern of toggling a class on a parent from a JS event listener.

```css
/* Floating label — rises when input is focused or filled */
.field .label {
  transform: translateY(0) scale(1);
  transition: transform 200ms ease-out;
}
.field:has(input:focus) .label,
.field:has(input:not(:placeholder-shown)) .label {
  transform: translateY(-20px) scale(0.8);
}

/* Option card dims when its checkbox is checked */
.option {
  transition: opacity 150ms, transform 150ms ease-out;
}
.option:has(input[type="checkbox"]:checked) {
  opacity: 0.45;
  transform: scale(0.97);
}

/* Nav blurs when a dropdown inside it is expanded */
.nav:has([aria-expanded="true"]) {
  backdrop-filter: blur(8px);
  transition: backdrop-filter 200ms ease-out;
}

/* Sibling: next element after a focused input (e.g. show helper text) */
input:focus + .helper {
  opacity: 1;
  transform: translateY(0);
  transition: opacity 150ms, transform 150ms ease-out;
}
```

Support: Chrome 105+, Safari 15.4+, Firefox 121+. Use `:has()` when the trigger is a CSS-native state (`:focus`, `:checked`, `:placeholder-shown`, `[open]`, `[aria-expanded]`). Fall back to JS/Framer Motion when the state is app-level (React state, URL, async), the animation is sequential, or you need exit animations.

**`text-wrap: balance` — eliminate orphaned last words in multi-line quotes:**

Without it, a quote can end with a single short word on its own line, which looks awkward especially at large type sizes. `balance` re-flows the text so all lines have roughly equal length.

```css
/* Apply to quote text and short headlines — not body copy (too much reflow) */
.quote-text {
  text-wrap: balance;
  /* Limit to ~6 lines — beyond that, the algorithm's performance degrades */
}
```

Support: Chrome 114+, Safari 17.5+, Firefox 121+. No fallback needed — ignored gracefully in older browsers.

When to use vs. `pretty`:
- `text-wrap: balance` — equal line lengths. Best for short display text (quotes, headings, CTAs).
- `text-wrap: pretty` — avoids widows (lone last words). Best for body paragraphs. Chrome 117+.
- `text-wrap: nowrap` — no wrapping. For single-line labels, tags, badges.

**CSS scroll-snap — full-viewport one-item-per-screen (quote viewer, gallery, onboarding):**

```css
/* Container */
.snap-container {
  height: 100dvh;                  /* dvh = dynamic viewport height — handles mobile browser chrome */
  overflow-y: scroll;
  scroll-snap-type: y mandatory;   /* mandatory: always snaps. Use 'proximity' for shorter items */
}

/* Each section */
.snap-item {
  height: 100dvh;
  scroll-snap-align: start;        /* 'center' for items shorter than the viewport */
  scroll-snap-stop: always;        /* prevents fast-fling from skipping items */
}
```

| `scroll-snap-type` value | Behavior |
|--------------------------|----------|
| `y mandatory` | Always snaps — correct for full-height quote viewers, onboarding |
| `y proximity` | Only snaps when near a boundary — better for mixed-height feeds |
| `x mandatory` | Horizontal swipe carousel |

`scroll-snap-stop: always` — without it, a fast swipe skips multiple items. Add it to every snap item when each view is meant to be seen.

`100dvh` vs `100vh`: always use `dvh` in mobile contexts — `vh` includes the browser's retractable toolbar, causing the bottom of the last item to be hidden. `dvh` measures the viewport without it.

**Framer Motion + scroll-snap**: `useScroll` with `offset: ['start start', 'end end']` tracks progress *within* a snapped section — use for per-section enter animations. Don't mix GSAP ScrollTrigger `pin` with CSS scroll-snap — they conflict.

**`scrollsnapchange` / `scrollsnapchanging` — native snap item transition events (Chrome 129+):**

These events fire on the scroll *container* when the snapped item changes. Use them to animate quote/card content in and out without polling `scroll` events.

- `scrollsnapchange` fires once after snapping completes — trigger enter animations here.
- `scrollsnapchanging` fires every frame during the snap — use only for real-time parallax overlays, not state updates (too frequent).

```ts
// Vanilla — toggle .is-active class when snap settles
const container = document.querySelector<HTMLElement>('.snap-container')!

container.addEventListener('scrollsnapchange', (e) => {
  const ev = e as SnapEvent
  document.querySelector('.is-active')?.classList.remove('is-active')
  ev.snapTargetBlock?.classList.add('is-active')
})
```

```css
/* Quote fades up on enter — zero JS animation code */
.snap-item .quote-content {
  opacity: 0;
  transform: translateY(12px);
  transition: opacity 0.3s ease-out, transform 0.3s ease-out;
}
.snap-item.is-active .quote-content {
  opacity: 1;
  transform: none;
}
```

**React pattern** — `useEffect` on a container ref:

```tsx
import { useEffect, useRef, useState } from 'react'

// SnapEvent not yet in TypeScript's dom lib — augment locally
interface SnapEvent extends Event {
  snapTargetBlock: Element | null
  snapTargetInline: Element | null
}

function QuoteViewer({ quotes }: { quotes: Quote[] }) {
  const containerRef = useRef<HTMLDivElement>(null)
  const [activeIndex, setActiveIndex] = useState(0)

  useEffect(() => {
    const el = containerRef.current
    if (!el) return
    const handleSnapChange = (e: Event) => {
      const snap = (e as SnapEvent).snapTargetBlock as HTMLElement | null
      if (snap?.dataset.index !== undefined) {
        setActiveIndex(parseInt(snap.dataset.index, 10))
      }
    }
    el.addEventListener('scrollsnapchange', handleSnapChange)
    return () => el.removeEventListener('scrollsnapchange', handleSnapChange)
  }, [])

  return (
    <div ref={containerRef} className="snap-container">
      {quotes.map((q, i) => (
        <div key={q.id} data-index={i} className={`snap-item${i === activeIndex ? ' is-active' : ''}`}>
          <QuoteCard quote={q} isActive={i === activeIndex} />
        </div>
      ))}
    </div>
  )
}
```

**Cross-browser fallback** — `scrollsnapchange` is Chrome 129+ only; Safari and Firefox use IntersectionObserver instead:

```ts
function observeSnapItems(container: HTMLElement, onActive: (el: Element) => void) {
  if ('onscrollsnapchange' in container) {
    container.addEventListener('scrollsnapchange', (e) => {
      const target = (e as SnapEvent).snapTargetBlock
      if (target) onActive(target)
    })
    return
  }
  // Fallback: IntersectionObserver at 0.6 threshold
  const io = new IntersectionObserver(
    (entries) => entries.filter(e => e.isIntersecting).forEach(e => onActive(e.target)),
    { root: container, threshold: 0.6 }
  )
  container.querySelectorAll('.snap-item').forEach(el => io.observe(el))
}
```

**Next.js App Router** — wrap the snap container in a client component if you read `scrollY` from it; the container element itself can be server-rendered.

**CSS `offset-path` — animate elements along a curved SVG path:**

Use when an element should travel a non-linear path: particles following a data-viz line, a dot tracing a curve, objects moving along a track. Hardware-accelerated via the compositor; the path itself is static CSS.

```css
@keyframes travel {
  to { offset-distance: 100%; }
}

.dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: currentColor;
  position: absolute;

  offset-path: path('M 0,100 C 50,0 150,200 200,100');
  offset-distance: 0%;
  offset-rotate: auto; /* rotates to follow path tangent */

  animation: travel 1.2s ease-in-out forwards;
}
```

`offset-rotate` options:

| Value | Effect |
|-------|--------|
| `auto` | Element's forward face follows the path tangent |
| `auto 90deg` | 90° offset — for a top-pointing arrow on a horizontal path |
| `reverse` | Points backward along the path |
| `0deg` | No rotation — element stays upright regardless of curve |

In React / Framer Motion:
```tsx
import { motion } from 'framer-motion'

<motion.div
  initial={{ offsetDistance: '0%' }}
  animate={{ offsetDistance: '100%' }}
  transition={{ duration: 1.2, ease: 'easeInOut', repeat: Infinity }}
  style={{
    offsetPath: "path('M 0,100 C 50,0 150,200 200,100')",
    offsetRotate: 'auto',
    width: 10,
    height: 10,
    borderRadius: '50%',
    background: 'currentColor',
    position: 'absolute',
  } as React.CSSProperties}
/>
```

With the Web Animations API (imperative, no library):
```ts
const dot = document.querySelector('.dot') as HTMLElement
dot.animate(
  [{ offsetDistance: '0%' }, { offsetDistance: '100%' }],
  { duration: 1200, easing: 'ease-in-out', iterations: Infinity }
)
```

Support: Chrome 79+, Firefox 72+, Safari 15.4+.

`offset-path` vs `@keyframes transform`:
- **`offset-path`**: curved path that can't be described by simple transforms; correct tangent tracking (element "faces" direction of travel).
- **`@keyframes transform`**: straight lines, diagonals, simple arcs; simpler to write; element doesn't rotate to follow the path.
- Never use both on the same element — the results compose in non-obvious ways.

**CSS sprite animation — frame-by-frame characters with `steps()`:**

The right tool for Paper.design sprite sheets, game characters, and any multi-frame illusion without JS. Two approaches:

**Option A: CSS background-position sprite sheet (one image, pure CSS):**

```css
/* Sprite sheet: N frames laid out horizontally, total width = frame-width * N */
/* steps(N) jumps exactly N times — one jump per frame, no interpolation */
@keyframes walk {
  from { background-position: 0px 0px; }
  to   { background-position: calc(-1 * var(--frame-w) * var(--frame-count)) 0px; }
}

.panda {
  --frame-w: 120px;
  --frame-count: 10;
  width: var(--frame-w);
  height: 150px;
  background: url('/panda/walk-sprite.webp') no-repeat 0 0;
  background-size: calc(var(--frame-w) * var(--frame-count)) auto;
  animation: walk 1s steps(var(--frame-count)) infinite;
}
```

`steps(N)` vs `steps(N, end)` vs `steps(N, start)`:
- `steps(N)` / `steps(N, end)` — steps after each interval. Frame 1 shows first, then snaps. Use for sprite walks.
- `steps(N, start)` — steps before each interval. Frame 2 shows immediately. Use when you want the last frame to hold.
- Never use a smooth easing with sprite animation — it would interpolate between frame positions, producing a blur smear.

**Option B: `<img>` frame swap with JS (multi-image, full control):**

Better when frames come from separate files (e.g. Paper.design exports per-frame WebP) or when you need multi-phase sequences (walk → eat → walk → nap):

```tsx
// Preload frames on mount so first swap is instant
const frames = Array.from({ length: 10 }, (_, i) => `/panda/walk-${i + 1}.webp`)

useEffect(() => {
  frames.forEach(src => { const img = new Image(); img.src = src })
}, [])

// Drive frame index with requestAnimationFrame or setInterval
const [frameIdx, setFrameIdx] = useState(0)
const FRAME_MS = 150

useEffect(() => {
  const id = setInterval(() => {
    setFrameIdx(i => (i + 1) % frames.length)
  }, FRAME_MS)
  return () => clearInterval(id)
}, [frames.length])

return <img src={frames[frameIdx]} style={{ imageRendering: 'pixelated' }} />
```

**Multi-phase CSS keyframe timeline** — walk → eat → walk → nap using `animation-delay` and percentage holds:

```css
/* The cross-screen position and the frame sequence are two separate animations on two elements */

/* Outer: cross-screen travel */
@keyframes walk-across {
  0%   { transform: translateX(-20vw); }
  30%  { transform: translateX(45vw); }  /* arrive mid-screen */
  62%  { transform: translateX(45vw); }  /* hold: eating phase */
  84%  { transform: translateX(80vw); }  /* walk-on stop */
  100% { transform: translateX(105vw); } /* exit right */
}

/* Inner: control which frame set is active via JS, keyed to animation progress */
/* Check (currentTime / totalDuration) in a requestAnimationFrame loop to switch frame sets */
```

Tracking phase progress in JS:
```tsx
// Attach a Web Animations API animation to read its progress
const anim = el.current?.getAnimations()[0]
const checkPhase = () => {
  if (!anim) return
  const progress = (anim.currentTime as number) / (anim.effect?.getTiming().duration as number)
  if (progress < 0.30) setPhase('walk-in')
  else if (progress < 0.62) setPhase('eat')
  else if (progress < 0.84) setPhase('walk-on')
  else setPhase('nap')
  requestAnimationFrame(checkPhase)
}
```

**Paper.design → WebP sprite build script (Node.js):**

Paper exports a sprite sheet SVG (one large canvas, N frames in a grid). To convert to per-frame WebP for `<img>` swap:

```mjs
// scripts/build-panda.mjs — slice a Paper sprite sheet into per-frame WebP files
// Usage: node scripts/build-panda.mjs
import { createCanvas, loadImage } from 'canvas'
import { writeFileSync } from 'fs'

const COLS = 5, ROWS = 2, FRAME_W = 440, FRAME_H = 560

async function sliceSheet(srcPath, outDir, prefix) {
  const img = await loadImage(srcPath)
  const frameCount = COLS * ROWS
  for (let i = 0; i < frameCount; i++) {
    const col = i % COLS, row = Math.floor(i / COLS)
    const canvas = createCanvas(FRAME_W, FRAME_H)
    const ctx = canvas.getContext('2d')
    // Baseline each frame onto a shared canvas size — prevents height jitter between frames
    ctx.drawImage(img, col * FRAME_W, row * FRAME_H, FRAME_W, FRAME_H, 0, 0, FRAME_W, FRAME_H)
    writeFileSync(`${outDir}/${prefix}-${i + 1}.webp`, canvas.toBuffer('image/webp', { quality: 0.92 }))
  }
}

await sliceSheet('scripts/panda-sheet.png', 'public/panda', 'walk')
```

Rules:
- **Always baseline onto a fixed canvas** — don't clip to the figure's bounding box. Variable heights cause the character to jump vertically between frames.
- **WebP > PNG** for sprite frames — typically 50–70% smaller with identical quality at >0.9 quality.
- **Preload all frames on mount** — a brief `useEffect` that creates `new Image()` for each src warms the browser cache so frame swaps never flicker.
- **`imageRendering: 'pixelated'`** (CSS) — only if the frames are pixel art. For vector-exported Paper frames, omit it.
- **`sessionStorage`** — for once-per-session splash animations, gate behind `sessionStorage.getItem('seen-splash')` so it doesn't replay on every navigation.

### Next.js App Router — animation constraints

Every Framer Motion, Reanimated, or motion-hook call requires a client component. In Next.js App Router:

- Mark any file using `motion.*`, `AnimatePresence`, `useAnimate`, `useMotionValue` with `'use client'` at the top — the build will fail or silently break otherwise.
- `AnimatePresence` for **page transitions** must live in a client component that wraps the route segment — put it in a dedicated `<LayoutClient>` component imported by your server `layout.tsx`:

```tsx
// app/layout-client.tsx
'use client'
import { AnimatePresence, motion } from 'framer-motion'
import { usePathname } from 'next/navigation'

export function LayoutClient({ children }: { children: React.ReactNode }) {
  const key = usePathname()
  return (
    <AnimatePresence mode="wait">
      <motion.div key={key} initial={{ opacity: 0 }} animate={{ opacity: 1 }}
        exit={{ opacity: 0 }} transition={{ duration: 0.2 }}>
        {children}
      </motion.div>
    </AnimatePresence>
  )
}

// app/layout.tsx (Server Component — fine to import from here)
import { LayoutClient } from './layout-client'
export default function RootLayout({ children }) {
  return <html><body><LayoutClient>{children}</LayoutClient></body></html>
}
```

- **Prefer View Transitions API** (native, no JS overhead) for cross-route morphs — see the View Transitions section below. Reserve Framer Motion `AnimatePresence` for within-route show/hide.
- **`motion.div layout` + RSC**: if a component uses the `layout` prop and its parent is a Server Component, hydration mismatches can occur. Keep layout-animated trees entirely inside client components.

**`template.tsx` — the correct App Router page-enter animation (Framer Motion):**

`layout.tsx` reuses the same component instance across navigations — React reconciles its `children` diff, so `AnimatePresence` on a `key={pathname}` div inside a layout fires inconsistently and exit animations rarely complete before the new page loads. The correct tool is `template.tsx`: Next.js creates a *new instance* on every navigation, so `initial` always fires on enter. No `AnimatePresence`, no `usePathname`, no `key` prop needed.

```tsx
// app/template.tsx
'use client'
import { motion } from 'framer-motion'

export default function Template({ children }: { children: React.ReactNode }) {
  return (
    <motion.div
      initial={{ opacity: 0, y: 8 }}
      animate={{ opacity: 1, y: 0 }}
      transition={{ duration: 0.2, ease: 'easeOut' }}
    >
      {children}
    </motion.div>
  )
}
```

The `exit` prop in `template.tsx` does not reliably fire — Next.js unmounts the template immediately when the new route renders. For exit animations use the View Transitions API instead (it handles both entry and exit natively via CSS).

| | `layout.tsx` + AnimatePresence | `template.tsx` | View Transitions API |
|---|---|---|---|
| Enter animation | Unreliable | Yes — always fires | Yes |
| Exit animation | Often cut off | No | Yes |
| Shared-element morph | With layoutId | No | Yes (view-transition-name) |
| JS overhead | Yes | Yes | Zero |
| Use for | Persistent UI (nav, sidebar) | Simple page fades | Full route transitions |

---

### View Transitions API (web — zero-JS cross-route morphs)

The native browser API for animating between page states. In Next.js 15.1+, it's the right tool for route changes and shared-element morphs — no JS animation library needed. The browser snapshots the old and new state, then cross-fades them (or runs any CSS animation you specify).

**Enable in Next.js 15:**

```tsx
// next.config.ts
const config: NextConfig = { experimental: { viewTransition: true } }
```

```tsx
// next/link with viewTransition prop (Next.js 15.1+)
import Link from 'next/link'
<Link href="/books/123" viewTransition>Book title</Link>

// Or trigger programmatically:
import { useRouter } from 'next/navigation'
const router = useRouter()
const navigate = (href: string) => {
  if (!document.startViewTransition) { router.push(href); return }
  document.startViewTransition(() => router.push(href))
}
```

**Default behavior:** cross-fade between old and new page. Override with CSS:

```css
/* Slide in from right, slide old out to left */
@keyframes slide-in-right { from { transform: translateX(100%) } }
@keyframes slide-out-left  { to   { transform: translateX(-30%) } }

::view-transition-old(root) { animation: 300ms ease-in  both slide-out-left; }
::view-transition-new(root) { animation: 300ms ease-out both slide-in-right; }
```

**Named transitions — shared element morph:**

Give matching elements the same `view-transition-name` on both source and destination. The browser morphs position, size, and shape between them automatically.

```tsx
// Source page (e.g. book list card)
<img src={book.coverUrl} style={{ viewTransitionName: `book-cover-${book.id}` }} />
<h2 style={{ viewTransitionName: `book-title-${book.id}` }}>{book.title}</h2>

// Destination page (e.g. book detail) — same names, different size/position
<img src={book.coverUrl} style={{ viewTransitionName: `book-cover-${book.id}` }} />
<h1 style={{ viewTransitionName: `book-title-${book.id}` }}>{book.title}</h1>
```

The browser takes a screenshot of each named element's old bounds and new bounds, then interpolates between them — the cover smoothly grows from its card size to its hero size. No JS needed for the position/size animation.

```css
/* Optional: customize the cross-fade timing on the morph */
::view-transition-old(book-cover-123) { animation-duration: 250ms; animation-timing-function: ease-in; }
::view-transition-new(book-cover-123) { animation-duration: 350ms; animation-timing-function: ease-out; }
```

**Rules:**
- `view-transition-name` must be unique per page — two elements sharing a name on the same page is undefined behavior.
- Dynamic names in React: use inline style `viewTransitionName: \`book-${id}\`` directly — string template literals in style props work fine.
- Named transitions only morph when the same name appears on BOTH pages. If only one side has it, that element cross-fades independently of the root transition.
- `position: fixed` elements (sticky headers, overlays): give them a `view-transition-name` (e.g. `nav`) to exclude them from the root page cross-fade. Without it, they flash/ghost as part of the root snapshot.
- `@media (prefers-reduced-motion: reduce)` disables view transitions in supporting browsers automatically — no extra code needed.
- Does not work in Firefox without the flag as of late 2026; always provide a fallback: `if (!document.startViewTransition) router.push(href)`.

**View Transitions vs AnimatePresence:**

| Use View Transitions | Use AnimatePresence |
|---------------------|---------------------|
| Route change (page → page) | Component mount/unmount within a page |
| Shared-element morph between routes | Exit animation of a modal/sheet/popover |
| Hero image expansion across routes | Complex sequenced show/hide |
| Zero-dep page slide / cross-fade | React-tree-managed visibility |

---

### Framer Motion (React)

> **Package note (2024+):** Framer Motion was rebranded to **Motion** (npm package: `motion`). For new projects:
> ```bash
> npm install motion
> ```
> New import path: `import { motion, AnimatePresence } from 'motion/react'`
> `LazyMotion` / `m.*` also live at `'motion/react'`.
> The `framer-motion` package is kept in sync as a backwards-compatible alias — **existing codebases don't need to change**. All examples in this skill use `framer-motion` for readability; swap the import for new projects.

```tsx
import { motion, AnimatePresence } from 'framer-motion'

// Mount animation
<motion.div initial={{ opacity: 0, y: 12 }} animate={{ opacity: 1, y: 0 }}
  transition={{ duration: 0.3, ease: 'easeOut' }} />

// Exit animation (needs AnimatePresence wrapper)
<AnimatePresence>
  {show && <motion.div exit={{ opacity: 0, scale: 0.95 }} />}
</AnimatePresence>

// Layout animation (auto-animates position/size changes)
<motion.div layout />

// Stagger children
const container = { animate: { transition: { staggerChildren: 0.05 } } }
const item = { initial: { opacity: 0, y: 8 }, animate: { opacity: 1, y: 0 } }

// Spring
transition={{ type: 'spring', stiffness: 400, damping: 30 }}

// useAnimate for imperative sequences
const [scope, animate] = useAnimate()
await animate(scope.current, { x: 100 }, { duration: 0.3 })
await animate(scope.current, { rotate: 360 })
```

**`useScroll` + `useTransform` — scroll-linked values in React (web):**

The primary Framer Motion pattern for scroll-driven animations. Two flavors: page scroll (window) and element scroll (element entering/leaving viewport).

```tsx
import { useScroll, useTransform, motion } from 'framer-motion'
import { useRef } from 'react'

// 1. Page-level (window scroll) — hero fades/slides as you scroll down
function Hero() {
  const { scrollY } = useScroll()
  const opacity = useTransform(scrollY, [0, 300], [1, 0])
  const y       = useTransform(scrollY, [0, 300], [0, -40])

  return <motion.section style={{ opacity, y }}>{/* … */}</motion.section>
}

// 2. Element-relative — value tracks where the element sits in the viewport
function ParallaxCard() {
  const ref = useRef<HTMLDivElement>(null)
  const { scrollYProgress } = useScroll({
    target: ref,
    // [when tracking starts, when tracking ends] — here: bottom enters viewport → top leaves
    offset: ['start end', 'end start'],
  })
  // scrollYProgress is 0 when bottom enters viewport, 1 when top leaves
  const scale   = useTransform(scrollYProgress, [0, 0.5, 1], [0.9, 1, 0.9])
  const opacity = useTransform(scrollYProgress, [0, 0.2, 0.8, 1], [0, 1, 1, 0])

  return <motion.div ref={ref} style={{ scale, opacity }}>{/* … */}</motion.div>
}

// 3. Smooth scroll velocity (spring the output for a trailing/elastic feel)
import { useSpring } from 'framer-motion'

const { scrollYProgress } = useScroll({ target: ref, offset: ['start end', 'end start'] })
const smoothProgress = useSpring(scrollYProgress, { stiffness: 100, damping: 30, restDelta: 0.001 })
const y = useTransform(smoothProgress, [0, 1], ['-10%', '10%']) // parallax layer
```

`useTransform` multi-stop (same as CSS `@keyframes`):
```tsx
const scale = useTransform(scrollYProgress, [0, 0.3, 0.7, 1], [0.8, 1, 1, 0.8])
// Input must be monotonically increasing. Output can go up or down freely.
```

`offset` values — a pair of strings `[whenToStart, whenToEnd]`:
- `'start start'` — element top reaches viewport top
- `'start end'` — element top reaches viewport bottom (element bottom-edge entering)
- `'end start'` — element bottom reaches viewport top (element fully gone)
- `'end end'` — element bottom reaches viewport bottom

When to use `useScroll` vs GSAP ScrollTrigger:
- `useScroll` — React-native, no extra dep, composable with other motion hooks. Preferred in Next.js App Router.
- GSAP ScrollTrigger — richer controls (scrub, pin, snap, markers), better for pinned sections and complex multi-element timelines.

**`whileInView` + `viewport` prop — declarative scroll-entrance animations:**

The simplest Framer Motion scroll pattern. No hooks, no refs — just a prop. Activates while the element is visible; `viewport.once: true` turns it into a one-shot entrance (the correct default for almost all scroll reveals).

```tsx
import { motion } from 'framer-motion'

// One-shot entrance — animates in when visible, stays there on scroll-back
<motion.div
  initial={{ opacity: 0, y: 16 }}
  whileInView={{ opacity: 1, y: 0 }}
  viewport={{ once: true }}
  transition={{ duration: 0.4, ease: 'easeOut' }}
/>

// Stagger a list — variants let children inherit timing automatically
const containerVariants = {
  hidden: {},
  visible: { transition: { staggerChildren: 0.06, delayChildren: 0.05 } },
}
const itemVariants = {
  hidden: { opacity: 0, y: 12 },
  visible: { opacity: 1, y: 0, transition: { duration: 0.35, ease: 'easeOut' } },
}

<motion.ul
  variants={containerVariants}
  initial="hidden"
  whileInView="visible"
  viewport={{ once: true }}
>
  {items.map(item => (
    <motion.li key={item.id} variants={itemVariants}>{item.text}</motion.li>
  ))}
</motion.ul>
```

`viewport` options:

| Option | Default | Effect |
|--------|---------|--------|
| `once` | `false` | `true` = fire once only; element stays in `whileInView` state permanently after first entry. Use for almost all scroll reveals — re-animating on scroll-back is distracting. |
| `amount` | `'some'` | How much must be visible: `0.3` = 30%, `'some'` = any pixel, `'all'` = fully visible. |
| `margin` | `'0px'` | Like `rootMargin` on IntersectionObserver — `'-80px'` fires 80px before the element fully enters, so the animation is already running when the element becomes visible. |

```tsx
// 40% visible, fires once, triggered 60px before entering
<motion.div
  initial={{ opacity: 0, scale: 0.96 }}
  whileInView={{ opacity: 1, scale: 1 }}
  viewport={{ once: true, amount: 0.4, margin: '-60px' }}
  transition={{ type: 'spring', stiffness: 300, damping: 30 }}
/>
```

`whileInView` vs `useInView`:
- `whileInView` — declarative, zero extra code. Use for entrance animations on single elements or staggered lists.
- `useInView` — use when visibility gates JS logic (analytics, timers) or when `animate` depends on visibility + other state.

**`useMotionTemplate` — cursor-tracking glow/spotlight (phosphor aesthetic):**

Builds a CSS string from motion values. The key primitive for spotlight effects, glow halos, and gradient-follows-cursor — all without re-rendering on every mouse move.

```tsx
import { useMotionValue, useMotionTemplate, motion } from 'framer-motion'

// Spotlight card — radial glow follows cursor inside the card
function SpotlightCard({ children }: { children: React.ReactNode }) {
  const mouseX = useMotionValue(0)
  const mouseY = useMotionValue(0)

  const handleMouseMove = (e: React.MouseEvent<HTMLDivElement>) => {
    const { left, top } = e.currentTarget.getBoundingClientRect()
    mouseX.set(e.clientX - left)
    mouseY.set(e.clientY - top)
  }

  // Builds: "radial-gradient(300px circle at Xpx Ypx, ...)"
  // Re-evaluates on every motion value change, not on React render
  const spotlight = useMotionTemplate`radial-gradient(300px circle at ${mouseX}px ${mouseY}px, rgba(255,255,255,0.07), transparent 80%)`
  const border    = useMotionTemplate`radial-gradient(200px circle at ${mouseX}px ${mouseY}px, rgba(255,255,255,0.18), transparent 70%)`

  return (
    <div className="relative" onMouseMove={handleMouseMove}>
      {/* Border glow — sits under the card */}
      <motion.div
        className="absolute inset-0 rounded-xl opacity-0 group-hover:opacity-100 transition-opacity"
        style={{ background: border, padding: '1px' }}
      />
      {/* Spotlight overlay — multiply over dark card */}
      <motion.div
        className="absolute inset-0 rounded-xl pointer-events-none"
        style={{ background: spotlight }}
      />
      <div className="relative z-10">{children}</div>
    </div>
  )
}
```

**Neon glow that reacts to mouse position** — driven by distance from center:

```tsx
import { useMotionValue, useTransform, useMotionTemplate, motion } from 'framer-motion'

function NeonButton({ children }: { children: React.ReactNode }) {
  const mouseX = useMotionValue(0)
  const mouseY = useMotionValue(0)

  // Distance from center → glow intensity (0 at edge, 1 at center)
  const handleMouseMove = (e: React.MouseEvent<HTMLButtonElement>) => {
    const rect = e.currentTarget.getBoundingClientRect()
    const cx = rect.left + rect.width / 2
    const cy = rect.top + rect.height / 2
    mouseX.set((e.clientX - cx) / (rect.width / 2))   // -1 to 1
    mouseY.set((e.clientY - cy) / (rect.height / 2))
  }

  const distance = useTransform([mouseX, mouseY], ([x, y]) => {
    const d = Math.sqrt((x as number) ** 2 + (y as number) ** 2)
    return Math.max(0, 1 - d) // 1 = dead center, 0 = edge
  })

  const glowAlpha  = useTransform(distance, [0, 1], [0.3, 0.85])
  const glowRadius = useTransform(distance, [0, 1], [12, 28])

  const boxShadow = useMotionTemplate`0 0 ${glowRadius}px rgba(120,220,180,${glowAlpha})`

  return (
    <motion.button
      onMouseMove={handleMouseMove}
      onMouseLeave={() => { mouseX.set(0); mouseY.set(0) }}
      style={{ boxShadow }}
      className="px-6 py-2 font-mono text-sm text-zinc-100 bg-zinc-900 border border-zinc-700 rounded"
    >
      {children}
    </motion.button>
  )
}
```

Rules:
- `useMotionTemplate` accepts a template literal with motion values interpolated in — it re-evaluates on the UI thread, no React re-render.
- Use it for anything that builds a CSS string from animated values: `box-shadow`, `background`, `clip-path`, `filter`, `text-shadow`.
- Always `set(0)` on `onMouseLeave` to reset to resting state, or use `useSpring` to ease back: `const springX = useSpring(mouseX, { stiffness: 80, damping: 15 })`.
- Works at 60fps even with complex CSS string templates — the motion value system batches writes between frames.
- Pair with `@property` (CSS) or `useMotionValue` + `interpolateColor` for color-interpolating glows — `rgba()` strings don't interpolate through CSS transitions but motion values do.

**`useMotionValue` + `set()` vs React state — the performance reason:**

```tsx
// Wrong: React state re-renders on every mousemove
const [xy, setXY] = useState({ x: 0, y: 0 }) // renders 60× per second = expensive

// Right: motion value updates outside React's render cycle
const x = useMotionValue(0)
const y = useMotionValue(0)
// set() never triggers a React render; only motion.div reads it
```

**`AnimatePresence` `mode` — pick the right one:**

```tsx
// sync (default) — enter and exit run at the same time; layout may shift
<AnimatePresence>...</AnimatePresence>

// wait — exit completes before enter starts; no overlap, no layout shift
<AnimatePresence mode="wait">...</AnimatePresence>

// popLayout — exiting element is immediately removed from layout flow (display:none-like)
// so the entering element pops into its final position without pushing things around
<AnimatePresence mode="popLayout">...</AnimatePresence>
```

| `mode` | Use when |
|--------|---------|
| `sync` (default) | elements don't overlap and layout doesn't shift |
| `wait` | one element must fully exit before the next enters (e.g. tab content swap, route change) |
| `popLayout` | rapidly-cycling counters, badges, notification numbers — exit leaves layout immediately so enter pops clean |

Countdown timers, scores, and live-updating numbers should use `mode="popLayout"`. Text or content that needs a clean handoff uses `mode="wait"`.

### `layoutId` — Shared Element Morphing

`layoutId` is Framer Motion's "magic move": two `motion.div` elements anywhere in the React tree share the same `layoutId`, and Framer automatically animates between their positions and sizes when one mounts and the other unmounts. The classic use cases are card → detail expand, list item → hero, and active tab indicator pills.

```tsx
// Pattern: card list → full-screen detail overlay
// Both the card and the overlay use the SAME layoutId strings.

function CardList({ items, onSelect }) {
  return items.map(item => (
    <motion.div
      key={item.id}
      layoutId={`card-${item.id}`}         // ← the morph anchor
      onClick={() => onSelect(item)}
      className="card"
    >
      <motion.h2 layoutId={`title-${item.id}`}>{item.title}</motion.h2>
      <motion.img layoutId={`img-${item.id}`} src={item.img} />
    </motion.div>
  ))
}

function DetailOverlay({ item, onClose }) {
  return (
    <motion.div
      layoutId={`card-${item.id}`}         // ← same string — Framer morphs between them
      className="detail-overlay"
      onClick={onClose}
    >
      <motion.h2 layoutId={`title-${item.id}`}>{item.title}</motion.h2>
      <motion.img layoutId={`img-${item.id}`} src={item.img} />
      <p>{item.description}</p>
    </motion.div>
  )
}

// Parent — controls which is rendered:
function Gallery() {
  const [selected, setSelected] = useState(null)

  return (
    <>
      <CardList items={items} onSelect={setSelected} />

      <AnimatePresence>
        {selected && (
          <DetailOverlay item={selected} onClose={() => setSelected(null)} />
        )}
      </AnimatePresence>
    </>
  )
}
```

Key rules:
- `layoutId` values must be unique across the ENTIRE React tree at the same time — make them namespaced: `` `card-${id}` `` not just `"card"`.
- If the two elements are in different React subtrees (different portals, route segments), wrap both in `<LayoutGroup id="gallery">` from `framer-motion` so Framer can find the pair.
- The two elements can have completely different `className`, `style`, and children — Framer interpolates between them. Shared child elements with their own `layoutId` morph independently (title, image).
- The `transition` prop on the `layoutId` element controls the morph spring. Default is a good spring; override with `transition={{ type: 'spring', stiffness: 300, damping: 30 }}`.
- Add `style={{ originX: 0, originY: 0 }}` to the card if it should expand from its own corner rather than the center.
- Combine with `mode="wait"` in `AnimatePresence` only when you also want a fade (usually unnecessary — the morph itself implies the transition).

```tsx
// Simpler: active indicator pill (tab bar / segment control)
function Tabs({ tabs }) {
  const [active, setActive] = useState(tabs[0].id)

  return (
    <div className="tabs">
      {tabs.map(tab => (
        <button key={tab.id} onClick={() => setActive(tab.id)} className="tab-btn">
          {active === tab.id && (
            <motion.span
              layoutId="tab-pill"          // only ONE instance rendered at a time
              className="tab-pill"
              transition={{ type: 'spring', stiffness: 400, damping: 30 }}
            />
          )}
          {tab.label}
        </button>
      ))}
    </div>
  )
}
```

Decision table:
| Pattern | Tool |
|---------|------|
| Card list → full-screen detail | `layoutId` on card + child elements |
| Tab / segment active indicator | `layoutId` on the pill span, one instance |
| Image gallery → lightbox | `layoutId` on `motion.img` |
| Accordion item → expanded card | `layoutId` on the container, `layout` on children |
| Route A → route B shared element | `layoutId` + `LayoutGroup` across routes |

### Lenis Smooth Scroll + Framer Motion `useScroll`

Native browser scroll is not smooth — it steps discretely, which makes scroll-linked Framer Motion animations stutter on fast machines and on Safari. **Lenis** fixes this: it intercepts native scroll, runs a lerp/spring physics loop, and emits a smooth, interpolated scroll position that `useScroll` reads correctly.

**Install:**
```bash
npm install lenis
```

**Next.js App Router setup — one `ReactLenis` provider wraps the layout:**

```tsx
// app/layout-client.tsx
'use client'
import { ReactLenis } from 'lenis/react'
import type { ReactNode } from 'react'

export function SmoothScrollProvider({ children }: { children: ReactNode }) {
  return (
    <ReactLenis root options={{ lerp: 0.1, duration: 1.2, smoothWheel: true }}>
      {children}
    </ReactLenis>
  )
}

// app/layout.tsx (Server Component)
import { SmoothScrollProvider } from './layout-client'

export default function RootLayout({ children }: { children: ReactNode }) {
  return (
    <html lang="en">
      <body>
        <SmoothScrollProvider>{children}</SmoothScrollProvider>
      </body>
    </html>
  )
}
```

**Framer Motion `useScroll` works immediately once Lenis is installed** — no extra wiring needed. Lenis patches the native scroll API; Framer Motion reads `window.scrollY` as usual but now gets smooth values.

**Key Lenis options:**

| Option | Default | Effect |
|--------|---------|--------|
| `lerp` | `0.1` | Smoothing factor (0–1). Lower = smoother, more lag. `0.08`–`0.12` is the sweet spot. |
| `duration` | `1.2` | Alternative to `lerp` — total scroll animation time in seconds. Use one or the other. |
| `smoothWheel` | `true` | Smooth mouse wheel. Disable if the page uses native scroll-snap (`scroll-snap-type`). |
| `syncTouch` | `false` | Apply smooth to touch. Usually leave `false` — native iOS momentum is already good. |
| `easing` | `(t) => Math.min(1, 1.001 - Math.pow(2, -10 * t))` | The interpolation curve. Leave default unless customizing for brand feel. |

**Lenis + CSS scroll-snap conflict** — do NOT use Lenis `smoothWheel: true` on containers that use `scroll-snap-type: y mandatory`. They fight over the scroll position and produce jank. Disable Lenis for those containers:

```tsx
// Snap container — tell Lenis to ignore it
<div data-lenis-prevent>
  <div className="snap-item h-screen">…</div>
  <div className="snap-item h-screen">…</div>
</div>
```

`data-lenis-prevent` opts the element out of Lenis entirely; native snap behavior is preserved.

**Access the Lenis instance imperatively (e.g. scroll-to-top on route change):**

```tsx
'use client'
import { useLenis } from 'lenis/react'
import { usePathname } from 'next/navigation'
import { useEffect } from 'react'

export function ScrollToTopOnNavigate() {
  const lenis = useLenis()
  const pathname = usePathname()

  useEffect(() => {
    lenis?.scrollTo(0, { immediate: true })
  }, [pathname, lenis])

  return null
}
// Mount once inside SmoothScrollProvider — scroll snaps to top on every route change
```

**`lenis.scrollTo()` — programmatic smooth scroll:**

```tsx
lenis?.scrollTo('#section-id', { duration: 1.2, easing: (t) => t * (2 - t) })
lenis?.scrollTo(targetEl, { offset: -80, duration: 0.8 }) // -80 for sticky header height
lenis?.scrollTo(0, { immediate: true })                   // instant jump (route change)
```

**Does not work with Lenis:**
- GSAP ScrollTrigger `pin` — Lenis scroll position and GSAP's pin conflict. If using pinned sections, use GSAP ScrollSmoother instead of Lenis.
- `scroll-snap-type: mandatory` containers (use `data-lenis-prevent`).
- `position: sticky` on Safari with Lenis `syncTouch: true` — leave touch native.

**Lenis + GSAP ScrollTrigger (non-pinned):**

Lenis intercepts native scroll events, so ScrollTrigger misses them. Wire them by passing Lenis's raf into GSAP's ticker and updating ScrollTrigger on each scroll event:

```ts
import gsap from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'
import Lenis from 'lenis'

gsap.registerPlugin(ScrollTrigger)

const lenis = new Lenis({ autoRaf: false }) // disable Lenis's own raf loop

lenis.on('scroll', ScrollTrigger.update)    // push scroll pos to ScrollTrigger each frame

gsap.ticker.add((time) => lenis.raf(time * 1000)) // GSAP drives the loop
gsap.ticker.lagSmoothing(0)                       // prevent GSAP catching up after tab focus
```

For React/Next.js using the `ReactLenis` provider, `autoRaf: false` conflicts with the provider's own loop. Instead, wire via `useLenis` callback inside any component that uses ScrollTrigger:

```tsx
import { useLenis } from 'lenis/react'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

// Mount once inside SmoothScrollProvider
function LenisScrollTriggerSync() {
  useLenis(() => { ScrollTrigger.update() })
  return null
}
```

`useLenis` fires on every Lenis tick — calling `ScrollTrigger.update()` there keeps trigger progress in sync with smooth scroll position. Without this, GSAP ScrollTrigger animations stutter or fire at wrong scroll positions.

**`LazyMotion` — reduce the Framer Motion bundle in Next.js:**

The default `motion.*` import includes everything (~35KB gzip). For production Next.js, use `LazyMotion` + the `m` primitive to ship only what the page needs.

```tsx
// app/layout-client.tsx — wrap the app once
'use client'
import { LazyMotion, m } from 'framer-motion'

// Async-load features for the smallest possible initial JS
const loadFeatures = () => import('framer-motion').then(r => r.domAnimation)

export function MotionProvider({ children }: { children: React.ReactNode }) {
  return (
    <LazyMotion features={loadFeatures} strict>
      {children}
    </LazyMotion>
  )
}
// strict: throws in dev if motion.div is imported instead of m.div — prevents accidental full-bundle imports
```

```tsx
// In components: m.div instead of motion.div (drop-in replacement)
import { m } from 'framer-motion'
import { AnimatePresence } from 'framer-motion'  // AnimatePresence stays a normal import

<m.div initial={{ opacity: 0 }} animate={{ opacity: 1 }} transition={{ duration: 0.3 }} />
```

| Import | Gzip | Includes |
|--------|------|---------|
| `motion.div` (no LazyMotion) | ~35KB | everything |
| `m.div` + `domAnimation` | ~18KB | transitions, keyframes, gestures, scroll |
| `m.div` + `domMax` | ~27KB | + layout animations, `layoutId`, drag |

Key rule: **`layoutId` requires `domMax`** — it's excluded from `domAnimation`. If you use shared-element morphs, use `domMax` instead.

**`MotionConfig` — set default transitions for an entire subtree:**

`MotionConfig` injects a default `transition` into every `motion.*` or `m.*` element below it in the tree. Use it to avoid repeating the same spring config on every component, making the whole app feel consistent without prop-drilling.

```tsx
import { MotionConfig } from 'framer-motion'

// Set once at layout level — every motion.div below inherits this spring
function AppLayout({ children }: { children: React.ReactNode }) {
  return (
    <MotionConfig transition={{ type: 'spring', stiffness: 300, damping: 25 }}>
      {children}
    </MotionConfig>
  )
}

// A component can still override per-element:
<motion.div
  animate={{ scale: 1.05 }}
  transition={{ duration: 0.15 }}  // overrides MotionConfig for this one element
/>

// Global reduced-motion — swap to instant for the whole app:
const isReduced = useReducedMotion()
<MotionConfig
  transition={isReduced ? { duration: 0 } : { type: 'spring', stiffness: 300, damping: 25 }}
>
  {children}
</MotionConfig>

// Or use the built-in reducedMotion prop — no hook needed:
<MotionConfig reducedMotion="user">  {/* respects OS preference across the entire tree */}
  {children}
</MotionConfig>
```

Rules:
- `MotionConfig` is the right way to encode a brand's spring "feel" — don't repeat `transition={{ type: 'spring', ... }}` on every component.
- A `transition` prop on a `motion.div` overrides the `MotionConfig` for that element only.
- Nesting `MotionConfig` is supported — the nearest ancestor wins.
- `reducedMotion="user"` is the simplest whole-app reduced motion gate. Replaces per-component `useReducedMotion()` checks for simple cases. Use `"always"` for screenshot/testing contexts.
- For `LazyMotion` users: `MotionConfig` imports from `framer-motion` (not `m.*`) — unchanged.

**`AnimatePresence initial={false}` — skip mount animations on the first render:**

Without `initial={false}`, every child visible when `AnimatePresence` first mounts plays its `initial → animate` transition on page load. A list of 20 items all flies in simultaneously — usually not the intent. `initial={false}` treats already-mounted children as already-animated; only items added *after* the initial render animate in.

```tsx
// Without initial={false}: ALL items animate in on page load (usually wrong for lists)
<AnimatePresence>
  {items.map(item => (
    <motion.li key={item.id} initial={{ opacity: 0, y: 6 }} animate={{ opacity: 1, y: 0 }} exit={{ opacity: 0 }} />
  ))}
</AnimatePresence>

// With initial={false}: items on first render appear instantly;
// only items added later animate in — correct for toasts, live lists, notification feeds
<AnimatePresence initial={false}>
  {items.map(item => (
    <motion.li key={item.id} initial={{ opacity: 0, y: 6 }} animate={{ opacity: 1, y: 0 }} exit={{ opacity: 0 }} />
  ))}
</AnimatePresence>
```

When to use `initial={false}`:
- Server-rendered or pre-populated lists where the items exist on load
- Toast / notification lists — existing toasts should not re-animate when the component mounts
- Tab content already populated before `AnimatePresence` mounts
- Any case where "animate in" should mean "appeared *after* I started watching"

When to leave `initial` at default:
- A dialog that conditionally renders: its first appearance IS the mount event you want to animate
- Onboarding / splash flows where the first-render animation is intentional

---

### GSAP (complex web timelines)

```js
import gsap from 'gsap'
import ScrollTrigger from 'gsap/ScrollTrigger'
gsap.registerPlugin(ScrollTrigger)

// Timeline
const tl = gsap.timeline({ defaults: { ease: 'power2.out', duration: 0.4 } })
tl.from('.hero-title', { y: 40, opacity: 0 })
  .from('.hero-sub', { y: 20, opacity: 0 }, '-=0.2')
  .from('.hero-cta', { scale: 0.9, opacity: 0 }, '-=0.1')

// Stagger
gsap.from('.card', { y: 30, opacity: 0, stagger: 0.08, ease: 'power2.out' })

// ScrollTrigger
gsap.from('.section', {
  opacity: 0, y: 60,
  scrollTrigger: { trigger: '.section', start: 'top 80%', end: 'top 40%', scrub: 1 }
})

// Text split
gsap.from(chars, { opacity: 0, y: '100%', stagger: 0.03, ease: 'power3.out' })
```

### Reanimated 3 (Expo / React Native)

> **Reanimated 4 note (check `package.json` first):** v4 is New-Architecture-only and moves worklet runtime into `react-native-worklets` (Babel plugin becomes `react-native-worklets/plugin`, listed last). The shared-value / `useAnimatedStyle` / `withSpring` API below is unchanged. Differences: `runOnJS(fn)(x)` → `scheduleOnRN(fn, x)` and `runOnUI` → `scheduleOnUI` (both from `react-native-worklets`; the old names are deprecated, not gone, in early 4.x). v4 also adds CSS-style `transitionProperty` / `animationName` props on `Animated.View` for simple state transitions — fine for hover/press tint, but keep shared values + springs for gestures and anything interruptible. If the project is on Reanimated 3 / old arch, use the code below as written.

```tsx
import Animated, { useSharedValue, useAnimatedStyle,
  withSpring, withTiming, withSequence, withDelay, withRepeat, withDecay,
  FadeIn, FadeOut, useAnimatedScrollHandler, runOnJS, runOnUI,
  useAnimatedReaction, useAnimatedRef, useScrollViewOffset,
  useAnimatedKeyboard, useAnimatedSensor,
  LinearTransition, CurvedTransition,
  interpolate, interpolateColor, Extrapolation,
  Easing, ReduceMotion, cancelAnimation,
  LayoutAnimationConfig } from 'react-native-reanimated'
import { Gesture, GestureDetector, Direction } from 'react-native-gesture-handler'
// Import only what you use — tree-shaking reduces bundle size

// Shared value → animated style
const scale = useSharedValue(1)
const style = useAnimatedStyle(() => ({ transform: [{ scale: scale.value }] }))
const onPress = () => { scale.value = withSpring(0.95, { damping: 15 }) }

// Layout entry/exit
<Animated.View entering={FadeIn.duration(300)} exiting={FadeOut.duration(200)}>

// Sequence: animate through multiple values in order
scale.value = withSequence(
  withTiming(0.94, { duration: 80 }),   // press down
  withSpring(1, { damping: 12 })        // spring back
)

// Delay: wait before starting
opacity.value = withDelay(200, withTiming(1, { duration: 300 }))

// Repeat: loop (positive count, or -1 for infinite)
rotation.value = withRepeat(withTiming(2 * Math.PI, { duration: 1000 }), -1)

// runOnJS: call a JS function from a worklet (e.g. trigger navigation, setState)
const handleSnapEnd = (index: number) => setActiveIndex(index)
const pan = Gesture.Pan().onEnd(() => {
  'worklet'
  runOnJS(handleSnapEnd)(computedIndex)
})

// Scroll handler — track scroll position on the UI thread
const scrollY = useSharedValue(0)
const scrollHandler = useAnimatedScrollHandler({ onScroll: (e) => {
  scrollY.value = e.contentOffset.y
}})
const headerStyle = useAnimatedStyle(() => ({
  opacity: 1 - scrollY.value / 100,
  transform: [{ translateY: -scrollY.value * 0.3 }],
}))
// <Animated.ScrollView onScroll={scrollHandler} scrollEventThrottle={16}>

// Simpler alternative for scroll-driven styles: useScrollViewOffset (Reanimated 3.3+)
// No handler, no scrollEventThrottle — just pass an Animated ref
import { useAnimatedRef, useScrollViewOffset } from 'react-native-reanimated'

function StickyHeader() {
  const scrollRef = useAnimatedRef<Animated.ScrollView>()
  const scrollOffset = useScrollViewOffset(scrollRef) // read-only SharedValue<number>

  const headerStyle = useAnimatedStyle(() => ({
    opacity: interpolate(scrollOffset.value, [0, 80], [0, 1], Extrapolation.CLAMP),
    transform: [{ translateY: interpolate(scrollOffset.value, [0, 80], [-8, 0], Extrapolation.CLAMP) }],
  }))

  return (
    <Animated.ScrollView ref={scrollRef} scrollEventThrottle={16}>
      <Animated.View style={[styles.stickyHeader, headerStyle]} />
      {/* content */}
    </Animated.ScrollView>
  )
}
// useScrollViewOffset vs useAnimatedScrollHandler:
// - useScrollViewOffset: simpler, for read-only scroll position → derived styles
// - useAnimatedScrollHandler: use when you need onBeginDrag, onEndDrag, onMomentumEnd events

// `scrollTo` — programmatic scroll on the UI thread (no JS bridge round-trip)
import { useAnimatedRef, scrollTo, useSharedValue, useAnimatedStyle } from 'react-native-reanimated'

function QuoteList({ jumpToIndex }: { jumpToIndex: number }) {
  const scrollRef = useAnimatedRef<Animated.ScrollView>()

  // Trigger scroll from JS side by writing to a shared value
  const targetIndex = useSharedValue(0)

  useAnimatedReaction(
    () => targetIndex.value,
    (index) => {
      'worklet'
      scrollTo(scrollRef, 0, index * ITEM_HEIGHT, true) // (ref, x, y, animated)
    }
  )

  // Or trigger directly from a gesture/tap via runOnUI:
  const scrollToItem = (index: number) => {
    runOnUI(() => {
      'worklet'
      scrollTo(scrollRef, 0, index * ITEM_HEIGHT, true)
    })()
  }

  return <Animated.ScrollView ref={scrollRef}>{/* items */}</Animated.ScrollView>
}
// scrollTo runs on the UI thread — no JS → native round-trip, no dropped frames.
// The animated flag uses the native scroll animation; pass false for instant jump.
// For FlatList, use Animated.createAnimatedComponent(FlatList) and the same ref pattern,
// or prefer FlatList.scrollToIndex() for index-based jumps (it handles item height estimation).

// Layout animation (list reorder, add/remove items)
<Animated.View layout={LinearTransition.springify().damping(20)}>

// Gesture-driven (RNGH v2 — useAnimatedGestureHandler is deprecated)
const translateX = useSharedValue(0)
const pan = Gesture.Pan()
  .onUpdate((e) => { translateX.value = e.translationX })
  .onEnd(() => { translateX.value = withSpring(0) })

// In JSX:
<GestureDetector gesture={pan}>
  <Animated.View style={animatedStyle} />
</GestureDetector>

// Simultaneous gestures (pinch + pan)
const composed = Gesture.Simultaneous(Gesture.Pinch(), pan)

// withDecay — physics-based fling after a pan gesture (swipe-to-dismiss, momentum scroll)
import { withDecay } from 'react-native-reanimated'

const translateX = useSharedValue(0)
const fling = Gesture.Pan()
  .onUpdate((e) => { translateX.value = e.translationX })
  .onEnd((e) => {
    translateX.value = withDecay({
      velocity: e.velocityX,        // hand off exact finger velocity
      rubberBandEffect: true,       // elastic bounce at clamp edges
      clamp: [-SCREEN_WIDTH * 0.5, SCREEN_WIDTH * 0.5], // hard limits
    })
  })
// withDecay reads like the object is still moving when your finger lifts — no spring bounce.
// Use it for: swipe-to-dismiss drawers, momentum carousel, physics-based scroll overscroll.
// For snapping to a grid after decay, combine with onEnd checking final position + withSpring.
```

**Bottom sheet with snap points:**

The assembled pattern — drag handle, snap-to-nearest, fling-to-close, dimming backdrop:

```tsx
import { Dimensions, StyleSheet } from 'react-native'
import Animated, { useSharedValue, useAnimatedStyle, withSpring,
  runOnJS, interpolate, Extrapolation } from 'react-native-reanimated'
import { Gesture, GestureDetector } from 'react-native-gesture-handler'
import { useEffect } from 'react'

const { height: SCREEN_H } = Dimensions.get('window')
const SNAP_OPEN   = 0               // fully open — sheet top is at screen top
const SNAP_HALF   = SCREEN_H * 0.5  // half-open
const SNAP_CLOSED = SCREEN_H        // fully off-screen

function BottomSheet({ onClose }: { onClose: () => void }) {
  const translateY = useSharedValue(SCREEN_H) // starts offscreen
  const startY     = useSharedValue(0)

  useEffect(() => {
    translateY.value = withSpring(SNAP_OPEN, { damping: 22, stiffness: 200 })
  }, [])

  const pan = Gesture.Pan()
    .onStart(() => { startY.value = translateY.value })
    .onUpdate((e) => {
      translateY.value = Math.max(0, startY.value + e.translationY)
    })
    .onEnd((e) => {
      'worklet'
      // Fast downward fling → close immediately
      if (e.velocityY > 800) {
        translateY.value = withSpring(SNAP_CLOSED, { damping: 22 }, (finished) => {
          if (finished) runOnJS(onClose)()
        })
        return
      }
      // Snap to nearest point
      const pts = [SNAP_OPEN, SNAP_HALF, SNAP_CLOSED]
      const snap = pts.reduce((a, b) => Math.abs(b - translateY.value) < Math.abs(a - translateY.value) ? b : a)
      translateY.value = withSpring(snap, { damping: 22, stiffness: 200 }, (finished) => {
        if (finished && snap === SNAP_CLOSED) runOnJS(onClose)()
      })
    })

  const sheetStyle = useAnimatedStyle(() => ({
    transform: [{ translateY: translateY.value }],
  }))
  const backdropStyle = useAnimatedStyle(() => ({
    opacity: interpolate(translateY.value, [SNAP_OPEN, SNAP_HALF], [0.55, 0.15], Extrapolation.CLAMP),
  }))

  return (
    <>
      <Animated.View
        style={[StyleSheet.absoluteFill, { backgroundColor: '#000' }, backdropStyle]}
        onTouchEnd={onClose}
      />
      <GestureDetector gesture={pan}>
        <Animated.View style={[styles.sheet, sheetStyle]}>
          <Animated.View style={styles.handle} />
          {/* sheet content */}
        </Animated.View>
      </GestureDetector>
    </>
  )
}

const styles = StyleSheet.create({
  sheet: {
    position: 'absolute', bottom: 0, left: 0, right: 0,
    backgroundColor: '#111', borderTopLeftRadius: 16, borderTopRightRadius: 16,
    minHeight: SCREEN_H * 0.5, paddingBottom: 32,
  },
  handle: {
    width: 36, height: 4, borderRadius: 2, backgroundColor: '#444',
    alignSelf: 'center', marginTop: 10, marginBottom: 8,
  },
})
```

Key rules:
- **`startY` in `onStart`** — capture sheet position at gesture start so `onUpdate` offsets from that, not from 0. Without this, the sheet jumps on first touch.
- **`Math.max(0, ...)`** — prevents dragging above the fully-open position.
- **Velocity threshold** — fast downward fling closes even if the sheet is near the top.
- For nested `FlatList`/`ScrollView` inside the sheet, use `@gorhom/bottom-sheet` which handles the scroll-vs-pan conflict automatically.

**`useAnimatedKeyboard` — keyboard-aware layouts without KeyboardAvoidingView:**

```tsx
import { useAnimatedKeyboard, useAnimatedStyle, KeyboardState } from 'react-native-reanimated'

function CommentInput() {
  const keyboard = useAnimatedKeyboard()

  // Translate the input up by exactly the keyboard height as it animates in
  const containerStyle = useAnimatedStyle(() => ({
    transform: [{ translateY: -keyboard.height.value }],
  }))

  return (
    <Animated.View style={[styles.inputBar, containerStyle]}>
      <TextInput placeholder="Add a reflection…" />
    </Animated.View>
  )
}
// keyboard.state.value: KeyboardState.OPEN | CLOSING | OPENING | CLOSED
// keyboard.height.value: animated height — already interpolated, just use it
// Works on both iOS and Android; no LayoutAnimation or KeyboardAvoidingView needed.
// Note: requires Reanimated 3.1+ and enableExperimentalWebImplementation for web.
```

**`Easing` module — the presets for `withTiming`:**

Springs are for direct-touch interactions. Everything else uses `withTiming` — the `Easing` module controls its curve.

```tsx
import { Easing } from 'react-native-reanimated'

// The useful subset:
withTiming(val, { duration: 300, easing: Easing.out(Easing.cubic) })    // decelerate (enter, reveal)
withTiming(val, { duration: 200, easing: Easing.in(Easing.cubic) })     // accelerate (exit, remove)
withTiming(val, { duration: 250, easing: Easing.inOut(Easing.cubic) }) // S-curve (state swap)
withTiming(val, { duration: 600, easing: Easing.out(Easing.elastic(1.2)) }) // bounce without spring overhead
withTiming(val, { duration: 200, easing: Easing.bezier(0.34, 1.56, 0.64, 1) }) // spring-like with exact control

// Easing.out/in/inOut are wrappers — they take any base curve:
// .poly(n): power curve  (n=2 = quad, n=3 = cubic, n=4 = quart)
// .sin:     sine curve
// .circle:  circular curve (more aggressive than cubic at ends)
// .elastic(bounciness): overshoot + settle — use only for decorative enters
// .bounce:  like elastic but bounces multiple times — rarely appropriate
// .bezier(x1, y1, x2, y2): custom cubic-bezier matching CSS/Figma values

// Rule: Easing.out(Easing.cubic) is the default for almost everything.
// Easing.linear has its place: progress bars, loaders, color temperature shifts.
```

| Situation | Easing choice |
|-----------|--------------|
| UI element entering screen | `Easing.out(Easing.cubic)` |
| UI element leaving screen | `Easing.in(Easing.cubic)` |
| State swap (both directions) | `Easing.inOut(Easing.cubic)` |
| Loading bar / count-up | `Easing.out(Easing.quad)` — eases near end |
| Playful spring-without-spring | `Easing.out(Easing.elastic(1))` |
| Mechanical / robotic intentionally | `Easing.linear` |

**Spring presets for common RN contexts:**

| Context | `damping` | `stiffness` | Feel |
|---------|-----------|-------------|------|
| Button tap feedback | 15 | 400 | Snappy, responsive |
| Drawer / bottom sheet | 20 | 200 | Smooth, physical |
| Card flip / expand | 18 | 300 | Confident, not bouncy |
| Playful / game UI | 8 | 180 | Bouncy, fun |
| Modal slide-up | 25 | 250 | Purposeful, settled |

**`withSpring` fine-tuning — control when the spring is "done":**

Springs run until they settle below two thresholds. The defaults are conservative and can cause unnecessary extra frames or premature cutoffs.

```tsx
translateY.value = withSpring(targetValue, {
  damping: 20,
  stiffness: 200,
  mass: 1,                         // heavier = slower start and longer tail
  overshootClamping: false,        // true = no bounce past target (toasts, snackbars)
  restDisplacementThreshold: 0.01, // stop when |position - target| < this (px)
  restSpeedThreshold: 2,           // stop when |velocity| < this (px/s) — main knob to tune
})
```

| Scenario | Adjustment |
|----------|-----------|
| Spring never seems to fully settle | Lower `restSpeedThreshold` (2 → 0.5) |
| Spring cuts off before visually settling | Raise `restSpeedThreshold` (2 → 8) |
| Toast / snackbar must not bounce | `overshootClamping: true` |
| Heavy card flip / dramatic entrance | `mass: 1.5` — builds momentum, longer tail |
| Spring chews CPU on a long tail | Raise `restSpeedThreshold` — declares done sooner, no visible difference |

Defaults: `restDisplacementThreshold: 0.001`, `restSpeedThreshold: 2`. The displacement threshold is already very tight; the speed threshold is the one to tune in practice.

**Velocity passthrough — pass gesture velocity to `withSpring` so motion continues from the finger's speed:**

This is the most-missed detail in pan gesture → spring handoffs. Without `velocity`, the spring starts from rest even if the user was moving fast — it feels wrong and disconnected from the gesture. Always pass `e.velocityX` / `e.velocityY` from the gesture `onEnd` event:

```tsx
const pan = Gesture.Pan()
  .onStart(() => { startX.value = translateX.value })
  .onUpdate((e) => { translateX.value = startX.value + e.translationX })
  .onEnd((e) => {
    'worklet'
    // Snap to nearest snap point, but CONTINUE from finger velocity
    const snapTarget = findNearestSnapPoint(translateX.value)
    translateX.value = withSpring(snapTarget, {
      velocity: e.velocityX,   // hand off exact finger speed — spring picks up from here
      damping: 22,
      stiffness: 200,
    })
  })
```

Without `velocity: e.velocityX`: the spring starts from zero speed regardless of how fast the finger was moving. The element seems to "stutter" or briefly reverse before springing to the snap point — especially noticeable on fast swipes.

With `velocity: e.velocityX`: the spring inherits the finger's momentum, overshoots naturally based on actual speed, then settles. Feels physically attached to the gesture.

Same applies to vertical pan (`e.velocityY` → `translateY`), bottom sheets, drawers, and card stacks. The only time to skip it: a programmatic snap with no prior gesture (e.g. snapping to a position on button press — use `velocity: 0` or omit it).

**`withClamp` — hard-limit the range of any animated value:**

Wraps any animation (`withSpring`, `withTiming`, `withDecay`) and ensures the animated value never leaves a min/max range, even if the physics would otherwise overshoot it.

```tsx
import { withClamp, withSpring, withDecay } from 'react-native-reanimated'

// Prevent a spring from going below 0 or above screen height
translateY.value = withClamp(
  { min: 0, max: SCREEN_HEIGHT },
  withSpring(targetY, { damping: 18 })
)

// Decay fling that stops at the edges instead of bouncing
translateX.value = withClamp(
  { min: -MAX_OFFSET, max: MAX_OFFSET },
  withDecay({ velocity: gestureVelocityX })
)
```

`withClamp` vs `Extrapolation.CLAMP` in `interpolate`:
- `withClamp`: clamps the **animated value itself** during motion — the spring will stop at the boundary rather than overshooting it, even mid-animation.
- `Extrapolation.CLAMP`: clamps the **output of a mapping** — the shared value can still exceed the range; only the derived style output is clamped.

Use `withClamp` when the underlying position itself must stay bounded (e.g. a draggable that can't leave the screen). Use `Extrapolation.CLAMP` when you want the animation to continue but cap what gets applied visually.

**`interpolate` — map a shared value to an output range (essential for scroll-driven UIs):**

```tsx
import { interpolate, Extrapolation } from 'react-native-reanimated'

// Header fades + slides as user scrolls
const scrollY = useSharedValue(0)
const headerStyle = useAnimatedStyle(() => ({
  opacity: interpolate(scrollY.value, [0, 80], [1, 0], Extrapolation.CLAMP),
  transform: [{ translateY: interpolate(scrollY.value, [0, 80], [0, -20], Extrapolation.CLAMP) }],
}))
// Extrapolation.CLAMP: stays at boundary values outside range — almost always correct
// Extrapolation.EXTEND: keeps extrapolating beyond range (can run to ±∞ — avoid)
// Multi-stop (like a CSS @keyframe): interpolate(t, [0, 0.5, 1], [0, 1, 0], Extrapolation.CLAMP)

// Tab bar scale on scroll (grows when scrolling up, shrinks when scrolling down)
const tabStyle = useAnimatedStyle(() => ({
  transform: [{ scaleY: interpolate(scrollY.value, [-20, 0, 80], [1.05, 1, 0.9], Extrapolation.CLAMP) }],
}))
```

**`interpolateColor` — interpolate between colors using a shared value:**

Unlike numeric `interpolate`, colors need `interpolateColor` to blend correctly. Use it anywhere a style's color value changes in response to animation — progress bars, button states, theme transitions.

```tsx
import { interpolateColor, Extrapolation } from 'react-native-reanimated'

// Progress bar that shifts red → amber → green by fill level
const progress = useSharedValue(0) // 0–1
const barStyle = useAnimatedStyle(() => ({
  backgroundColor: interpolateColor(
    progress.value,
    [0,         0.5,       1        ],  // input range
    ['#ef4444', '#f59e0b', '#22c55e'], // colors at each stop
    'RGB',                             // 'RGB' (default) or 'HSV'
    Extrapolation.CLAMP,
  ),
}))

// Button press tint
const pressed = useSharedValue(0)
const btnStyle = useAnimatedStyle(() => ({
  backgroundColor: interpolateColor(pressed.value, [0, 1], ['#18181b', '#3f3f46']),
}))
const gesture = Gesture.Tap()
  .onBegin(() => { pressed.value = withTiming(1, { duration: 80 }) })
  .onFinalize(() => { pressed.value = withTiming(0, { duration: 200 }) })
```

Color space:
- `'RGB'` (default): straight component blend — can produce grey midpoints when mixing complementaries
- `'HSV'`: blends through hue — better for rainbow or score gradients; avoids muddy midpoints
- Theme light→dark switch: use `'RGB'` (both are neutral tones)
- Health/score gradient (red→yellow→green): `'HSV'` produces cleaner mid-transitions

**`useAnimatedReaction` — worklet side-effect when a shared value crosses a threshold:**

```tsx
import { useAnimatedReaction, runOnJS } from 'react-native-reanimated'

useAnimatedReaction(
  () => scrollY.value,                    // selector — runs on UI thread, must be a worklet
  (current, previous) => {
    'worklet'
    if (current > 100 && (previous ?? 0) <= 100) {
      runOnJS(setHeaderCollapsed)(true)   // bridge to JS — all JS calls need runOnJS
    }
    if (current <= 100 && (previous ?? 0) > 100) {
      runOnJS(setHeaderCollapsed)(false)
    }
  }
)
// Use for: threshold triggers, haptics on snap, analytics events, setState from scroll
// Don't use for derived styles — that's useAnimatedStyle
```

**`useDerivedValue` — compute a derived animated value on the UI thread:**

```tsx
import { useDerivedValue } from 'react-native-reanimated'

// Derive a value from shared values — runs on UI thread, returns a read-only shared value
const rotation = useSharedValue(0)
const radians = useDerivedValue(() => (rotation.value * Math.PI) / 180)

// Use in useAnimatedStyle like any shared value
const style = useAnimatedStyle(() => ({
  transform: [{ rotate: `${radians.value}rad` }],
}))

// More practical: compute once, share across multiple components
const scrollY = useSharedValue(0)
const headerOpacity = useDerivedValue(() =>
  Math.min(1, Math.max(0, scrollY.value / 80))
)
const headerScale = useDerivedValue(() =>
  interpolate(scrollY.value, [0, 80], [1, 0.96], Extrapolation.CLAMP)
)
// Pass headerOpacity and headerScale to any child — no repeated interpolation logic
```

Rules:
- `useDerivedValue` = compute a derived *animated value* (read on UI thread). Use when the same derived expression would appear in multiple `useAnimatedStyle` calls.
- `useAnimatedStyle` = map animated values → style object. Can read `useDerivedValue` results directly.
- `useAnimatedReaction` = side effects when a value crosses a threshold (haptics, `runOnJS`).
- Never call `useDerivedValue` just to trigger a JS effect — that produces silent worklet errors.

**Worklet closure capture — the shared value rule:**

Worklets (`useAnimatedStyle`, `useDerivedValue`, `useAnimatedReaction`, gesture handlers) run on the UI thread. They read `SharedValue.value` directly — always current. They can also capture plain JS variables from their enclosing closure, but those are **serialized to the UI thread when the worklet is registered** (each time the hook re-runs on render). If the component doesn't re-render, the worklet holds a stale JS value.

Rule: **any value that must be current on the UI thread synchronously should be a `useSharedValue`, not a plain variable.**

```tsx
// FOOTGUN: threshold is a prop — won't update on the UI thread until the
// next render re-registers the worklet (can be missed or delayed)
const style = useAnimatedStyle(() => ({
  opacity: scrollY.value > threshold ? 0 : 1,  // threshold is stale if no re-render
}))

// CORRECT: mirror into a SharedValue so the UI thread always reads current
const thresholdSV = useSharedValue(threshold)
useEffect(() => { thresholdSV.value = threshold }, [threshold])

const style = useAnimatedStyle(() => ({
  opacity: scrollY.value > thresholdSV.value ? 0 : 1,  // ✓ UI-thread read
}))
```

Safe to leave as plain closure: constants, dimensions computed once on mount, static config. Convert to `useSharedValue` when: values change via timers/async (no guaranteed re-render), thresholds, feature flags, state machine phase, or anything read inside `runOnUI()` calls outside of a hook.

**`useSharedValue` with objects — the in-place mutation footgun:**

`sv.value.x = 1` mutates the object silently — Reanimated only detects a write when `sv.value` is **replaced**:

```tsx
// WRONG: mutates in place — worklets that read sv won't see the change
position.value.x = newX

// CORRECT: replace the object reference — triggers UI thread propagation
position.value = { ...position.value, x: newX }

// Or use sv.modify() — runs a worklet on the UI thread, mutates, notifies subscribers
position.modify((v) => { 'worklet'; v.x = newX; return v })
```

`sv.modify()` is cleaner than a spread when the object is large; it avoids creating a new object and runs atomically on the UI thread.

**`useAnimatedProps` — animate non-style props (SVG attributes, third-party component props):**

`useAnimatedStyle` handles CSS-like View styles. `useAnimatedProps` handles everything else — SVG attributes, `BlurView` intensity, `TextInput` value, video `currentTime`, any prop that isn't a style.

```tsx
import Animated, { useAnimatedProps, useSharedValue, withTiming, Easing } from 'react-native-reanimated'
import Svg, { Circle } from 'react-native-svg'

const AnimatedCircle = Animated.createAnimatedComponent(Circle)

// SVG progress ring — strokeDashoffset is not a style prop, needs useAnimatedProps
function ProgressRing({ progress }: { progress: SharedValue<number> }) {
  const RADIUS = 40
  const CIRCUMFERENCE = 2 * Math.PI * RADIUS

  const animatedProps = useAnimatedProps(() => ({
    strokeDashoffset: CIRCUMFERENCE * (1 - progress.value),
  }))

  return (
    <Svg width={100} height={100} viewBox="0 0 100 100">
      {/* Track ring */}
      <Circle cx="50" cy="50" r={RADIUS} stroke="#27272a" strokeWidth={4} fill="none" />
      {/* Progress arc — driven by animatedProps */}
      <AnimatedCircle
        cx="50" cy="50" r={RADIUS}
        stroke="#a1a1aa" strokeWidth={4} fill="none"
        strokeDasharray={CIRCUMFERENCE}
        strokeLinecap="round"
        animatedProps={animatedProps}
        transform="rotate(-90, 50, 50)"  // start from top
      />
    </Svg>
  )
}

// Drive it: progress.value goes 0 → 1
const progressVal = useSharedValue(0)
useEffect(() => {
  progressVal.value = withTiming(0.72, { duration: 1200, easing: Easing.out(Easing.cubic) })
}, [])
// <ProgressRing progress={progressVal} />
```

Other `useAnimatedProps` uses:
```tsx
// expo-blur — intensity is a prop, not a style
import { BlurView } from 'expo-blur'
const AnimatedBlur = Animated.createAnimatedComponent(BlurView)
const blurProps = useAnimatedProps(() => ({
  intensity: interpolate(scrollY.value, [0, 80], [0, 60], Extrapolation.CLAMP),
}))
// <AnimatedBlur animatedProps={blurProps} tint="dark" style={StyleSheet.absoluteFill} />

// MapView bearing / camera — props, not styles
// Video currentTime scrubbing
// Lottie progress — animatedProps on LottieView.progress
```

Rule: if the prop you want to animate isn't in the `style` object, use `useAnimatedProps`. Always pair it with `Animated.createAnimatedComponent(YourComponent)` unless the component already exports an `Animated.*` variant.

**`useAnimatedRef` + `measure` — get rendered position on the UI thread:**

Needed when an animation's origin depends on where a component was actually rendered (overlay positioning, origin-aware expand, shared-element-like effects in RN):

```tsx
import { useAnimatedRef, measure, runOnUI, useSharedValue, useAnimatedStyle } from 'react-native-reanimated'

// Get screen-relative coordinates of a rendered component
function useOriginCapture() {
  const ref   = useAnimatedRef<Animated.View>()
  const pageX = useSharedValue(0)
  const pageY = useSharedValue(0)
  const width = useSharedValue(0)

  const capture = () => {
    runOnUI(() => {
      'worklet'
      const layout = measure(ref)
      if (!layout) return // null if not yet rendered
      // layout: { x, y } (relative to parent) + { pageX, pageY } (screen-relative) + { width, height }
      pageX.value = layout.pageX
      pageY.value = layout.pageY
      width.value = layout.width
    })()
  }

  return { ref, pageX, pageY, width, capture }
}

// Practical use: position a floating tooltip above the tapped element
function TagWithTooltip({ label }: { label: string }) {
  const [open, setOpen] = useState(false)
  const { ref, pageX, pageY, width, capture } = useOriginCapture()
  const tipX = useSharedValue(0)
  const tipY = useSharedValue(0)

  const tipStyle = useAnimatedStyle(() => ({
    position: 'absolute',
    left: tipX.value,
    top:  tipY.value,
  }))

  const handlePress = () => {
    capture()
    runOnUI(() => {
      'worklet'
      tipX.value = pageX.value + width.value / 2 - 60 // centered over tag
      tipY.value = pageY.value - 48                    // above it
    })()
    setOpen(true)
  }

  return (
    <>
      <Animated.View ref={ref}>
        <Pressable onPress={handlePress}><Text>{label}</Text></Pressable>
      </Animated.View>
      {open && (
        <Animated.View style={[styles.tooltip, tipStyle]}>
          <Text style={styles.tipText}>Tooltip content</Text>
        </Animated.View>
      )}
    </>
  )
}
```

Rules:
- `measure()` runs on the UI thread only — always call inside `runOnUI()`
- Returns `null` if the component hasn't rendered yet — always null-check
- Use `pageX/pageY` for absolute screen positioning; `x/y` for parent-relative
- Call `capture()` in response to a user interaction (press, gesture) — not on mount
- If `measure()` returns `null`, add `collapsable={false}` to the `Animated.View` — React Native's view-flattening optimization can collapse the native node, severing ref-based measurement

**Haptics coordination — pair physical feedback with spring animation completion:**

```tsx
import * as Haptics from 'expo-haptics'

// Fire haptic exactly when spring settles (third arg to withSpring is a completion callback)
const snapToIndex = (index: number) => {
  translateX.value = withSpring(snapPoints[index], { damping: 20 }, (finished) => {
    'worklet'
    if (finished) runOnJS(Haptics.impactAsync)(Haptics.ImpactFeedbackStyle.Medium)
  })
}
// Feedback levels:
// Light  → hover, focus, soft arrival
// Medium → tap, select, card snap, list reorder
// Heavy  → drag release, confirm, destructive action
// Notification.Success / .Warning / .Error → system-level outcomes
```

**Expo Router screen transitions:**

```tsx
// app/_layout.tsx — custom stack animation
import { Stack } from 'expo-router'

<Stack screenOptions={{
  animation: 'slide_from_right',   // default iOS
  // 'slide_from_bottom' for modals
  // 'fade' for tab-like switches
  // 'none' to disable (then drive with Reanimated manually)
  gestureEnabled: true,
  gestureDirection: 'horizontal',
}} />

// Shared element transition (Expo Router v3+ with react-native-reanimated)
// Tag both elements with the same sharedTransitionTag
// Source screen:
<Animated.Image source={item.img} sharedTransitionTag={`image-${item.id}`} />
// Destination screen:
<Animated.Image source={item.img} sharedTransitionTag={`image-${item.id}`} />
// No extra config needed — Reanimated handles the morph automatically

// Custom shared transition — control the interpolation curve:
import { SharedTransition, withSpring } from 'react-native-reanimated'

const customTransition = SharedTransition.custom((values) => {
  'worklet'
  return {
    width:  withSpring(values.targetWidth,  { damping: 22, stiffness: 200 }),
    height: withSpring(values.targetHeight, { damping: 22, stiffness: 200 }),
    originX: withSpring(values.targetOriginX, { damping: 22 }),
    originY: withSpring(values.targetOriginY, { damping: 22 }),
  }
})

// Apply to the element:
<Animated.Image
  source={item.img}
  sharedTransitionTag={`cover-${item.id}`}
  sharedTransitionStyle={customTransition}
/>
// values contains: targetWidth, targetHeight, targetOriginX, targetOriginY
// (and current* versions of each — for building mid-transition from current state)
// Omitting a property falls back to Reanimated's default interpolation for it.
// For a book cover → full-screen hero morph: let width/height spring in,
// but use withTiming for originX/Y so position resolves at a different rate than size.
```

**`useFocusEffect` — animation that reruns every time the screen gains focus:**

`useEffect` runs once on mount. `useFocusEffect` runs on every navigation event that brings the screen into view (tab tap, stack push, modal open, back navigation).

```tsx
import { useFocusEffect } from 'expo-router'
import { useCallback } from 'react'
import { useSharedValue, withSpring, withTiming, useAnimatedStyle } from 'react-native-reanimated'

// Screen entrance that replays on every visit
function useScreenEntrance() {
  const opacity    = useSharedValue(0)
  const translateY = useSharedValue(16)

  useFocusEffect(
    useCallback(() => {
      // animate in on focus
      opacity.value    = withTiming(1, { duration: 250 })
      translateY.value = withSpring(0, { damping: 22, stiffness: 300 })

      return () => {
        // reset on blur so the animation replays next visit
        opacity.value    = 0
        translateY.value = 16
      }
    }, []) // [] is intentional — effect identity must be stable
  )

  return useAnimatedStyle(() => ({
    opacity: opacity.value,
    transform: [{ translateY: translateY.value }],
  }))
}

// Usage — wrap screen root:
export default function LibraryScreen() {
  const screenStyle = useScreenEntrance()
  return <Animated.View style={[{ flex: 1 }, screenStyle]}>{/* content */}</Animated.View>
}
```

| Hook | Runs |
|------|------|
| `useEffect([])` | Once on component mount |
| `useFocusEffect` | Every time the screen is navigated to |

**Critical**: wrap the callback in `useCallback` with `[]` deps. `useFocusEffect` re-subscribes whenever the callback reference changes — a new function on every render means the effect fires repeatedly. `useCallback([])` pins it to one reference.

Omit the cleanup return if the screen should not reset between visits (e.g. a one-time intro that plays only on first mount — use `useEffect` for that instead).

**`cancelAnimation` — stop a running animation immediately:**

Essential when a `withRepeat(-1, ...)` loop or long `withTiming` must be stopped on blur/unmount, or when new input should interrupt an in-flight animation.

```tsx
import { cancelAnimation, useSharedValue, withRepeat, withTiming } from 'react-native-reanimated'

function PulsingDot() {
  const scale = useSharedValue(1)

  useFocusEffect(
    useCallback(() => {
      scale.value = withRepeat(
        withTiming(1.3, { duration: 700 }),
        -1,          // infinite
        true         // reverse: ping-pong between 1 and 1.3
      )

      return () => {
        cancelAnimation(scale)  // stops the loop immediately on blur
        scale.value = 1         // reset to rest state
      }
    }, [])
  )

  const style = useAnimatedStyle(() => ({ transform: [{ scale: scale.value }] }))
  return <Animated.View style={[styles.dot, style]} />
}
```

Rules:
- `cancelAnimation` halts the animation but **does not reset the value** — assign `scale.value = target` after if you want a specific rest state.
- Always cancel repeating loops in cleanup (`useFocusEffect` return, `useEffect` return, unmount). An uncancelled `withRepeat(-1)` keeps running after the component is gone, wasting UI thread work.
- In a gesture `.onEnd`, you don't need `cancelAnimation` — starting a new `withSpring` on a shared value automatically cancels the previous animation on that value.

**`useAnimatedSensor` — tilt / gyroscope-driven parallax (Reanimated 3):**

Reads device accelerometer/gyroscope data directly on the UI thread — no JS bridge, no polling. Creates the illusion of depth in a card, background layer, or floating element.

```tsx
import {
  useAnimatedSensor, SensorType,
  useAnimatedStyle, interpolate, Extrapolation,
} from 'react-native-reanimated'
import Animated from 'react-native-reanimated'

function TiltCard({ children }: { children: React.ReactNode }) {
  // ROTATION gives pitch (forward/back) and roll (left/right) in radians
  const sensor = useAnimatedSensor(SensorType.ROTATION, { interval: 16 }) // ~60fps

  const cardStyle = useAnimatedStyle(() => {
    const { pitch, roll } = sensor.sensor.value
    return {
      transform: [
        { perspective: 800 },
        { rotateX: `${interpolate(pitch, [-0.5, 0.5], [-8, 8], Extrapolation.CLAMP)}deg` },
        { rotateY: `${interpolate(roll,  [-0.5, 0.5], [8, -8], Extrapolation.CLAMP)}deg` },
      ],
    }
  })

  // Background layer moves counter to the tilt — creates depth
  const bgStyle = useAnimatedStyle(() => {
    const { pitch, roll } = sensor.sensor.value
    return {
      transform: [
        { translateX: interpolate(roll,  [-0.5, 0.5], [-12, 12], Extrapolation.CLAMP) },
        { translateY: interpolate(pitch, [-0.5, 0.5], [-12, 12], Extrapolation.CLAMP) },
      ],
    }
  })

  return (
    <Animated.View style={[styles.card, cardStyle]}>
      <Animated.View style={[StyleSheet.absoluteFill, bgStyle]}>{/* background */}</Animated.View>
      {children}
    </Animated.View>
  )
}
```

`SensorType` options:
- `ROTATION` — pitch/roll/yaw (best for tilt parallax, card depth)
- `ACCELEROMETER` — raw x/y/z in m/s² (good for shake detection, inertia effects)
- `GYROSCOPE` — angular velocity (good for motion-blur drives)

`interval`: `16` = every frame. Use `100+` for low-priority reads to save battery.
`interval: 'auto'` lets Reanimated pick the fastest rate the device supports.

`{ perspective }` **must be the first item** in the `transform` array when doing 3D rotations. Unlike CSS (where `perspective` is a separate property), React Native applies transforms left to right — placing `{ perspective }` after `{ rotateX }` produces a flat, broken 3D effect:
```tsx
// Wrong — perspective comes after rotateX, the 3D effect is lost
transform: [{ rotateX: '20deg' }, { perspective: 800 }]

// Correct — perspective always first
transform: [{ perspective: 800 }, { rotateX: '20deg' }, { rotateY: '10deg' }]
```

Android requires `BODY_SENSORS` permission — add to `app.json` → `android.permissions`. iOS has no prompt requirement for motion data.

**`expo-image` — blurhash placeholder transitions (Expo):**

`expo-image` has a built-in `transition` prop and blurhash `placeholder` that handles loading → loaded cross-dissolve with zero animation code. Use it everywhere you'd otherwise manage a loading shimmer manually.

```tsx
import { Image } from 'expo-image'

// Basic fade-in on load
<Image
  source={{ uri: book.coverUrl }}
  style={{ width: 120, height: 180, borderRadius: 8 }}
  transition={300}
  contentFit="cover"
  cachePolicy="memory-disk"
/>

// Blurhash placeholder — blurry shape while loading, cross-dissolves to real image
<Image
  source={{ uri: book.coverUrl }}
  placeholder={{ blurhash: book.blurhash }} // e.g. 'L6PZfSi_.AyE_3t7t7R**0o#DgR4'
  transition={{ duration: 400, effect: 'cross-dissolve' }}
  style={{ width: 120, height: 180, borderRadius: 8 }}
  contentFit="cover"
  cachePolicy="memory-disk"
  recyclingKey={book.id}   // prevents wrong image flash during fast FlatList scroll
/>
```

`transition` options:
- `300` — shorthand for `{ duration: 300, effect: 'cross-dissolve' }`
- `{ duration, effect: 'cross-dissolve' | 'flip-from-top' | 'flip-from-left' | 'curl-up' }` — iOS-only for flip/curl; cross-dissolve works everywhere
- `{ duration, timing: 'ease-in' | 'ease-out' | 'ease-in-out' | 'linear' }`

`cachePolicy`:
- `"memory"` (default) — re-fetches on cold launch
- `"memory-disk"` — persists across sessions — correct for book covers that don't change
- `"disk"` — disk only, no in-memory cache (large images)

`recyclingKey`: Set to the item's stable id in any FlatList. Without it, expo-image reuses the component when rows virtualize and can flash the previous item's image briefly on fast scroll.

**Generating a blurhash server-side** (Supabase Edge Function or on upload):
```ts
import { encode } from 'blurhash'
import Jimp from 'jimp'

async function getBlurhash(imageUrl: string): Promise<string> {
  const image = await Jimp.read(imageUrl)
  const { data, width, height } = image.bitmap
  return encode(new Uint8ClampedArray(data), width, height, 4, 3)
}
// Store the result alongside the image URL in your DB (~30 chars, negligible payload)
```

For Supabase Storage uploads, generate the blurhash in a `storage.objects` insert trigger or an Edge Function triggered by the upload webhook, then write it back to the parent record.

Fallback: if no blurhash is stored yet, pass a solid `placeholder` color instead:
```tsx
<Image
  source={{ uri: book.coverUrl }}
  placeholder={book.blurhash ?? '#1a1a1a'}  // solid dark bg if hash missing
  transition={300}
  ...
/>
```

**`LayoutAnimationConfig` + FlatList — control which items animate on first render:**

On first render, a list with `entering` on each item plays all entering animations simultaneously — visually chaotic. `LayoutAnimationConfig` controls this.

```tsx
import Animated, {
  FadeInDown, FadeOut, LinearTransition, LayoutAnimationConfig,
} from 'react-native-reanimated'
import { FlatList } from 'react-native'

// Pattern A: Animate new items in (realtime adds), suppress on initial render
function LiveList<T extends { id: string }>({ data }: { data: T[] }) {
  return (
    <LayoutAnimationConfig skipEntering>
      <FlatList
        data={data}
        keyExtractor={(item) => item.id}
        renderItem={({ item }) => (
          <Animated.View
            entering={FadeInDown.duration(280)}
            exiting={FadeOut.duration(200)}
            layout={LinearTransition.springify().damping(18)}
          >
            {/* item content */}
          </Animated.View>
        )}
      />
    </LayoutAnimationConfig>
  )
}

// Pattern B: Stagger on initial load — no LayoutAnimationConfig, every item enters with delay
function StaggeredList<T extends { id: string }>({ data }: { data: T[] }) {
  return (
    <FlatList
      data={data}
      keyExtractor={(item) => item.id}
      renderItem={({ item, index }) => (
        <Animated.View entering={FadeInDown.delay(index * 30).duration(300)}>
          {/* item content */}
        </Animated.View>
      )}
    />
  )
}
```

Rules:
- `skipEntering` suppresses entering animations on items that **exist at mount** — items added afterward still animate in (correct behavior for realtime lists)
- Put `entering`/`exiting`/`layout` on the `Animated.View` inside `renderItem`, not on `FlatList` itself
- `layout={LinearTransition.springify()}` smoothly shifts existing items when items are added or removed
- For 100+ item lists, prefer `@shopify/flash-list` — drop-in replacement with better virtualization; wrap with `Animated.createAnimatedComponent(FlashList)` to keep entering/layout support

**Gradient fade mask — indicate scrollable content without a hard edge (React Native):**

A bottom-edge LinearGradient overlay that fades the list content into the background. The hard cutoff of a list edge looks accidental in a minimal/calm app; a fade edge reads as intentional design.

```tsx
import { StyleSheet, View } from 'react-native'
import { LinearGradient } from 'expo-linear-gradient'

// Wrap any FlatList or ScrollView to add a fading bottom edge
function FadedList({ children, bgColor = '#0a0a0a' }: { children: React.ReactNode; bgColor?: string }) {
  return (
    <View style={{ flex: 1 }}>
      {children}
      <LinearGradient
        colors={['transparent', bgColor]}
        style={styles.fadeOverlay}
        pointerEvents="none"
      />
    </View>
  )
}

const styles = StyleSheet.create({
  fadeOverlay: {
    ...StyleSheet.absoluteFillObject,
    top: undefined,   // stick to bottom only
    height: 72,
  },
})
// bgColor must match the list's background — transparent-to-opaque only looks right on a solid bg
// For a top-edge fade: set bottom: undefined and height: 48, reverse colors to [bgColor, 'transparent']
// Both edges: two overlays, one at top and one at bottom
// For web: use a CSS mask instead — mask-image: linear-gradient(to bottom, black 70%, transparent 100%)
```

**Breathing empty state — invitation, not error (React Native / React):**

For contemplative apps (question libraries, quote apps, journals) where the empty state is a design moment: a slow, autonomous opacity pulse that feels alive without demanding attention. Contrast with task-app empty states that pop or bounce — those signal "fix this." A breathing empty state signals "come back when you're ready."

```tsx
import Animated, {
  useSharedValue, useAnimatedStyle,
  withRepeat, withTiming, cancelAnimation, Easing,
} from 'react-native-reanimated'
import { useFocusEffect } from 'expo-router'
import { useCallback } from 'react'
import { StyleSheet } from 'react-native'

function BreathingEmptyState({ message = 'nothing here yet.' }: { message?: string }) {
  const opacity = useSharedValue(0.3)

  useFocusEffect(
    useCallback(() => {
      opacity.value = withRepeat(
        withTiming(0.7, { duration: 2800, easing: Easing.inOut(Easing.sin) }),
        -1,
        true   // ping-pong — breathes in and out continuously
      )
      return () => {
        cancelAnimation(opacity)
        opacity.value = 0.3   // reset to dim on blur
      }
    }, [])
  )

  const style = useAnimatedStyle(() => ({ opacity: opacity.value }))

  return (
    <Animated.Text style={[styles.text, style]}>
      {message}
    </Animated.Text>
  )
}

const styles = StyleSheet.create({
  text: {
    fontFamily: 'JetBrainsMono',
    fontSize: 14,
    color: '#71717a',
    textAlign: 'center',
    lineHeight: 22,
  },
})
// Duration rule: 2400–3200ms per half-cycle. Below 1500ms = anxious. Above 4000ms = imperceptible.
// Never use withSpring — springs respond to physical input; breathing is ambient, autonomous.
// Easing.inOut(Easing.sin) produces a smooth biological sine-wave rhythm.
```

```tsx
// React / Next.js (Framer Motion)
import { motion } from 'framer-motion'
import { useReducedMotion } from 'framer-motion'

function BreathingEmptyState({ message = 'nothing here yet.' }: { message?: string }) {
  const prefersReduced = useReducedMotion()
  return (
    <motion.p
      className="text-sm text-zinc-500 font-mono text-center leading-relaxed"
      animate={prefersReduced ? { opacity: 0.5 } : { opacity: [0.3, 0.7, 0.3] }}
      transition={{ duration: 5.6, ease: 'easeInOut', repeat: Infinity }}
    >
      {message}
    </motion.p>
  )
}
// Total cycle = 5.6s (2.8s in + 2.8s out). Keyframes [0.3, 0.7, 0.3] animate as a continuous loop.
```

Calm empty state rules:
- **Never** add a bouncing icon or popping illustration — it shatters the contemplative mood
- The text IS the empty state; no graphic needed in a typography-led app
- Opacity range **0.3–0.7**: perceptibly alive, not demanding attention
- If there's a CTA (e.g. "Add your first question"), keep the button static — only the ambient message breathes
- Pair with `text-wrap: balance` so the text never orphans a word on its own line

**Module-colored ambient background — immersive journaling / reading mode (React Native):**

When a screen takes over fullscreen for a focused activity (journaling, immersive reading, lesson), tinting the background to the active module/category color signals context shift without UI chrome. The tint should be desaturated, dark, and barely perceptible — an atmosphere, not a brand statement.

```tsx
import Animated, {
  useSharedValue, useAnimatedStyle, withTiming, interpolateColor
} from 'react-native-reanimated'
import { StyleSheet } from 'react-native'

// Module color map — desaturated versions of brand tokens, never full saturation
const MODULE_TINTS: Record<string, string> = {
  reflection:  '#1a1a2e', // deep blue-navy
  gratitude:   '#1a2a1e', // deep forest
  creativity:  '#251820', // deep magenta-plum
  mindfulness: '#1e1e1a', // near-neutral warm
  default:     '#111111',
}

function ImmersiveScreen({ moduleKey, children }: { moduleKey: string; children: React.ReactNode }) {
  const progress = useSharedValue(0)

  useEffect(() => {
    // Fade into the module tint on mount
    progress.value = withTiming(1, { duration: 600 })
    return () => {
      progress.value = withTiming(0, { duration: 300 })
    }
  }, [])

  const bgStyle = useAnimatedStyle(() => ({
    backgroundColor: interpolateColor(
      progress.value,
      [0, 1],
      ['#111111', MODULE_TINTS[moduleKey] ?? MODULE_TINTS.default]
    ),
  }))

  return (
    <Animated.View style={[StyleSheet.absoluteFill, bgStyle]}>
      {children}
    </Animated.View>
  )
}
```

Rules:
- **Tint darkness matters more than hue** — if the color is too bright, it fights the text. Keep luminosity below 18–22% in HSL.
- **600ms fade in, 300ms fade out** — coming in is slower (entering a mood), going out is faster (snapping back).
- **Never animate on every re-render** — put the `withTiming` inside `useEffect`, not `useAnimatedStyle`. The style only reads the shared value.
- **`interpolateColor` (not `interpolate`)** — colors need the dedicated function to blend correctly through RGB space.
- If the module changes while the screen is open: animate from the current tint to the new one by also animating a `fromColor` shared value, or use `useDerivedValue` to compute the mid-point.
- Pair with a `useFocusEffect` reset so the tint re-enters each time the screen gains focus (tab switch, back navigation).

**Ambient floating blob drift — atmospheric background for immersive screens (React Native):**

Two radial-gradient SVG circles drifting slowly at different periods and phase offsets give a lava-lamp, living background without any interaction. Use for journaling, reading, or any fullscreen screen that needs atmosphere, not UI. Uses Core `Animated` API — no Reanimated needed here since there's no gesture response or UI-thread deadline.

```tsx
import { Animated, Easing, View, StyleSheet, Dimensions } from 'react-native'
import Svg, { Circle, Defs, RadialGradient, Stop } from 'react-native-svg'
import { useRef, useEffect } from 'react'

const { width: SCREEN_W, height: SCREEN_H } = Dimensions.get('window')
const BLOB_SIZE = Math.max(SCREEN_W, SCREEN_H) * 0.7

function driftLoop(value: Animated.Value, duration: number, delay = 0) {
  return Animated.loop(
    Animated.sequence([
      Animated.timing(value, { toValue: 1, duration, delay, easing: Easing.inOut(Easing.sin), useNativeDriver: true }),
      Animated.timing(value, { toValue: 0, duration, easing: Easing.inOut(Easing.sin), useNativeDriver: true }),
    ])
  )
}

function GlowBlob({ color, size, style, driftX, driftY, progress }: {
  color: string; size: number; style: any; driftX: number; driftY: number; progress: Animated.Value
}) {
  const translateX = progress.interpolate({ inputRange: [0, 1], outputRange: [-driftX, driftX] })
  const translateY = progress.interpolate({ inputRange: [0, 1], outputRange: [driftY, -driftY] })

  return (
    <Animated.View pointerEvents="none"
      style={[{ position: 'absolute', width: size, height: size, transform: [{ translateX }, { translateY }] }, style]}>
      <Svg width={size} height={size}>
        <Defs>
          <RadialGradient id="grad" cx="50%" cy="50%" r="50%">
            <Stop offset="0%"   stopColor={color} stopOpacity={0.1} />
            <Stop offset="55%"  stopColor={color} stopOpacity={0.04} />
            <Stop offset="100%" stopColor={color} stopOpacity={0} />
          </RadialGradient>
        </Defs>
        <Circle cx={size / 2} cy={size / 2} r={size / 2} fill="url(#grad)" />
      </Svg>
    </Animated.View>
  )
}

export function AmbientBackground({ color = '#A9ABF9' }: { color?: string }) {
  const progressA = useRef(new Animated.Value(0)).current
  const progressB = useRef(new Animated.Value(0)).current

  useEffect(() => {
    const a = driftLoop(progressA, 13000)
    const b = driftLoop(progressB, 17000, 1500)  // different period + 1.5s offset = never in sync
    a.start()
    b.start()
    return () => { a.stop(); b.stop() }
  }, [progressA, progressB])

  return (
    <View style={StyleSheet.absoluteFill} pointerEvents="none">
      <GlowBlob color={color} size={BLOB_SIZE}
        style={{ top: -BLOB_SIZE * 0.35, left: -BLOB_SIZE * 0.3 }}
        driftX={30} driftY={22} progress={progressA} />
      <GlowBlob color={color} size={BLOB_SIZE * 0.8}
        style={{ bottom: -BLOB_SIZE * 0.35, right: -BLOB_SIZE * 0.25 }}
        driftX={24} driftY={28} progress={progressB} />
    </View>
  )
}
```

Rules:
- **Two periods (13s / 17s) + 1.5s phase offset** — blobs are never in sync → lava-lamp drift rather than synchronized oscillation
- **Core `Animated` over Reanimated** — background ambiance has no gesture response or UI-thread deadline; `Animated.loop` reads cleaner and is fine here
- **`Easing.inOut(Easing.sin)`** — smooth entry and exit, sine shape = most biologically "alive" of the standard curves; never `spring` for autonomous ambient motion
- **Blobs positioned partly off-screen** — edge softening is invisible; never clip at a hard edge (position with negative offsets so the `r=0` edge is outside the screen bounds)
- **`pointerEvents="none"`** on both container and blob — ambient bg must never capture touches
- **Blob opacity: 10% center → 4% mid → 0% edge** — any higher reads as a design accident on a light background
- **Color**: pass a desaturated accent color; fully-saturated colors feel like a bug, not atmosphere
- **Cleanup**: always `.stop()` both animations in `useEffect` return — loop animations leak without it

**`Gesture.Tap` + `Gesture.LongPress` — interactive press and hold:**

`Gesture.Pan()` is for drag. For tap feedback and hold gestures, use `Gesture.Tap()` and `Gesture.LongPress()`:

```tsx
import { Gesture, GestureDetector } from 'react-native-gesture-handler'
import Animated, { useSharedValue, useAnimatedStyle,
  withSpring, withTiming, runOnJS } from 'react-native-reanimated'

// Tap — press-down visual + onPress callback
const scale = useSharedValue(1)
const tap = Gesture.Tap()
  .onBegin(() => {
    scale.value = withSpring(0.95, { damping: 15, stiffness: 400 })
  })
  .onFinalize(() => {
    scale.value = withSpring(1, { damping: 15, stiffness: 400 })
  })
  .onEnd(() => {
    runOnJS(handlePress)()  // fires only on successful tap (not on cancel)
  })

const pressStyle = useAnimatedStyle(() => ({ transform: [{ scale: scale.value }] }))

// LongPress — fires after minDuration, with animated hold-progress indicator
const holdProgress = useSharedValue(0)
const longPress = Gesture.LongPress()
  .minDuration(600)  // ms to hold before recognized
  .onBegin(() => {
    holdProgress.value = withTiming(1, { duration: 600 })  // animate a fill indicator
  })
  .onStart(() => {
    runOnJS(handleLongPress)()  // fires after minDuration is reached
  })
  .onFinalize(() => {
    holdProgress.value = withTiming(0, { duration: 200 })  // reset whether or not recognized
  })

// Compose: long press has priority; if not held, tap fires instead
const composed = Gesture.Exclusive(longPress, tap)

<GestureDetector gesture={composed}>
  <Animated.View style={[styles.card, pressStyle]}>
    {/* content */}
  </Animated.View>
</GestureDetector>
```

Lifecycle rules:
- `onBegin` — touch-down, before recognition. Use for press-down visuals (scale, color).
- `onStart` — gesture officially activated (after `minDuration` for LongPress).
- `onEnd` — gesture succeeded and finger lifted.
- `onFinalize` — always fires (success or cancel). Use for press-up visual reset.
- `Gesture.Exclusive(a, b)` — `a` tried first; if `a` fails, `b` fires. Put LongPress first to give it priority over Tap.
- `Gesture.Race(a, b)` — the FIRST recognizer to activate wins; all others are immediately cancelled. Use when a pan gesture competes with a native scrollable — `Gesture.Race(panDismiss, nativeScroll)` ensures whichever fires first claims the touch, preventing ghost scrolls during a swipe-to-dismiss.
- Never call `runOnJS` in `onBegin` or `onFinalize` for navigation or state changes — only in `onEnd` / `onStart` where success is confirmed.

**`Pressable` — lightweight alternative when no complex gesture is needed:**

When the element only needs tap/hold and there's no `GestureDetector` parent, `Pressable` with `onPressIn/Out` is simpler than `GestureHandler`:

```tsx
import { Pressable } from 'react-native'
import Animated, { useSharedValue, withSpring, useAnimatedStyle } from 'react-native-reanimated'

function PressableCard({ onPress, children }: { onPress: () => void; children: React.ReactNode }) {
  const scale = useSharedValue(1)

  return (
    <Pressable
      onPressIn={() => { scale.value = withSpring(0.96, { damping: 15, stiffness: 400 }) }}
      onPressOut={() => { scale.value = withSpring(1,    { damping: 15, stiffness: 400 }) }}
      onPress={onPress}
      onLongPress={onLongPress}          // built-in, no GestureHandler needed
      delayLongPress={600}
    >
      <Animated.View style={useAnimatedStyle(() => ({ transform: [{ scale: scale.value }] }))}>
        {children}
      </Animated.View>
    </Pressable>
  )
}
```

| Use `Pressable` when | Use `Gesture.Tap()` when |
|---------------------|-------------------------|
| Only tap + optional long-press needed | Composing with Pan, Pinch, or other gestures |
| No parent `GestureDetector` on the element | `GestureDetector` already wraps the element |
| Simple `onPress` callback | Need `onBegin`/`onEnd`/`onFinalize` lifecycle control |

Mixing `Pressable` inside a `GestureDetector` causes responder conflicts — use one or the other on the same element.

**`Gesture.Fling` — Swipe-to-advance without drag tracking:**

`Gesture.Pan` tracks position throughout the drag. `Gesture.Fling` only recognizes *intent* — it fires when velocity exceeds a threshold, before the finger lifts, without tracking intermediate positions. Use it for "swipe to advance" (question browser, card deck, horizontal pager) rather than "drag to position."

```tsx
import { Gesture, GestureDetector, Direction } from 'react-native-gesture-handler'
import Animated, {
  useSharedValue, useAnimatedStyle,
  withTiming, withSpring, runOnJS,
} from 'react-native-reanimated'
import { Dimensions, StyleSheet } from 'react-native'

const { width: SCREEN_W } = Dimensions.get('window')

function QuestionSlide({ onNext, onPrev }: { onNext(): void; onPrev(): void }) {
  const x       = useSharedValue(0)
  const opacity = useSharedValue(1)

  const fling = Gesture.Fling()
    .direction(Direction.LEFT | Direction.RIGHT)
    .onEnd((e) => {
      'worklet'
      const goLeft = e.velocityX < 0
      const exit   = goLeft ? -SCREEN_W * 1.1 : SCREEN_W * 1.1
      const enter  = goLeft ? SCREEN_W  * 0.6 : -SCREEN_W * 0.6

      x.value       = withTiming(exit, { duration: 220 })
      opacity.value = withTiming(0, { duration: 180 }, () => {
        runOnJS(goLeft ? onNext : onPrev)()
        x.value       = enter       // reset off-screen on the opposite side
        opacity.value = 1
        x.value       = withSpring(0, { damping: 22, stiffness: 200 })
      })
    })

  return (
    <GestureDetector gesture={fling}>
      <Animated.View style={[styles.card, useAnimatedStyle(() => ({
        transform: [{ translateX: x.value }],
        opacity: opacity.value,
      }))]} />
    </GestureDetector>
  )
}
```

`Direction` values — combine with `|`: `Direction.LEFT`, `Direction.RIGHT`, `Direction.UP`, `Direction.DOWN`

**Decision: `Gesture.Fling` vs `Gesture.Pan` + `withDecay`:**

| Scenario | Use |
|---|---|
| Swipe to advance (card browser, question flow) | `Gesture.Fling` — fires on intent, no drag tracking |
| Swipe to dismiss (bottom sheet, drawer) | `Gesture.Pan` + `withDecay` — user controls trajectory |
| Swipe to reveal row actions | `Gesture.Pan` — snaps to revealed position |
| Need to track drag distance for resistance | `Gesture.Pan` |

Rules:
- `Gesture.Fling` has no `onUpdate` — it doesn't track position. Add a `Gesture.Pan` if you also want drag-follow behavior.
- Inside a `ScrollView`: `Gesture.Race(fling, Gesture.Native())` — whichever fires first wins, preventing conflicts.
- Compose with `Gesture.Exclusive(fling, tap)` when the element also responds to taps.
- `e.velocityX` / `e.velocityY` in `onEnd` carry the velocity at recognition time — use the sign for direction, not magnitude.

**Animated `TextInput` — focus border tint + error shake:**

Standard form field pattern for React Native. Extracts the animation into a reusable hook so the `TextInput` component stays clean:

```tsx
import Animated, {
  useSharedValue, useAnimatedStyle, withTiming, withSequence,
  interpolateColor,
} from 'react-native-reanimated'
import { TextInput, StyleSheet } from 'react-native'
import * as Haptics from 'expo-haptics'

function useFieldAnimation(hasError = false) {
  const focus  = useSharedValue(0)
  const shakeX = useSharedValue(0)

  const style = useAnimatedStyle(() => ({
    borderColor: hasError
      ? '#ef4444'
      : interpolateColor(focus.value, [0, 1], ['#3f3f46', '#a1a1aa']),
    transform: [{ translateX: shakeX.value }],
  }))

  const onFocus = () => { focus.value = withTiming(1, { duration: 200 }) }
  const onBlur  = () => { focus.value = withTiming(0, { duration: 150 }) }

  const shake = () => {
    shakeX.value = withSequence(
      withTiming(-8, { duration: 55 }),
      withTiming( 8, { duration: 55 }),
      withTiming(-5, { duration: 55 }),
      withTiming( 5, { duration: 55 }),
      withTiming( 0, { duration: 55 }),
    )
    Haptics.notificationAsync(Haptics.NotificationFeedbackType.Error)
  }

  return { style, onFocus, onBlur, shake }
}

// Usage
function BookTitleInput({ value, onChangeText }: { value: string; onChangeText: (v: string) => void }) {
  const field = useFieldAnimation()

  return (
    <Animated.View style={[styles.inputContainer, field.style]}>
      <TextInput
        value={value}
        onChangeText={onChangeText}
        onFocus={field.onFocus}
        onBlur={field.onBlur}
        placeholder="Book title"
        placeholderTextColor="#52525b"
        style={styles.input}
      />
    </Animated.View>
  )
}

// Call field.shake() from your submit handler on validation failure

const styles = StyleSheet.create({
  inputContainer: { borderWidth: 1, borderRadius: 8, paddingHorizontal: 14, paddingVertical: 10 },
  input: { color: '#fff', fontSize: 14, fontFamily: 'JetBrainsMono' },
})
```

Rules:
- Pass `hasError` to `useFieldAnimation` when the error state is known at render time (e.g. from react-hook-form). Call `shake()` imperatively on validation failure — the shake + haptic fires once, not on every render.
- For multi-field forms, call one `useFieldAnimation()` per field and pass the hook's `onFocus`/`onBlur` directly to each `TextInput`.
- `interpolateColor` handles the `hasError` branch with a ternary — `borderColor` is either a fixed red or a focus-driven interpolation. Don't try to run `interpolateColor` inside an `if` — it's a worklet call that must always execute.

### Moti (Expo — simpler Reanimated 3 wrapper)

```tsx
import { MotiView, MotiText } from 'moti'

<MotiView from={{ opacity: 0, translateY: 10 }} animate={{ opacity: 1, translateY: 0 }}
  transition={{ type: 'timing', duration: 300 }} />
```

### Core React Native `Animated` API (no Reanimated)

Use when Reanimated is **not** in the project (`react-native-reanimated` not in `package.json`). The built-in `Animated` module ships with React Native — zero extra deps.

**Decision matrix: which animation primitive to use?**

| Situation | Reach for |
|-----------|----------|
| No Reanimated, simple fade/slide | `Animated.Value` + `Animated.timing` |
| No Reanimated, press scale feedback | `TouchableOpacity` `activeOpacity` |
| No Reanimated, list item add/remove | `LayoutAnimation.configureNext(...)` |
| Reanimated installed, any gesture | `useSharedValue` + Gesture Handler |
| Reanimated installed, scroll-driven | `useScrollViewOffset` + `useAnimatedStyle` |

**`Animated.Value` — fade + slide in:**

```tsx
import { Animated, Easing } from 'react-native'
import { useRef, useEffect } from 'react'

function FadeSlideIn({ children }: { children: React.ReactNode }) {
  const opacity = useRef(new Animated.Value(0)).current
  const translateY = useRef(new Animated.Value(12)).current

  useEffect(() => {
    Animated.parallel([
      Animated.timing(opacity,     { toValue: 1, duration: 300, easing: Easing.out(Easing.cubic), useNativeDriver: true }),
      Animated.timing(translateY,  { toValue: 0, duration: 300, easing: Easing.out(Easing.cubic), useNativeDriver: true }),
    ]).start()
  }, [])

  return (
    <Animated.View style={{ opacity, transform: [{ translateY }] }}>
      {children}
    </Animated.View>
  )
}
```

**`Animated.spring` — press feedback without Reanimated:**

```tsx
import { Animated, Pressable } from 'react-native'
import { useRef } from 'react'

function SpringCard({ onPress, children }: { onPress: () => void; children: React.ReactNode }) {
  const scale = useRef(new Animated.Value(1)).current

  const pressIn  = () => Animated.spring(scale, { toValue: 0.96, useNativeDriver: true, speed: 50, bounciness: 0 }).start()
  const pressOut = () => Animated.spring(scale, { toValue: 1,    useNativeDriver: true, speed: 50, bounciness: 4  }).start()

  return (
    <Pressable onPressIn={pressIn} onPressOut={pressOut} onPress={onPress}>
      <Animated.View style={{ transform: [{ scale }] }}>
        {children}
      </Animated.View>
    </Pressable>
  )
}
```

`TouchableOpacity` is even simpler when you just need opacity feedback and no spring:

```tsx
<TouchableOpacity activeOpacity={0.6} onPress={handlePress}>
  {/* content — opacity briefly drops to 0.6 on press, no code needed */}
</TouchableOpacity>
```

**`LayoutAnimation` — animate list changes with one line:**

`LayoutAnimation.configureNext` tells RN to animate the *next* state update that changes the layout. Zero per-component code.

```tsx
import { LayoutAnimation, Platform, UIManager } from 'react-native'

// Android requires explicit enablement (no-op on iOS)
if (Platform.OS === 'android') {
  UIManager.setLayoutAnimationEnabledExperimental?.(true)
}

// Before any setState that adds/removes/reorders items:
LayoutAnimation.configureNext(LayoutAnimation.Presets.spring)
setItems(prev => prev.filter(i => i.id !== removedId))

// Or use the easing preset:
LayoutAnimation.configureNext({
  duration: 250,
  update: { type: LayoutAnimation.Types.easeInEaseOut },
  delete: { type: LayoutAnimation.Types.easeIn, property: LayoutAnimation.Properties.opacity },
  create: { type: LayoutAnimation.Types.easeOut, property: LayoutAnimation.Properties.opacity },
})
```

`LayoutAnimation.Presets`: `easeInEaseOut` (default), `linear`, `spring`.

Rules:
- `useNativeDriver: true` is critical — without it, animations run on the JS thread and drop frames
- `useNativeDriver` only supports `transform` and `opacity` — not `width`, `height`, `backgroundColor`
- For color or size animations without Reanimated, use `Animated.timing` with `useNativeDriver: false` (accepts frame drops)
- `LayoutAnimation` animates ALL layout changes in the next render — if multiple things change, they all animate. Guard with a boolean if you need to be selective.
- Reanimated 3 is strictly superior in every dimension; `Animated`/`LayoutAnimation` is the fallback when the project hasn't added it yet.

### Supabase Realtime + Animation

When data arrives from a Supabase realtime subscription, animate the new item in rather than letting it pop. Pattern for React Native:

```tsx
import { useEffect } from 'react'
import { useSharedValue, withSpring, withDelay, useAnimatedStyle } from 'react-native-reanimated'
import { supabase } from '@/lib/supabase'

// Track a list and animate new arrivals
function useLiveItems<T extends { id: string }>(table: string) {
  const [items, setItems] = useState<T[]>([])
  const [newId, setNewId] = useState<string | null>(null)

  useEffect(() => {
    const channel = supabase.channel('realtime:' + table)
      .on('postgres_changes', { event: 'INSERT', schema: 'public', table },
        (payload) => {
          setItems(prev => [payload.new as T, ...prev])
          setNewId((payload.new as T).id)
        })
      .subscribe()
    return () => { supabase.removeChannel(channel) }
  }, [table])

  return { items, newId }
}

// Per-item animated row — fades + slides in only for the newest
function AnimatedRow({ id, isNew }: { id: string; isNew: boolean }) {
  const opacity = useSharedValue(isNew ? 0 : 1)
  const translateY = useSharedValue(isNew ? -12 : 0)
  
  useEffect(() => {
    if (isNew) {
      opacity.value = withDelay(50, withSpring(1))
      translateY.value = withDelay(50, withSpring(0, { damping: 18 }))
    }
  }, [isNew])

  const style = useAnimatedStyle(() => ({
    opacity: opacity.value,
    transform: [{ translateY: translateY.value }],
  }))
  return <Animated.View style={style}>{/* row content */}</Animated.View>
}
```

Key rule: **only animate the new item** — re-animating the whole list on each subscription event is jarring and looks broken.

**Scroll direction show/hide — reveal tab bar / FAB on scroll up, hide on scroll down:**

The pattern for navigation elements that hide as the user reads, then reappear when they signal intent to navigate. The micro-interaction table lists it; here is the full implementation:

```tsx
import { useSharedValue, useAnimatedScrollHandler, useAnimatedStyle, withSpring } from 'react-native-reanimated'

const HIDE_THRESHOLD = 8   // must scroll this far down before hiding
const SHOW_THRESHOLD = 4   // must scroll this far up before showing

function useScrollDirectionVisibility(hiddenOffset = 64) {
  const lastScrollY = useSharedValue(0)
  const translateY  = useSharedValue(0)  // 0 = visible, hiddenOffset = hidden (below screen)

  const scrollHandler = useAnimatedScrollHandler({
    onScroll: (e) => {
      const current = e.contentOffset.y
      const delta   = current - lastScrollY.value

      if (current < 10) {
        // Elastic top — always show
        translateY.value = withSpring(0, { damping: 20, stiffness: 300 })
      } else if (delta > HIDE_THRESHOLD) {
        // Scrolling down → hide
        translateY.value = withSpring(hiddenOffset, { damping: 20, stiffness: 300 })
      } else if (delta < -SHOW_THRESHOLD) {
        // Scrolling up → reveal
        translateY.value = withSpring(0, { damping: 20, stiffness: 300 })
      }

      lastScrollY.value = current
    },
  })

  const barStyle = useAnimatedStyle(() => ({
    transform: [{ translateY: translateY.value }],
  }))

  return { scrollHandler, barStyle }
}

// Usage — bottom tab bar that hides when reading content:
function BookScreen() {
  const { scrollHandler, barStyle } = useScrollDirectionVisibility(80)

  return (
    <View style={{ flex: 1 }}>
      <Animated.ScrollView
        onScroll={scrollHandler}
        scrollEventThrottle={16}
        contentContainerStyle={{ paddingBottom: 80 }}
      >
        {/* content */}
      </Animated.ScrollView>
      <Animated.View style={[styles.tabBar, barStyle]}>
        {/* tab items */}
      </Animated.View>
    </View>
  )
}
```

Rules:
- **Track `lastScrollY` separately from `scrollY`** — `delta` is frame-to-frame change, not absolute position. Reading from 0 each time would hide on any downward scroll.
- **`current < 10` force-show** — elastic overscroll at the top snaps `delta` negative → positive rapidly; anchoring to y < 10 prevents flicker.
- **For a top header** that hides on scroll-down: same pattern, hidden state = `-height` (translate up off-screen), visible = 0.
- **For a FAB** (floating action button): use `opacity` + `scale` instead of translateY — `opacity: 1→0`, `scale: 1→0.82` — floating elements feel more natural fading than sliding.
- **For Expo Router `<Tabs>`** that should auto-hide: render the custom tab bar as an `Animated.View` absolutely positioned at the bottom, driven by this hook. The native `<Tabs>` bar cannot be animated this way — you must set `tabBar={...}` with a custom component.

**Reanimated `Keyframe` API — custom entering/exiting beyond the presets:**

Built-in presets (`FadeIn`, `FadeInDown`, `SlideInLeft`, etc.) cover 80% of cases. Use `Keyframe` when you need multi-stop precision — a hold, a bounce, a direction change — that no preset offers, or exact per-stop `easing` control.

```tsx
import Animated, { Keyframe, Easing } from 'react-native-reanimated'

// Terminal / phosphor aesthetic — slides in from left, slight compress-then-expand
const terminalEnter = new Keyframe({
  0: {
    opacity: 0,
    transform: [{ translateX: -14 }, { scale: 0.97 }],
    easing: Easing.out(Easing.cubic),
  },
  100: {
    opacity: 1,
    transform: [{ translateX: 0 }, { scale: 1 }],
  },
}).duration(220)

// Exit — compress right, fade
const terminalExit = new Keyframe({
  0: {
    opacity: 1,
    transform: [{ translateX: 0 }, { scale: 1 }],
    easing: Easing.in(Easing.cubic),
  },
  100: {
    opacity: 0,
    transform: [{ translateX: 10 }, { scale: 0.96 }],
  },
}).duration(160)

// Multi-stop — bounce enter with precise hold at overshoot:
const bounceEnter = new Keyframe({
  0:   { opacity: 0, transform: [{ translateY: 18 }], easing: Easing.out(Easing.cubic) },
  72:  { opacity: 1, transform: [{ translateY: -4 }], easing: Easing.inOut(Easing.cubic) },
  100: { opacity: 1, transform: [{ translateY:  0 }] },
}).duration(320)

// Usage — identical to built-in presets:
<Animated.View entering={terminalEnter} exiting={terminalExit}>
  {/* component */}
</Animated.View>

// Chain delay + duration (same API as built-in presets):
entering={bounceEnter.delay(80)}
```

`Keyframe` vs built-in presets:

| Built-in (`FadeInDown`, etc.) | `Keyframe` |
|-------------------------------|------------|
| Quick setup for standard entrances | Multi-stop sequences (bounce, hold, reversal) |
| `.springify()`, `.damping()`, `.delay()` modifiers | Per-keyframe `easing` — different curve per segment |
| 80% of cases | Phosphor aesthetic, deliberate custom personality |

Rules:
- Keys are percentages `0–100`. Each key can set `easing` — it applies to the segment *from* that key to the next.
- `transform` values in keyframes follow the same array format as `useAnimatedStyle`.
- **Do NOT use `Keyframe` for gesture-driven animations** — use `withSpring`/`withTiming` in `useAnimatedStyle`. `Keyframe` is lifecycle-only (mount/unmount).
- Omitting `easing` on a key defaults to `linear` for that segment. Set it explicitly on `0` to control the full animation curve.

### WebGL / GLSL (r3f or raw canvas)

Key patterns: per-frame grain via `uTime`, simplex noise for organic movement, `mix()` for smooth transitions, `smoothstep()` for edge control.

```glsl
// Grain overlay (fragment)
float grain(vec2 uv, float t) {
  return fract(sin(dot(uv * 1000.0 + t, vec2(12.9898, 78.233))) * 43758.5453);
}
void main() {
  float g = grain(vUv, uTime * 0.5) * 0.08;
  gl_FragColor = vec4(vec3(g), 1.0);
}
```

#### Feedback Loop (Touch Designer style) — trails, echo, displacement

TD's signature aesthetic comes from **ping-pong render targets**: each frame reads the previous frame's output as a texture input, feeding it back with slight decay or distortion. This creates trails, smear/echo effects, and organic displacement.

**Three.js / r3f — ping-pong setup:**

```js
import * as THREE from 'three'

// Two render targets — swap each frame
const rtA = new THREE.WebGLRenderTarget(width, height)
const rtB = new THREE.WebGLRenderTarget(width, height)
let [read, write] = [rtA, rtB]

// Feedback material reads the previous frame
const feedbackMaterial = new THREE.ShaderMaterial({
  uniforms: {
    uPrev:  { value: read.texture },   // last frame
    uInput: { value: sourceTex },       // live webcam or scene
    uDecay: { value: 0.96 },            // <1 fades; 1.0 = infinite trail
    uDisplace: { value: 0.003 },        // UV shift per frame
    uTime:  { value: 0 },
  },
  vertexShader: /* glsl */`
    varying vec2 vUv;
    void main() { vUv = uv; gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0); }
  `,
  fragmentShader: /* glsl */`
    uniform sampler2D uPrev;
    uniform sampler2D uInput;
    uniform float uDecay;
    uniform float uDisplace;
    uniform float uTime;
    varying vec2 vUv;

    vec2 noiseDisplace(vec2 uv, float t) {
      float nx = fract(sin(dot(uv + t * 0.1, vec2(12.98, 78.23))) * 43758.5);
      float ny = fract(sin(dot(uv + t * 0.1, vec2(93.98, 17.85))) * 43758.5);
      return vec2(nx, ny) * 2.0 - 1.0;
    }

    void main() {
      vec2 displaced = vUv + noiseDisplace(vUv, uTime) * uDisplace;
      vec4 prev  = texture2D(uPrev, displaced) * uDecay;
      vec4 live  = texture2D(uInput, vUv);
      gl_FragColor = max(prev, live * 0.8); // live source bleeds through
    }
  `,
})

// In your render loop:
function renderFeedback(renderer, scene, camera) {
  feedbackMaterial.uniforms.uPrev.value = read.texture
  feedbackMaterial.uniforms.uTime.value += 0.016

  renderer.setRenderTarget(write)
  renderer.render(feedbackScene, camera) // feedbackScene uses feedbackMaterial on a plane
  renderer.setRenderTarget(null)

  ;[read, write] = [write, read] // swap — next frame reads what we just wrote
}
```

**Key controls:**

| Uniform | Effect |
|---------|--------|
| `uDecay: 0.96` | Trails fade slowly — lower = faster fade |
| `uDecay: 1.0` | Infinite accumulation — no fade |
| `uDisplace: 0.003` | Subtle drift/smear — higher = more distortion |
| `uDisplace: 0.0` | Clean echo with no spatial drift |
| `max(prev, live)` | Additive brightness (glow buildup) |
| `mix(prev, live, 0.15)` | Smooth blend — softer transition |

**Reaction-diffusion (Gray-Scott)** — organic cellular/coral patterns, fully generative:

```glsl
// Ping-pong fragment — Gray-Scott reaction-diffusion
uniform sampler2D uState; // previous RD state (r=chemical A, g=chemical B)
uniform vec2 uResolution;

// GS parameters — tune for different patterns:
// Coral: f=0.0545, k=0.062 | Spots: f=0.025, k=0.06 | Worms: f=0.078, k=0.061
uniform float uFeed;  // f: feed rate of A
uniform float uKill;  // k: kill rate of B
const float dA = 1.0, dB = 0.5;

vec4 lap(vec2 uv) { // Laplacian (discrete diffusion)
  vec2 px = 1.0 / uResolution;
  return -4.0 * texture2D(uState, uv)
    + texture2D(uState, uv + vec2(px.x, 0)) + texture2D(uState, uv - vec2(px.x, 0))
    + texture2D(uState, uv + vec2(0, px.y)) + texture2D(uState, uv - vec2(0, px.y));
}

void main() {
  vec2 uv = gl_FragCoord.xy / uResolution;
  vec4 state = texture2D(uState, uv);
  float a = state.r, b = state.g;
  float reaction = a * b * b;
  float na = a + (dA * lap(uv).r - reaction + uFeed * (1.0 - a)) * 0.5;
  float nb = b + (dB * lap(uv).g + reaction - (uKill + uFeed) * b) * 0.5;
  gl_FragColor = vec4(clamp(na, 0.0, 1.0), clamp(nb, 0.0, 1.0), 0.0, 1.0);
}
```

**UV displacement from noise** — distort any texture (webcam, image, scene) without a ping-pong:

```glsl
uniform sampler2D uTexture;
uniform float uTime;
uniform float uStrength; // 0.02–0.08 for subtle; 0.1+ for glitchy

vec2 warpUV(vec2 uv, float t) {
  float nx = sin(uv.y * 8.0 + t) * cos(uv.x * 3.0 + t * 0.7);
  float ny = cos(uv.x * 6.0 + t * 1.3) * sin(uv.y * 4.0 - t * 0.5);
  return uv + vec2(nx, ny) * uStrength;
}

void main() {
  gl_FragColor = texture2D(uTexture, warpUV(vUv, uTime));
}
```

**fBm (fractal Brownian motion) — the core tool for organic generative GLSL:**

fBm sums multiple octaves of noise at increasing frequency and decreasing amplitude. The result looks organic — clouds, terrain, skin texture, hair follicles. Every GLSL scene that reads as "natural" is built on fBm. Combine with domain warping for biological complexity.

```glsl
// --- Value noise building blocks ---

// Hash: maps any 2D point to a pseudorandom [0,1] scalar (robust, low artifact)
float hash21(vec2 p) {
  p = fract(p * vec2(234.34, 435.345));
  p += dot(p, p + 34.23);
  return fract(p.x * p.y);
}

// Smooth value noise — bilinear interpolation between hashed corners
float noise(vec2 p) {
  vec2 i = floor(p);
  vec2 f = fract(p);
  vec2 u = f * f * (3.0 - 2.0 * f); // smoothstep — removes visible grid seams
  return mix(
    mix(hash21(i),             hash21(i + vec2(1.0, 0.0)), u.x),
    mix(hash21(i + vec2(0.0, 1.0)), hash21(i + vec2(1.0, 1.0)), u.x),
    u.y
  );
}

// fBm: sum 5 octaves — frequency doubles, amplitude halves each pass
// 5 octaves: sweet spot — fewer looks mechanical, more slows GPU
float fbm(vec2 p) {
  float value     = 0.0;
  float amplitude = 0.5;
  float frequency = 1.0;
  for (int i = 0; i < 5; i++) {
    value     += amplitude * noise(p * frequency);
    frequency *= 2.07;  // slightly > 2.0 breaks up grid artifacts
    amplitude *= 0.5;
  }
  return value; // approximately [0, 1] after 5 octaves
}
```

**Using fBm** — warp UV, drive color, animate over time:

```glsl
void main() {
  vec2 uv = vUv * 3.0;               // scale controls zoom — higher = tighter pattern
  float n = fbm(uv + uTime * 0.15);  // animate by translating the noise field

  // Skin/membrane color map — dark base → pale surface, controlled contrast
  vec3 col = mix(
    vec3(0.08, 0.04, 0.02),           // dark (melanin layer)
    vec3(0.90, 0.75, 0.60),           // pale surface
    smoothstep(0.35, 0.65, n)         // widen range = softer; narrow = harder edge
  );
  gl_FragColor = vec4(col, 1.0);
}
```

**Domain warping — fBm fed back into itself:**

Output from fBm is used as input coordinates for the next fBm call. Each layer of warping makes the pattern more twisted. Iquilez's pattern: single warp `q`, then double warp `r` = biological tissue, nebulae, oil on water.

```glsl
// Single-domain warp (fast, moderately organic)
float domainWarp1(vec2 p) {
  vec2 q = vec2(fbm(p + vec2(0.0, 0.0)),
                fbm(p + vec2(5.2, 1.3)));  // offset seeds MUST differ — same collapses to no warp
  return fbm(p + 4.0 * q);
}

// Double-domain warp (more expensive, very organic — biological tissue, nebulae)
float domainWarp2(vec2 p) {
  vec2 q = vec2(fbm(p + vec2(0.0, 0.0)),
                fbm(p + vec2(5.2, 1.3)));
  vec2 r = vec2(fbm(p + 4.0 * q + vec2(1.7, 9.2)),
                fbm(p + 4.0 * q + vec2(8.3, 2.8)));
  return fbm(p + 4.0 * r);
}

// Animated — time enters only the first warp layer (subtler drift than time in both)
float domainWarpAnimated(vec2 p, float t) {
  vec2 q = vec2(fbm(p + vec2(0.0, 0.0) + t * 0.06),
                fbm(p + vec2(5.2, 1.3) + t * 0.06));
  vec2 r = vec2(fbm(p + 4.0 * q + vec2(1.7, 9.2)),
                fbm(p + 4.0 * q + vec2(8.3, 2.8)));
  return fbm(p + 4.0 * r);
}
```

**Complete r3f setup — fullscreen domain warp:**

```tsx
// Paste the noise/fbm/domainWarpAnimated functions above into the template literal
const frag = /* glsl */`
  uniform float uTime;
  varying vec2 vUv;

  float hash21(vec2 p) {
    p = fract(p * vec2(234.34, 435.345));
    p += dot(p, p + 34.23);
    return fract(p.x * p.y);
  }
  float noise(vec2 p) {
    vec2 i = floor(p), f = fract(p);
    vec2 u = f * f * (3.0 - 2.0 * f);
    return mix(
      mix(hash21(i), hash21(i + vec2(1,0)), u.x),
      mix(hash21(i + vec2(0,1)), hash21(i + vec2(1,1)), u.x), u.y);
  }
  float fbm(vec2 p) {
    float v = 0.0, a = 0.5, fr = 1.0;
    for (int i = 0; i < 5; i++) { v += a * noise(p * fr); fr *= 2.07; a *= 0.5; }
    return v;
  }

  void main() {
    vec2 p = vUv * 3.0;
    vec2 q = vec2(fbm(p + uTime * 0.06),
                  fbm(p + vec2(5.2, 1.3) + uTime * 0.06));
    vec2 r = vec2(fbm(p + 4.0 * q + vec2(1.7, 9.2)),
                  fbm(p + 4.0 * q + vec2(8.3, 2.8)));
    float n = fbm(p + 4.0 * r);
    // Warm skin/membrane palette — swap colors for different aesthetics
    vec3 col = mix(vec3(0.0, 0.0, 0.0), vec3(0.85, 0.75, 0.65),
                   smoothstep(0.35, 0.65, n));
    gl_FragColor = vec4(col, 1.0);
  }
`

function FbmScene() {
  const ref = useRef<THREE.ShaderMaterial>(null)
  useFrame(({ clock }) => {
    if (ref.current) ref.current.uniforms.uTime.value = clock.elapsedTime
  })
  return (
    <mesh>
      <planeGeometry args={[2, 2]} />
      <shaderMaterial
        ref={ref}
        uniforms={{ uTime: { value: 0 } }}
        vertexShader={`varying vec2 vUv; void main() { vUv = uv; gl_Position = vec4(position, 1.0); }`}
        fragmentShader={frag}
      />
    </mesh>
  )
}
```

**Tuning guide — what different settings produce:**

| Scale + warp | Look |
|---|---|
| `p * 2.0`, warp `4.0 * q` | Coarse, map-like terrain |
| `p * 4.0`, warp `4.0 * q` | Tight organic — skin, membrane |
| `p * 6.0`, warp `2.0 * q` | Fine fibrous — hair follicles, mycelium |
| `p * 2.0`, warp `6.0 * q` | Heavy warp — fluid streaks, oil on water |
| `p * 3.0`, double-warp `r` | Biological tissue, nebulae |

**Audio-reactive fBm** — combine with bass input from Web Audio FFT:

```glsl
uniform float uBass;    // 0–1 smoothed from Web Audio (see Audio-Reactive section)
uniform float uTime;
varying vec2 vUv;
// ... (hash21, noise, fbm from above)

void main() {
  float warpStrength = 2.0 + uBass * 6.0; // resting state + beat push
  vec2 q = vec2(fbm(vUv * 3.0 + uTime * 0.06),
                fbm(vUv * 3.0 + vec2(5.2, 1.3)));
  float n = fbm(vUv * 3.0 + warpStrength * q);
  gl_FragColor = vec4(vec3(n), 1.0);
}
```

Rules:
- **Never copy hash functions from random sources** — hash quality varies. `hash21` above is robust and low-artifact
- **`frequency *= 2.07`**, not `2.0` — exact powers of 2 create visible grid aliasing at high octave counts
- **Domain warp seed offsets must differ** — `vec2(5.2, 1.3)` and `vec2(0.0, 0.0)` must not match
- **Performance**: single-warp `fbm(p + 4.0 * q)` is ~3× faster than double-warp — use single for real-time audio-reactive work
- **On mobile (Skia `RuntimeEffect`)**: reduce to 3 octaves and single-warp — 5 octaves + double-warp is too expensive for 60fps on iPhone

---

**GLSL glitch effects — chromatic aberration, RGB split, scanlines:**

These are the primary tools for a Touch Designer / photobooth / dystopian aesthetic. GPU-side, zero layout cost.

```glsl
// Chromatic aberration (RGB split) — offset R, G, B channels by different UV amounts
uniform sampler2D uTexture;
uniform float uStrength;  // 0.005–0.02 for subtle; 0.03+ for glitchy
uniform float uTime;
varying vec2 vUv;

void main() {
  // Directional split — subtle circular aberration
  vec2 dir = vUv - 0.5;
  float dist = length(dir);
  vec2 offset = normalize(dir) * uStrength * dist;

  float r = texture2D(uTexture, vUv + offset).r;
  float g = texture2D(uTexture, vUv).g;
  float b = texture2D(uTexture, vUv - offset).b;
  gl_FragColor = vec4(r, g, b, 1.0);
}
```

```glsl
// Digital glitch — horizontal slice displacement driven by noise + time
uniform sampler2D uTexture;
uniform float uTime;
uniform float uIntensity; // 0.0 = off, 1.0 = heavy glitch
varying vec2 vUv;

float rand(float n) { return fract(sin(n) * 43758.5453); }

void main() {
  float sliceY = floor(vUv.y * 40.0) / 40.0;          // quantize into horizontal bands
  float noise  = rand(sliceY + floor(uTime * 12.0));   // changes ~12× per second
  float active = step(0.92, noise) * uIntensity;       // only ~8% of bands glitch at once
  float shift  = (rand(sliceY * 7.3 + uTime) * 2.0 - 1.0) * 0.04 * active;

  vec2 uv = vUv + vec2(shift, 0.0);
  gl_FragColor = texture2D(uTexture, uv);
}
```

```glsl
// Scanlines overlay — dark horizontal bands, TV/CRT look
uniform float uResolutionY;  // canvas height in px
varying vec2 vUv;

void main() {
  float line = mod(vUv.y * uResolutionY, 2.0);  // alternating 1px rows
  float scanline = line < 1.0 ? 0.85 : 1.0;    // darken every other row
  // Multiply over your base color/texture:
  gl_FragColor = vec4(vec3(scanline), 1.0);
  // In practice, mix this into your final composite:
  // gl_FragColor = baseColor * scanline;
}
```

Compositing in r3f (Three.js EffectComposer pattern):
```tsx
// Use @react-three/postprocessing for clean effect stacking
// Or run glitch as a final pass over the feedback render target
// uIntensity can be driven from audio (bass), a Reanimated shared value, or a JS ref
```

**r3f / React integration pattern:**

```tsx
import { useFBO, useFrame } from '@react-three/fiber'
import { useRef } from 'react'

function FeedbackEffect() {
  const targets = [useFBO(), useFBO()]
  const idx = useRef(0)

  useFrame(({ gl, scene, camera, clock }) => {
    const read = targets[idx.current]
    const write = targets[1 - idx.current]
    feedbackMat.uniforms.uPrev.value = read.texture
    feedbackMat.uniforms.uTime.value = clock.elapsedTime
    gl.setRenderTarget(write)
    gl.render(scene, camera)
    gl.setRenderTarget(null)
    idx.current = 1 - idx.current
  })

  return <mesh material={feedbackMat}><planeGeometry args={[2, 2]} /></mesh>
}
```

**Webcam → Three.js VideoTexture (live camera as GLSL input):**

The missing piece for photobooth and camera-reactive effects — pipe `getUserMedia` video into a `THREE.VideoTexture` so GLSL shaders can sample it as `uInput` or any uniform sampler.

```tsx
import { useEffect, useRef } from 'react'
import * as THREE from 'three'

// Returns a VideoTexture that updates every frame from the user's camera
// Call once on mount; pass the texture to your ShaderMaterial as a uniform
export function useWebcamTexture(): { texture: THREE.VideoTexture | null; ready: boolean } {
  const [texture, setTexture] = useState<THREE.VideoTexture | null>(null)
  const [ready, setReady] = useState(false)

  useEffect(() => {
    let video: HTMLVideoElement
    let tex: THREE.VideoTexture

    navigator.mediaDevices.getUserMedia({ video: { width: 1280, height: 720 }, audio: false })
      .then((stream) => {
        video = document.createElement('video')
        video.srcObject = stream
        video.playsInline = true
        video.muted = true
        video.play()

        video.addEventListener('playing', () => {
          tex = new THREE.VideoTexture(video)
          tex.minFilter = THREE.LinearFilter
          tex.magFilter = THREE.LinearFilter
          tex.format = THREE.RGBAFormat
          // Mirror for selfie view — negate X in GLSL or flip here:
          tex.wrapS = THREE.RepeatWrapping
          tex.repeat.x = -1  // horizontal mirror
          tex.offset.x = 1
          setTexture(tex)
          setReady(true)
        }, { once: true })
      })
      .catch((err) => console.warn('Camera access denied:', err))

    return () => {
      tex?.dispose()
      const stream = video?.srcObject as MediaStream
      stream?.getTracks().forEach(t => t.stop())
    }
  }, [])

  return { texture, ready }
}

// Usage in r3f — pass the VideoTexture as uInput to the feedback shader
function WebcamFeedback() {
  const { texture, ready } = useWebcamTexture()
  const matRef = useRef<THREE.ShaderMaterial>(null)

  useFrame(({ clock }) => {
    if (matRef.current && texture) {
      texture.needsUpdate = true  // required every frame — tells Three.js to re-upload the video frame
      matRef.current.uniforms.uInput.value = texture
      matRef.current.uniforms.uTime.value = clock.elapsedTime
    }
  })

  if (!ready || !texture) return null

  return (
    <mesh>
      <planeGeometry args={[2, 2]} />
      <shaderMaterial
        ref={matRef}
        uniforms={{ uInput: { value: texture }, uTime: { value: 0 } }}
        vertexShader={`varying vec2 vUv; void main() { vUv = uv; gl_Position = vec4(position, 1.0); }`}
        fragmentShader={`
          uniform sampler2D uInput;
          uniform float uTime;
          varying vec2 vUv;
          void main() { gl_FragColor = texture2D(uInput, vUv); }
        `}
      />
    </mesh>
  )
}
```

Rules:
- **`texture.needsUpdate = true` every frame** — without this, Three.js only uploads the first video frame. This is the most common webcam texture bug.
- **`video.playsInline = true` + `video.muted = true`** — both required for autoplay to work without user gesture on mobile.
- `tex.repeat.x = -1; tex.offset.x = 1` — mirrors the webcam for selfie orientation. Alternatively, `uv.x = 1.0 - vUv.x` in the fragment shader.
- **CORS / permissions**: `getUserMedia` requires HTTPS (or localhost). In Next.js dev, use `next dev --experimental-https`.

**Greenscreen / chroma-key GLSL — full implementation:**

Replace any color range in the webcam feed with a background texture. Works for both green-screen and blue-screen; the key is working in HSV space so hue match is color-temperature-independent.

```glsl
uniform sampler2D uInput;       // webcam VideoTexture
uniform sampler2D uBackground;  // replacement background (image or another texture)
uniform float uKeyHue;          // target hue in 0–1 (green = 0.33, blue = 0.67)
uniform float uHueTolerance;    // hue band width (0.12 for tight, 0.2 for loose)
uniform float uSpill;           // how much to suppress green spill on edges (0.5–1.0)
varying vec2 vUv;

// RGB → HSV (returns vec3(h, s, v), all 0–1)
vec3 rgb2hsv(vec3 c) {
  vec4 K = vec4(0.0, -1.0/3.0, 2.0/3.0, -1.0);
  vec4 p = mix(vec4(c.bg, K.wz), vec4(c.gb, K.xy), step(c.b, c.g));
  vec4 q = mix(vec4(p.xyw, c.r), vec4(c.r, p.yzx), step(p.x, c.r));
  float d = q.x - min(q.w, q.y);
  float e = 1.0e-10;
  return vec3(abs(q.z + (q.w - q.y) / (6.0 * d + e)), d / (q.x + e), q.x);
}

void main() {
  vec4 fg  = texture2D(uInput, vUv);
  vec4 bg  = texture2D(uBackground, vUv);
  vec3 hsv = rgb2hsv(fg.rgb);

  // Hue distance (wrap-around safe)
  float hueDist = abs(hsv.x - uKeyHue);
  hueDist = min(hueDist, 1.0 - hueDist); // handle 0/1 wrap
  
  // Key mask: smooth falloff at edges (smoothstep avoids hard aliased matte)
  float mask = smoothstep(0.0, uHueTolerance, hueDist);
  // Boost mask in low-saturation areas (hair edges, semi-transparent regions)
  mask = max(mask, 1.0 - hsv.y * 2.0); // near-grey pixels are less keyed

  // Green spill suppression — neutralise residual green cast on the matte edge
  vec3 spillFixed = fg.rgb;
  float spillAmount = (1.0 - mask) * uSpill;
  spillFixed.g -= spillAmount * fg.g;                  // remove green channel
  spillFixed.rb += spillAmount * 0.5 * fg.g;           // redistribute to r/b

  // Composite
  gl_FragColor = mix(bg, vec4(spillFixed, fg.a), mask);
}
```

Usage in r3f:
```tsx
uniforms={{
  uInput:        { value: webcamTexture },
  uBackground:   { value: bgTexture },
  uKeyHue:       { value: 0.33 },    // 0.33 = green, 0.67 = blue
  uHueTolerance: { value: 0.15 },    // widen if edges are ragged
  uSpill:        { value: 0.7 },     // lower = subtler, higher = more correction
}}
```

Tuning guidance:
- Start with `uHueTolerance: 0.15`. If the subject has holes, widen to 0.20. If the background bleeds in, narrow to 0.10.
- `uSpill: 0.7` removes the green fringe without graying out skin tones.
- For video backgrounds: make `uBackground` a `THREE.VideoTexture` and call `needsUpdate = true` each frame the same as the webcam.
- "Rate me" / analysis overlay: render UI elements to a `THREE.CanvasTexture` (draw to a 2D canvas), then use as a third layer over the composited result.

**Pixelation filter GLSL:**

```glsl
// Pixelate — quantize UVs to a grid; simplest photobooth effect, zero overhead
uniform sampler2D uTexture;
uniform vec2  uResolution;  // canvas size in px (e.g. 1280, 720)
uniform float uPixelSize;   // pixel block size in screen-px (4 = subtle, 16 = heavy, 64 = extreme)
varying vec2 vUv;

void main() {
  // Snap UVs to the nearest pixel-block corner
  vec2 pixelUV = floor(vUv * uResolution / uPixelSize) * uPixelSize / uResolution;
  gl_FragColor = texture2D(uTexture, pixelUV);
}
```

Animated pixelation (start pixelated → sharpen on reveal):
```glsl
// uPixelSize animated 64 → 1 over ~600ms; use withTiming or GSAP to drive the uniform
uniform float uPixelSize; // drive from JS: withTiming(1, { duration: 600 })
// At uPixelSize = 1, floor() is a no-op and the image is sharp
```

React hook to drive it:
```tsx
const pixelSize = useMotionValue(64)
// In useEffect: animate(pixelSize, 1, { duration: 0.6, ease: 'easeOut' })
// In useFrame: mat.uniforms.uPixelSize.value = pixelSize.get()
```

| `uPixelSize` | Look |
|---|---|
| 1–2 | Full resolution (no pixelation) |
| 4–8 | Subtle retro / lo-fi |
| 16–32 | Classic 8-bit feel |
| 48–64 | Extreme / debut reveal effect |

**Audio-reactive GLSL — Web Audio API FFT → shader uniform:**

Feed frequency data from the microphone or audio element into GLSL as a 1D data texture. Each bar of the equalizer becomes a texel — the shader reads it with `texture2D`.

```tsx
import { useEffect, useRef, useState } from 'react'
import * as THREE from 'three'

// Creates a DataTexture updated from an AnalyserNode each frame
// frequencyBinCount controls resolution (power of 2: 32–2048)
export function useAudioTexture(source: 'microphone' | HTMLMediaElement = 'microphone') {
  const analyserRef  = useRef<AnalyserNode | null>(null)
  const dataRef      = useRef<Uint8Array | null>(null)
  const [texture, setTexture] = useState<THREE.DataTexture | null>(null)

  useEffect(() => {
    const ctx = new AudioContext()
    const analyser = ctx.createAnalyser()
    analyser.fftSize = 256          // 128 frequency bins (fftSize / 2)
    analyser.smoothingTimeConstant = 0.8  // 0 = no smoothing, 1 = max lag

    const data = new Uint8Array(analyser.frequencyBinCount)  // 128 bytes, 0–255
    const tex = new THREE.DataTexture(data, analyser.frequencyBinCount, 1, THREE.LuminanceFormat)
    tex.needsUpdate = true

    let sourceNode: AudioNode

    if (source === 'microphone') {
      navigator.mediaDevices.getUserMedia({ audio: true, video: false }).then((stream) => {
        sourceNode = ctx.createMediaStreamSource(stream)
        sourceNode.connect(analyser)
        // Note: don't connect analyser to ctx.destination — you'd hear your own mic
      })
    } else {
      // HTML <audio> or <video> element
      sourceNode = ctx.createMediaElementSource(source)
      sourceNode.connect(analyser)
      analyser.connect(ctx.destination)  // do connect for media — user expects to hear it
    }

    analyserRef.current = analyser
    dataRef.current = data
    setTexture(tex)

    return () => { ctx.close() }
  }, [])

  // Call this in useFrame to push fresh FFT data to the texture each frame
  const updateTexture = () => {
    if (analyserRef.current && dataRef.current && texture) {
      analyserRef.current.getByteFrequencyData(dataRef.current)
      texture.needsUpdate = true
    }
  }

  return { texture, updateTexture }
}

// GLSL — read frequency bands from the data texture
const audioFragmentShader = /* glsl */`
  uniform sampler2D uFreq;     // 1D frequency texture (128×1 luminance)
  uniform float uTime;
  varying vec2 vUv;

  void main() {
    // Sample specific bands: bass = 0.0–0.1, mids = 0.1–0.5, highs = 0.5–1.0
    float bass   = texture2D(uFreq, vec2(0.05, 0.5)).r;  // ~100Hz
    float mid    = texture2D(uFreq, vec2(0.25, 0.5)).r;  // ~2kHz
    float treble = texture2D(uFreq, vec2(0.75, 0.5)).r;  // ~8kHz

    // Beat-reactive scale — brighten entire frame on bass hit
    float beatGlow = smoothstep(0.6, 1.0, bass) * 0.4;

    // Color shift by frequency balance
    vec3 col = vec3(bass, mid * 0.5, treble) + beatGlow;

    // Add grain for texture
    float g = fract(sin(dot(vUv * 300.0 + uTime, vec2(12.9898, 78.233))) * 43758.5) * 0.06;
    gl_FragColor = vec4(col + g, 1.0);
  }
`

// r3f usage:
function AudioReactiveScene() {
  const { texture, updateTexture } = useAudioTexture('microphone')
  const matRef = useRef<THREE.ShaderMaterial>(null)

  useFrame(({ clock }) => {
    updateTexture()
    if (matRef.current) matRef.current.uniforms.uTime.value = clock.elapsedTime
  })

  if (!texture) return null

  return (
    <mesh>
      <planeGeometry args={[2, 2]} />
      <shaderMaterial
        ref={matRef}
        uniforms={{ uFreq: { value: texture }, uTime: { value: 0 } }}
        vertexShader={`varying vec2 vUv; void main() { vUv = uv; gl_Position = vec4(position, 1.0); }`}
        fragmentShader={audioFragmentShader}
      />
    </mesh>
  )
}
```

Key frequency bands and what they drive:

| UV x range | Freq range | Drive |
|------------|------------|-------|
| `0.0–0.1` | Sub-bass (~20–100Hz) | Scale, beat flash, pulse |
| `0.1–0.3` | Bass (~100–500Hz) | Color saturation, glow |
| `0.3–0.6` | Mids (~500–4kHz) | Displacement, warp strength |
| `0.6–1.0` | Highs (~4–20kHz) | Grain intensity, shimmer |

Rules:
- `smoothingTimeConstant: 0.8` is important — raw FFT flickers too fast to look good. 0.6–0.85 is the visual sweet spot.
- **`fftSize` must be a power of 2** (`32`, `64`, `128`, `256`, `512`, `2048`). Higher = more frequency resolution, lower = more responsive to transients.
- `AudioContext` requires a user gesture to start on most browsers — call `ctx.resume()` inside a click handler if the first beat doesn't register.
- Combine with the ping-pong feedback loop: use `bass` to drive `uDecay` (louder = slower fade = more trails) and `treble` to drive `uDisplace` (high frequencies = more spatial distortion).

**Iquilez's cosine palette — procedural color generation:**

A compact formula that maps any float `t ∈ [0,1]` to a smooth, looping RGB color. `a + b * cos(2π(c*t + d))` where `a`, `b`, `c`, `d` are `vec3`. Every generative GLSL piece needs a color function — this is the right one. Pairs directly with fBm output, domain warp values, or SDF distances.

```glsl
// Core function — always include this in generative shaders
vec3 palette(float t, vec3 a, vec3 b, vec3 c, vec3 d) {
  return a + b * cos(6.28318 * (c * t + d));
}

// Presets for Yan's generative work (all derived from iquilezles.org/articles/palettes):

// Warm tech — amber to teal via ivory; pairs with Techno Goosebumps domain warp
vec3 warmTech(float t)  { return palette(t, vec3(0.5), vec3(0.5), vec3(1.0), vec3(0.00, 0.33, 0.67)); }
// Neon / phosphor — magenta, cyan, lime; terminal aesthetic
vec3 neon(float t)      { return palette(t, vec3(0.5), vec3(0.5), vec3(2.0, 1.0, 0.0), vec3(0.50, 0.20, 0.25)); }
// Skin tones — peach to russet; for biological/goosebumps aesthetic
vec3 skinTones(float t) { return palette(t, vec3(0.65, 0.40, 0.25), vec3(0.35, 0.25, 0.20), vec3(1.0), vec3(0.0, 0.10, 0.20)); }
// Ice — white to deep cyan
vec3 iceBlue(float t)   { return palette(t, vec3(0.6, 0.8, 1.0), vec3(0.4, 0.2, 0.0), vec3(1.0, 1.0, 0.5), vec3(0.0, 0.0, 0.5)); }
```

Using cosine palette with fBm (the standard pairing):

```glsl
void main() {
  vec2 uv = vUv * 3.0;
  float n = fbm(uv + uTime * 0.12);  // fBm drives palette input — smooth, organic color sweep
  vec3 col = warmTech(n);
  gl_FragColor = vec4(col, 1.0);
}
```

With domain warp for a richer result:

```glsl
void main() {
  vec2 uv = vUv * 3.0;
  float n = domainWarpAnimated(uv, uTime);  // domain-warped noise → palette
  // Offset t by time to cycle colors while keeping the spatial structure
  vec3 col = skinTones(n + uTime * 0.04);
  gl_FragColor = vec4(col, 1.0);
}
```

Tuning the `d` (phase) vec3 — per-channel phase offsets control the hue range:

| `d` | Color mood |
|-----|-----------|
| `vec3(0.0, 0.33, 0.67)` | Full spectrum (classic rainbow) |
| `vec3(0.0, 0.10, 0.20)` | Warm analogous (skin, amber, rust) |
| `vec3(0.5, 0.5, 0.5)` | Monochromatic (single hue, varies brightness) |
| `vec3(0.5, 0.2, 0.25)` | Neon / complementary pop |

---

**2D SDF (Signed Distance Field) shape primitives:**

An SDF returns the signed distance from a point `p` to the nearest edge of a shape. Negative inside, positive outside, zero on the boundary. Use `smoothstep(-aa, aa, d)` where `aa = fwidth(d)` for 1-pixel anti-aliased rendering. SDFs compose cleanly via min/max combinators and animate naturally — perfect for pores, cells, particles, and biological geometry.

```glsl
// --- Shape primitives ---

float sdCircle(vec2 p, float r) {
  return length(p) - r;
}

float sdBox(vec2 p, vec2 b) {
  vec2 d = abs(p) - b;
  return length(max(d, 0.0)) + min(max(d.x, d.y), 0.0);
}

// Rounded box: shrink box by r, inflate by r — natural rounded corners
float sdRoundedBox(vec2 p, vec2 b, float r) {
  return sdBox(p, b - r) - r;
}

float sdRing(vec2 p, float innerR, float outerR) {
  return max(length(p) - outerR, innerR - length(p));
}

// --- Combinators ---

float opUnion(float d1, float d2)     { return min(d1, d2); }
float opSubtract(float d1, float d2)  { return max(-d1, d2); } // d2 minus d1
float opIntersect(float d1, float d2) { return max(d1, d2); }

// Smooth union — blends shapes organically; k = blend zone radius (0.05–0.3)
// Creates metaball / liquid merging behavior — biological blob aesthetic
float opSmoothUnion(float d1, float d2, float k) {
  float h = clamp(0.5 + 0.5 * (d2 - d1) / k, 0.0, 1.0);
  return mix(d2, d1, h) - k * h * (1.0 - h);
}

// --- Rendering ---

// Anti-aliased alpha from any SDF value
float renderShape(float d) {
  float aa = fwidth(d); // 1-pixel-wide smooth edge regardless of zoom level
  return 1.0 - smoothstep(-aa, aa, d);
}
```

| Shape | Use in generative work |
|-------|----------------------|
| `sdCircle` | Pores, particles, bubbles, pupils |
| `sdBox` | Cells, pixels, tech panels, hexagons (rotated) |
| `sdRoundedBox` | Amoeba shapes, soft cells |
| `sdRing` | Irises, halos, ripples, annular waves |
| `opSmoothUnion` | Metaballs, biological blob merging, liquid |

**Tiled pore / goosebump pattern** — fBm-disturbed cell grid:

```glsl
void main() {
  vec2 uv = (vUv - 0.5) * 2.0; // -1 to 1

  // Distort the tiling coordinates with fBm so the grid isn't uniform
  vec2 tileUV = uv * 7.0 + fbm(uv * 2.0 + uTime * 0.04) * 0.5;
  vec2 cell   = fract(tileUV) - 0.5; // local cell coords: -0.5 to 0.5

  // Per-cell radius from hashed fBm — avoids uniform repetition
  float cellId   = fbm(floor(tileUV) * 0.37 + 0.5);
  float poreR    = 0.07 + cellId * 0.09;
  float pore     = sdCircle(cell, poreR);
  float alpha    = renderShape(pore);

  // Color: warm skin base → dark pore center
  float n = domainWarp1(uv * 1.5);
  vec3 col = mix(skinTones(n + uTime * 0.03), vec3(0.03, 0.01, 0.01), alpha);
  gl_FragColor = vec4(col, 1.0);
}
```

**Morphing between two SDF shapes:**

```glsl
// Smooth morph: t=0 is fully d1, t=1 is fully d2
float morphSDF(float d1, float d2, float t) {
  return mix(d1, d2, t); // interpolating distances warps the shape organically
}

// In main:
float t = 0.5 + 0.5 * sin(uTime * 0.8);
float d = morphSDF(sdCircle(p, 0.3), sdBox(p, vec2(0.22)), t);
float alpha = renderShape(d);
```

**Rules:**
- Always center the primitive at the origin; translate `p` to position: `sdCircle(uv - center, r)`.
- Never animate from `r = 0.0` on `sdCircle` — it looks mechanical. Use `0.02` as the minimum; pair with opacity fade.
- `fwidth(d)` requires `dFdx`/`dFdy` — works in any WebGL2 fragment shader. If targeting WebGL1, use `0.002` as a fixed AA width instead.
- Stack `opSmoothUnion` for metaballs: start with 2–3 circles driven by sin/cos offsets, `k = 0.15–0.25`.

---

**Voronoi / cellular noise — crack patterns, cells, pores:**

Voronoi returns the distance to the nearest of N randomly-placed points. Pairs naturally with 2D SDFs and fBm to create biological, cracked, or crystalline surface patterns.

```glsl
// --- Voronoi ---

// Hash a 2D point to a pseudo-random 2D offset in [0,1]
vec2 hash22(vec2 p) {
  p = vec2(dot(p, vec2(127.1, 311.7)), dot(p, vec2(269.5, 183.3)));
  return fract(sin(p) * 43758.5453);
}

// Returns x = distance to nearest point, y = id (hash of nearest cell)
vec2 voronoi(vec2 uv) {
  vec2 cell = floor(uv);
  vec2 local = fract(uv);
  float minDist = 8.0;
  vec2 minId = vec2(0.0);

  // Check 3×3 neighborhood — nearest point may be in an adjacent cell
  for (int y = -1; y <= 1; y++) {
    for (int x = -1; x <= 1; x++) {
      vec2 neighbor = vec2(float(x), float(y));
      vec2 point = hash22(cell + neighbor); // random point inside this cell
      point = 0.5 + 0.5 * sin(uTime * 0.6 + 6.28 * point); // animate
      vec2 diff = neighbor + point - local;
      float d = dot(diff, diff); // squared distance (avoid sqrt until needed)
      if (d < minDist) {
        minDist = d;
        minId = cell + neighbor;
      }
    }
  }

  return vec2(sqrt(minDist), hash22(minId).x); // .x = dist, .y = cell id [0,1]
}
```

Useful derived quantities:
```glsl
vec2 v = voronoi(uv * 6.0);
float dist  = v.x;        // distance to nearest cell center — smooth, [0, ~0.7]
float id    = v.y;        // unique per-cell float — drive color, radius, timing

// Cell interior: dark center, bright edge
float cell = smoothstep(0.0, 0.4, dist);  // 0 at center → 1 at edge

// Crack: thin bright line at cell boundary
float crack = 1.0 - smoothstep(0.0, 0.05, dist);
```

**Animated cracked-glass / biological skin:**

```glsl
void main() {
  vec2 uv = vUv * 4.0;

  // Disturb with fBm so cracks aren't perfectly straight
  vec2 warpedUV = uv + 0.3 * vec2(fbm(uv + uTime * 0.05), fbm(uv + vec2(5.2, 1.3)));
  vec2 v = voronoi(warpedUV);

  // Base: skin-tone palette driven by cell id
  vec3 base = skinTones(v.y + uTime * 0.02);

  // Overlay: dark cracks at cell edges
  float crack = 1.0 - smoothstep(0.0, 0.08, v.x);
  vec3 col = mix(base, vec3(0.02, 0.01, 0.01), crack * 0.85);

  gl_FragColor = vec4(col, 1.0);
}
```

**Voronoi + SDF pores (combining both techniques):**

```glsl
void main() {
  vec2 uv = (vUv - 0.5) * 2.0;

  // Large-scale Voronoi for cell structure
  vec2 v = voronoi(uv * 5.0 + fbm(uv + uTime * 0.04) * 0.4);

  // Small SDF circle per cell, radius driven by voronoi id
  vec2 cellUV = fract(uv * 5.0) - 0.5;
  float poreR = 0.08 + v.y * 0.10;
  float pore = renderShape(sdCircle(cellUV, poreR));

  vec3 base = warmTech(v.y);
  vec3 col = mix(base, vec3(0.02), pore);
  gl_FragColor = vec4(col, 1.0);
}
```

**Rules:**
- Always use `dot(diff, diff)` (squared distance) inside the loop; `sqrt` only once on the winner — avoids ~8 unnecessary square roots per pixel.
- Animate the hash offsets with `sin(uTime + ...)` for fluid cell movement; keep the coefficient < 1.0 or cells visibly teleport.
- Keep loop to 3×3 (9 neighbors) — sufficient for closest point; 5×5 is only needed for second-nearest-point effects.

---

**Raymarching — 3D shapes in a 2D canvas:**

Raymarching renders a 3D SDF by stepping a ray through space until it's close enough to a surface. No geometry or vertex buffers — the entire 3D scene is defined by a single `sceneSDF(vec3 p)` function.

```glsl
// --- 3D SDF primitives ---

float sdSphere(vec3 p, float r) {
  return length(p) - r;
}

float sdBox3(vec3 p, vec3 b) {
  vec3 d = abs(p) - b;
  return length(max(d, 0.0)) + min(max(d.x, max(d.y, d.z)), 0.0);
}

float sdTorus(vec3 p, vec2 t) { // t.x = major r, t.y = tube r
  vec2 q = vec2(length(p.xz) - t.x, p.y);
  return length(q) - t.y;
}

// 3D smooth union (same as 2D opSmoothUnion)
float opSmoothUnion3(float d1, float d2, float k) {
  float h = clamp(0.5 + 0.5 * (d2 - d1) / k, 0.0, 1.0);
  return mix(d2, d1, h) - k * h * (1.0 - h);
}

// --- Scene ---

float sceneSDF(vec3 p) {
  // Slowly rotate the whole scene
  float angle = uTime * 0.3;
  mat2 rot = mat2(cos(angle), -sin(angle), sin(angle), cos(angle));
  p.xz = rot * p.xz;

  float sphere = sdSphere(p - vec3(0.3, 0.0, 0.0), 0.5);
  float blob   = sdSphere(p - vec3(-0.3, 0.1 * sin(uTime), 0.0), 0.4);
  return opSmoothUnion3(sphere, blob, 0.3);
}

// --- Soft normals (for lighting) ---

vec3 calcNormal(vec3 p) {
  const float eps = 0.001;
  return normalize(vec3(
    sceneSDF(p + vec3(eps, 0, 0)) - sceneSDF(p - vec3(eps, 0, 0)),
    sceneSDF(p + vec3(0, eps, 0)) - sceneSDF(p - vec3(0, eps, 0)),
    sceneSDF(p + vec3(0, 0, eps)) - sceneSDF(p - vec3(0, 0, eps))
  ));
}

// --- Raymarcher ---

const int MAX_STEPS = 80;
const float MAX_DIST = 10.0;
const float HIT_THRESHOLD = 0.001;

float raymarch(vec3 ro, vec3 rd) {
  float t = 0.0;
  for (int i = 0; i < MAX_STEPS; i++) {
    float d = sceneSDF(ro + rd * t);
    if (d < HIT_THRESHOLD) return t;  // hit
    if (t > MAX_DIST) break;          // miss
    t += d;                           // safe step (SDF guarantees no overshoot)
  }
  return -1.0; // no hit
}

// --- Main ---

void main() {
  vec2 uv = (vUv - 0.5) * 2.0;
  uv.x *= uResolution.x / uResolution.y; // correct aspect ratio

  // Camera: positioned at z=2, looking at origin
  vec3 ro = vec3(0.0, 0.0, 2.0);        // ray origin
  vec3 rd = normalize(vec3(uv, -1.0));  // ray direction

  float t = raymarch(ro, rd);

  vec3 col;
  if (t > 0.0) {
    vec3 p = ro + rd * t;
    vec3 n = calcNormal(p);

    // Simple diffuse + rim lighting
    vec3 lightDir = normalize(vec3(1.0, 1.5, 2.0));
    float diff = max(dot(n, lightDir), 0.0);
    float rim  = 1.0 - max(dot(-rd, n), 0.0);

    // Color: cosine palette driven by normal's y-component + time
    vec3 baseCol = warmTech(n.y * 0.5 + 0.5 + uTime * 0.05);
    col = baseCol * (0.2 + 0.8 * diff) + 0.3 * rim * vec3(0.9, 0.7, 0.5);
  } else {
    col = vec3(0.0); // background
  }

  // Gamma correction
  col = pow(col, vec3(0.4545));
  gl_FragColor = vec4(col, 1.0);
}
```

r3f setup for raymarcher (fullscreen quad):
```tsx
// RaymarchScene.tsx
import { useRef } from 'react'
import { useFrame, useThree } from '@react-three/fiber'
import * as THREE from 'three'

const vert = `
  varying vec2 vUv;
  void main() { vUv = uv; gl_Position = vec4(position, 1.0); }
`
const frag = /* glsl */ `
  uniform float uTime;
  uniform vec2 uResolution;
  varying vec2 vUv;
  // ... (paste sceneSDF, calcNormal, raymarch, main from above)
`

export function RaymarchScene() {
  const matRef = useRef<THREE.ShaderMaterial>(null)
  const { size } = useThree()

  useFrame(({ clock }) => {
    if (!matRef.current) return
    matRef.current.uniforms.uTime.value = clock.getElapsedTime()
  })

  return (
    <mesh>
      <planeGeometry args={[2, 2]} />
      <shaderMaterial
        ref={matRef}
        vertexShader={vert}
        fragmentShader={frag}
        uniforms={{
          uTime: { value: 0 },
          uResolution: { value: new THREE.Vector2(size.width, size.height) },
        }}
      />
    </mesh>
  )
}
```

**Rules:**
- `MAX_STEPS = 80` for real-time (60fps). Raise to 128+ for offline renders.
- Soft normals via central differences (6 SDF calls) are correct — don't use forward differences (3 calls, cheap but inaccurate at edges).
- Always gamma-correct (`pow(col, vec3(0.4545))`) — without it colors look flat and washed out.
- `calcNormal` has an eps of `0.001` — if you have very thin features, reduce to `0.0005`; too small causes numerical noise.
- Always pass `uResolution` and correct aspect with `uv.x *= width/height` — without it the scene is stretched.
- Keep `sceneSDF` cheap: avoid loops inside it. SDF is called O(MAX_STEPS * pixel_count) times per frame.

---

## Curl Noise — Smooth Organic Flow Fields (GLSL)

Curl noise is a divergence-free vector field derived from the curl of a 3D noise function. Because it has zero divergence (like real fluid), particles moving in a curl field flow smoothly without bunching or dispersing — they trace continuous, looping paths. Essential for biological motion: immune cells, smoke, hair dynamics, pore fields (Techno Goosebumps use case).

The 2D curl of a scalar potential `p(x,y)` is `vec2(dp/dy, -dp/dx)`. Sampling fBm at four offset points and finite-differencing gives the derivative numerically.

```glsl
// Requires the fbm() function defined in the fBm section above.

// Returns a 2D tangent vector — zero divergence, continuous flow
vec2 curlNoise(vec2 p, float t) {
  float eps = 0.001;
  float n1 = fbm(vec2(p.x,       p.y + eps) + t * 0.1);
  float n2 = fbm(vec2(p.x,       p.y - eps) + t * 0.1);
  float n3 = fbm(vec2(p.x + eps, p.y)       + t * 0.1);
  float n4 = fbm(vec2(p.x - eps, p.y)       + t * 0.1);
  float dny_dx = (n3 - n4) / (2.0 * eps);
  float dnx_dy = (n1 - n2) / (2.0 * eps);
  return vec2(dnx_dy, -dny_dx);
}
```

**Particle trails using curl** (ping-pong update pass):
```glsl
// In the state update shader — advance each particle by one curl step
void main() {
  vec4 state = texture2D(uParticleState, vUv);  // .xy = position (0..1), .zw = velocity
  vec2 pos   = state.xy;

  vec2 flow = curlNoise(pos * 2.0, uTime);  // scale controls density of flow features
  pos += flow * 0.004;                       // small step keeps motion smooth
  pos  = fract(pos);                         // wrap at canvas boundaries

  gl_FragColor = vec4(pos, state.zw);
}
```

**Render pass** — draw trails by accumulating low-alpha splats per particle:
```glsl
void main() {
  vec2 pos   = texture2D(uParticleState, vUv).xy;
  vec2 field = curlNoise(pos * 2.0, uTime);
  float speed = length(field);               // ~0..1

  vec3 col = warmTech(speed);                // cosine palette — speed → color
  gl_FragColor = vec4(col, 0.03);            // low alpha → trails accumulate
}
```

**Rules:**
- `eps = 0.001` for smooth gradients. Larger → blocky field; smaller → numerical noise.
- Scale input coordinates (`pos * 2.0`) to control flow feature size. Smaller multiplier = larger, lazier swirls.
- Keep the step size small (`0.004` per frame) — large steps skip across field features, losing continuity.
- Combine: warp `pos` through `domainWarpAnimated()` before passing to `curlNoise` for extra biological complexity.
- Particle count ≤ 128×128 (16k) for real-time 60fps. For 512×512 state texture, target 30fps or use compute shaders.

---

## r3f Post-Processing — Bloom + Vignette + Film Grain

The finishing layer for generative r3f scenes. `@react-three/postprocessing` wraps `postprocessing` (pmndrs) so all effects compose into a single render pass — no per-effect draw calls, no intermediate framebuffers to manage manually.

```bash
npm install @react-three/postprocessing postprocessing
```

```tsx
// PostProcessingStack.tsx
import { EffectComposer, Bloom, Vignette, Noise } from '@react-three/postprocessing'
import { BlendFunction, KernelSize } from 'postprocessing'

export function PostProcessingStack() {
  return (
    <EffectComposer>
      {/* Bloom — glow on luminance threshold; good for GLSL emissive surfaces */}
      <Bloom
        luminanceThreshold={0.3}
        luminanceSmoothing={0.9}
        intensity={0.8}
        kernelSize={KernelSize.MEDIUM}
      />
      {/* Vignette — dark edges focus attention inward */}
      <Vignette
        offset={0.3}
        darkness={0.6}
        blendFunction={BlendFunction.NORMAL}
      />
      {/* Film grain — adds analogue texture; should be felt, not seen */}
      <Noise
        premultiply
        blendFunction={BlendFunction.ADD}
        opacity={0.08}
      />
    </EffectComposer>
  )
}
```

**Usage — add after scene content inside `<Canvas>`:**
```tsx
function GenerativeScene() {
  return (
    <Canvas>
      <RaymarchScene />
      <PostProcessingStack />  {/* always last */}
    </Canvas>
  )
}
```

**Chromatic aberration** (RGB split — glitch aesthetic):
```tsx
import { ChromaticAberration } from '@react-three/postprocessing'
import { Vector2 } from 'three'

// Inside EffectComposer, before Bloom:
<ChromaticAberration
  offset={new Vector2(0.0025, 0.0025)}
  radialModulation={false}
  modulationOffset={0.5}
/>
```

**Scanlines** (CRT / phosphor terminal aesthetic):
```tsx
import { Scanline } from '@react-three/postprocessing'

<Scanline
  blendFunction={BlendFunction.OVERLAY}
  density={1.5}
  opacity={0.15}
/>
```

**Depth of field** (focus blur for 3D raymarched scenes):
```tsx
import { DepthOfField } from '@react-three/postprocessing'

<DepthOfField
  focusDistance={0.0}
  focalLength={0.02}
  bokehScale={3}
/>
```

**Rules:**
- `EffectComposer` runs all effects in one multi-pass. Never nest two `EffectComposer` instances.
- Order: Chromatic Aberration → Bloom → Vignette → Noise. Aberrate first, then glow the split channels.
- `premultiply` on `Noise` prevents halo artifacts around bright areas.
- For the Techno Goosebumps biological aesthetic: low grain (`0.08`) + gentle vignette (`offset: 0.3, darkness: 0.5`) + minimal bloom (`intensity: 0.3`). Heavy bloom reads sci-fi; restraint reads organic.
- `BlendFunction.ADD` on Noise is brighter. `BlendFunction.SCREEN` is gentler. Use `NORMAL` with low opacity for accurate film grain.

---

## Ping-Pong FBO — GPU Particle State (r3f + drei)

The curl noise section shows the _shader logic_ for a particle update pass, but the actual render-target plumbing is what makes it run on the GPU. This is the r3f pattern using `useFBO` from `@react-three/drei`.

```bash
npm install @react-three/drei @react-three/fiber three
```

The core idea: two `WebGLRenderTarget`s (A and B) swap roles each frame — one is the "read" state (last frame's positions), one is the "write" target (this frame). A full-screen quad samples the read texture, runs the physics shader, and writes new positions into the write target. The render shader then reads the write target to place particles.

```tsx
// GPUParticles.tsx — ping-pong particle state with curl noise
import { useRef, useMemo } from 'react'
import { useFBO } from '@react-three/drei'
import { useFrame, createPortal, useThree } from '@react-three/fiber'
import * as THREE from 'three'

const SIZE = 128  // 128×128 = 16,384 particles

// Minimal vertex shader for the full-screen update quad
const updateVert = /* glsl */`
  varying vec2 vUv;
  void main() {
    vUv = uv;
    gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
  }
`

// State update fragment — advances particles by one curl step
const updateFrag = /* glsl */`
  uniform sampler2D uState;   // current particle positions (.xy = pos 0..1)
  uniform float uTime;
  varying vec2 vUv;

  // --- paste fbm() and curlNoise() from the GLSL sections above ---

  void main() {
    vec2 pos = texture2D(uState, vUv).xy;
    vec2 flow = curlNoise(pos * 2.5, uTime);
    pos += flow * 0.003;
    pos = fract(pos);         // wrap: 0..1 boundary
    gl_FragColor = vec4(pos, 0.0, 1.0);
  }
`

// Render fragment — visualise particles as soft round splats
const renderFrag = /* glsl */`
  uniform sampler2D uState;
  uniform float uTime;
  varying vec2 vUv;

  void main() {
    vec2 pos = texture2D(uState, vUv).xy;
    // Distance from this fragment to this particle's screen position
    // Particle space (0..1) → NDC (-1..1) → screen depends on aspect;
    // for a square canvas this is fine.
    float dist = length(vUv - pos);
    float alpha = 1.0 - smoothstep(0.001, 0.008, dist);
    gl_FragColor = vec4(1.0, 0.95, 0.85, alpha * 0.08);
  }
`

export function GPUParticles() {
  const { gl, scene, camera } = useThree()

  // Two FBOs for ping-pong
  const fboA = useFBO(SIZE, SIZE, { type: THREE.FloatType })
  const fboB = useFBO(SIZE, SIZE, { type: THREE.FloatType })
  const pingPong = useRef({ read: fboA, write: fboB })

  // Update scene: a full-screen quad that runs the physics shader
  const updateScene = useMemo(() => new THREE.Scene(), [])
  const updateCamera = useMemo(() => new THREE.OrthographicCamera(-1, 1, 1, -1, 0, 1), [])

  const updateMat = useRef<THREE.ShaderMaterial>(null)
  const renderMat = useRef<THREE.ShaderMaterial>(null)

  // Seed the initial FBO with random positions
  useMemo(() => {
    const data = new Float32Array(SIZE * SIZE * 4)
    for (let i = 0; i < SIZE * SIZE; i++) {
      data[i * 4]     = Math.random()  // x
      data[i * 4 + 1] = Math.random()  // y
    }
    const tex = new THREE.DataTexture(data, SIZE, SIZE, THREE.RGBAFormat, THREE.FloatType)
    tex.needsUpdate = true
    // Prime both FBOs with the seed texture so the first frame has valid state
    ;[fboA, fboB].forEach(fbo => {
      gl.setRenderTarget(fbo)
      // A simple blit: render a quad that just outputs the seed texture
      gl.clear()
      gl.setRenderTarget(null)
    })
  }, [])

  useFrame(({ gl, clock }) => {
    const { read, write } = pingPong.current
    if (!updateMat.current || !renderMat.current) return

    // 1. Update pass — read current state, write next state
    updateMat.current.uniforms.uState.value = read.texture
    updateMat.current.uniforms.uTime.value = clock.getElapsedTime()
    gl.setRenderTarget(write)
    gl.render(updateScene, updateCamera)
    gl.setRenderTarget(null)

    // 2. The render shader reads the freshly written state
    renderMat.current.uniforms.uState.value = write.texture

    // 3. Swap: write becomes read for the next frame
    pingPong.current = { read: write, write: read }
  })

  return (
    <>
      {/* Full-screen update quad — rendered to FBO, invisible in main scene */}
      {createPortal(
        <mesh>
          <planeGeometry args={[2, 2]} />
          <shaderMaterial
            ref={updateMat}
            vertexShader={updateVert}
            fragmentShader={updateFrag}
            uniforms={{ uState: { value: null }, uTime: { value: 0 } }}
          />
        </mesh>,
        updateScene
      )}

      {/* Render pass — a full-screen additive quad in the main scene */}
      <mesh>
        <planeGeometry args={[2, 2]} />
        <shaderMaterial
          ref={renderMat}
          vertexShader={updateVert}  // same simple vert
          fragmentShader={renderFrag}
          uniforms={{ uState: { value: null }, uTime: { value: 0 } }}
          transparent
          blending={THREE.AdditiveBlending}
          depthWrite={false}
        />
      </mesh>
    </>
  )
}
```

**Rules:**
- `THREE.FloatType` FBOs require the `OES_texture_float` extension (supported in all modern WebGL2 contexts). No action needed — Three.js checks automatically.
- `useFBO` from drei is preferred over `new THREE.WebGLRenderTarget(...)` — it handles resize, cleanup, and the React ref lifecycle.
- `createPortal(children, scene)` from r3f renders `children` into an offscreen scene without affecting the main scene graph. This is how the update quad stays invisible.
- Keep SIZE ≤ 256 (65,536 particles) for 60fps on mobile GPUs. 512 (262k) is fine on desktop.
- Seed both FBOs with the same initial data or the first swap frame will read garbage from the unprimed FBO.
- For 3D curl noise, upgrade `uState` to RGBA: `.xy = position`, `.zw = velocity` or `.zw = additional state`.

---

## Reaction-Diffusion — Gray-Scott Model (GLSL)

Reaction-diffusion simulates two chemicals (A and B) diffusing and reacting. The Gray-Scott parameterization produces a wide zoo of biological patterns: spots, stripes, labyrinthine mazes, pores, coral, and skin textures. This is the biological pattern engine for Techno Goosebumps — pore fields, skin detail, cellular growth.

The model: chemical A is "activator" (default 1.0, eaten by the reaction), chemical B is "inhibitor" (created by the reaction). Two parameters, `feed` and `kill`, control which pattern emerges.

```glsl
// reaction_diffusion.frag — Gray-Scott, single ping-pong step
precision highp float;

uniform sampler2D uState;    // current state: .r = A concentration, .g = B concentration
uniform vec2 uResolution;
uniform float uFeed;
uniform float uKill;
uniform float uDa;           // diffusion rate A — typically 1.0
uniform float uDb;           // diffusion rate B — typically 0.5

varying vec2 vUv;

// 2D discrete Laplacian — 9-point stencil (more accurate than 5-point for RD)
vec2 laplacian(sampler2D tex, vec2 uv, vec2 pixel) {
  vec2 sum = vec2(0.0);
  sum += texture2D(tex, uv + vec2(-pixel.x, -pixel.y)).rg * 0.05;
  sum += texture2D(tex, uv + vec2(       0, -pixel.y)).rg * 0.20;
  sum += texture2D(tex, uv + vec2( pixel.x, -pixel.y)).rg * 0.05;
  sum += texture2D(tex, uv + vec2(-pixel.x,        0)).rg * 0.20;
  sum += texture2D(tex, uv                            ).rg *-1.00;  // center, weight sum = 0
  sum += texture2D(tex, uv + vec2( pixel.x,        0)).rg * 0.20;
  sum += texture2D(tex, uv + vec2(-pixel.x,  pixel.y)).rg * 0.05;
  sum += texture2D(tex, uv + vec2(       0,  pixel.y)).rg * 0.20;
  sum += texture2D(tex, uv + vec2( pixel.x,  pixel.y)).rg * 0.05;
  return sum;
}

void main() {
  vec2 pixel = 1.0 / uResolution;
  vec2 state = texture2D(uState, vUv).rg;

  float A = state.r;
  float B = state.g;

  vec2 lap = laplacian(uState, vUv, pixel);

  // Gray-Scott reaction equations:
  //   dA/dt = Da*∇²A − A*B² + f*(1−A)
  //   dB/dt = Db*∇²B + A*B² − (k+f)*B
  float reaction = A * B * B;

  float newA = A + (uDa * lap.r - reaction + uFeed * (1.0 - A));
  float newB = B + (uDb * lap.g + reaction - (uKill + uFeed) * B);

  gl_FragColor = vec4(clamp(newA, 0.0, 1.0), clamp(newB, 0.0, 1.0), 0.0, 1.0);
}
```

**Visualization shader** — map B concentration to color (plug in cosine palette for organic tones):
```glsl
// rd_render.frag — read state, map B → color
uniform sampler2D uState;
varying vec2 vUv;

// cosine palette — biological: warm tan → deep umber
vec3 bioColor(float t) {
  return vec3(0.6, 0.4, 0.2)
       + vec3(0.4, 0.3, 0.2) * cos(6.28318 * (vec3(1.0) * t + vec3(0.0, 0.1, 0.2)));
}

void main() {
  float B = texture2D(uState, vUv).g;
  gl_FragColor = vec4(bioColor(B), 1.0);
}
```

**Pattern presets** — `feed` and `kill` control everything:

| Pattern | feed | kill | Looks like |
|---------|------|------|------------|
| Spots | 0.035 | 0.065 | Leopard, pores, bubbles |
| Stripes | 0.035 | 0.060 | Zebra, coral, wood grain |
| Labyrinth | 0.037 | 0.060 | Brain coral, fingerprints |
| Mitosis | 0.028 | 0.062 | Dividing cells, bacterial growth |
| Holes | 0.039 | 0.058 | Swiss cheese, negative-space spots |
| Chaos | 0.026 | 0.051 | Turbulent organic noise |

Techno Goosebumps pore field: `feed=0.037, kill=0.060` (labyrinthine) or `feed=0.035, kill=0.065` (round pores).

**r3f integration** — same ping-pong FBO setup as above, but seed with noise instead of random positions:
```tsx
// Seed: A=1 everywhere, B=1 in a small center region (or noise splats)
const data = new Float32Array(SIZE * SIZE * 4)
for (let i = 0; i < SIZE * SIZE; i++) {
  data[i * 4]     = 1.0   // A = 1
  data[i * 4 + 1] = 0.0   // B = 0
}
// Drop a few seeds of B to kick off the reaction
for (let i = 0; i < 20; i++) {
  const x = Math.floor(Math.random() * SIZE)
  const y = Math.floor(Math.random() * SIZE)
  for (let dy = -3; dy <= 3; dy++) {
    for (let dx = -3; dx <= 3; dx++) {
      const idx = ((y + dy + SIZE) % SIZE * SIZE + (x + dx + SIZE) % SIZE) * 4
      data[idx]     = 0.0  // A = 0
      data[idx + 1] = 1.0  // B = 1
    }
  }
}
```

**Rules:**
- RD is simulation-step-rate-sensitive. Each `useFrame` tick should run 8–16 sub-steps for visible pattern growth (run the update shader multiple times per frame by looping the ping-pong swap).
- Clamp A and B to `[0, 1]` per step — without it the values diverge and the simulation dies.
- Resolution: 256×256 is enough for interesting patterns; 512×512 for fine detail. Larger = more GPU cost per step.
- The 9-point Laplacian stencil (above) is more accurate than the 5-point version. For very fine patterns (spots near Turing instability boundary), the 5-point version develops grid artifacts.
- Animate `uFeed`/`uKill` over time (`feed ± sin(t)*0.003`) to watch patterns morph between behaviors — effective for a living-skin effect.
- Combine with the curl noise field: use the curl velocity as a slow advection term (`pos += flow * 0.0001` on the state UVs) so the pattern slowly drifts across the surface — biological, never static.

---

## Micro-Interaction Patterns

| Pattern | Best approach | Key values |
|---------|--------------|----------|
| Button press feedback | CSS `active` + scale | `scale(0.96)`, 100ms ease-out |
| Hover lift | CSS transition | `translateY(-2px)` + shadow, 150ms |
| Toggle switch | Framer Motion / CSS | spring or 200ms ease-in-out |
| Modal appear | Framer Motion AnimatePresence | fade + scale(0.96→1), 250ms |
| List item stagger | Framer Motion / GSAP | 30–50ms per item, ease-out |
| Skeleton shimmer | CSS `@keyframes` | gradient sweep, 1.5s linear infinite |
| Page transition | Framer Motion / GSAP | fade + slight Y shift, 300ms |
| Pull-to-refresh | Reanimated 3 | spring, clamp displacement |
| Scroll reveal | Scroll-driven CSS or ScrollTrigger | threshold 20–30% from bottom |
| Sticky header on scroll-past | IntersectionObserver + `AnimatePresence` / `interpolate` | appears when hero exits viewport; fade-in 200ms + `-8px` → `0` translateY |
| Number count-up | GSAP `gsap.to(obj, { val })` | ease-out, duration matched to magnitude |
| Text character reveal | GSAP SplitText or manual split | stagger 0.02–0.04s, power3.out |
| Ink/grain texture | GLSL fragment shader | `uTime`-driven noise, low alpha overlay |
| Loading progress (determinate) | CSS `scaleX` or Reanimated | `withTiming(pct, { duration: 300, easing: Easing.out(Easing.quad) })` |
| Loading progress (indeterminate) | CSS `@keyframes` | sweeping gradient, 1.2s ease-in-out infinite |
| Glow / aura pulse | CSS animation | `box-shadow` pulse on `@keyframes`, 2–4s ease-in-out infinite |
| Shake / error feedback | CSS `@keyframes` or Reanimated `withSequence` | alternating `translateX`, ~500ms, 6 keyframes |
| Tab / segment switch | Framer Motion `layoutId` pill or Reanimated `withSpring` on indicator | pill slides under active tab; 200ms spring, not a hard jump |
| Hover reveal card | CSS `position:absolute` + `transform` | scale + opacity, set `transform-origin` to edge nearest trigger |
| Simulated async progress | Framer Motion `useMotionValue` / Reanimated `withTiming` | asymptote to 95%, snap to 100% on complete |
| Optimistic UI state | Framer Motion `AnimatePresence` + local state | animate instantly, rollback in catch |
| Breathing empty state | Reanimated `withRepeat` + `Easing.inOut(Easing.sin)` | 0.3–0.7 opacity ping-pong, 2800ms/cycle; invitation feel, not error |
| List gradient fade | `expo-linear-gradient` LinearGradient overlay | 72px height, `pointerEvents="none"`, bg-color match required |
| Card swipe stack | Reanimated + RNGH Pan — rotate+translate, threshold or velocity fling | 35% width threshold, 800px/s velocity; snap back with `withSpring(0, {damping:22})` |
| Drag-to-reorder row | LongPress (400ms) + Pan `Gesture.Simultaneous`, shift others with `withSpring` | `ITEM_HEIGHT` must be fixed; haptic on lift + drop; guard `onUpdate` with `isDragging` |
| Drum-roll / wheel picker | Reanimated `useAnimatedScrollHandler` + `interpolate` on `ScrollView` with `snapToInterval` | `ITEM_HEIGHT: 44`, `decelerationRate: "fast"`, `Haptics.selectionAsync()` on `onMomentumEnd` |

**IntersectionObserver sticky header — appears once user scrolls past a section:**

The pattern for a sticky header that fades in only after a specific element (e.g. a book cover, a hero) has left the viewport:

```tsx
// React / Next.js
'use client'
import { useEffect, useRef, useState } from 'react'
import { motion, AnimatePresence } from 'framer-motion'

function useScrolledPast(offsetPx = 0) {
  const sentinelRef = useRef<HTMLDivElement>(null)
  const [passed, setPassed] = useState(false)

  useEffect(() => {
    const el = sentinelRef.current
    if (!el) return
    const observer = new IntersectionObserver(
      ([entry]) => setPassed(!entry.isIntersecting),
      { rootMargin: `${-offsetPx}px 0px 0px 0px` }
    )
    observer.observe(el)
    return () => observer.disconnect()
  }, [offsetPx])

  return { sentinelRef, passed }
}

// Usage: place a zero-height sentinel right after the watched element
function BookPage({ book, quotes }: { book: Book; quotes: Quote[] }) {
  const { sentinelRef, passed } = useScrolledPast()

  return (
    <>
      <AnimatePresence>
        {passed && (
          <motion.header
            key="sticky-header"
            initial={{ opacity: 0, y: -8 }}
            animate={{ opacity: 1, y: 0 }}
            exit={{ opacity: 0, y: -8 }}
            transition={{ duration: 0.2, ease: 'easeOut' }}
            className="fixed top-0 inset-x-0 z-50 bg-zinc-950/90 backdrop-blur-sm px-6 py-3 border-b border-white/5"
          >
            <p className="font-mono text-sm text-zinc-200 truncate">{book.title}</p>
          </motion.header>
        )}
      </AnimatePresence>

      {/* Hero / book cover section */}
      <section className="min-h-screen flex items-center justify-center">
        {/* book cover */}
      </section>

      {/* Sentinel — zero-height, placed right after the watched section */}
      <div ref={sentinelRef} aria-hidden="true" />

      {/* Quotes list */}
    </>
  )
}
```

Rules:
- Place the sentinel **after** the section you're watching, not on the hero element itself (attaching the observer to the hero fires mid-scroll while it's half-visible).
- `rootMargin: -Npx 0px 0px 0px` adds N pixels of buffer — prevents the header from flickering on tiny upward micro-scrolls.
- `IntersectionObserver` runs off the main thread scroll listener — no `requestAnimationFrame` needed, no jank.
- For React Native, use `useScrollViewOffset` + `interpolate` instead (see scroll section above) — no equivalent to IntersectionObserver in RN.

**Hover / tap reveal card — scale expand anchored to its trigger (author / book citation):**

For inline citation elements that reveal a larger card on hover (web) or tap (mobile) without shifting layout:

```tsx
// React — the card is absolutely positioned so it never shifts layout
'use client'
import { useState } from 'react'
import { motion, AnimatePresence } from 'framer-motion'

function CitationReveal({ author, bio, photoUrl }: { author: string; bio: string; photoUrl?: string }) {
  const [open, setOpen] = useState(false)

  return (
    <span
      className="relative inline-block"
      onMouseEnter={() => setOpen(true)}
      onMouseLeave={() => setOpen(false)}
      onFocus={() => setOpen(true)}
      onBlur={() => setOpen(false)}
    >
      {/* The trigger — underlined citation */}
      <span className="cursor-default underline decoration-white/20 underline-offset-4 text-zinc-400 text-sm">
        {author}
      </span>

      {/* The card — absolutely positioned, never shifts layout */}
      <AnimatePresence>
        {open && (
          <motion.div
            key="card"
            role="tooltip"
            initial={{ opacity: 0, scale: 0.92, y: 6 }}
            animate={{ opacity: 1, scale: 1, y: 0 }}
            exit={{ opacity: 0, scale: 0.92, y: 6 }}
            transition={{ duration: 0.18, ease: 'easeOut' }}
            // transform-origin: bottom center — card opens upward from the trigger
            style={{ transformOrigin: 'bottom center' }}
            className="absolute bottom-full left-1/2 -translate-x-1/2 mb-2 z-50
                       w-64 p-4 rounded-lg bg-zinc-900 border border-white/8
                       shadow-xl shadow-black/50 pointer-events-none"
          >
            {photoUrl && (
              <img src={photoUrl} alt={author}
                className="w-12 h-12 rounded-full object-cover mb-3 grayscale" />
            )}
            <p className="font-mono text-xs text-zinc-200 font-medium mb-1">{author}</p>
            <p className="text-xs text-zinc-400 leading-relaxed line-clamp-4">{bio}</p>
          </motion.div>
        )}
      </AnimatePresence>
    </span>
  )
}
```

Card positioning variants:
```tsx
// Above the trigger (default — avoids covering adjacent quote text)
style={{ transformOrigin: 'bottom center' }}
className="absolute bottom-full left-1/2 -translate-x-1/2 mb-2"

// Below the trigger (when at the top of the viewport)
style={{ transformOrigin: 'top center' }}
className="absolute top-full left-1/2 -translate-x-1/2 mt-2"

// Right-aligned (when near left edge)
className="absolute bottom-full right-0 mb-2"
```

Rules:
- `pointer-events: none` on the card — no hover state on the tooltip itself, cursor doesn't accidentally dismiss it while moving from trigger to card.
- `transform-origin` must match where the card opens from — `bottom center` for upward-opening cards so the scale feels anchored to the trigger.
- Never scale from `0` — use `0.92` minimum. Zero scale looks mechanical and snaps uncomfortably at open.
- On mobile, replace `onMouseEnter/Leave` with `onTouchStart` + a tap-to-toggle that closes on outside tap (use a `useEffect` document `touchstart` listener).
- For cursor: `cursor: default` (arrow) is correct when the trigger is informational (not a link). Use `cursor: pointer` only if the card contains a clickable action.

**Number count-up — animate a displayed number from 0 to target:**

```tsx
// React (Framer Motion useMotionValue + useTransform)
'use client'
import { useEffect } from 'react'
import { useMotionValue, useTransform, animate, motion } from 'framer-motion'

function CountUp({ to, duration = 1.2, decimals = 0 }: { to: number; duration?: number; decimals?: number }) {
  const count = useMotionValue(0)
  const rounded = useTransform(count, (v) => v.toFixed(decimals))

  useEffect(() => {
    const controls = animate(count, to, { duration, ease: [0.25, 1, 0.5, 1] })
    return controls.stop
  }, [to])

  return <motion.span>{rounded}</motion.span>
}
// Usage: <CountUp to={847} duration={1.5} /> → animates "0" → "847"
// For a score out of 10: <CountUp to={7.4} duration={0.9} decimals={1} />
```

```tsx
// React Native (Reanimated 3) — drives a Text via useAnimatedProps
import Animated, { useSharedValue, withTiming, useAnimatedProps, Easing } from 'react-native-reanimated'
import { TextInput } from 'react-native'

const AnimatedTextInput = Animated.createAnimatedComponent(TextInput)

function CountUp({ to, duration = 1200 }: { to: number; duration?: number }) {
  const count = useSharedValue(0)

  useEffect(() => {
    count.value = withTiming(to, { duration, easing: Easing.out(Easing.cubic) })
  }, [to])

  const animatedProps = useAnimatedProps(() => ({
    text: String(Math.round(count.value)),
    defaultValue: '0',
  }))

  return (
    <AnimatedTextInput
      animatedProps={animatedProps}
      editable={false}
      style={{ color: '#fff', fontSize: 48, fontFamily: 'JetBrainsMono' }}
    />
  )
}
```

Duration rule: **match duration to magnitude** — a score out of 10 deserves ~600ms; a large stat like 12,450 deserves 1.5–2s. Don't use the same duration for both.

**Loading progress bar patterns:**

```css
/* Indeterminate — no known completion time */
@keyframes sweep {
  0%   { transform: translateX(-100%) scaleX(0.4); }
  50%  { transform: translateX(0%)    scaleX(0.8); }
  100% { transform: translateX(100%)  scaleX(0.4); }
}
.progress-track { overflow: hidden; height: 3px; background: rgba(255,255,255,0.12); }
.progress-bar   { height: 100%; background: currentColor;
                  animation: sweep 1.2s ease-in-out infinite; }
```

```tsx
// Determinate (React) — Framer Motion width
import { motion } from 'framer-motion'
<div className="overflow-hidden h-[3px] bg-white/10 rounded-full">
  <motion.div className="h-full bg-white rounded-full"
    initial={{ width: '0%' }}
    animate={{ width: `${progress}%` }}
    transition={{ duration: 0.3, ease: [0.25, 1, 0.5, 1] }} />
</div>

// Determinate (React Native / Reanimated)
import { Easing } from 'react-native-reanimated'
const width = useSharedValue(0)
const setProgress = (pct: number) => {
  width.value = withTiming(pct, { duration: 300, easing: Easing.out(Easing.quad) })
}
const barStyle = useAnimatedStyle(() => ({ width: `${width.value}%` as any }))
```

**Simulated async progress — for ops with no real progress signal (like an API call):**

Drive toward 95% asymptotically while the call is running; snap to 100% on completion. Never stall at 100% — brief hold, then reset. This is the right pattern for Motamo's "publishing" flow, Supabase writes, and any server action that takes 2–8s with no incremental signal.

```tsx
// React (Framer Motion useMotionValue)
'use client'
import { useEffect } from 'react'
import { motion, useMotionValue, animate } from 'framer-motion'

function useSimulatedProgress(isRunning: boolean) {
  const progress = useMotionValue(0)

  useEffect(() => {
    let controls: ReturnType<typeof animate> | null = null
    if (isRunning) {
      progress.set(0)
      // Asymptotic: fast start, slows to near-stop before 95% (won't complete in ~8s)
      controls = animate(progress, 0.95, { duration: 8, ease: [0.1, 0.4, 0.6, 0.9] })
    } else if (progress.get() > 0) {
      controls?.stop()
      // Snap to 100%, hold 400ms, then clear
      animate(progress, 1, { duration: 0.2 }).then(() => {
        setTimeout(() => animate(progress, 0, { duration: 0 }), 400)
      })
    }
    return () => controls?.stop()
  }, [isRunning])

  return progress
}

// Usage
function PublishButton({ onPublish }: { onPublish: () => Promise<void> }) {
  const [running, setRunning] = useState(false)
  const progress = useSimulatedProgress(running)

  const handleClick = async () => {
    setRunning(true)
    await onPublish()
    setRunning(false) // triggers snap-to-100 + clear
  }

  return (
    <button onClick={handleClick} disabled={running}>
      <div className="overflow-hidden h-[3px] bg-white/10 rounded-full">
        <motion.div className="h-full bg-white rounded-full origin-left"
          style={{ scaleX: progress }} />
      </div>
      {running ? 'Publishing…' : 'Publish'}
    </button>
  )
}
```

```tsx
// React Native — Reanimated 3 version
import { useSharedValue, withTiming, withSequence, withDelay, Easing } from 'react-native-reanimated'

function useSimulatedProgress(isRunning: boolean) {
  const progress = useSharedValue(0)

  useEffect(() => {
    if (isRunning) {
      progress.value = 0
      // Slow asymptote — won't reach 0.95 before ~8s
      progress.value = withTiming(0.95, { duration: 8000, easing: Easing.out(Easing.cubic) })
    } else if (progress.value > 0) {
      progress.value = withSequence(
        withTiming(1, { duration: 200 }),
        withDelay(400, withTiming(0, { duration: 0 })),
      )
    }
  }, [isRunning])

  return progress
}
```

Key rule: the asymptote target is **95%, not 100%** — never animate to 100% before the call actually completes. Seeing a bar stuck at 100% while still loading is more frustrating than one that slowly crawls toward 95%.

---

**Optimistic UI animation — animate success immediately, roll back on error:**

For dashboard interactions (publish, approve, delete) where you want instant feel without waiting for the server:

```tsx
'use client'
import { useState } from 'react'
import { motion, AnimatePresence } from 'framer-motion'

function PublishableRow({ quote, onPublish }: { quote: Quote; onPublish: (id: string) => Promise<void> }) {
  // Optimistic: immediately show published state
  const [optimisticPublished, setOptimisticPublished] = useState(quote.published)
  const [error, setError] = useState(false)

  const handlePublish = async () => {
    const prev = optimisticPublished
    setOptimisticPublished(true) // immediate — animation fires now
    setError(false)
    try {
      await onPublish(quote.id)
    } catch {
      setOptimisticPublished(prev) // rollback
      setError(true)
    }
  }

  return (
    <motion.div
      animate={{ opacity: optimisticPublished ? 1 : 0.6 }}
      transition={{ duration: 0.2 }}
    >
      <AnimatePresence mode="wait">
        {optimisticPublished ? (
          <motion.span key="pub"
            initial={{ opacity: 0, scale: 0.9 }} animate={{ opacity: 1, scale: 1 }}
            exit={{ opacity: 0 }} transition={{ duration: 0.15 }}
          >PUBLISHED</motion.span>
        ) : (
          <motion.button key="draft" onClick={handlePublish}
            initial={{ opacity: 0 }} animate={{ opacity: 1 }} exit={{ opacity: 0 }}
          >PUBLISH</motion.button>
        )}
      </AnimatePresence>
      {error && <span className="text-red-500 text-xs">Failed — try again</span>}
    </motion.div>
  )
}
```

Rollback rule: always store the previous state before the optimistic update — `const prev = currentState` — so you can restore it in the catch block. The error state triggers its own micro-animation (shake, color change, or inline message — not a toast).

**React 19 / Next.js 15 — `useOptimistic` with server actions:**

For server actions, `useOptimistic` eliminates the manual rollback — React reverts automatically on error:

```tsx
'use client'
import { useOptimistic, useTransition } from 'react'
import { motion, AnimatePresence } from 'framer-motion'
import { publishQuote } from '@/app/actions' // 'use server' action

function PublishableRow({ quote }: { quote: Quote }) {
  const [isPending, startTransition] = useTransition()
  const [optimisticPublished, setOptimistic] = useOptimistic(
    quote.published,
    (_state, newValue: boolean) => newValue
  )

  const handlePublish = () => {
    startTransition(async () => {
      setOptimistic(true)       // immediate — no await
      await publishQuote(quote.id)
      // if publishQuote throws, React automatically reverts to quote.published
    })
  }

  return (
    <motion.div animate={{ opacity: optimisticPublished ? 1 : 0.6 }} transition={{ duration: 0.2 }}>
      <AnimatePresence mode="wait">
        {optimisticPublished ? (
          <motion.span key="pub"
            initial={{ opacity: 0, scale: 0.9 }} animate={{ opacity: 1, scale: 1 }}
            exit={{ opacity: 0 }} transition={{ duration: 0.15 }}>
            {isPending ? 'PUBLISHING…' : 'PUBLISHED'}
          </motion.span>
        ) : (
          <motion.button key="draft" onClick={handlePublish} disabled={isPending}
            initial={{ opacity: 0 }} animate={{ opacity: 1 }} exit={{ opacity: 0 }}>
            PUBLISH
          </motion.button>
        )}
      </AnimatePresence>
    </motion.div>
  )
}
```

The animation code is identical to the manual pattern — only state management differs. `useOptimistic` overlays the optimistic value during the transition; after the action settles, the overlay lifts and the real server value shows through.

| Pattern | Use when |
|---------|---------|
| `useOptimistic` | Next.js 15 server actions, React 19 form actions |
| Manual `useState` | REST API / `fetch` calls, React < 19, non-server-action async |

---

**Glow / aura pulse (CSS — phosphor aesthetic):**

```css
@keyframes aura {
  0%, 100% { box-shadow: 0 0 12px 4px var(--glow-color, rgba(120,220,180,0.4)); }
  50%       { box-shadow: 0 0 28px 10px var(--glow-color, rgba(120,220,180,0.7)); }
}
.glowing { animation: aura 3s ease-in-out infinite; }

/* Dynamic color per element — set --glow-color via JS */
el.style.setProperty('--glow-color', `rgba(${r},${g},${b},0.5)`)
```

**Shake / error feedback (CSS + Reanimated):**

Use for: wrong password, magic 8-ball reveal, invalid input, game feedback. The rhythm — wide, narrow, wide, settle — reads as physical.

```css
@keyframes shake {
  0%, 100% { transform: translateX(0); }
  15%       { transform: translateX(-8px) rotate(-1deg); }
  30%       { transform: translateX(8px)  rotate(1deg); }
  45%       { transform: translateX(-6px); }
  60%       { transform: translateX(6px); }
  75%       { transform: translateX(-3px); }
  90%       { transform: translateX(3px); }
}
.shake { animation: shake 0.5s ease-out; }
/* Re-trigger: remove class, force reflow, add back */
el.classList.remove('shake')
void el.offsetWidth // reflow
el.classList.add('shake')
```

```tsx
// Reanimated 3 — shake a React Native element
const shakeX = useSharedValue(0)
const shakeStyle = useAnimatedStyle(() => ({ transform: [{ translateX: shakeX.value }] }))
const shake = () => {
  shakeX.value = withSequence(
    withTiming(-10, { duration: 55 }),
    withTiming( 10, { duration: 55 }),
    withTiming( -8, { duration: 55 }),
    withTiming(  8, { duration: 55 }),
    withTiming( -4, { duration: 55 }),
    withTiming(  0, { duration: 55 }),
  )
}
// Also fire a haptic on the first frame: runOnJS(Haptics.notificationAsync)(Haptics.NotificationFeedbackType.Error)
```

**Tab / segment switch — animated indicator that slides under the active tab:**

```tsx
// React — Framer Motion layoutId pill (web)
import { motion } from 'framer-motion'

const tabs = ['Quotes', 'Books']
const [active, setActive] = useState('Quotes')

<div className="flex gap-1 relative">
  {tabs.map((tab) => (
    <button key={tab} onClick={() => setActive(tab)}
      className="relative px-4 py-1.5 text-sm font-medium text-white/60 transition-colors hover:text-white"
      style={{ color: active === tab ? '#fff' : undefined }}
    >
      {active === tab && (
        <motion.span
          layoutId="tab-pill"  // same id across all tabs — Framer morphs the single element
          className="absolute inset-0 rounded-full bg-white/10"
          transition={{ type: 'spring', stiffness: 400, damping: 30 }}
        />
      )}
      <span className="relative z-10">{tab}</span>
    </button>
  ))}
</div>
```

```tsx
// React Native — Reanimated 3 underline indicator
import { useSharedValue, useAnimatedStyle, withSpring } from 'react-native-reanimated'

const TAB_WIDTH = 80
const indicatorX = useSharedValue(0)

const indicatorStyle = useAnimatedStyle(() => ({
  transform: [{ translateX: indicatorX.value }],
}))

const handleTabPress = (index: number) => {
  indicatorX.value = withSpring(index * TAB_WIDTH, { damping: 20, stiffness: 300 })
  setActiveTab(index)
}

// JSX: a <Animated.View style={indicatorStyle}> positioned absolute below the tab row,
// width = TAB_WIDTH, height = 2, backgroundColor = activeColor
```

Key: never toggle visibility of the indicator between tabs — let one indicator *slide* to the active position. A blinking-in indicator looks broken.

**Tab content swap — animated horizontal pager (React Native):**

The pattern for switching between two content sections (e.g. Quotes / Books) with a sliding tab bar + translateX pager — no library needed, no `react-navigation` required.

```tsx
import { Dimensions, Pressable, StyleSheet, Text, View } from 'react-native'
import Animated, {
  useSharedValue, useAnimatedStyle, withSpring,
} from 'react-native-reanimated'
import { useState } from 'react'

const TABS = ['Quotes', 'Books'] as const
type Tab = typeof TABS[number]

const { width: SCREEN_W } = Dimensions.get('window')
const TAB_W = SCREEN_W / TABS.length

function TabContent() {
  const [activeTab, setActiveTab] = useState<Tab>('Quotes')
  const translateX  = useSharedValue(0)
  const indicatorX  = useSharedValue(0)

  const selectTab = (tab: Tab, index: number) => {
    setActiveTab(tab)
    translateX.value  = withSpring(-index * SCREEN_W, { damping: 22, stiffness: 250 })
    indicatorX.value  = withSpring(index * TAB_W,     { damping: 22, stiffness: 300 })
  }

  const contentStyle   = useAnimatedStyle(() => ({ transform: [{ translateX: translateX.value }] }))
  const indicatorStyle = useAnimatedStyle(() => ({ transform: [{ translateX: indicatorX.value }] }))

  return (
    <View style={{ flex: 1 }}>
      {/* Tab bar */}
      <View style={styles.tabBar}>
        {TABS.map((tab, i) => (
          <Pressable key={tab} style={styles.tab} onPress={() => selectTab(tab, i)}>
            <Text style={[styles.tabLabel, activeTab === tab && styles.activeLabel]}>{tab}</Text>
          </Pressable>
        ))}
        <Animated.View style={[styles.indicator, indicatorStyle]} />
      </View>

      {/* Content pager — both pages sit side by side in a wide row, clipped to SCREEN_W */}
      <View style={{ flex: 1, overflow: 'hidden' }}>
        <Animated.View style={[{ flexDirection: 'row', width: SCREEN_W * TABS.length, flex: 1 }, contentStyle]}>
          <View style={{ width: SCREEN_W, flex: 1 }}><QuotesList /></View>
          <View style={{ width: SCREEN_W, flex: 1 }}><BooksList /></View>
        </Animated.View>
      </View>
    </View>
  )
}

const styles = StyleSheet.create({
  tabBar: {
    flexDirection: 'row', position: 'relative',
    borderBottomWidth: 1, borderBottomColor: '#27272a',
  },
  tab: { flex: 1, alignItems: 'center', paddingVertical: 12 },
  tabLabel: { fontSize: 13, color: '#71717a', fontFamily: 'JetBrainsMono' },
  activeLabel: { color: '#fff' },
  indicator: {
    position: 'absolute', bottom: 0, height: 2,
    width: TAB_W, backgroundColor: '#fff',
  },
})
```

Rules:
- `overflow: 'hidden'` on the clip container is essential — without it the off-screen page is visible
- `width: SCREEN_W * TABS.length` makes the row wide enough to hold all pages side-by-side
- Match the spring configs for indicator and content so they feel coupled, not independent
- To add swipe gestures between tabs: add a `Gesture.Pan` on the clip container that drives `translateX` live on `.onUpdate`, then snap to the nearest page index in `.onEnd` using `withSpring` + `runOnJS(setActiveTab)`
- For 3+ tabs, compute `TAB_W = SCREEN_W / TABS.length` and iterate

---

**Hover reveal card (scale up from trigger edge):**

The pattern for a tooltip/info card that appears 25% larger than its base state — used when the card IS the revealed content, not a separate floating element (Motamo author card pattern). Key: `transform-origin` must point to the edge/corner closest to the trigger so the card grows "toward" the reader, not away from the trigger.

```css
.citation { position: relative; display: inline-block; cursor: default; }

.reveal-card {
  position: absolute;
  bottom: calc(100% + 8px); /* or top / left / right based on available space */
  left: 50%;
  transform: translateX(-50%) scale(0.88);
  transform-origin: bottom center; /* grows upward from the citation line */
  opacity: 0;
  pointer-events: none;
  transition: transform 200ms cubic-bezier(0.34, 1.56, 0.64, 1),
              opacity 180ms ease-out;
  /* slight spring overshoot on scale makes it feel alive */
}

.citation:hover .reveal-card,
.citation:focus-within .reveal-card {
  transform: translateX(-50%) scale(1);
  opacity: 1;
  pointer-events: auto;
}
```

```tsx
// React — Framer Motion hover card (layoutId optional for shared element)
import { motion, AnimatePresence } from 'framer-motion'
import { useState } from 'react'

function CitationCard({ author, bio, photo }: { author: string; bio: string; photo?: string }) {
  const [open, setOpen] = useState(false)
  return (
    <span className="relative inline-block" onMouseEnter={() => setOpen(true)} onMouseLeave={() => setOpen(false)}>
      <span className="cursor-default underline decoration-dotted">{author}</span>
      <AnimatePresence>
        {open && (
          <motion.div
            className="absolute bottom-full left-1/2 -translate-x-1/2 mb-2 w-56 rounded-lg bg-neutral-900 p-3 shadow-xl"
            initial={{ opacity: 0, scale: 0.88, y: 4 }}
            animate={{ opacity: 1, scale: 1, y: 0 }}
            exit={{ opacity: 0, scale: 0.92, y: 2 }}
            transition={{ type: 'spring', stiffness: 400, damping: 28 }}
            style={{ transformOrigin: 'bottom center' }}
          >
            {photo && <img src={photo} alt={author} className="mb-2 h-12 w-12 rounded-full object-cover" />}
            <p className="text-xs text-neutral-300">{bio}</p>
          </motion.div>
        )}
      </AnimatePresence>
    </span>
  )
}
// Note: on mobile (touch), swap hover for tap-to-toggle — onMouseEnter/Leave won't fire
```

---

## Scroll-Snap Animation Coordination

Activate when the user describes full-viewport, one-section-per-screen layouts — quote viewers, presentation slides, product showcases, photo galleries. Each snap point is a "scene" and animations should feel cinematic: enter on snap, hold, exit on next snap.

### The pattern: Intersection Observer + scroll-snap

CSS handles snap; JS drives per-scene animation state via `IntersectionObserver`:

```css
.scroll-container {
  height: 100dvh;
  overflow-y: scroll;
  scroll-snap-type: y mandatory;
}
.scene {
  height: 100dvh;
  scroll-snap-align: start;
}
```

```js
const observer = new IntersectionObserver(
  (entries) => {
    entries.forEach((entry) => {
      entry.target.dataset.active = entry.isIntersecting ? 'true' : 'false'
      // trigger enter/exit CSS class or imperative animation
      if (entry.isIntersecting) entry.target.classList.add('in-view')
      else entry.target.classList.remove('in-view')
    })
  },
  { threshold: 0.8 } // 80% visible = "snapped"
)
document.querySelectorAll('.scene').forEach((s) => observer.observe(s))
```

```css
/* Scene content animates in when snapped */
.scene .content { opacity: 0; transform: translateY(16px); transition: opacity 400ms ease-out, transform 400ms ease-out; }
.scene.in-view .content { opacity: 1; transform: translateY(0); }
```

### React pattern (Framer Motion + scroll-snap)

```tsx
import { motion, useInView } from 'framer-motion'
import { useRef } from 'react'

function Scene({ children }: { children: React.ReactNode }) {
  const ref = useRef<HTMLDivElement>(null)
  const inView = useInView(ref, { amount: 0.8 }) // fires at 80% visibility

  return (
    <div ref={ref} className="h-dvh snap-start flex items-center justify-center">
      <motion.div
        initial={{ opacity: 0, y: 16 }}
        animate={inView ? { opacity: 1, y: 0 } : { opacity: 0, y: 16 }}
        transition={{ duration: 0.4, ease: 'easeOut' }}
      >
        {children}
      </motion.div>
    </div>
  )
}
```

### Staggered content inside a snap scene

When the snapped section has multiple elements (title, subtitle, CTA), stagger them:

```tsx
const container = {
  hidden: {},
  visible: { transition: { staggerChildren: 0.08, delayChildren: 0.1 } },
}
const item = {
  hidden: { opacity: 0, y: 12 },
  visible: { opacity: 1, y: 0, transition: { duration: 0.35, ease: 'easeOut' } },
}

<motion.div variants={container} initial="hidden" animate={inView ? 'visible' : 'hidden'}>
  <motion.h2 variants={item}>Quote text</motion.h2>
  <motion.p variants={item}>— Author, Book</motion.p>
</motion.div>
```

### Key rules for scroll-snap animation

- **Don't re-animate on snap-back** — detect direction if needed; or only animate `in-view` state, let exit be instant
- **`scroll-snap-stop: always`** on critical content prevents fast-scroll skip
- **`height: 100dvh`** not `100vh` — accounts for mobile browser chrome (Safari bottom bar)
- **Avoid layout animation inside snap scenes** — `motion.div layout` causes height recalculation which fights snap
- **Test on mobile** — scroll-snap inertia on iOS differs from desktop; `IntersectionObserver` timing can be off by one frame on fast flicks

---

## Scroll-Past Sticky Header

Activate when: a page has a hero element (book cover, profile image, product photo) at the top, and a condensed header should appear only after the user has scrolled past it. Common in book/quote pages, profile pages, product pages.

### Web — IntersectionObserver + Framer Motion AnimatePresence

```tsx
'use client'
import { useEffect, useRef, useState } from 'react'
import { AnimatePresence, motion } from 'framer-motion'

function BookPage({ book, quotes }: { book: Book; quotes: Quote[] }) {
  const heroRef = useRef<HTMLDivElement>(null)
  const [pastHero, setPastHero] = useState(false)

  useEffect(() => {
    const observer = new IntersectionObserver(
      ([entry]) => setPastHero(!entry.isIntersecting),
      { threshold: 0, rootMargin: '-64px 0px 0px 0px' } // adjust for any fixed nav above
    )
    if (heroRef.current) observer.observe(heroRef.current)
    return () => observer.disconnect()
  }, [])

  return (
    <>
      {/* Sticky header — mounts when hero exits the viewport */}
      <AnimatePresence>
        {pastHero && (
          <motion.header
            className="fixed top-0 inset-x-0 z-50 bg-neutral-950/95 backdrop-blur-sm border-b border-white/8"
            initial={{ opacity: 0, y: -8 }}
            animate={{ opacity: 1, y: 0 }}
            exit={{ opacity: 0, y: -4 }}
            transition={{ duration: 0.2, ease: 'easeOut' }}
          >
            <div className="flex items-center h-14 px-4 gap-3">
              <span className="text-sm font-medium truncate">{book.title}</span>
            </div>
          </motion.header>
        )}
      </AnimatePresence>

      {/* Hero — observed for exit */}
      <div ref={heroRef}>
        {/* book cover, title, etc. */}
      </div>

      {quotes.map(q => <QuoteRow key={q.id} quote={q} />)}
    </>
  )
}
```

Key: `!entry.isIntersecting` — header appears when the hero is NOT intersecting (scrolled off the top). `rootMargin: '-64px 0px 0px 0px'` accounts for any fixed nav above; match to your layout. Exit animation is subtler than entrance — `-4px` vs `-8px` — because abrupt disappearance reads as a glitch.

### Combining sticky header with a single-quote horizontal scroll

When the sticky header itself should show one quote at a time (e.g. MOTAMO book page), embed a horizontal scroll-snap inside it:

```tsx
// Inside the sticky header motion.header above:
<div className="flex items-center gap-3 h-14 px-4">
  <span className="text-xs text-white/40 shrink-0">{book.title}</span>
  {/* Single-quote carousel — horizontal snap, no visible scrollbar */}
  <div className="flex-1 overflow-x-auto snap-x snap-mandatory scroll-smooth no-scrollbar">
    <div className="flex">
      {quotes.map((q) => (
        <div key={q.id} className="snap-start shrink-0 w-full px-2">
          <p className="text-xs text-white/80 truncate">{q.text}</p>
        </div>
      ))}
    </div>
  </div>
</div>
```

```css
/* Hide scrollbar but keep scrollability */
.no-scrollbar { scrollbar-width: none; }
.no-scrollbar::-webkit-scrollbar { display: none; }
```

Drive the scroll position programmatically from the main page's active snap index, or let the user swipe independently. For a programmatic link between the main scroll and the sticky header's quote, use `scrollIntoView` on the quote element:

```tsx
// When the user snaps to quote i on the main page, advance the header carousel
useEffect(() => {
  headerQuoteRefs.current[activeIndex]?.scrollIntoView({ behavior: 'smooth', inline: 'start', block: 'nearest' })
}, [activeIndex])
```

### React Native — `useAnimatedScrollHandler` + `interpolate`

```tsx
import { useSharedValue, useAnimatedScrollHandler, useAnimatedStyle, interpolate, Extrapolation } from 'react-native-reanimated'
import Animated from 'react-native-reanimated'

const HERO_HEIGHT = 320 // px — height of book cover section

function BookScreen({ book, quotes }: { book: Book; quotes: Quote[] }) {
  const scrollY = useSharedValue(0)
  const scrollHandler = useAnimatedScrollHandler({ onScroll: (e) => { scrollY.value = e.contentOffset.y } })

  const stickyStyle = useAnimatedStyle(() => ({
    opacity: interpolate(scrollY.value, [HERO_HEIGHT - 60, HERO_HEIGHT], [0, 1], Extrapolation.CLAMP),
    transform: [{ translateY: interpolate(scrollY.value, [HERO_HEIGHT - 60, HERO_HEIGHT], [-8, 0], Extrapolation.CLAMP) }],
  }))

  return (
    <>
      <Animated.View style={[styles.stickyHeader, stickyStyle]} pointerEvents="box-none">
        <Text numberOfLines={1} style={styles.stickyTitle}>{book.title}</Text>
      </Animated.View>

      <Animated.ScrollView onScroll={scrollHandler} scrollEventThrottle={16}>
        <View style={{ height: HERO_HEIGHT }}>{/* book cover */}</View>
        {quotes.map(q => <QuoteRow key={q.id} quote={q} />)}
      </Animated.ScrollView>
    </>
  )
}

const styles = StyleSheet.create({
  stickyHeader: {
    position: 'absolute', top: 0, left: 0, right: 0, zIndex: 50,
    height: 56, paddingHorizontal: 16,
    flexDirection: 'row', alignItems: 'center',
    backgroundColor: 'rgba(10, 10, 10, 0.95)',
  },
  stickyTitle: { fontSize: 14, fontWeight: '600', color: '#fff', flex: 1 },
})
```

Interpolating over the last 60px of the hero (`HERO_HEIGHT - 60` → `HERO_HEIGHT`) ties the opacity + slide to scroll position — it feels physically attached to the hero leaving screen. Never use a hard blink (`pointerEvents` toggle only) — it reads as a flash.

**React Native — sticky header + horizontal quote carousel:**

When the sticky header should also show a one-quote-at-a-time horizontal carousel (driven by the main page's active snap section), extend the pattern above with a `FlatList` ref inside the header:

```tsx
import { FlatList } from 'react-native'
import { useRef, useCallback } from 'react'

function BookScreen({ book, quotes }: { book: Book; quotes: Quote[] }) {
  const scrollY        = useSharedValue(0)
  const scrollHandler  = useAnimatedScrollHandler({ onScroll: (e) => { scrollY.value = e.contentOffset.y } })
  const headerCarousel = useRef<FlatList>(null)
  const [activeQuote, setActiveQuote] = useState(0)

  const stickyStyle = useAnimatedStyle(() => ({
    opacity:   interpolate(scrollY.value, [HERO_HEIGHT - 60, HERO_HEIGHT], [0, 1], Extrapolation.CLAMP),
    transform: [{ translateY: interpolate(scrollY.value, [HERO_HEIGHT - 60, HERO_HEIGHT], [-8, 0], Extrapolation.CLAMP) }],
  }))

  // When the main scroll advances to a new quote section, sync the header carousel
  const handleViewableChange = useCallback(({ viewableItems }: { viewableItems: ViewToken[] }) => {
    if (!viewableItems[0]) return
    const index = viewableItems[0].index ?? 0
    setActiveQuote(index)
    headerCarousel.current?.scrollToIndex({ index, animated: true })
  }, [])

  return (
    <>
      <Animated.View style={[styles.stickyHeader, stickyStyle]} pointerEvents="box-none">
        <Text numberOfLines={1} style={styles.stickyTitle}>{book.title}</Text>
        {/* One-quote-at-a-time carousel in the header */}
        <FlatList
          ref={headerCarousel}
          data={quotes}
          keyExtractor={(q) => q.id}
          horizontal
          pagingEnabled
          scrollEnabled={false}   // driven programmatically, not by user swipe
          showsHorizontalScrollIndicator={false}
          style={{ flex: 1 }}
          renderItem={({ item }) => (
            <View style={{ width: CAROUSEL_W, paddingHorizontal: 8 }}>
              <Text numberOfLines={1} style={styles.stickyQuote}>{item.text}</Text>
            </View>
          )}
        />
      </Animated.View>

      <Animated.ScrollView
        onScroll={scrollHandler}
        scrollEventThrottle={16}
        onViewableItemsChanged={handleViewableChange}
        viewabilityConfig={{ itemVisiblePercentThreshold: 70 }}
      >
        <View style={{ height: HERO_HEIGHT }}>{/* book cover / hero */}</View>
        {quotes.map((q) => <QuoteSection key={q.id} quote={q} />)}
      </Animated.ScrollView>
    </>
  )
}

const CAROUSEL_W = SCREEN_W - 120  // leave room for book title + padding
const styles = StyleSheet.create({
  stickyHeader: {
    position: 'absolute', top: 0, left: 0, right: 0, zIndex: 50,
    height: 56, paddingHorizontal: 16, flexDirection: 'row', alignItems: 'center',
    gap: 8, backgroundColor: 'rgba(10, 10, 10, 0.95)',
  },
  stickyTitle:  { fontSize: 11, color: '#71717a', fontFamily: 'JetBrainsMono', flexShrink: 0, maxWidth: 96 },
  stickyQuote:  { fontSize: 12, color: '#e4e4e7', fontFamily: 'JetBrainsMono' },
})
```

Key rules:
- `scrollEnabled={false}` on the header carousel — it's driven by `scrollToIndex`, not user swipe. Letting the user swipe it independently creates a confusing desync.
- `onViewableItemsChanged` + `viewabilityConfig` is the correct way to track which quote section is visible in the main scroll. `scrollEventThrottle` alone doesn't give you item indices.
- `scrollToIndex` requires that the item is already rendered — wrap in a `try/catch` or use `scrollToOffset` if the carousel hasn't rendered yet.
- The `CAROUSEL_W` should account for the book title width so quote text doesn't clip behind it.

---

## Card Swipe Stack (Question Browser)

Activate when: swiping through a deck of cards — a question-by-question browser, reading list, or any "advance by flicking" pattern. The card tilts as you drag (rotation proportional to translateX), snaps back on partial swipe, flies off on threshold or velocity fling.

```tsx
import { Dimensions, StyleSheet, View } from 'react-native'
import Animated, {
  useSharedValue, useAnimatedStyle, withSpring, withTiming,
  runOnJS, interpolate, Extrapolation,
} from 'react-native-reanimated'
import { Gesture, GestureDetector } from 'react-native-gesture-handler'
import { useState } from 'react'

const { width: SCREEN_W } = Dimensions.get('window')
const SWIPE_THRESHOLD = SCREEN_W * 0.35  // 35% of width — decisive swipe
const SWIPE_VELOCITY  = 800             // px/s — fling even below threshold

type Direction = 'left' | 'right'

function SwipeCard({
  children,
  onSwipe,
}: {
  children: React.ReactNode
  onSwipe: (direction: Direction) => void
}) {
  const translateX = useSharedValue(0)
  const translateY = useSharedValue(0)
  const startX     = useSharedValue(0)
  const startY     = useSharedValue(0)

  const pan = Gesture.Pan()
    .onStart(() => {
      startX.value = translateX.value
      startY.value = translateY.value
    })
    .onUpdate((e) => {
      translateX.value = startX.value + e.translationX
      translateY.value = startY.value + e.translationY * 0.25  // dampen vertical
    })
    .onEnd((e) => {
      'worklet'
      const isRight = translateX.value >  SWIPE_THRESHOLD || e.velocityX >  SWIPE_VELOCITY
      const isLeft  = translateX.value < -SWIPE_THRESHOLD || e.velocityX < -SWIPE_VELOCITY

      if (isRight) {
        translateX.value = withTiming(SCREEN_W * 1.5, { duration: 280 }, (done) => {
          if (done) runOnJS(onSwipe)('right')
        })
      } else if (isLeft) {
        translateX.value = withTiming(-SCREEN_W * 1.5, { duration: 280 }, (done) => {
          if (done) runOnJS(onSwipe)('left')
        })
      } else {
        translateX.value = withSpring(0, { damping: 22, stiffness: 300 })
        translateY.value = withSpring(0, { damping: 22, stiffness: 300 })
      }
    })

  const cardStyle = useAnimatedStyle(() => {
    const rotate = interpolate(
      translateX.value,
      [-SCREEN_W / 2, 0, SCREEN_W / 2],
      [-12, 0, 12],
      Extrapolation.CLAMP
    )
    return {
      transform: [
        { translateX: translateX.value },
        { translateY: translateY.value },
        { rotate: `${rotate}deg` },
      ],
    }
  })

  return (
    <GestureDetector gesture={pan}>
      <Animated.View style={[styles.card, cardStyle]}>
        {children}
      </Animated.View>
    </GestureDetector>
  )
}

// Deck — renders top 3 cards; back cards are scaled/offset to suggest depth
function QuestionDeck({ questions }: { questions: Array<{ id: string }> }) {
  const [index, setIndex] = useState(0)
  const handleSwipe = () => setIndex(i => i + 1)
  const visible = questions.slice(index, index + 3)

  if (!visible.length) return null  // deck exhausted — render empty state

  return (
    <View style={styles.deckContainer}>
      {[...visible].reverse().map((q, i) => {
        const depth = visible.length - 1 - i  // 0 = active (top), 1 = behind, 2 = back
        const isActive = depth === 0
        const scale = 1 - depth * 0.04
        const offsetY = depth * 8

        if (!isActive) {
          return (
            <View
              key={q.id}
              style={[styles.card, {
                transform: [{ scale }, { translateY: offsetY }],
                zIndex: visible.length - depth,
              }]}
            />
          )
        }
        return (
          <SwipeCard key={q.id} onSwipe={handleSwipe}>
            {/* question content here */}
          </SwipeCard>
        )
      })}
    </View>
  )
}

const styles = StyleSheet.create({
  deckContainer: {
    flex: 1,
    alignItems: 'center',
    justifyContent: 'center',
  },
  card: {
    position: 'absolute',
    width: SCREEN_W - 40,
    borderRadius: 16,
    backgroundColor: '#18181b',
    padding: 24,
    // shadow
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 4 },
    shadowOpacity: 0.15,
    shadowRadius: 12,
    elevation: 6,
  },
})
```

Key rules:
- **Capture `startX` in `onStart`** — same reason as bottom sheet: without it the card jumps to offset-from-0 on first move.
- **Dampen vertical by 0.25** — questions are read vertically; full vertical freedom fights the reading intent.
- **`depth * 0.04` scale + `depth * 8` offset** — subtle but clearly communicates "there are more". Bigger gaps look like a messy pile.
- **`[...visible].reverse()`** — render back cards first so the active card is last in DOM order and paints on top without an explicit `zIndex` war.
- **Haptics**: add `runOnJS(Haptics.impactAsync)(Haptics.ImpactFeedbackStyle.Light)` in `.onStart` for a subtle lift feedback, and `.Medium` on the fling threshold being crossed.
- For a **left-only** question browser (no right swipe): only check `isLeft`; snap back on any rightward motion. This is the Motamo "next question" pattern.

---

## Drag-to-Reorder List Items

Activate when: the user can reorder items by long-pressing and dragging — question collections, playlists, ordered queues. The item lifts on long press, other items shift to make room as it hovers, and a haptic fires on lift and on drop.

```tsx
import { StyleSheet } from 'react-native'
import Animated, {
  useSharedValue, useAnimatedStyle, withSpring, runOnJS, SharedValue,
} from 'react-native-reanimated'
import { Gesture, GestureDetector } from 'react-native-gesture-handler'
import * as Haptics from 'expo-haptics'
import { useState } from 'react'

const ITEM_HEIGHT = 64   // fixed row height — required for position math

// Reorders an array: moves item at `from` to `to`
function reorder<T>(arr: T[], from: number, to: number): T[] {
  const result = [...arr]
  const [item] = result.splice(from, 1)
  result.splice(to, 0, item)
  return result
}

// Per-item draggable row
function DraggableRow({
  index,
  draggingIndex,
  hoverIndex,
  onDragStart,
  onDragEnd,
  children,
}: {
  index: number
  draggingIndex: SharedValue<number>
  hoverIndex: SharedValue<number>
  onDragStart: (index: number) => void
  onDragEnd: (from: number, to: number) => void
  children: React.ReactNode
}) {
  const offsetY    = useSharedValue(0)
  const isDragging = useSharedValue(false)

  const longPress = Gesture.LongPress()
    .minDuration(400)
    .onStart(() => {
      'worklet'
      isDragging.value = true
      draggingIndex.value = index
      runOnJS(onDragStart)(index)
      runOnJS(Haptics.impactAsync)(Haptics.ImpactFeedbackStyle.Medium)
    })

  const pan = Gesture.Pan()
    .onUpdate((e) => {
      'worklet'
      if (!isDragging.value) return
      offsetY.value = e.translationY
      // Compute which slot the center of the dragged item is over
      const centerY = index * ITEM_HEIGHT + ITEM_HEIGHT / 2 + e.translationY
      hoverIndex.value = Math.round(centerY / ITEM_HEIGHT - 0.5)
    })
    .onEnd(() => {
      'worklet'
      if (!isDragging.value) return
      const from = draggingIndex.value
      const to   = Math.max(0, hoverIndex.value)
      isDragging.value = false
      draggingIndex.value = -1
      hoverIndex.value = -1
      offsetY.value = withSpring(0, { damping: 20 })
      runOnJS(onDragEnd)(from, to)
      runOnJS(Haptics.impactAsync)(Haptics.ImpactFeedbackStyle.Light)
    })

  const gesture = Gesture.Simultaneous(longPress, pan)

  const rowStyle = useAnimatedStyle(() => {
    const isMe = draggingIndex.value === index

    if (isMe) {
      return {
        transform: [{ translateY: offsetY.value }, { scale: 1.04 }],
        zIndex: 100,
        shadowOpacity: 0.25,
      }
    }

    // Compute how far to shift to make room
    const drag  = draggingIndex.value
    const hover = hoverIndex.value
    let shift = 0
    if (drag !== -1 && hover !== -1) {
      if (drag < hover && index > drag && index <= hover) shift = -ITEM_HEIGHT
      if (drag > hover && index < drag && index >= hover) shift = ITEM_HEIGHT
    }

    return {
      transform: [{ translateY: withSpring(shift, { damping: 20, stiffness: 200 }), scale: 1 }],
      zIndex: 1,
      shadowOpacity: 0,
    }
  })

  return (
    <GestureDetector gesture={gesture}>
      <Animated.View style={[styles.row, rowStyle]}>
        {children}
      </Animated.View>
    </GestureDetector>
  )
}

// Usage — mount all rows; shared values live in the parent
function ReorderableList<T extends { id: string }>({ items: initial }: { items: T[] }) {
  const [items, setItems]  = useState(initial)
  const draggingIndex      = useSharedValue(-1)
  const hoverIndex         = useSharedValue(-1)

  const handleDragEnd = (from: number, to: number) => {
    if (from !== to) setItems(prev => reorder(prev, from, to))
  }

  return (
    <Animated.View style={{ position: 'relative' }}>
      {items.map((item, i) => (
        <DraggableRow
          key={item.id}
          index={i}
          draggingIndex={draggingIndex}
          hoverIndex={hoverIndex}
          onDragStart={() => {}}
          onDragEnd={handleDragEnd}
        >
          {/* row content */}
        </DraggableRow>
      ))}
    </Animated.View>
  )
}

const styles = StyleSheet.create({
  row: {
    height: ITEM_HEIGHT,
    flexDirection: 'row',
    alignItems: 'center',
    paddingHorizontal: 16,
    backgroundColor: '#18181b',
    borderBottomWidth: 1,
    borderBottomColor: '#27272a',
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 2 },
    shadowRadius: 8,
  },
})
```

Key rules:
- **`Gesture.Simultaneous(longPress, pan)`** — long press activates, pan drives. Without `Simultaneous`, the pan gesture doesn't fire during a long press.
- **`isDragging.value` guard in `onUpdate`** — the pan gesture starts immediately, before `onStart` of `LongPress` has fired. Without the guard, the row would start moving on any drag, not just after the hold.
- **`ITEM_HEIGHT` must be fixed** — variable heights require a different approach (measure each row on mount and store offsets). Fixed is correct for question/playlist rows.
- **Shift math**: dragging down (`drag < hover`) → items between drag and hover shift up. Dragging up → they shift down.
- **`withSpring` on shift** — the surrounding items spring into position as the user drags, giving the illusion of physical space opening up.
- For a **FlatList** version, replace the parent `Animated.View` with a `FlatList` using `renderItem`. The shared values still live in the list component. Wrap `renderItem` in `useCallback` to prevent re-renders from crashing the gesture.

---

## View Transitions API

Activate when: page-to-page navigation in Next.js / Astro / vanilla MPA, shared-element transitions between routes, seamless hero image or card → detail view transitions.

The View Transitions API is natively supported in all modern browsers (Chrome 111+, Safari 18+, Firefox 131+). No library required. For cross-document (`@view-transition { navigation: auto }`) and React/Next SPA morph patterns, see the later section "View Transitions API — Native Cross-Document & SPA Morphs".

### Vanilla — wrapping a route change

```js
// Wrap any DOM mutation in a transition
async function navigate(url) {
  if (!document.startViewTransition) {
    // fallback: navigate without transition
    window.location.href = url
    return
  }
  const transition = document.startViewTransition(async () => {
    // update the DOM here — fetch new content, swap innerHTML, etc.
    const html = await fetch(url).then(r => r.text())
    document.body.innerHTML = parseHTML(html).body.innerHTML
    history.pushState({}, '', url)
  })
  await transition.finished
}
```

```css
/* Default cross-fade — override per element */
::view-transition-old(root) { animation: 200ms ease-out both fade-out; }
::view-transition-new(root) { animation: 300ms ease-out both fade-in; }

@keyframes fade-out { to { opacity: 0 } }
@keyframes fade-in  { from { opacity: 0 } }
```

### Shared element transition (card → detail)

Name the element in both pages with `view-transition-name`. The browser morphs between them automatically.

```css
/* On the list page — give the card a unique name */
.card[data-id="42"] { view-transition-name: card-42; }

/* On the detail page — same name on the hero */
.hero { view-transition-name: card-42; }
```

```css
/* Control the morphing animation */
::view-transition-group(card-42) {
  animation-duration: 400ms;
  animation-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
}
```

Dynamic name assignment via JS (for lists where name is data-driven):
```js
el.style.viewTransitionName = `card-${id}` // set before transition starts
// clear after transition to avoid name collisions
transition.finished.then(() => { el.style.viewTransitionName = '' })
```

### Next.js 15 App Router

Next.js 15 doesn't enable View Transitions natively, but you can wrap `router.push()`:

```tsx
'use client'
import { useRouter } from 'next/navigation'

export function useViewTransitionRouter() {
  const router = useRouter()
  
  const push = (href: string) => {
    if (!document.startViewTransition) {
      router.push(href)
      return
    }
    document.startViewTransition(() => {
      router.push(href)
    })
  }
  
  return { push }
}
```

Usage: `const { push } = useViewTransitionRouter()` → `<button onClick={() => push('/quote/42')}>`.

### When to prefer View Transitions over Framer Motion

| Situation | Reach for |
|-----------|----------|
| MPA / hard navigation, shared element morph | View Transitions API |
| SPA with complex state-driven animation | Framer Motion `layoutId` |
| Mixed SPA + server components (Next.js 15) | View Transitions wrapper around `router.push` |
| Animating within the same route | Framer Motion |

### `prefers-reduced-motion` with View Transitions

```css
@media (prefers-reduced-motion: reduce) {
  ::view-transition-old(root), ::view-transition-new(root) {
    animation: none;
  }
}
```

---

## Audio-Reactive Animation

Activate when: "audio reactive", "sound visualizer", "beat-driven", "amplitude", "frequency", or any animation that responds to microphone or audio playback.

### Web — WebAudio API

```js
async function initAudio() {
  const stream = await navigator.mediaDevices.getUserMedia({ audio: true })
  const ctx = new AudioContext()
  const source = ctx.createMediaStreamSource(stream)
  const analyser = ctx.createAnalyser()
  analyser.fftSize = 256 // 128 frequency bins; lower = coarser but faster
  source.connect(analyser)

  const data = new Uint8Array(analyser.frequencyBinCount)

  // Smoothed values — EMA with α=0.15 (lower = smoother/slower, 0.3 = snappier)
  let sBass = 0, sMid = 0, sTreble = 0
  const ema = (prev, next, α = 0.15) => prev + α * (next - prev)

  function tick() {
    analyser.getByteFrequencyData(data) // 0–255 per bin
    const rawBass   = avg(data.slice(0, 4))   / 255
    const rawMid    = avg(data.slice(4, 32))  / 255
    const rawTreble = avg(data.slice(32, 64)) / 255

    // Smooth to remove jitter — raw data looks broken without this
    sBass   = ema(sBass,   rawBass)
    sMid    = ema(sMid,    rawMid)
    sTreble = ema(sTreble, rawTreble)

    // sBass/sMid/sTreble: 0–1, smoothed
    // Beat detection: rawBass > 0.6 AND rawBass > sBass * 1.3 → transient / kick
    const isBeat = rawBass > 0.6 && rawBass > sBass * 1.3

    requestAnimationFrame(tick)
  }
  tick()
}

const avg = (arr) => arr.reduce((a, b) => a + b, 0) / arr.length
```

**Driving CSS/DOM from audio:**
```js
// Scale an element with bass
el.style.transform = `scale(${1 + bass * 0.4})`

// Drive GLSL uniform
uniforms.uBass.value = bass

// Drive Framer Motion with `useMotionValue` + `set()`
bassMotion.set(bass)
```

**Driving a Three.js scene:**
```js
// In useFrame or rAF:
analyser.getByteFrequencyData(data)
mesh.scale.setScalar(1 + avg(data.slice(0, 8)) / 255 * 2)
material.uniforms.uBass.value = avg(data.slice(0, 4)) / 255
```

### React Native — Expo AV metering → Reanimated 3

Full FFT isn't available natively in RN. Use amplitude metering from the microphone for beat-driven effects. A custom hook wraps `expo-av` recording with proper cleanup and exposes a `SharedValue<number>` you read directly in `useAnimatedStyle` — no JS re-renders on every meter tick.

```tsx
import { useEffect, useRef } from 'react'
import { Audio } from 'expo-av'
import { useSharedValue } from 'react-native-reanimated'

// Returns a smoothed SharedValue<number> in [0, 1] tracking microphone amplitude.
// Write from JS thread; read in useAnimatedStyle on UI thread — Reanimated handles the bridge.
// smoothing: EMA α — 0.15 = calm pulse, 0.4 = snappier beat response
export function useAudioAmplitude(floorDb = -60, intervalMs = 50, smoothing = 0.2) {
  const amplitude = useSharedValue(0)
  const recordingRef = useRef<Audio.Recording | null>(null)

  useEffect(() => {
    let active = true
    let smoothed = 0

    async function start() {
      await Audio.requestPermissionsAsync()
      // Both flags required on iOS — missing either produces near-zero levels
      await Audio.setAudioModeAsync({ allowsRecordingIOS: true, playsInSilentModeIOS: true })

      const { recording } = await Audio.Recording.createAsync(
        { ...Audio.RecordingOptionsPresets.HIGH_QUALITY, isMeteringEnabled: true },
        (status) => {
          if (!active || !status.isRecording || status.metering == null) return
          // dBFS: silence ≈ floorDb, loud ≈ 0dB — normalize to 0–1
          const raw = Math.max(0, (status.metering - floorDb) / (-floorDb))
          // EMA smoothing — without this, raw metering is jittery at fast intervals
          smoothed = smoothed + smoothing * (raw - smoothed)
          amplitude.value = smoothed
        },
        intervalMs
      )
      recordingRef.current = recording
    }

    start()
    return () => {
      active = false
      recordingRef.current?.stopAndUnloadAsync()
    }
  }, [])

  return amplitude
}
```

```tsx
// Usage — scale an aura ring by microphone level
import Animated, { useAnimatedStyle, interpolate, Extrapolation } from 'react-native-reanimated'
import { useAudioAmplitude } from '@/hooks/useAudioAmplitude'

function AuraRing() {
  const amplitude = useAudioAmplitude()

  const style = useAnimatedStyle(() => {
    // Square root: boosts quiet sounds visually, prevents clipping on loud
    const amp = Math.pow(amplitude.value, 0.5)
    return {
      transform: [{ scale: interpolate(amp, [0, 1], [1, 1.4], Extrapolation.CLAMP) }],
      opacity:   interpolate(amp, [0, 0.15, 1], [0.3, 0.65, 1], Extrapolation.CLAMP),
    }
  })

  return <Animated.View style={[styles.ring, style]} />
}
```

Frequency band equivalents (no FFT in RN — approximate with single amplitude):

| Web Audio API (FFT) | Expo AV equivalent |
|---|---|
| Bass (`0.0–0.1 UV`) | High amplitude — bass/kick-heavy content dominates metering |
| Mids / treble | Not separable with amplitude metering alone |
| Beat detection | `amplitude.value > 0.65` — above this is typically a transient |

> **SDK 52+ alternative: `expo-audio`** — introduced as the going-forward replacement for `expo-av`'s Audio module. Same dBFS metering, cleaner hook-based API. `expo-av` still works in SDK 52; migrate when starting a new project.

Rules:
- **`Audio.requestPermissionsAsync()` first** — recording without permission silently returns near-zero on iOS, throws on Android
- **`allowsRecordingIOS: true` + `playsInSilentModeIOS: true`** — both required on iOS; missing either causes very low levels
- **50ms interval** (20Hz) is enough for beat-driven visuals; 100ms for ambient pulses. Lower = more CPU.
- **`Math.pow(amplitude, 0.5)`** before mapping — square root makes quiet sounds more visible and prevents loud sounds from clamping everything at max
- **Always call `stopAndUnloadAsync()` in cleanup** — active recordings drain battery and block audio in other apps
- `amplitude` is a `SharedValue<number>` — read it directly in `useAnimatedStyle`, no `useAnimatedReaction` bridge needed

### Aesthetic principles for audio-reactive work

- **Lag/smoothing**: raw FFT data is jittery — smooth with `lerp(prev, current, 0.15)` or exponential moving average. Instant response feels broken.
- **Non-linear mapping**: `Math.pow(bass, 2)` makes quiet moments calm and loud moments explosive. Linear is boring.
- **Frequency-to-visual mapping**: bass → scale/position, mids → color/brightness, treble → detail/texture — this maps naturally to how humans perceive music.
- **Avoid full-screen flashing** — it's nauseating and inaccessible. Scale, position, and opacity are safer than flipping background colors.

---

## Real-Time Camera / Canvas Effects

Activate when: "camera filter", "greenscreen", "pixelate", "photobooth", "live video effect", "canvas from webcam".

```js
// Setup: stream webcam into a <video>, render to canvas each frame
const video = document.querySelector('video')
const canvas = document.querySelector('canvas')
const ctx = canvas.getContext('2d')
navigator.mediaDevices.getUserMedia({ video: true })
  .then(stream => { video.srcObject = stream; video.play() })

function tick() {
  ctx.drawImage(video, 0, 0, canvas.width, canvas.height)
  const frame = ctx.getImageData(0, 0, canvas.width, canvas.height)
  applyEffect(frame)
  ctx.putImageData(frame, 0, 0)
  requestAnimationFrame(tick)
}
```

**Pixelation:**
```js
function pixelate(ctx, blockSize = 10) {
  const { width, height } = ctx.canvas
  ctx.imageSmoothingEnabled = false
  const tmpCanvas = document.createElement('canvas')
  tmpCanvas.width = width / blockSize
  tmpCanvas.height = height / blockSize
  const tmp = tmpCanvas.getContext('2d')
  tmp.drawImage(ctx.canvas, 0, 0, tmpCanvas.width, tmpCanvas.height)
  ctx.drawImage(tmpCanvas, 0, 0, width, height)
}
```

**Chroma key (greenscreen) — CPU-side:**
```js
function chromaKey(frame, keyR, keyG, keyB, threshold = 80) {
  const d = frame.data
  for (let i = 0; i < d.length; i += 4) {
    const dist = Math.sqrt(
      (d[i] - keyR) ** 2 + (d[i+1] - keyG) ** 2 + (d[i+2] - keyB) ** 2
    )
    if (dist < threshold) d[i+3] = 0 // set alpha to 0 (transparent)
  }
}
// Call after ctx.getImageData, before putImageData
// Layer over background image using two stacked <canvas> elements
```

**GLSL chromakey (GPU — better performance):**
```glsl
uniform sampler2D uVideo;
uniform vec3 uKeyColor;
uniform float uThreshold;

void main() {
  vec4 texel = texture2D(uVideo, vUv);
  float dist = length(texel.rgb - uKeyColor);
  float alpha = step(uThreshold, dist);
  gl_FragColor = vec4(texel.rgb, alpha);
}
```

**Speech-to-visible-text (Web Speech API):**

Chrome/Edge only (Safari has no support as of 2026). Always use the standard API with webkit fallback — `webkitSpeechRecognition` alone breaks in newer Chrome without the prefix.

```js
// Standard API first, webkit fallback — not just webkit
const SR = window.SpeechRecognition || window.webkitSpeechRecognition
if (!SR) { /* show a "not supported" state */ return }

const recognition = new SR()
recognition.continuous = true
recognition.interimResults = true  // fires partial results as you speak

recognition.onresult = (e) => {
  let interim = '', finalText = ''
  for (const result of e.results) {
    if (result.isFinal) finalText += result[0].transcript + ' '
    else interim += result[0].transcript
  }
  // interim = live, unconfirmed text → scramble/glitch animation
  // finalText = confirmed phrase → lock in with clean reveal
}
recognition.start()
// Always stop on cleanup: recognition.stop()
```

**React hook — `useSpeechTranscript`:**

```tsx
import { useEffect, useRef, useState, useCallback } from 'react'

function useSpeechTranscript() {
  const [interim, setInterim] = useState('')
  const [finals, setFinals] = useState<string[]>([])
  const ref = useRef<SpeechRecognition | null>(null)

  useEffect(() => {
    const SR = (window as any).SpeechRecognition || (window as any).webkitSpeechRecognition
    if (!SR) return
    const r: SpeechRecognition = new SR()
    r.continuous = true
    r.interimResults = true
    r.onresult = (e: SpeechRecognitionEvent) => {
      let live = ''
      const newFinals: string[] = []
      for (const result of Array.from(e.results)) {
        if (result.isFinal) newFinals.push(result[0].transcript.trim())
        else live += result[0].transcript
      }
      setInterim(live)
      if (newFinals.length) setFinals(prev => [...prev, ...newFinals])
    }
    ref.current = r
    return () => r.stop()
  }, [])

  const start = useCallback(() => ref.current?.start(), [])
  const stop  = useCallback(() => ref.current?.stop(), [])
  return { interim, finals, start, stop }
}
```

**Photobooth live-decode captions** — words you say appear on screen with a scramble-then-resolve effect. Interim text scrambles while you speak; final text locks in cleanly:

```tsx
// Per-word scramble that resolves to the real character
function ScrambleWord({ word }: { word: string }) {
  const CHARS = '!#$%01アイウエオ'
  const [display, setDisplay] = useState(word)

  useEffect(() => {
    let frame = 0
    const total = word.length * 3  // 3 frames per character to resolve
    const id = setInterval(() => {
      setDisplay(
        [...word].map((ch, i) =>
          frame / total > i / word.length
            ? ch
            : CHARS[Math.floor(Math.random() * CHARS.length)]
        ).join('')
      )
      if (++frame >= total) { clearInterval(id); setDisplay(word) }
    }, 16)
    return () => clearInterval(id)
  }, [word])

  return <span>{display}</span>
}

function PhotoboothCaptions() {
  const { interim, finals, start, stop } = useSpeechTranscript()

  return (
    <div className="font-mono text-white absolute bottom-8 inset-x-0 px-6 text-center">
      {/* Confirmed words — dimmer, smaller */}
      <p className="text-sm opacity-40 mb-1">
        {finals.map((phrase, i) => <span key={i}>{phrase} </span>)}
      </p>
      {/* Live word — scrambling while not yet confirmed */}
      <p className="text-2xl tracking-wide">
        {interim.split(' ').filter(Boolean).map((word, i) => (
          <ScrambleWord key={`${word}-${i}`} word={word} />
        ))}
      </p>
    </div>
  )
}
```

Rules:
- `isFinal: true` = phrase recognized and committed. `isFinal: false` = interim, may change.
- Scramble per-word on interim, clean lock-in on final — don't animate the already-final text.
- Always call `recognition.stop()` on component unmount — leaving it running drains battery and keeps the mic indicator on.
- Use `recognition.lang = 'en-US'` if the UI is English-only — the default uses the browser's system language.

**Photobooth capture flash + countdown animation:**

The two animation moments every photobooth needs: a countdown before capture, and a flash on shutter.

```js
// Capture flash — white overlay that appears instantly and fades out fast
// Pure CSS + JS class toggle: no library needed
function triggerFlash(overlayEl) {
  overlayEl.style.opacity = '1'
  // Force reflow so the transition fires from opacity:1, not from wherever it was
  void overlayEl.offsetWidth
  overlayEl.style.transition = 'opacity 400ms ease-out'
  overlayEl.style.opacity = '0'
}
// CSS: .flash-overlay { position:fixed; inset:0; background:#fff; opacity:0; pointer-events:none; z-index:999; }
```

```tsx
// React — Framer Motion flash
import { useAnimate } from 'framer-motion'

function useFlash() {
  const [scope, animate] = useAnimate()
  const flash = async () => {
    await animate(scope.current, { opacity: 1 }, { duration: 0 })      // instant white
    await animate(scope.current, { opacity: 0 }, { duration: 0.4, ease: 'easeOut' })
  }
  return { scope, flash }
}
// <div ref={scope} className="fixed inset-0 bg-white pointer-events-none z-50 opacity-0" />
```

```tsx
// Countdown timer — 3…2…1…GO with scale pop per tick
import { useState, useEffect } from 'react'
import { motion, AnimatePresence } from 'framer-motion'

function Countdown({ from = 3, onComplete }: { from?: number; onComplete: () => void }) {
  const [count, setCount] = useState(from)

  useEffect(() => {
    if (count === 0) { onComplete(); return }
    const t = setTimeout(() => setCount(c => c - 1), 1000)
    return () => clearTimeout(t)
  }, [count])

  return (
    <AnimatePresence mode="popLayout">
      <motion.div
        key={count}
        initial={{ scale: 1.6, opacity: 0 }}
        animate={{ scale: 1,   opacity: 1 }}
        exit={{    scale: 0.6, opacity: 0 }}
        transition={{ type: 'spring', stiffness: 500, damping: 25 }}
        className="text-8xl font-bold text-white tabular-nums"
      >
        {count === 0 ? '📸' : count}
      </motion.div>
    </AnimatePresence>
  )
}
```

React Native countdown uses the same pattern with `MotiView` or `Animated.View` + `withSpring`.

Key: use `mode="popLayout"` not `mode="wait"` — `popLayout` removes the exiting element from layout immediately so the incoming number pops in cleanly without waiting.

**Dominant color extraction from a video/canvas frame — for aura and palette effects:**

Samples a grid of pixels, skips near-black and near-white (background/highlights), averages the rest. Fast enough to run every few frames without a worker.

```js
// Extract dominant color from a canvas context
// Returns [r, g, b] (0–255 each)
function extractDominantColor(ctx, width, height, sampleStep = 12) {
  const { data } = ctx.getImageData(0, 0, width, height)
  let r = 0, g = 0, b = 0, count = 0
  for (let i = 0; i < data.length; i += 4 * sampleStep) {
    const brightness = (data[i] + data[i + 1] + data[i + 2]) / 3
    // Skip near-black (background) and near-white (blown-out highlights)
    if (brightness < 24 || brightness > 230) continue
    r += data[i]; g += data[i + 1]; b += data[i + 2]
    count++
  }
  if (count === 0) return [120, 220, 180] // fallback teal
  return [Math.round(r / count), Math.round(g / count), Math.round(b / count)]
}
```

**Aura pipeline — live video → dominant color → animated CSS glow:**

Pairs the extraction above with the tick loop from the webcam setup. `lerp` smooths color transitions so the glow feels alive rather than flickering:

```js
let currentAura = [120, 220, 180]
let targetAura  = [120, 220, 180]
let frameCount  = 0

function lerpColor([r1, g1, b1], [r2, g2, b2], t) {
  return [
    Math.round(r1 + (r2 - r1) * t),
    Math.round(g1 + (g2 - g1) * t),
    Math.round(b1 + (b2 - b1) * t),
  ]
}

function auraTick(video, canvas, ctx, auraEl) {
  ctx.drawImage(video, 0, 0, canvas.width, canvas.height)

  // Re-sample color every 20 frames (≈3× per second at 60fps) — cheaper than every frame
  if (frameCount % 20 === 0) {
    targetAura = extractDominantColor(ctx, canvas.width, canvas.height)
  }
  frameCount++

  // Ease current color toward target — t=0.04 gives a ~25-frame settle
  currentAura = lerpColor(currentAura, targetAura, 0.04)
  const [r, g, b] = currentAura

  // Push to the glow element — this is the same --glow-color var used in the aura pulse section
  auraEl.style.setProperty('--glow-color', `rgba(${r},${g},${b},0.6)`)

  requestAnimationFrame(() => auraTick(video, canvas, ctx, auraEl))
}

// Start it after getUserMedia resolves
navigator.mediaDevices.getUserMedia({ video: true }).then((stream) => {
  video.srcObject = stream
  video.play().then(() => auraTick(video, canvas, ctx, auraEl))
})
```

```css
/* The glow element — reads the JS-driven --glow-color CSS variable */
.aura-halo {
  position: absolute;
  inset: -40px;
  border-radius: 50%;
  filter: blur(40px);
  background: var(--glow-color, rgba(120, 220, 180, 0.5));
  transition: background 300ms ease-out; /* smooth even between rAF updates */
  pointer-events: none;
}
```

Key rule: **sample step ≥ 10** — sampling every pixel at 640×480 is 300K iterations per frame. A step of 12 reads ~2 200 pixels and takes < 2ms. Use `filter: blur()` on the glow element, not on the video — blurring the whole camera feed tanks performance.

---

## Custom Font Loading & FOUT Prevention

For apps that define brand fonts via `@font-face` (Denton-Light, TWK Lausanne, custom variable fonts), controlling when and how text renders during load is as important as the motion itself. Mishandled font swaps cause jarring layout shifts — especially in full-viewport designs where typography IS the layout.

### `font-display` — pick one per font

| Value | Behavior | Use when |
|-------|----------|---------|
| `swap` | System fallback immediately; custom font replaces once loaded | Most UI text — no invisible period, but FOUT may shift layout |
| `optional` | 100ms window; custom font used only if it loads in time; otherwise fallback forever | Brand-critical display text where FOUT is unacceptable; one-shot on first load |
| `block` | Invisible text for up to 3s, then swap | When showing the wrong fallback is worse than showing nothing |
| `fallback` | 100ms invisible, then swap if loaded within 3s | Good middle ground — brief block prevents FOUT on fast loads |

For a full-viewport quote viewer where typography IS the art: `font-display: optional` or `block` on the display font, `fallback` on UI text.

### Metric-compatible fallback (`size-adjust`)

Reduce layout shift when the custom font swaps in by adjusting the fallback font's metrics to match the custom font's line height and cap height:

```css
/* Match fallback metrics to prevent layout jump on swap */
@font-face {
  font-family: 'Denton-Light-Fallback';
  src: local('Georgia');      /* closest system serif to Denton-Light */
  size-adjust: 92%;           /* scale to match custom font's cap height */
  ascent-override: 95%;
  descent-override: 22%;
  line-gap-override: 0%;
}

/* Use in the font stack — fallback renders at ~correct size */
.quote-text {
  font-family: 'Denton-Light', 'Denton-Light-Fallback', serif;
}
```

Getting `size-adjust` right: open DevTools, load both fonts at the same size, compare cap height. Tune in 2% increments. The [screenspan.com/size-adjust](https://screenspan.com/size-adjust) tool generates the exact values from uploaded font files.

### `document.fonts.ready` — reveal content after fonts load

For designs where showing the wrong fallback is worse than a brief delay — fade content in only after the custom font confirms it loaded:

```css
/* app/globals.css */
.font-dependent {
  opacity: 0;
  transition: opacity 350ms ease-out;
}
.fonts-loaded .font-dependent {
  opacity: 1;
}
```

```ts
// Run early — layout.tsx inline script or a client component
async function revealAfterFonts(timeout = 500) {
  await Promise.race([
    document.fonts.ready,
    new Promise(resolve => setTimeout(resolve, timeout)), // failsafe for slow network
  ])
  document.documentElement.classList.add('fonts-loaded')
}
revealAfterFonts()
```

`document.fonts.ready` resolves once all fonts in the CSS have loaded (or failed). Typically 100–400ms on a fast connection. The timeout failsafe ensures content never stays hidden indefinitely on slow connections.

### Next.js `next/font` — the correct pattern for Next.js 13+ apps

Don't use raw `@font-face` in Next.js 13+ — use `next/font`. It self-hosts the font, inlines the `@font-face` rule into `<head>` with `font-display: optional` by default, generates a CSS variable, and adds `<link rel="preload">` automatically.

```tsx
// app/fonts.ts
import localFont from 'next/font/local'
import { JetBrains_Mono } from 'next/font/google'

export const dentonLight = localFont({
  src: './fonts/Denton-Light.woff2',   // file lives in app/fonts/ (not public/)
  variable: '--font-denton',
  display: 'swap',  // or 'optional' if FOUT is unacceptable for this design
  preload: true,
  weight: '300',
})

export const twkLausanne = localFont({
  src: './fonts/TWKLausanne-300.woff2',
  variable: '--font-lausanne',
  display: 'swap',
  preload: true,
  weight: '300',
})

export const jetbrainsMono = JetBrains_Mono({
  subsets: ['latin'],
  variable: '--font-mono',
  display: 'swap',
  weight: ['400', '700'],
})

// app/layout.tsx
import { dentonLight, twkLausanne, jetbrainsMono } from './fonts'

export default function RootLayout({ children }) {
  return (
    <html lang="en" className={`${dentonLight.variable} ${twkLausanne.variable} ${jetbrainsMono.variable}`}>
      <body>{children}</body>
    </html>
  )
}

// tailwind.config.ts — consume the CSS variables
// theme.extend.fontFamily:
// denton: ['var(--font-denton)', 'Georgia', 'serif'],
// lausanne: ['var(--font-lausanne)', 'system-ui', 'sans-serif'],
// mono: ['var(--font-mono)', 'monospace'],

// Usage in JSX:
// <p className="font-denton text-[28px] font-light">…quote text…</p>
// <cite className="font-lausanne text-sm text-neutral-400">— Author</cite>
```

Rules:
- Put font files in `app/fonts/` (not `public/fonts/`) — `next/font/local` resolves relative to the file, and keeping them in `app/` prevents direct URL access.
- `display: 'optional'` prevents FOUT entirely but slow-network users see the fallback permanently. Right for brand-critical display text.
- `display: 'swap'` shows fallback immediately, swaps on load. Right for body copy and UI text.
- `preload: true` (the default for `next/font`) adds `<link rel="preload">` so the font starts loading before CSS is parsed — eliminates most FOUT on first load.
- Variable fonts: pass `weight: '100 800'` and `src` pointing to the `[wght].woff2` file; `next/font/local` handles the `font-weight: 100 800` range declaration.

---

## Performance Checklist (always verify)

- [ ] Only `transform` + `opacity` being animated (not layout properties)
- [ ] `will-change: transform` added only on elements that animate frequently (remove after if possible)
- [ ] No JS animation on every scroll tick without `requestAnimationFrame` or ScrollTrigger
- [ ] Reanimated worklets run on the UI thread (no `.value` access in render — only in `useAnimatedStyle`)
- [ ] GLSL uniforms updated via `useFrame` ref, not React state
- [ ] Lottie/Rive assets are compressed and not blocking the main thread
- [ ] `prefers-reduced-motion` respected — non-essential animations disabled or instant for users who've opted out

---

## Kinetic Typography & Generative ASCII (Kinetic Mode)

Activate this mode when the user mentions kinetic text, ASCII art, character animation, scramble effects, text particles, generative typography, or wants text that behaves like a material rather than a label.

### Vocabulary

| Term | Meaning |
|------|--------|
| **Character split** | Breaking a string into individually animatable `<span>` elements per char, word, or line |
| **Brightness ramp** | A string of ASCII chars ordered by visual density, used to map pixel brightness → glyph (e.g. `" .:-=+*#%@"`) |
| **Scramble** | Randomizing characters before they resolve to final text — creates a decode/reveal feel |
| **Typewriter** | Sequential character reveal, left to right, with optional cursor blink |
| **Kinetic** | Text whose individual characters move with physics, noise, or gesture |
| **Particle text** | Characters or points distributed along the outline of letterforms, then animated as a particle system |
| **SDF text** | Signed Distance Field — encodes glyph shapes in a texture; allows sharp rendering at any scale and GPU-side distortion |
| **Flow field** | A grid of vectors (usually noise-driven) that steers particles or characters as they move |
| **ASCII post-processing** | Rendering a scene normally, then mapping each block of pixels to an ASCII character in a post-processing pass |
| **Noise field ASCII** | Using simplex/Perlin noise to drive brightness → char mapping across a grid, animated over time |
| **Character rain** | Columns of falling random characters — each column advances independently, trails fade with low-alpha background |
| **Morph** | Transitioning between two text strings by interpolating character positions (requires same char count or padding) |
| **Glyph outline** | The vector path defining a character's shape — used as source geometry for particle or stroke animation |
| **Text-to-points** | Sampling points along a glyph outline for use as particle targets (p5.js `textToPoints()`, opentype.js) |
| **Variable font axis** | Animatable font axes like `wght`, `wdth`, `slnt` — enables smooth morphing between font weights/widths in CSS |

---

### ASCII: The Core Algorithm

Everything ASCII starts here — map pixel brightness to a character:

```js
const RAMP = ' .\'`^",:;Il!i><~+_-?][}{1)(|/tfjrxnuvczXYUJCLQ0OZmwqpdbkhao*#MW&8%B@$'
// denser string = finer gradation; shorter = more graphic/abstract

function brightnessToChar(r, g, b, ramp = RAMP) {
  const brightness = (r * 0.299 + g * 0.587 + b * 0.114) / 255
  return ramp[Math.floor(brightness * (ramp.length - 1))]
}
```

**DOM-based renderer** (canvas → `<pre>`) — works anywhere, great for generative pieces:

```js
function renderAscii(source, pre, cols = 80) {
  const offscreen = document.createElement('canvas')
  const ctx = offscreen.getContext('2d')
  const aspect = source.videoHeight / source.videoWidth || 1
  const rows = Math.floor(cols * aspect * 0.45) // chars are ~2× taller than wide
  offscreen.width = cols
  offscreen.height = rows
  ctx.drawImage(source, 0, 0, cols, rows)
  const { data } = ctx.getImageData(0, 0, cols, rows)
  let out = ''
  for (let i = 0; i < data.length; i += 4) {
    out += brightnessToChar(data[i], data[i+1], data[i+2])
    if ((i / 4 + 1) % cols === 0) out += '\n'
  }
  pre.textContent = out
}
// call on requestAnimationFrame for live video/canvas sources
```

**Noise-field ASCII** — no source image needed, fully generative:

```js
import { createNoise2D } from 'simplex-noise'
const noise2D = createNoise2D()

function drawNoiseAscii(pre, cols, rows, t) {
  let out = ''
  for (let y = 0; y < rows; y++) {
    for (let x = 0; x < cols; x++) {
      const n = (noise2D(x * 0.06 + t * 0.3, y * 0.12) + 1) / 2 // 0–1
      out += RAMP[Math.floor(n * (RAMP.length - 1))]
    }
    out += '\n'
  }
  pre.textContent = out
}
```

**Three.js AsciiEffect** — post-process a whole 3D scene:

```js
import { AsciiEffect } from 'three/addons/effects/AsciiEffect.js'

const effect = new AsciiEffect(renderer, ' .:-=+*#%@', { invert: true })
effect.setSize(window.innerWidth, window.innerHeight)
effect.domElement.style.color = 'white'
document.body.appendChild(effect.domElement)

function animate() {
  requestAnimationFrame(animate)
  effect.render(scene, camera) // replaces renderer.render()
}
```

**GLSL ASCII in a shader** — encodes char index into a lookup texture, fully GPU-side:

```glsl
// Fragment — sample scene texture, map brightness to char row in a font atlas
uniform sampler2D uScene;
uniform sampler2D uFontAtlas; // each row = one ASCII char rendered at charSize
uniform vec2 uResolution;
uniform float uCharSize; // e.g. 8.0 px

void main() {
  vec2 cell = floor(gl_FragCoord.xy / uCharSize);
  vec2 cellUV = cell * uCharSize / uResolution;
  vec4 color = texture2D(uScene, cellUV);
  float brightness = dot(color.rgb, vec3(0.299, 0.587, 0.114));
  float charIndex = floor(brightness * 9.0); // 10-char ramp
  vec2 subUV = mod(gl_FragCoord.xy, uCharSize) / uCharSize;
  subUV.y = (charIndex + subUV.y) / 10.0;
  gl_FragColor = texture2D(uFontAtlas, subUV);
}
```

---

### Kinetic Typography Patterns

**1. Character split — the foundation**

Manual split (no dependency):
```js
const split = (el) => {
  el.innerHTML = [...el.textContent]
    .map(c => `<span style="display:inline-block">${c === ' ' ? '&nbsp;' : c}</span>`)
    .join('')
  return el.querySelectorAll('span')
}
const chars = split(document.querySelector('h1'))
```

With GSAP SplitText (cleanest, handles ligatures):
```js
const split = new SplitText('h1', { type: 'chars,words,lines' })
gsap.from(split.chars, { y: '110%', opacity: 0, stagger: 0.02, ease: 'power3.out' })
```

**2. Scramble / decode reveal**

```js
const CHARS = '!@#$%^&*01アイウエオ'
function scramble(el, finalText, duration = 1200) {
  const len = finalText.length
  let frame = 0
  const totalFrames = duration / 16
  const id = setInterval(() => {
    el.textContent = [...finalText].map((ch, i) => {
      if (frame / totalFrames > i / len) return ch // resolved
      return CHARS[Math.floor(Math.random() * CHARS.length)]
    }).join('')
    if (++frame >= totalFrames) clearInterval(id)
  }, 16)
}
// Or with GSAP ScrambleText plugin:
gsap.to('h1', { duration: 1.5, scrambleText: { text: 'HELLO', chars: '01!アイ', revealDelay: 0.3 } })
```

**3. Variable font kinetic animation**

```css
@keyframes weightWave {
  0%, 100% { font-variation-settings: 'wght' 100, 'wdth' 75; }
  50%       { font-variation-settings: 'wght' 900, 'wdth' 125; }
}
.word span { animation: weightWave 2s ease-in-out infinite; }
.word span:nth-child(n) { animation-delay: calc(n * 0.1s); }
```

```js
// JS-driven per-char variable font via noise
chars.forEach((span, i) => {
  const n = (noise2D(i * 0.5, t) + 1) / 2
  span.style.fontVariationSettings = `'wght' ${100 + n * 800}`
})
```

**4. Particle text — characters flow to letterform outlines**

```js
// p5.js: textToPoints gives outline sample coords
const pts = font.textToPoints('Y', -60, 20, 200, { sampleFactor: 0.15 })

// Animate particles toward their target point (attractor)
particles.forEach((p, i) => {
  const target = pts[i % pts.length]
  p.vx += (target.x - p.x) * 0.05
  p.vy += (target.y - p.y) * 0.05
  p.vx *= 0.85; p.vy *= 0.85 // damping
  p.x += p.vx; p.y += p.vy
  // draw p as a dot or ASCII char
})
```

**5. Wave / sine motion**

```js
// Per-character sine wave — stagger phase by index
chars.forEach((span, i) => {
  const y = Math.sin(t * 2 + i * 0.4) * 8 // 8px amplitude
  span.style.transform = `translateY(${y}px)`
})
```

**6. Flow field text** — characters drift through a vector field:

```js
// Each char has position + velocity; velocity is set by noise at that position
function flowAngle(x, y, t) {
  return noise2D(x * 0.003, y * 0.003 + t * 0.001) * Math.PI * 4
}
chars.forEach(p => {
  const angle = flowAngle(p.x, p.y, t)
  p.x += Math.cos(angle) * p.speed
  p.y += Math.sin(angle) * p.speed
  // wrap at edges, render char at p.x, p.y
})
```

**7. Character rain (Matrix-style)**

```js
function initRain(canvas) {
  const ctx = canvas.getContext('2d')
  const size = 14
  const cols = Math.floor(canvas.width / size)
  const drops = Array.from({ length: cols }, () => Math.random() * -100)
  const chars = 'アイウエオカキクケコ0123456789ABCDEF'

  return function draw() {
    ctx.fillStyle = 'rgba(0,0,0,0.05)'
    ctx.fillRect(0, 0, canvas.width, canvas.height)
    ctx.fillStyle = '#00ff41'
    ctx.font = `${size}px monospace`
    drops.forEach((y, i) => {
      ctx.fillText(chars[Math.floor(Math.random() * chars.length)], i * size, y * size)
      if (y * size > canvas.height && Math.random() > 0.975) drops[i] = 0
      drops[i] += 1
    })
  }
}
```

---

### Render Targets for Kinetic ASCII

| Render target | Best for | Notes |
|---------------|----------|-------|
| `<pre>` + `textContent` | Generative noise fields, video ASCII | Simple, fast, easy to style with CSS color/mix-blend-mode |
| Canvas 2D `fillText` | Rain, particle text, flow fields | Full control over color per char |
| DOM `<span>` grid | Kinetic per-char animations, CSS transitions | CSS variable font axis animatable |
| WebGL texture atlas | GPU ASCII post-processing, shader-driven | Fastest at scale, hardest to set up |
| SVG `<text>` + GSAP | Path-following text, morphing letterforms | Best for precise control of text-on-path |

### Aesthetic Decisions

- **Ramp density** controls how graphic or photographic the output looks. Short ramps (`" .:#@"`) = high contrast, graphic. Long ramps = photographic, smooth.
- **Invert the ramp** for dark-on-light output: `ramp.split('').reverse().join('')`
- **Color** the ASCII: map hue from the source pixel's color instead of just brightness. Or use a single accent color with `mix-blend-mode: screen` over a dark background.
- **Scale the grid**: fewer columns = more abstract / brutal. More = representational.
- **Monospace is non-negotiable** — proportional fonts break the grid alignment.
- **Char aspect ratio correction**: multiply rows by ~0.45 because monospace chars are roughly twice as tall as wide.

---

## Web Speech API — Live Transcript Overlay

The "words you say appear on screen" photobooth effect. The Web Speech API delivers interim (in-progress) and final (committed) words in real time — animate each word as it lands.

```tsx
'use client'
import { useEffect, useRef, useState } from 'react'
import { AnimatePresence, motion } from 'framer-motion'

// Extends the global Window type for webkit prefix
declare global {
  interface Window {
    SpeechRecognition: typeof SpeechRecognition
    webkitSpeechRecognition: typeof SpeechRecognition
  }
}

type Word = { id: number; text: string; final: boolean }

export function useLiveTranscript() {
  const [words, setWords] = useState<Word[]>([])
  const [listening, setListening] = useState(false)
  const recogRef = useRef<SpeechRecognition | null>(null)
  const idRef = useRef(0)

  const start = () => {
    const SR = window.SpeechRecognition || window.webkitSpeechRecognition
    if (!SR) return console.warn('SpeechRecognition not supported')

    const r = new SR()
    r.continuous = true         // don't stop after first sentence
    r.interimResults = true     // deliver words as they're spoken
    r.lang = 'en-US'

    r.onresult = (e) => {
      for (let i = e.resultIndex; i < e.results.length; i++) {
        const transcript = e.results[i][0].transcript.trim()
        const isFinal = e.results[i].isFinal
        if (!transcript) continue

        if (isFinal) {
          // Split final result into individual words, animate each
          const newWords = transcript.split(/\s+/).filter(Boolean).map(text => ({
            id: ++idRef.current,
            text,
            final: true,
          }))
          setWords(prev => [...prev, ...newWords].slice(-40)) // keep last 40 words
        }
      }
    }

    r.onend = () => {
      // Restart automatically for continuous recognition
      if (recogRef.current) recogRef.current.start()
    }

    r.start()
    recogRef.current = r
    setListening(true)
  }

  const stop = () => {
    recogRef.current?.stop()
    recogRef.current = null
    setListening(false)
  }

  useEffect(() => () => { recogRef.current?.stop() }, [])

  return { words, listening, start, stop }
}

// Animated word cloud / rolling subtitle — phosphor aesthetic
export function LiveWordOverlay() {
  const { words, listening, start, stop } = useLiveTranscript()

  return (
    <div className="fixed inset-0 pointer-events-none flex flex-col justify-end p-8">
      {/* Word stream — each word flies in from below */}
      <div className="flex flex-wrap gap-x-2 gap-y-1 justify-center">
        <AnimatePresence mode="popLayout">
          {words.map(w => (
            <motion.span
              key={w.id}
              layout
              initial={{ opacity: 0, y: 16, filter: 'blur(4px)' }}
              animate={{ opacity: 1, y: 0,  filter: 'blur(0px)' }}
              exit={{ opacity: 0, scale: 0.85 }}
              transition={{ duration: 0.25, ease: 'easeOut' }}
              className="font-mono text-2xl text-white tracking-tight"
              style={{ textShadow: '0 0 20px rgba(255,255,255,0.5)' }}
            >
              {w.text}
            </motion.span>
          ))}
        </AnimatePresence>
      </div>

      {/* Mic toggle — needs pointer-events */}
      <button
        onClick={listening ? stop : start}
        className="pointer-events-auto mt-4 mx-auto font-mono text-xs text-zinc-400"
      >
        {listening ? '● stop' : '○ start'}
      </button>
    </div>
  )
}
```

**Kinetic variant — words appear at random positions (photobooth scatter effect):**

```tsx
type ScatterWord = Word & { x: number; y: number; rotate: number; size: number }

export function ScatterOverlay() {
  const { words, start } = useLiveTranscript()

  const scattered: ScatterWord[] = words.map(w => ({
    ...w,
    x: Math.random() * 80 + 10,              // 10–90% across screen
    y: Math.random() * 70 + 10,              // 10–80% down screen
    rotate: (Math.random() - 0.5) * 20,      // ±10°
    size: 1.2 + Math.random() * 1.8,         // 1.2–3rem
  }))

  return (
    <div className="fixed inset-0 pointer-events-none overflow-hidden" onClick={start}>
      <AnimatePresence>
        {scattered.map(w => (
          <motion.span
            key={w.id}
            initial={{ opacity: 0, scale: 0.4 }}
            animate={{ opacity: 0.9, scale: 1 }}
            exit={{ opacity: 0, scale: 1.4, transition: { duration: 1.5 } }}
            transition={{ type: 'spring', stiffness: 300, damping: 20 }}
            style={{
              position: 'absolute',
              left: `${w.x}%`,
              top: `${w.y}%`,
              rotate: w.rotate,
              fontSize: `${w.size}rem`,
            }}
            className="font-mono text-white whitespace-nowrap"
          >
            {w.text}
          </motion.span>
        ))}
      </AnimatePresence>
    </div>
  )
}
```

Rules:
- `r.continuous = true` + manual restart in `r.onend` — without this, recognition stops after a few seconds of silence.
- `interimResults: true` is needed to show the word while the user is still speaking; use `isFinal` to decide when to commit it permanently.
- Chrome/Edge: full support. Safari 17.4+: supported. Firefox: not supported — add `if (!SR) return` guard and show a fallback message.
- Needs microphone permission (`getUserMedia` audio or SpeechRecognition prompts its own). In Next.js, add `Permissions-Policy: microphone=()` header only if you need to *restrict* it — otherwise it's allowed by default.
- `words.slice(-40)` cap prevents unbounded DOM growth in long sessions.
- For the "aura behind you" feature: combine with greenscreen keying — key the background, then render a blurred, color-shifted copy of the person layer as a glow under them.

---

## React Native Skia — Creative Drawing & Image Effects on Mobile

`@shopify/react-native-skia` exposes the Skia graphics engine directly in React Native — the same GPU rasterizer Chrome and Android use. It's the right tool for blur effects, custom canvas drawing, image filters, and animated visual effects that can't be achieved with `Animated` styles alone. Use it when Reanimated reaches its limits for creative/visual work.

**Install:**
```bash
npx expo install @shopify/react-native-skia
```

Skia runs on the UI thread via JSI — no bridge, same performance tier as Reanimated 3. Always pair them.

### Canvas Basics

```tsx
import { Canvas, Rect, Circle, Path, Skia, Group, Paint } from '@shopify/react-native-skia'

// Canvas is the root — everything inside is GPU-rendered
<Canvas style={{ width: 300, height: 300 }}>
  <Rect x={10} y={10} width={100} height={50} color="#a1a1aa" />
  <Circle cx={150} cy={150} r={60} color="#18181b" />
</Canvas>
```

### Animated Skia Values (Reanimated 3 integration)

Skia has its own value system, but use `useSharedValueEffect` to drive Skia from Reanimated shared values — this lets gesture handlers, springs, and scroll-linked values control Skia drawing:

```tsx
import {
  Canvas, Circle, Fill, useValue, useSharedValueEffect
} from '@shopify/react-native-skia'
import { useSharedValue, withSpring } from 'react-native-reanimated'

function AnimatedCircle() {
  const rAnimated = useSharedValue(40)          // Reanimated shared value
  const rSkia     = useValue(40)               // Skia value — read by Canvas

  // Bridge: whenever rAnimated changes on the UI thread, update rSkia
  useSharedValueEffect(() => {
    rSkia.current = rAnimated.value
  }, rAnimated)

  // Tap to spring-animate the radius
  const handlePress = () => {
    rAnimated.value = withSpring(80, { damping: 12 })
  }

  return (
    <Canvas style={{ width: 200, height: 200 }} onTouchEnd={handlePress}>
      <Circle cx={100} cy={100} r={rSkia} color="#a1a1aa" />
    </Canvas>
  )
}
```

### Blur Effects (phosphor glow aesthetic)

```tsx
import { Canvas, Circle, BlurMask, Rect, LinearGradient, vec } from '@shopify/react-native-skia'

// Outer glow — element glows outward (like neon tubes)
<Canvas style={{ width: 200, height: 100 }}>
  <Rect x={20} y={20} width={160} height={60} color="#00ff88">
    <BlurMask blur={12} style="outer" />
  </Rect>
</Canvas>

// Inner glow — depth, pressed-in feel
<Canvas style={{ width: 200, height: 100 }}>
  <Rect x={20} y={20} width={160} height={60} color="#18181b">
    <BlurMask blur={8} style="inner" />
  </Rect>
</Canvas>

// Solid blur — softens edges of any shape (for shadow replacement)
// blur prop controls radius; style: 'outer' | 'inner' | 'solid' | 'normal'
```

### Gradient Canvas

```tsx
import { Canvas, Rect, LinearGradient, RadialGradient, SweepGradient, vec } from '@shopify/react-native-skia'

// Linear gradient fill
<Canvas style={{ width: 300, height: 200 }}>
  <Rect x={0} y={0} width={300} height={200}>
    <LinearGradient
      start={vec(0, 0)}
      end={vec(300, 200)}
      colors={['#0f0f11', '#1a1a2e', '#0f0f11']}
    />
  </Rect>
</Canvas>

// Radial — spotlight / vignette effect
<Canvas style={{ width: 300, height: 300 }}>
  <Rect x={0} y={0} width={300} height={300}>
    <RadialGradient
      c={vec(150, 150)}    // center
      r={200}               // radius
      colors={['rgba(255,255,255,0.15)', 'transparent']}
    />
  </Rect>
</Canvas>

// Sweep — conic gradient (rotating halo)
<Canvas style={{ width: 300, height: 300 }}>
  <Circle cx={150} cy={150} r={120}>
    <SweepGradient
      c={vec(150, 150)}
      colors={['#0ff', '#f0f', '#ff0', '#0ff']}
    />
  </Circle>
</Canvas>
```

### Image Filters — photobooth color effects

```tsx
import {
  Canvas, Image, useImage,
  ColorMatrix, ColorFilter,
  Blur
} from '@shopify/react-native-skia'

function PhotoFilter({ uri }: { uri: string }) {
  const image = useImage(uri)
  if (!image) return null

  // Color matrix: [R→R, G→R, B→R, A→R, bias, R→G, ...]
  // Identity: [1,0,0,0,0, 0,1,0,0,0, 0,0,1,0,0, 0,0,0,1,0]
  // Grayscale matrix:
  const grayscale = [
    0.21, 0.72, 0.07, 0, 0,
    0.21, 0.72, 0.07, 0, 0,
    0.21, 0.72, 0.07, 0, 0,
    0,    0,    0,    1, 0,
  ]

  return (
    <Canvas style={{ width: 300, height: 400 }}>
      <Image image={image} x={0} y={0} width={300} height={400} fit="cover">
        <ColorFilter matrix={grayscale} />
      </Image>
    </Canvas>
  )
}

// Common color matrices:
// Sepia: [0.393,0.769,0.189,0,0, 0.349,0.686,0.168,0,0, 0.272,0.534,0.131,0,0, 0,0,0,1,0]
// Invert: [-1,0,0,0,1, 0,-1,0,0,1, 0,0,-1,0,1, 0,0,0,1,0]
// High contrast (clamp in Skia): raise last column bias values
```

### Animated Gaussian Blur (reveal effect)

```tsx
import { Canvas, Image, useImage, Blur, useValue, useSharedValueEffect } from '@shopify/react-native-skia'
import { useSharedValue, withTiming, Easing } from 'react-native-reanimated'
import { useEffect } from 'react'

function BlurReveal({ uri }: { uri: string }) {
  const image = useImage(uri)

  const blurAnimated = useSharedValue(20)   // starts blurred
  const blurSkia     = useValue(20)

  useSharedValueEffect(() => { blurSkia.current = blurAnimated.value }, blurAnimated)

  useEffect(() => {
    blurAnimated.value = withTiming(0, { duration: 800, easing: Easing.out(Easing.cubic) })
  }, [])

  if (!image) return null
  return (
    <Canvas style={{ width: 300, height: 400 }}>
      <Image image={image} x={0} y={0} width={300} height={400} fit="cover">
        <Blur blur={blurSkia} />
      </Image>
    </Canvas>
  )
}
```

### Native Camera Pipeline — Skia Overlay Effects (photobooth)

Two approaches depending on the Expo workflow:

**Approach A — Overlay (Expo Go compatible, zero frame processing)**

Draw Skia effects *on top of* the camera preview. No per-pixel processing — the live camera shows through underneath. Works for: grain, vignette, color tints, scanlines, text overlays, aura glow, glitch artifacts.

```tsx
import { CameraView, useCameraPermissions } from 'expo-camera'
import { Canvas, Fill, rect, rrect } from '@shopify/react-native-skia'
import { StyleSheet, View } from 'react-native'

const { width: W, height: H } = Dimensions.get('window')

function PhotoboothOverlay() {
  const [permission, requestPermission] = useCameraPermissions()
  const tick = useSharedValue(0)

  // Drive animated overlay effects (grain, scanlines)
  useFocusEffect(useCallback(() => {
    tick.value = withRepeat(withTiming(1, { duration: 2000, easing: Easing.linear }), -1)
    return () => cancelAnimation(tick)
  }, []))

  if (!permission?.granted) return <Pressable onPress={requestPermission}><Text>Allow camera</Text></Pressable>

  return (
    <View style={StyleSheet.absoluteFill}>
      {/* Live camera preview underneath */}
      <CameraView style={StyleSheet.absoluteFill} facing="front" />

      {/* Skia canvas floats on top — pointer-events none so gestures pass through */}
      <Canvas style={StyleSheet.absoluteFill} pointerEvents="none">
        {/* Vignette — dark radial gradient at edges */}
        <Fill>
          <RadialGradient
            c={{ x: W / 2, y: H / 2 }}
            r={W * 0.8}
            colors={['transparent', 'rgba(0,0,0,0.65)']}
          />
        </Fill>

        {/* Animated scanlines — use a thin repeating rect loop or a Skia Path */}
        {/* Color tint overlay */}
        <Fill color="rgba(0,255,140,0.06)" />  {/* subtle phosphor green */}
      </Canvas>
    </View>
  )
}
```

Use this for 90% of photobooth effects — it's instant to set up and runs at full camera fps.

**Approach B — Per-pixel frame processing (development build required)**

For effects that need to read individual pixels (greenscreen keying, thermal, RGB split): use `react-native-vision-camera` with `useSkiaFrameProcessor`. This runs on the camera thread as a worklet — no JS bridge per frame.

```bash
npx expo install react-native-vision-camera
npx expo install @shopify/react-native-skia
```

```tsx
import { Camera, useCameraDevice } from 'react-native-vision-camera'
import { useSkiaFrameProcessor } from 'react-native-vision-camera/src/skia'
import { Skia } from '@shopify/react-native-skia'

// Thermal color matrix (4×5, row = output R G B A, columns = input R G B A + offset)
const THERMAL_MATRIX = Float32Array.from([
  1.5, -0.5,  0,    0, 0,
  0,    0.5, -0.5,  0, 0,
 -0.5,  0,    1.5,  0, 0,
  0,    0,    0,    1, 0,
])

function FrameProcessorCamera() {
  const device = useCameraDevice('front')

  const frameProcessor = useSkiaFrameProcessor((frame) => {
    'worklet'
    const paint = Skia.Paint()
    paint.setColorFilter(
      Skia.ColorFilter.MakeMatrix(THERMAL_MATRIX)
    )
    frame.render(paint)
  }, [])

  if (!device) return null
  return (
    <Camera
      device={device}
      isActive={true}
      frameProcessor={frameProcessor}
      style={StyleSheet.absoluteFill}
    />
  )
}
```

Swap `THERMAL_MATRIX` for any 4×5 float array to get different photobooth looks:

```ts
// Grayscale
const BW_MATRIX = Float32Array.from([
  0.33, 0.33, 0.33, 0, 0,
  0.33, 0.33, 0.33, 0, 0,
  0.33, 0.33, 0.33, 0, 0,
  0,    0,    0,    1, 0,
])

// Neon / channel-swapped
const NEON_MATRIX = Float32Array.from([
  0,   0,   1.2, 0, 0,
  1.2, 0,   0,   0, 0,
  0,   1.2, 0,   0, 0,
  0,   0,   0,   1, 0,
])

// Surveillance / Matrix green tint
const SURVEILLANCE_MATRIX = Float32Array.from([
  0.2,  0.6, 0.2, 0, 0.05,
  0.2,  0.8, 0.2, 0, 0.05,
  0.2,  0.6, 0.2, 0, 0,
  0,    0,   0,   1, 0,
])
```

For greenscreen keying in the frame processor: implement the hue-distance mask in GLSL (already in the WebGL section) ported to a Skia `RuntimeEffect` shader — pass the key hue as a uniform.

**Decision:**

| | Overlay (Approach A) | Frame processor (Approach B) |
|---|---|---|
| Works in Expo Go | ✓ | ✗ (dev build only) |
| Per-pixel effects | ✗ | ✓ |
| Setup cost | Zero | ~30 min |
| Use for | Grain, vignette, tints, aura, text overlays | Greenscreen, thermal, deep color effects |

Start with Approach A. Add Approach B when the feature specifically needs to read pixel data.

### Skia `RuntimeEffect` — GLSL-like shaders on mobile

`RuntimeEffect` lets you write GPU fragment shaders in SkSL (Google's GLSL dialect) that run directly inside a Skia `Canvas`. Same creative power as WebGL/GLSL — no JS bridge per frame, works on iOS and Android, composites into the native `Canvas` tree. The right tool for per-pixel photobooth effects, generative glows, and HSV color transforms when you're already in a `<Canvas>`.

**SkSL vs GLSL cheat sheet:**

| GLSL | SkSL |
|------|------|
| `vec2 uv = gl_FragCoord.xy / resolution;` | `float2 uv = xy / iResolution;` (xy is the entry point param) |
| `vec4` / `vec3` / `vec2` | `half4` / `half3` / `float2` |
| `void main() { gl_FragColor = col; }` | `half4 main(float2 xy) { return col; }` |
| `texture2D(sampler, uv)` | `shader.eval(uv)` on a child shader input |
| `uniform sampler2D` | Child shader passed via `<Shader>` children |
| `uniform float uTime` | `uniform float iTime` (same syntax) |

**Animated phosphor glow (bridge Reanimated → SkSL):**

```tsx
import { Skia, Canvas, Fill, Shader, useValue, useSharedValueEffect } from '@shopify/react-native-skia'
import { useSharedValue, withRepeat, withTiming, Easing, cancelAnimation } from 'react-native-reanimated'
import { useEffect } from 'react'

const PHOSPHOR_GLOW = `
  uniform float iTime;
  uniform float2 iResolution;

  half4 main(float2 xy) {
    float2 uv = xy / iResolution;
    float2 center = float2(0.5, 0.5);
    float dist = length(uv - center);

    float pulse = 0.5 + 0.5 * sin(iTime * 2.0);
    float glow = smoothstep(0.65, 0.0, dist) * pulse;

    // Phosphor terminal green
    return half4(0.0, glow * 0.85, glow * 0.45, glow * 0.7);
  }
`

// Always null-check — Make() returns null on SkSL compile error
const glowEffect = Skia.RuntimeEffect.Make(PHOSPHOR_GLOW)

function PhosphorGlowOverlay({ width, height }: { width: number; height: number }) {
  if (!glowEffect) return null  // shader failed to compile — bail silently

  const time = useSharedValue(0)
  const skiaTime = useValue(0)  // Skia's own reactive ref

  // Bridge Reanimated → Skia on the UI thread
  useSharedValueEffect(() => {
    skiaTime.current = time.value
  }, time)

  useEffect(() => {
    time.value = withRepeat(withTiming(100, { duration: 100_000, easing: Easing.linear }), -1)
    return () => cancelAnimation(time)
  }, [])

  return (
    <Canvas style={{ width, height }} pointerEvents="none">
      <Fill>
        <Shader
          source={glowEffect}
          uniforms={{ iTime: skiaTime, iResolution: [width, height] }}
        />
      </Fill>
    </Canvas>
  )
}
```

**Greenscreen chroma-key in SkSL (for `useSkiaFrameProcessor`):**

Ports the WebGL greenscreen mask to SkSL. Runs as a worklet on the camera thread — no JS per frame.

```tsx
import { Skia } from '@shopify/react-native-skia'
import { useSkiaFrameProcessor } from 'react-native-vision-camera'

const CHROMAKEY_SKSL = `
  uniform float keyHue;    // target hue in degrees (0–360)
  uniform float tolerance; // hue tolerance in degrees (e.g. 30)
  uniform shader frame;    // the camera frame as an input shader

  // RGB → HSV hue in degrees (0–360)
  float rgbHue(half3 c) {
    float maxC = max(max(c.r, c.g), c.b);
    float minC = min(min(c.r, c.g), c.b);
    float delta = maxC - minC;
    if (delta < 0.001) return 0.0;
    float h = 0.0;
    if (maxC == c.r)      h = mod((c.g - c.b) / delta, 6.0);
    else if (maxC == c.g) h = (c.b - c.r) / delta + 2.0;
    else                  h = (c.r - c.g) / delta + 4.0;
    return h * 60.0;
  }

  half4 main(float2 xy) {
    half4 px = frame.eval(xy);
    float hue = rgbHue(px.rgb);
    float hueDiff = abs(mod(hue - keyHue + 180.0, 360.0) - 180.0);
    float mask = smoothstep(tolerance, tolerance * 0.5, hueDiff);  // 0=green, 1=keep
    return half4(px.rgb * mask, mask);  // transparent where green
  }
`

function GreenscreenCamera() {
  const device = useCameraDevice('front')
  const effect = useMemo(() => Skia.RuntimeEffect.Make(CHROMAKEY_SKSL)!, [])

  const frameProcessor = useSkiaFrameProcessor((frame) => {
    'worklet'
    const uniforms = {
      keyHue: 120.0,    // green hue in degrees
      tolerance: 30.0,  // ±30° tolerance
    }
    // frame itself becomes the `frame` shader input — no extra setup needed
    const paint = Skia.Paint()
    paint.setShader(effect.makeShaderWithChildren(uniforms, [frame.makeShader()], true))
    frame.render(paint)
  }, [effect])

  if (!device) return null
  return <Camera device={device} isActive frameProcessor={frameProcessor} style={StyleSheet.absoluteFill} />
}
```

**Rules:**
- `Skia.RuntimeEffect.Make(sksl)` returns `null` on any SkSL syntax error — always null-check or assert. Log the error string with `Skia.RuntimeEffect.Make(sksl)?.getErrorText()` during development.
- `float2` uniform takes `[number, number]`. `float` takes `number`. No `vec` types.
- `half4 main(float2 xy)` — `xy` is pixel coordinates (not normalized). Divide by `iResolution` for UVs.
- Skia `useValue` bridges to `uniforms` without React re-renders — keep `iTime` as a Skia value, not React state.
- Compositing order: `<Shader>` inside `<Fill>` covers the whole canvas. Use `<Paint>` + `Shader` on a shape for selective application.
- For camera frame processors: the frame becomes a child shader via `frame.makeShader()` — pass it as `children` to `makeShaderWithChildren`.

---

### When to use Skia vs Reanimated

| Task | Tool |
|------|------|
| Animated View transforms (scale, opacity, translate) | Reanimated `useAnimatedStyle` |
| Blur effects, glow, image filters | Skia `BlurMask`, `Blur`, `ColorFilter` |
| Custom shapes, gradients, canvas drawing | Skia `Canvas` |
| SVG-like path animation | Skia `Path` with animated `Svg` or Reanimated paths |
| Performance-critical list animations | Reanimated (Skia is heavier per item) |
| Fullscreen creative visual effects | Skia |
| Real-time camera effects (per-pixel) | VisionCamera + `useSkiaFrameProcessor` |
| Camera overlay (tint, grain, vignette) | expo-camera + Skia `Canvas` overlay |
| Per-pixel GPU shader (glow, chroma-key, color warp) | Skia `RuntimeEffect` + SkSL |

**`useImage` rules:**
- Returns `null` until the image loads — always null-check before rendering
- For local assets: `useImage(require('./asset.png'))`
- For remote URIs: `useImage({ uri: url })` — loads async
- For dynamic textures (webcam frames, video): use `Skia.MakeImageFromEncoded()` inside a `useFrame`-like loop

---

## Number & Counter Animation

Animating numeric values — scores, counts, live stats, timers.

> See also **Animated Number Counter** below for the rolling-digit variants (Framer, Reanimated, Moti); this section covers tweened/count-up values.

### Framer Motion digit flip (web — `mode="popLayout"`)

The canonical pattern: each digit is a separate element; `AnimatePresence mode="popLayout"` swaps them without layout shift.

```tsx
import { AnimatePresence, motion } from 'framer-motion'

function AnimatedNumber({ value }: { value: number }) {
  const digits = String(Math.abs(value)).split('')

  return (
    <span className="flex font-mono tabular-nums overflow-hidden">
      <AnimatePresence mode="popLayout">
        {digits.map((d, i) => (
          <motion.span
            key={`${i}-${d}`}           // key includes digit so changing same position still re-mounts
            initial={{ y: '-100%', opacity: 0 }}
            animate={{ y: 0, opacity: 1 }}
            exit={{ y: '100%', opacity: 0 }}
            transition={{ type: 'spring', stiffness: 300, damping: 30 }}
            style={{ display: 'inline-block' }}
          >
            {d}
          </motion.span>
        ))}
      </AnimatePresence>
    </span>
  )
}
// Rule: use `tabular-nums` so digits don't cause layout shift when value changes width.
// Direction: y: '-100%' → 0 → '100%' = count up. Reverse for count down.
// For a score that only increments: enter from top (y: '-100%'), exit to bottom (y: '100%').
```

### Count-up animation (web — CSS `@property` + `@keyframes`)

Zero JS for static counters that animate on enter:

```css
@property --n {
  syntax: '<integer>';
  initial-value: 0;
  inherits: false;
}

.counter {
  counter-reset: n var(--n);
  animation: count-up 1.5s ease-out forwards;
  font-variant-numeric: tabular-nums;
}
.counter::after { content: counter(n); }

@keyframes count-up {
  from { --n: 0; }
  to   { --n: 1337; } /* replace with your target */
}
```

`@property` with `syntax: '<integer>'` makes `--n` interpolate as a whole number, which CSS `counter()` reads correctly. Zero JS, zero library.

### Reanimated count-up (React Native)

```tsx
import Animated, {
  useSharedValue, useAnimatedProps, withTiming, Easing,
} from 'react-native-reanimated'
import { Text } from 'react-native'

const AnimatedText = Animated.createAnimatedComponent(Text)

function CountUp({ to, duration = 1200 }: { to: number; duration?: number }) {
  const count = useSharedValue(0)

  useEffect(() => {
    count.value = withTiming(to, { duration, easing: Easing.out(Easing.cubic) })
  }, [to])

  const animatedProps = useAnimatedProps(() => ({
    text: String(Math.round(count.value)),
    defaultValue: '0',
  }))

  return <AnimatedText animatedProps={animatedProps} style={styles.counter} />
}
// Note: animating `text` prop requires `react-native-reanimated` 3.1+ and
// `@react-native-community/hooks` or similar — or use `useDerivedValue` + JS bridge.
// Alternative: drive a shared value, read it in `useAnimatedReaction`, and
// `runOnJS(setValue)(Math.round(count.value))` to update normal React state at 30fps.
```

**Simpler alternative — `useAnimatedReaction` at 30fps:**
```tsx
const count = useSharedValue(0)
const [display, setDisplay] = useState(0)

useAnimatedReaction(
  () => Math.round(count.value),
  (current, previous) => {
    if (current !== previous) runOnJS(setDisplay)(current)
  }
)

useEffect(() => {
  count.value = withTiming(to, { duration: 1200, easing: Easing.out(Easing.cubic) })
}, [to])

// <Text>{display}</Text>
```

### Live-updating badge (AnimatePresence `mode="popLayout"`)

```tsx
// Notification count badge — numbers fly in/out
function Badge({ count }: { count: number }) {
  if (count === 0) return null
  return (
    <div className="relative h-5 min-w-5 overflow-hidden rounded-full bg-zinc-100 px-1">
      <AnimatePresence mode="popLayout">
        <motion.span
          key={count}
          initial={{ y: -16 }}
          animate={{ y: 0 }}
          exit={{ y: 16 }}
          transition={{ type: 'spring', stiffness: 400, damping: 30 }}
          className="block font-mono text-xs text-zinc-900 tabular-nums leading-5 text-center"
        >
          {count > 99 ? '99+' : count}
        </motion.span>
      </AnimatePresence>
    </div>
  )
}
```

Rules:
- Use `tabular-nums` to prevent layout shift between single and double digit values
- `overflow-hidden` on the container clips the entering/exiting digit
- `mode="popLayout"` removes the exiting digit from layout flow immediately — no squishing
- Clamp display at `99+` — anything higher is visually noisy

---

## Expo Router Screen Transitions

Expo Router v3+ delegates routing to React Navigation. Custom screen animations live on `<Stack.Screen>` — either as presets or full `transitionSpec` / `cardStyleInterpolator` overrides.

> **SDK 52 / Expo Router v4 note:** The default `<Stack>` now uses the native stack navigator (`react-native-screens`). The `animation` string presets below work on both native and JS stacks. The `transitionSpec` spring override **requires the JS stack** — import `createStackNavigator` from `@react-navigation/stack` (`npm install @react-navigation/stack`) and wrap Expo Router's file-based layout with it, or stay on the native stack and use `animation` presets only.

### Built-in presets (zero config)

```tsx
// app/(stack)/_layout.tsx
import { Stack } from 'expo-router'

export default function Layout() {
  return (
    <Stack screenOptions={{ headerShown: false }}>
      {/* Slide from bottom — good for modals, detail views */}
      <Stack.Screen name="detail/[id]" options={{ animation: 'slide_from_bottom' }} />
      {/* Slide from right — the standard push */}
      <Stack.Screen name="profile"     options={{ animation: 'slide_from_right' }} />
      {/* Fade — for tab-root swaps or splash → home */}
      <Stack.Screen name="index"       options={{ animation: 'fade' }} />
    </Stack>
  )
}
```

Available `animation` values: `'default'`, `'fade'`, `'fade_from_bottom'`, `'flip'`, `'simple_push'`, `'slide_from_bottom'`, `'slide_from_right'`, `'slide_from_left'`, `'none'`.

### Custom spring transition (Reanimated 3 `TransitionPresets`)

```tsx
import { TransitionPresets } from '@react-navigation/stack'
import { Stack } from 'expo-router'

// Smooth spring push — apply globally or per-screen
export default function Layout() {
  return (
    <Stack
      screenOptions={{
        headerShown: false,
        ...TransitionPresets.SlideFromRightIOS,  // start from a preset
        transitionSpec: {
          open:  { animation: 'spring', config: { damping: 22, stiffness: 200, mass: 1, overshootClamping: false } },
          close: { animation: 'spring', config: { damping: 22, stiffness: 200, mass: 1 } },
        },
      }}
    />
  )
}
```

### `cancelAnimation` — cleanup on unmount

Always cancel Reanimated animations tied to a component's lifecycle. Missing `cancelAnimation` on unmount leaks UI-thread work and can produce `null is not an object (evaluating 'sv.value')` crashes.

```tsx
import { useEffect } from 'react'
import { cancelAnimation, useSharedValue, withRepeat, withTiming } from 'react-native-reanimated'

function PulsingDot() {
  const opacity = useSharedValue(1)

  useEffect(() => {
    opacity.value = withRepeat(withTiming(0.3, { duration: 700 }), -1, true)
    return () => cancelAnimation(opacity)   // ← always cancel repeating / infinite animations
  }, [])

  // ...
}
```

Cancel before re-triggering too — when a prop changes mid-animation, cancel the current one first or the two animations fight:

```tsx
useEffect(() => {
  cancelAnimation(scale)
  scale.value = withSpring(isActive ? 1.08 : 1, { damping: 18 })
}, [isActive])
```

### Shared element transitions between Expo Router screens

Reanimated 3.6+ shared element transitions morph named `Animated.View` elements across navigation boundaries. The entire API is the `sharedTransitionTag` prop — no hook, no extra import beyond `Animated`.

```tsx
import Animated from 'react-native-reanimated'

// Source screen — list item
function QuoteCard({ id, text }: { id: string; text: string }) {
  return (
    <Animated.View sharedTransitionTag={`quote-card-${id}`}>
      <Text>{text}</Text>
    </Animated.View>
  )
}

// Destination screen — detail view
function QuoteDetail({ id, text }: { id: string; text: string }) {
  return (
    <Animated.View sharedTransitionTag={`quote-card-${id}`}>
      <Text>{text}</Text>
    </Animated.View>
  )
}
```

`sharedTransitionTag` is the only required primitive — matching tags on two screens triggers an automatic morph during navigation. The value must be unique per element and consistent across source and destination.

**Custom spring physics** — use `SharedTransition.custom()` with a worklet:

```tsx
import Animated, { SharedTransition, withSpring } from 'react-native-reanimated'

const springTransition = SharedTransition.custom((values) => {
  'worklet'
  return {
    originX: withSpring(values.targetOriginX, { damping: 20, stiffness: 200 }),
    originY: withSpring(values.targetOriginY, { damping: 20, stiffness: 200 }),
    width:   withSpring(values.targetWidth,   { damping: 20, stiffness: 200 }),
    height:  withSpring(values.targetHeight,  { damping: 20, stiffness: 200 }),
  }
})

// Apply per-element via sharedTransitionStyle
<Animated.View
  sharedTransitionTag={`quote-card-${id}`}
  sharedTransitionStyle={springTransition}
>
```

The worklet receives `values.currentOriginX/Y`, `values.currentWidth/Height` (start) and `values.targetOriginX/Y`, `values.targetWidth/Height` (end). Return the animated properties to interpolate.

Fallback for older Reanimated: use `layoutId` from Framer Motion on web, or a manual `useAnimatedScrollHandler`-driven interpolation in RN.

| Pattern | Tool |
|---------|------|
| Simple push/pop | `animation` preset on `<Stack.Screen>` |
| Spring physics on route change | `transitionSpec` with `{ animation: 'spring', config: {...} }` |
| Hero element morph across screens | `sharedTransitionTag` (Reanimated 3.6+) |
| Tab change animation | Custom `tabBarButton` + `withSpring` on press |
| Cleanup infinite animations | `cancelAnimation` in `useEffect` return |

### Modal routes — `presentation` & `router.dismiss()`

Expo Router treats screens in a `(modal)` group — or any screen with `presentation` set in its options — as modals. The option controls both the native sheet style and the dismiss gesture.

```tsx
// app/(modal)/_layout.tsx
import { Stack } from 'expo-router'

export default function ModalLayout() {
  return (
    <Stack screenOptions={{ headerShown: false }}>
      {/* iOS detached sheet — reveals parent underneath */}
      <Stack.Screen
        name="question-detail"
        options={{ presentation: 'formSheet' }}
      />
      {/* Edge-to-edge modal — slides from bottom, covers everything */}
      <Stack.Screen
        name="new-question"
        options={{ presentation: 'fullScreenModal' }}
      />
    </Stack>
  )
}
```

`presentation` values: `'card'` (default push), `'modal'` (iOS sheet on iOS 16+), `'formSheet'` (detached sheet, parent visible), `'fullScreenModal'` (edge-to-edge), `'transparentModal'` (parent fully visible — use for bottom sheets / overlays).

**Programmatic dismiss** — use `router.dismiss()` inside a modal; `router.back()` works but skips the native sheet dismiss animation:

```tsx
import { useRouter } from 'expo-router'

export function CloseButton() {
  const router = useRouter()
  return (
    <Pressable onPress={() => router.dismiss()}>
      <Text>Done</Text>
    </Pressable>
  )
}

// Dismiss N levels (useful for stacked sheets)
router.dismiss(2)

// Dismiss everything back to the modal stack root
router.dismissAll()
```

**Animate content *inside* a formSheet** — the sheet itself animates natively; animate the content separately for a layered feel:

```tsx
import Animated, { FadeInUp } from 'react-native-reanimated'

export default function QuestionDetail() {
  return (
    // Sheet slides up → content fades + rises inside it
    <Animated.View entering={FadeInUp.duration(280).springify()}>
      {/* question content */}
    </Animated.View>
  )
}
```

| Use case | `presentation` |
|----------|---------------|
| Detail card, peek at parent | `'formSheet'` |
| Full-screen create / edit flow | `'fullScreenModal'` |
| Bottom sheet overlay | `'transparentModal'` + custom `<BottomSheet>` |
| Standard iOS modal (swipe-down dismiss) | `'modal'` |

> **Gotcha:** `formSheet` with `headerShown: false` leaves users no visible dismiss affordance — the swipe gesture works but isn't discoverable. Either keep the header or add an explicit close button.

### Custom animated tab bar (`tabBar` prop)

Expo Router's built-in `<Tabs>` doesn't support animating the active indicator or individual tab press feedback. For either, pass a custom component via the `tabBar` prop — it replaces the entire tab bar.

Wire it up in `_layout.tsx`:

```tsx
// app/(tabs)/_layout.tsx
import { Tabs } from 'expo-router'
import { CustomTabBar } from '@/components/CustomTabBar'

export default function TabLayout() {
  return (
    <Tabs
      tabBar={(props) => <CustomTabBar {...props} />}
      screenOptions={{ headerShown: false }}
    />
  )
}
```

The custom bar — spring indicator pill + per-tab press pop:

```tsx
// components/CustomTabBar.tsx
import React, { useState } from 'react'
import { View, Pressable, StyleSheet, LayoutChangeEvent } from 'react-native'
import Animated, {
  useSharedValue, useAnimatedStyle, withSpring,
  type SharedValue,
} from 'react-native-reanimated'
import type { BottomTabBarProps } from '@react-navigation/bottom-tabs'
import { useSafeAreaInsets } from 'react-native-safe-area-context'

// Extract each tab as its own component so useAnimatedStyle follows Rules of Hooks
function TabItem({ scale, focused, options, onPress }: {
  scale: SharedValue<number>
  focused: boolean
  options: BottomTabBarProps['descriptors'][string]['options']
  onPress: () => void
}) {
  const style = useAnimatedStyle(() => ({ transform: [{ scale: scale.value }] }))
  return (
    <Pressable style={styles.tab} onPress={onPress} hitSlop={8}>
      <Animated.View style={style}>
        {options.tabBarIcon?.({ focused, color: focused ? '#e4e4e7' : '#52525b', size: 22 })}
      </Animated.View>
    </Pressable>
  )
}

const TAB_H = 56

export function CustomTabBar({ state, descriptors, navigation }: BottomTabBarProps) {
  const insets = useSafeAreaInsets()
  const [tabWidth, setTabWidth] = useState(0)

  // Indicator slides horizontally to the active tab
  const indicatorX = useSharedValue(0)

  // One SharedValue per slot — extend if you have > 5 tabs
  const s0 = useSharedValue(1); const s1 = useSharedValue(1)
  const s2 = useSharedValue(1); const s3 = useSharedValue(1)
  const s4 = useSharedValue(1)
  const scales = [s0, s1, s2, s3, s4]

  const indicatorStyle = useAnimatedStyle(() => ({
    transform: [{ translateX: indicatorX.value }],
    width: tabWidth,
  }))

  const onLayout = (e: LayoutChangeEvent) => {
    const w = e.nativeEvent.layout.width / state.routes.length
    setTabWidth(w)
    indicatorX.value = state.index * w  // initial position, no animation
  }

  return (
    <View style={[styles.bar, { paddingBottom: insets.bottom }]} onLayout={onLayout}>
      {/* Background indicator pill */}
      <Animated.View style={[styles.pill, indicatorStyle]} />

      {state.routes.map((route, i) => {
        const { options } = descriptors[route.key]
        const focused = state.index === i

        const handlePress = () => {
          // Press-down pop — compress, then spring back
          scales[i].value = withSpring(0.88, { damping: 15, stiffness: 450 }, () => {
            'worklet'
            scales[i].value = withSpring(1, { damping: 12, stiffness: 300 })
          })
          // Slide indicator to this tab
          indicatorX.value = withSpring(i * tabWidth, { damping: 22, stiffness: 220 })
          // Emit tabPress — allows screens to do scroll-to-top when re-tapping the active tab
          const event = navigation.emit({ type: 'tabPress', target: route.key, canPreventDefault: true })
          if (!focused && !event.defaultPrevented) navigation.navigate(route.name, {})
        }

        return (
          <TabItem
            key={route.key}
            scale={scales[i]}
            focused={focused}
            options={options}
            onPress={handlePress}
          />
        )
      })}
    </View>
  )
}

const styles = StyleSheet.create({
  bar: {
    flexDirection: 'row',
    height: TAB_H,
    backgroundColor: '#0a0a0a',
    borderTopWidth: StyleSheet.hairlineWidth,
    borderTopColor: '#27272a',
  },
  pill: {
    position: 'absolute',
    top: 0,
    bottom: 0,
    backgroundColor: 'rgba(255,255,255,0.06)',
  },
  tab: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
  },
})
```

Key rules:
- **Extract `TabItem`** — `useAnimatedStyle` must be called at the top level of a component, not inside a `.map()`. Extracting each tab as its own component is the correct fix.
- **Fixed `scales` array** — `useSharedValue` can't be called conditionally or in a loop. Declare one per slot at the top; five covers most apps.
- **`onLayout` for `tabWidth`** — the indicator needs the actual rendered tab width, not a static constant. `onLayout` fires after the bar lays out; set `indicatorX.value` directly (no animation) on the initial call.
- **`indicatorX.value = state.index * w`** (not `withSpring`) in `onLayout` — prevents an animated slide on first render that the user didn't trigger.
- **Emit `tabPress` before navigating** — `navigation.emit({ type: 'tabPress', target: route.key, canPreventDefault: true })` lets screens listen for re-taps on their own tab (e.g. scroll-to-top via `navigation.addListener('tabPress', ...)`). Check `event.defaultPrevented` before calling `navigate` so a listener can suppress it.
- **`navigation.navigate(route.name, {})`** — pass an empty params object to satisfy TypeScript; Expo Router ignores it.
- **`tabBar={...}` vs `tabBarButton`** — `tabBar` replaces the entire bar (indicator + all items). `tabBarButton` replaces only one tab's touchable, leaving the rest of the native bar intact. Use `tabBar` when you need an indicator animation; use `tabBarButton` for per-tab feedback on an otherwise native bar.

### Screen-side tab re-press handling — `useScrollToTop`

The companion to emitting `tabPress` is listening for it on the screen side. Two patterns:

**Pattern 1: `useScrollToTop` — zero-config automatic scroll**

Pass a ref to a `ScrollView`, `FlatList`, or `FlashList` and the hook wires scroll-to-top on tab re-press automatically. Works with both native and custom tab bars as long as the tab bar emits `tabPress`.

```tsx
import { useRef } from 'react'
import { ScrollView } from 'react-native'
import { useScrollToTop } from '@react-navigation/native'

export default function HomeScreen() {
  const scrollRef = useRef<ScrollView>(null)
  useScrollToTop(scrollRef)  // fires on tab re-press — that's the whole hook

  return (
    <ScrollView ref={scrollRef}>
      {/* content */}
    </ScrollView>
  )
}
```

For `FlatList` / `FlashList` — the hook calls `scrollToOffset({ offset: 0, animated: true })`, which both list types support:

```tsx
import { FlatList } from 'react-native'
import { useScrollToTop } from '@react-navigation/native'

const listRef = useRef<FlatList>(null)
useScrollToTop(listRef)
```

**Pattern 2: `navigation.addListener('tabPress', ...)` — custom behavior on re-tap**

Use when scroll-to-top isn't enough — resetting a search field, collapsing a panel, or triggering a Reanimated animation:

```tsx
import { useNavigation } from 'expo-router'
import { useEffect } from 'react'
import { Keyboard } from 'react-native'
import { withSpring } from 'react-native-reanimated'

export default function SearchScreen() {
  const navigation = useNavigation()

  useEffect(() => {
    const unsubscribe = navigation.addListener('tabPress', () => {
      searchQuery.value = ''           // reset a shared value
      scrollY.value = withSpring(0, { damping: 20, stiffness: 200 })
      Keyboard.dismiss()
    })
    return unsubscribe  // cleanup removes the listener on unmount
  }, [navigation])
}
```

Key points:
- **`useScrollToTop` vs `addListener`** — prefer `useScrollToTop` when scroll is all you need: one import, zero effect cleanup, handles list types automatically.
- **Both patterns require the custom bar to emit `tabPress`** — if `navigation.emit` is missing from `handlePress`, neither fires. The `CustomTabBar` above emits it correctly.
- **Don't call `e.preventDefault()` in the listener** unless the screen must block navigation (rare). Calling it suppresses the tab switch even when the user taps a *different* tab.
- **`tabPress` only fires when the tab is already focused** (re-tap). It does not fire on initial navigation to that tab.

---

## Moti (Expo / React Native — declarative shorthand)

Moti wraps Reanimated 3 in a Framer Motion-style declarative API. Best for simple enter/exit/state animations where raw Reanimated shared-value boilerplate is overkill. Uses Reanimated under the hood — no performance difference, just less code.

**Install:**
```bash
npx expo install moti
```

### Basic enter animation

```tsx
import { MotiView, MotiText } from 'moti'

// Fade + slide up on mount
<MotiView
  from={{ opacity: 0, translateY: 12 }}
  animate={{ opacity: 1, translateY: 0 }}
  transition={{ type: 'spring', damping: 20, stiffness: 200 }}
/>

// Delay for stagger (manual)
<MotiView
  from={{ opacity: 0, scale: 0.95 }}
  animate={{ opacity: 1, scale: 1 }}
  transition={{ type: 'timing', duration: 300, delay: 100 }}
/>
```

`from` sets the initial values (before mount). `animate` is the target. `transition` controls the curve — same object as Reanimated `withSpring` / `withTiming` config.

### Exit animation with AnimatePresence

```tsx
import { MotiView, AnimatePresence } from 'moti'

function Toast({ visible, message }: { visible: boolean; message: string }) {
  return (
    <AnimatePresence>
      {visible && (
        <MotiView
          from={{ opacity: 0, translateY: -8 }}
          animate={{ opacity: 1, translateY: 0 }}
          exit={{ opacity: 0, translateY: -8 }}
          exitTransition={{ type: 'timing', duration: 150 }}
          transition={{ type: 'spring', damping: 20, stiffness: 300 }}
        >
          <Text>{message}</Text>
        </MotiView>
      )}
    </AnimatePresence>
  )
}
```

`exit` and `exitTransition` are separate from `transition` — exit can use a faster `timing` while enter uses a spring.

### State-driven animation (`animate` object changes)

```tsx
// Toggle between two states without a shared value
function ExpandableCard({ expanded }: { expanded: boolean }) {
  return (
    <MotiView
      animate={{
        scale: expanded ? 1.02 : 1,
        borderRadius: expanded ? 16 : 8,
      }}
      transition={{ type: 'spring', damping: 18 }}
    />
  )
}
```

No `useSharedValue` needed — Moti diffs the `animate` object and animates the delta whenever it changes.

### Staggered list with `stagger` helper

```tsx
import { MotiView } from 'moti'
import { Stagger } from 'moti/interactions'

// Built-in stagger helper — each child gets an incremental delay
function QuoteList({ items }: { items: string[] }) {
  return (
    <Stagger stagger={60} initial={{ opacity: 0, translateY: 16 }}>
      {items.map((item, i) => (
        <MotiView key={i}>
          <Text>{item}</Text>
        </MotiView>
      ))}
    </Stagger>
  )
}
```

### Sequence animation (`useDynamicAnimation`)

```tsx
import { useDynamicAnimation, MotiView } from 'moti'

function PressEffect() {
  const animation = useDynamicAnimation(() => ({ scale: 1 }))

  const handlePress = async () => {
    animation.animateTo({ scale: 0.93 })
    setTimeout(() => animation.animateTo({ scale: 1 }), 100)
  }

  return (
    <MotiView state={animation} onTouchEnd={handlePress}>
      {/* content */}
    </MotiView>
  )
}
```

`useDynamicAnimation` gives imperative control without touching `useSharedValue` directly — good for sequential multi-step animations.

### Looping animation

```tsx
// Pulse loop — breathing indicator, loading state
<MotiView
  from={{ opacity: 0.4, scale: 0.97 }}
  animate={{ opacity: 1, scale: 1 }}
  transition={{
    type: 'timing',
    duration: 900,
    loop: true,          // loops back and forth
    repeatReverse: true,
  }}
/>
```

### When Moti vs raw Reanimated

| Use Moti | Use raw Reanimated |
|----------|-------------------|
| Simple enter/exit/state change | Gesture-driven animation (pan, pinch) |
| Declarative "when prop changes, animate" | Complex scroll-linked values |
| Fast prototyping | Multi-worklet coordination, `runOnJS` |
| Staggered list enters | Bottom sheet, swipe-to-dismiss |
| Looping ambient effects | `useAnimatedScrollHandler` |

Rule: if the animation responds to direct touch/gesture input, always reach for Reanimated + Gesture Handler directly — Moti adds a layer that complicates worklet access. For everything else (state-driven, mount/unmount, ambient), Moti is faster to write.

---

## Haptic Feedback with Animation

The tactile layer — pairing Expo Haptics with Reanimated springs gives apps a premium, physical feel. Sound design for touch.

**Install:**
```bash
npx expo install expo-haptics
```

### The four haptic types

```tsx
import * as Haptics from 'expo-haptics'

// Impact — for direct physical presses, snaps, and drag releases
Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Light)   // subtle — hover states, selection
Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Medium)  // standard — button taps, card picks
Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Heavy)   // emphatic — destructive, confirm

// Notification — for outcomes (async results, state changes)
Haptics.notificationAsync(Haptics.NotificationFeedbackType.Success) // done, saved, approved
Haptics.notificationAsync(Haptics.NotificationFeedbackType.Error)   // failed, invalid
Haptics.notificationAsync(Haptics.NotificationFeedbackType.Warning) // caution

// Selection — for discrete picker/segmented-control steps
Haptics.selectionAsync()  // one tick per incremental selection change
```

### Pairing haptics with spring animations

Fire haptics at the **same moment** the visual animation peaks or settles — not at gesture start and not after. The timing is the feel.

```tsx
// Button tap — haptic fires with the press, not before
const scale = useSharedValue(1)

const press = Gesture.Tap()
  .onBegin(() => {
    scale.value = withSpring(0.94, { damping: 15 })
    runOnJS(Haptics.impactAsync)(Haptics.ImpactFeedbackStyle.Light)
  })
  .onFinalize(() => {
    scale.value = withSpring(1, { damping: 12 })
  })
```

```tsx
// Snap to position — haptic fires when it snaps, not when the drag ends
const translateX = useSharedValue(0)

const pan = Gesture.Pan()
  .onUpdate((e) => { translateX.value = e.translationX })
  .onEnd((e) => {
    'worklet'
    const snap = findNearestSnap(translateX.value)
    translateX.value = withSpring(snap, { damping: 20, velocity: e.velocityX }, (finished) => {
      if (finished) runOnJS(Haptics.impactAsync)(Haptics.ImpactFeedbackStyle.Medium)
    })
  })
```

The spring callback `(finished) => ...` fires after the spring settles — this is when the haptic is most satisfying for snaps.

```tsx
// Success confirmation — notification haptic + scale pulse
async function onSave() {
  await saveData()
  Haptics.notificationAsync(Haptics.NotificationFeedbackType.Success)
  scale.value = withSequence(
    withSpring(1.04, { damping: 10 }),
    withSpring(1,    { damping: 20 })
  )
}
```

```tsx
// Selection tick — fires once per item as a picker scrolls
const handleSelectionChange = (index: number) => {
  Haptics.selectionAsync()
  setSelectedIndex(index)
}
```

### Rules

- **iOS only** — Android haptics via `expo-haptics` are approximations. Always test on both; never build a core interaction that depends on haptic precision on Android.
- **Never on looping animations** — do not fire haptics in `withRepeat` callbacks. Vibrating at 60fps harms the device and the user.
- **One haptic per gesture, not per frame** — debounce selection ticks; fire snap haptics in the spring callback, not in `onUpdate`.
- **Don't fire on programmatic animations** — haptics are for direct user-initiated interactions. Haptic on a timer-driven animation is confusing.
- **Intensity ladder**: Light for hover/hover-lift, Medium for tap/snap, Heavy for destructive/long-press-confirm, Notification for async outcomes.
- **Test without haptics**: `runOnJS(Haptics.impactAsync)` is the only haptic call allowed inside a worklet — wrap all haptic calls this way if inside a gesture handler.

---

## Animated Number Counter

Rolling digit transitions for scores, stats, live data, countdowns. Three approaches for web and native.

> Tweened count-up values (0 → N) live in **Number & Counter Animation** above; this section is for rolling-digit swaps.

### Framer Motion (web) — `AnimatePresence mode="popLayout"`

The right tool for a number that increments or decrements while another page handles the exit. `popLayout` removes the outgoing digit from layout immediately so the entering digit pops clean.

```tsx
import { AnimatePresence, motion } from 'framer-motion'

function RollingNumber({ value }: { value: number }) {
  return (
    <div className="relative overflow-hidden h-8 w-12 font-mono tabular-nums">
      <AnimatePresence mode="popLayout" initial={false}>
        <motion.span
          key={value}
          initial={{ y: -20, opacity: 0 }}
          animate={{ y: 0, opacity: 1 }}
          exit={{ y: 20, opacity: 0 }}
          transition={{ duration: 0.2, ease: 'easeOut' }}
          className="absolute inset-0 flex items-center justify-center"
        >
          {value}
        </motion.span>
      </AnimatePresence>
    </div>
  )
}

// Multi-digit: split the number and animate each digit independently
function MultiDigitCounter({ value }: { value: number }) {
  const digits = String(value).padStart(4, '0').split('')
  return (
    <div className="flex">
      {digits.map((d, i) => (
        <RollingNumber key={i} value={Number(d)} />
      ))}
    </div>
  )
}
```

Direction trick — roll up for increments, down for decrements:
```tsx
const prev = useRef(value)
const direction = value > prev.current ? 1 : -1
prev.current = value

initial={{ y: direction * -20, opacity: 0 }}
exit={{ y: direction * 20, opacity: 0 }}
```

### Reanimated 3 (Expo/RN) — `withTiming` + re-render via `runOnJS`

For a number that animates from its old value to its new one (count-up):

```tsx
import Animated, { useSharedValue, useAnimatedProps, withTiming, Easing } from 'react-native-reanimated'
import { TextInput } from 'react-native'

const AnimatedTextInput = Animated.createAnimatedComponent(TextInput)

function CountUp({ to, duration = 800 }: { to: number; duration?: number }) {
  const animatedValue = useSharedValue(0)

  useEffect(() => {
    animatedValue.value = withTiming(to, {
      duration,
      easing: Easing.out(Easing.cubic),
    })
  }, [to])

  const animatedProps = useAnimatedProps(() => ({
    // TextInput value must be a string — format on the UI thread
    text: String(Math.round(animatedValue.value)),
  }))

  return (
    <AnimatedTextInput
      animatedProps={animatedProps}
      editable={false}
      style={{ fontFamily: 'JetBrainsMono', fontSize: 32 }}
    />
  )
}
```

For digit-roll (slot machine style) in RN, use `withSequence` + `withRepeat` to quickly cycle through characters before landing:

```tsx
// Digit slot: spins through 0–9 and lands on `target`
function SlotDigit({ target }: { target: number }) {
  const displayed = useSharedValue(0)

  useEffect(() => {
    // Overshoot to target + 10 (full extra rotation), land on target
    displayed.value = withTiming(target + 10, {
      duration: 600,
      easing: Easing.out(Easing.cubic),
    })
  }, [target])

  const style = useAnimatedStyle(() => ({
    transform: [{ translateY: -(displayed.value % 10) * DIGIT_HEIGHT }],
  }))

  return (
    <View style={{ height: DIGIT_HEIGHT, overflow: 'hidden' }}>
      <Animated.View style={style}>
        {[0,1,2,3,4,5,6,7,8,9,0,1,2,3,4,5,6,7,8,9].map((d, i) => (
          <Text key={i} style={{ height: DIGIT_HEIGHT }}>{d}</Text>
        ))}
      </Animated.View>
    </View>
  )
}
const DIGIT_HEIGHT = 40
```

Rules:
- `tabular-nums` (CSS) / `fontVariant: ['tabular-nums']` (RN) — prevents layout shift as digit widths vary
- Always animate on score/stat changes from Supabase realtime — the visual confirmation reinforces the live update
- For Motamo: pair a `notificationAsync(Success)` haptic with the counter increment at the same moment the spring settles

---

## Character Scramble / Terminal Text Reveal

The phosphor/terminal aesthetic signature: characters cycle through random symbols before landing on their final value. Gives revealing text a cryptographic, decoded feeling.

### Web (vanilla JS / React)

```tsx
import { useEffect, useRef, useState } from 'react'

const CHARS = '!<>-_\\/[]{}—=+*^?#∫∑µ¬∆≈Ω∞0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ'

function useScramble(target: string, speed = 40) {
  const [output, setOutput] = useState(target)
  const iteration = useRef(0)
  const raf = useRef<number>()

  const scramble = () => {
    iteration.current = 0

    const step = () => {
      setOutput(
        target.split('').map((char, i) => {
          if (i < iteration.current) return char  // revealed
          if (char === ' ') return ' '
          return CHARS[Math.floor(Math.random() * CHARS.length)]
        }).join('')
      )

      if (iteration.current < target.length) {
        iteration.current += 1 / 3  // fractional: reveals ~3 frames per character
        raf.current = requestAnimationFrame(step)
      }
    }

    raf.current = requestAnimationFrame(step)
  }

  useEffect(() => {
    scramble()
    return () => { if (raf.current) cancelAnimationFrame(raf.current) }
  }, [target])

  return { output, scramble }
}

// Usage
function ScrambleText({ text }: { text: string }) {
  const { output, scramble } = useScramble(text)
  return (
    <span
      onMouseEnter={scramble}
      className="font-mono cursor-pointer"
      data-value={text}
    >
      {output}
    </span>
  )
}
```

Variants:
- **On mount**: pass `target` and let `useEffect` trigger on first render
- **On hover**: expose `scramble` and bind to `onMouseEnter`
- **On data load**: call `scramble()` when a new value arrives from Supabase
- **Cascade**: call `scramble()` on each word with staggered `setTimeout(n * 80ms)`

### React Native (Reanimated-compatible)

In RN there's no `requestAnimationFrame` on the UI thread — drive the reveal with `setInterval` instead:

```tsx
import { useState, useEffect, useRef } from 'react'
import { Text } from 'react-native'

const CHARS = '!<>-_[]{}=+*?#0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ'

function ScrambleText({ target, delay = 0 }: { target: string; delay?: number }) {
  const [output, setOutput] = useState(target)
  const progressRef = useRef(0)

  useEffect(() => {
    progressRef.current = 0
    const timer = setTimeout(() => {
      const interval = setInterval(() => {
        setOutput(
          target.split('').map((char, i) => {
            if (i < progressRef.current) return char
            if (char === ' ') return ' '
            return CHARS[Math.floor(Math.random() * CHARS.length)]
          }).join('')
        )
        progressRef.current += 0.4
        if (progressRef.current >= target.length) clearInterval(interval)
      }, 30)
      return () => clearInterval(interval)
    }, delay)
    return () => clearTimeout(timer)
  }, [target, delay])

  return (
    <Text style={{ fontFamily: 'JetBrainsMono', letterSpacing: 1 }}>
      {output}
    </Text>
  )
}
```

### JetBrains Mono weight pulse during scramble

Pair the scramble with a font-weight animation so the text "resolves" visually as characters lock in:

```tsx
// Web: animate font-variation-settings as characters reveal
const [wght, setWght] = useState(200)

useEffect(() => {
  // Starts thin (200), resolves to regular (400) as reveal completes
  const t = setTimeout(() => setWght(400), target.length * (1000 / 3 / speed))
  return () => clearTimeout(t)
}, [target])

style={{ fontVariationSettings: `'wght' ${wght}`, transition: 'font-variation-settings 400ms ease-out' }}
```

Rules:
- Cap at ~3 characters per frame or the scramble reads as noise instead of decoding
- `data-value={text}` on the element allows a CSS `::after` trick for showing the final value on print/accessibility
- Never scramble more than ~40 characters — at that length it becomes noise, not a reveal
- For ambient / idle scrambles (screensaver-style), use a lower speed (60ms per step) and loop: after fully revealing, immediately scramble again

---

## Pull-to-Refresh (Reanimated 3 — custom indicator)

The RN core `onRefresh` prop on `FlatList`/`ScrollView` works but gives you no animation control. When you want a custom indicator (spinner replacement, phosphor-aesthetic, branded) use Reanimated + Gesture Handler directly.

```tsx
import { useSharedValue, useAnimatedStyle, withSpring, interpolate, runOnJS } from 'react-native-reanimated'
import { Gesture, GestureDetector } from 'react-native-gesture-handler'
import * as Haptics from 'expo-haptics'
import Animated from 'react-native-reanimated'

const THRESHOLD = 80   // px of pull to trigger refresh
const MAX_PULL = 120   // clamp beyond this

function PullToRefresh({ onRefresh, children }: { onRefresh: () => Promise<void>; children: React.ReactNode }) {
  const pullY = useSharedValue(0)
  const refreshing = useSharedValue(false)
  const thresholdCrossed = useSharedValue(false)

  const triggerHaptic = () => Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Medium)

  const pan = Gesture.Pan()
    .onUpdate((e) => {
      if (refreshing.value) return
      if (e.translationY < 0) return  // ignore upward scroll
      const clamped = Math.min(e.translationY, MAX_PULL)
      pullY.value = clamped
      if (clamped >= THRESHOLD && !thresholdCrossed.value) {
        thresholdCrossed.value = true
        runOnJS(triggerHaptic)()
      } else if (clamped < THRESHOLD) {
        thresholdCrossed.value = false
      }
    })
    .onEnd(() => {
      if (pullY.value >= THRESHOLD && !refreshing.value) {
        refreshing.value = true
        pullY.value = withSpring(THRESHOLD, { damping: 20, stiffness: 200 })
        runOnJS(onRefresh)().then(() => {
          refreshing.value = false
          pullY.value = withSpring(0, { damping: 20, stiffness: 300 })
          thresholdCrossed.value = false
        })
      } else {
        pullY.value = withSpring(0, { damping: 20, stiffness: 300 })
        thresholdCrossed.value = false
      }
    })

  const contentStyle = useAnimatedStyle(() => ({
    transform: [{ translateY: pullY.value }],
  }))

  const indicatorStyle = useAnimatedStyle(() => ({
    opacity: interpolate(pullY.value, [0, THRESHOLD], [0, 1]),
    transform: [{ scale: interpolate(pullY.value, [0, THRESHOLD], [0.6, 1]) }],
  }))

  return (
    <GestureDetector gesture={pan}>
      <View style={{ flex: 1 }}>
        {/* Indicator sits behind content, revealed by translateY */}
        <Animated.View style={[{ position: 'absolute', top: 12, alignSelf: 'center', zIndex: 1 }, indicatorStyle]}>
          <RefreshIndicator refreshing={refreshing} threshold={THRESHOLD} pullY={pullY} />
        </Animated.View>
        <Animated.View style={contentStyle}>
          {children}
        </Animated.View>
      </View>
    </GestureDetector>
  )
}
```

Minimalist indicator — a rotating phosphor-style spinner that spins once threshold is crossed:

```tsx
function RefreshIndicator({ refreshing, pullY, threshold }: { refreshing: SharedValue<boolean>; pullY: SharedValue<number>; threshold: number }) {
  const rotate = useDerivedValue(() =>
    refreshing.value
      ? withRepeat(withTiming(360, { duration: 800, easing: Easing.linear }), -1, false)
      : interpolate(pullY.value, [0, threshold], [0, 270])
  )
  const style = useAnimatedStyle(() => ({
    transform: [{ rotate: `${rotate.value}deg` }],
  }))
  return (
    <Animated.View style={[{ width: 20, height: 20, borderWidth: 2, borderColor: '#fff', borderTopColor: 'transparent', borderRadius: 10 }, style]} />
  )
}
```

Rules:
- `if (e.translationY < 0) return` — let the native scroll handle upward motion; only intercept downward pull at top
- The `onRefresh` callback must return a `Promise` so the indicator knows when to snap back
- Keep `MAX_PULL` at 1.5× `THRESHOLD` — more than that and the elastic feel breaks
- For FlatList: wrap just the content, not the entire FlatList — or use `scrollEventThrottle={1}` + `onScroll` to disable PTR when not at top

---

## Onboarding / First-run Flow (Expo Router)

For an app going to TestFlight: a polished onboarding walk-through that shows once and redirects to the app on completion. Direct from the `(auth)` group pattern in Expo Router.

### Gate: show once with AsyncStorage

```tsx
// app/_layout.tsx or app/(auth)/_layout.tsx
import AsyncStorage from '@react-native-async-storage/async-storage'
import { useRouter } from 'expo-router'

export function useOnboardingGate() {
  const router = useRouter()

  useEffect(() => {
    AsyncStorage.getItem('onboarding_complete').then((done) => {
      if (done) router.replace('/(tabs)')
    })
  }, [])
}

export async function completeOnboarding() {
  await AsyncStorage.setItem('onboarding_complete', 'true')
}
```

### Horizontal pager with animated dot indicators

```tsx
import { FlatList, Dimensions } from 'react-native'
import Animated, { useSharedValue, useAnimatedScrollHandler, interpolate, useAnimatedStyle } from 'react-native-reanimated'

const { width: SCREEN_W } = Dimensions.get('window')
const AnimatedFlatList = Animated.createAnimatedComponent(FlatList<OnboardingSlide>)

const SLIDES: OnboardingSlide[] = [
  { key: 'welcome', title: 'Welcome to Motamo', body: 'Your reading, reflected.' },
  { key: 'collect', title: 'Collect what moves you', body: 'Save quotes from anywhere.' },
  { key: 'revisit', title: 'Revisit what matters', body: 'Your library, at a glance.' },
]

function OnboardingScreen() {
  const scrollX = useSharedValue(0)

  const scrollHandler = useAnimatedScrollHandler((e) => {
    scrollX.value = e.contentOffset.x
  })

  return (
    <View style={{ flex: 1, backgroundColor: '#0a0a0a' }}>
      <AnimatedFlatList
        data={SLIDES}
        horizontal
        pagingEnabled
        showsHorizontalScrollIndicator={false}
        onScroll={scrollHandler}
        scrollEventThrottle={16}
        renderItem={({ item, index }) => (
          <SlideView item={item} index={index} scrollX={scrollX} />
        )}
        keyExtractor={(s) => s.key}
      />

      {/* Dot indicators */}
      <View style={{ flexDirection: 'row', justifyContent: 'center', gap: 8, paddingBottom: 32 }}>
        {SLIDES.map((_, i) => (
          <DotIndicator key={i} index={i} scrollX={scrollX} total={SLIDES.length} />
        ))}
      </View>

      {/* Get started — fades in on last slide */}
      <GetStartedButton scrollX={scrollX} total={SLIDES.length} />
    </View>
  )
}

function DotIndicator({ index, scrollX, total }: { index: number; scrollX: SharedValue<number>; total: number }) {
  const style = useAnimatedStyle(() => {
    const inputRange = [(index - 1) * SCREEN_W, index * SCREEN_W, (index + 1) * SCREEN_W]
    return {
      width: interpolate(scrollX.value, inputRange, [6, 20, 6], 'clamp'),
      opacity: interpolate(scrollX.value, inputRange, [0.3, 1, 0.3], 'clamp'),
    }
  })
  return <Animated.View style={[{ height: 6, borderRadius: 3, backgroundColor: '#fff' }, style]} />
}

function GetStartedButton({ scrollX, total }: { scrollX: SharedValue<number>; total: number }) {
  const router = useRouter()
  const style = useAnimatedStyle(() => ({
    opacity: interpolate(scrollX.value, [(total - 2) * SCREEN_W, (total - 1) * SCREEN_W], [0, 1], 'clamp'),
    transform: [{ translateY: interpolate(scrollX.value, [(total - 2) * SCREEN_W, (total - 1) * SCREEN_W], [12, 0], 'clamp') }],
  }))
  return (
    <Animated.View style={[{ paddingHorizontal: 24, paddingBottom: 48 }, style]}>
      <Pressable
        onPress={async () => { await completeOnboarding(); router.replace('/(tabs)') }}
        style={{ backgroundColor: '#fff', borderRadius: 12, padding: 16, alignItems: 'center' }}
      >
        <Text style={{ fontFamily: 'JetBrainsMono', fontWeight: '700', color: '#0a0a0a' }}>Get Started</Text>
      </Pressable>
    </Animated.View>
  )
}
```

### Slide entrance animation

Each slide animates in as you swipe to it:

```tsx
function SlideView({ item, index, scrollX }: { item: OnboardingSlide; index: number; scrollX: SharedValue<number> }) {
  const style = useAnimatedStyle(() => {
    const inputRange = [(index - 1) * SCREEN_W, index * SCREEN_W, (index + 1) * SCREEN_W]
    return {
      opacity: interpolate(scrollX.value, inputRange, [0.4, 1, 0.4], 'clamp'),
      transform: [
        { translateX: interpolate(scrollX.value, inputRange, [SCREEN_W * 0.15, 0, -SCREEN_W * 0.15], 'clamp') },
      ],
    }
  })

  return (
    <View style={{ width: SCREEN_W, flex: 1, justifyContent: 'center', paddingHorizontal: 32 }}>
      <Animated.View style={style}>
        <Text style={{ fontFamily: 'JetBrainsMono', fontSize: 28, fontWeight: '700', color: '#fff', marginBottom: 16 }}>
          {item.title}
        </Text>
        <Text style={{ fontFamily: 'JetBrainsMono', fontSize: 16, color: '#aaa', lineHeight: 24 }}>
          {item.body}
        </Text>
      </Animated.View>
    </View>
  )
}
```

### Permission request screen (camera or notifications)

Slot this as an extra slide or a dedicated screen before `completeOnboarding()`:

```tsx
import { useCameraPermissions } from 'expo-camera'
import * as Notifications from 'expo-notifications'

function PermissionSlide({ onGranted, onSkipped }: { onGranted: () => void; onSkipped: () => void }) {
  const [status, setStatus] = useState<'idle' | 'asking' | 'granted' | 'denied'>('idle')
  const [, requestCameraPermission] = useCameraPermissions()

  const requestCamera = async () => {
    setStatus('asking')
    const result = await requestCameraPermission()
    setStatus(result.granted ? 'granted' : 'denied')
    if (result.granted) setTimeout(onGranted, 400)  // brief moment to show success state
  }

  // Animate the icon based on status
  const scale = useSharedValue(1)
  useEffect(() => {
    if (status === 'granted') {
      scale.value = withSpring(1.2, { damping: 10, stiffness: 400 }, () => {
        scale.value = withSpring(1)
      })
    }
  }, [status])

  const iconStyle = useAnimatedStyle(() => ({ transform: [{ scale: scale.value }] }))

  return (
    <View style={{ width: SCREEN_W, flex: 1, justifyContent: 'center', alignItems: 'center', paddingHorizontal: 32 }}>
      <Animated.View style={[{ marginBottom: 32 }, iconStyle]}>
        <CameraIcon size={64} color={status === 'granted' ? '#4ade80' : '#fff'} />
      </Animated.View>
      <Text style={styles.title}>Enable Camera</Text>
      <Text style={styles.body}>Used for the photobooth and profile photos.</Text>
      <Pressable onPress={requestCamera} style={styles.primaryBtn}>
        <Text style={styles.btnLabel}>{status === 'asking' ? '…' : 'Allow Camera'}</Text>
      </Pressable>
      <Pressable onPress={onSkipped}><Text style={styles.skipLabel}>Not now</Text></Pressable>
    </View>
  )
}
```

Rules:
- Mark onboarding complete **before** navigating — if navigation fails, you don't want a loop
- Use `pagingEnabled` + `FlatList` over a manual `Animated.Value` pager — easier to maintain and composited by the native scroller
- The `interpolate` for dots and slide opacity uses `'clamp'` to prevent overshooting on first/last slide
- Skip button: always offer it; removing friction is more important than completion rate at the MVP stage
- For Expo Router: put onboarding at `app/onboarding.tsx` and redirect from the root layout before the tabs mount; don't nest it inside the tab navigator

---

## `useAnimatedKeyboard` — Keyboard-Aware Layout (Reanimated 3)

The keyboard appearing and disappearing is one of the most commonly botched transitions in React Native apps. `KeyboardAvoidingView` works but gives no animation control. `useAnimatedKeyboard` from Reanimated 3 exposes keyboard height and state as shared values, enabling spring-quality animated layout shifts on the UI thread — no JS bridge, no jank.

```tsx
import Animated, {
  useAnimatedKeyboard,
  useAnimatedStyle,
  KeyboardState,
  withSpring,
} from 'react-native-reanimated'
import { TextInput, View, Pressable, Text } from 'react-native'

// Bottom comment/chat input that slides up with the keyboard
function BottomInputBar() {
  const keyboard = useAnimatedKeyboard()

  const containerStyle = useAnimatedStyle(() => ({
    // Lift the bar by exactly the keyboard height — no jank, no spring overshoot on keyboard
    transform: [{ translateY: -keyboard.height.value }],
  }))

  return (
    <Animated.View style={[{
      position: 'absolute',
      bottom: 0,
      left: 0,
      right: 0,
      flexDirection: 'row',
      alignItems: 'center',
      paddingHorizontal: 16,
      paddingVertical: 12,
      backgroundColor: '#0a0a0a',
      borderTopWidth: 1,
      borderTopColor: '#27272a',
    }, containerStyle]}>
      <TextInput
        placeholder="Add a comment…"
        placeholderTextColor="#71717a"
        style={{ flex: 1, fontFamily: 'JetBrainsMono', color: '#fff' }}
      />
      <SendButton />
    </Animated.View>
  )
}
```

### Reading keyboard state for conditional behavior

```tsx
import { useAnimatedKeyboard, KeyboardState, useDerivedValue } from 'react-native-reanimated'

function KeyboardAwareSheet() {
  const keyboard = useAnimatedKeyboard()

  // Derived: is keyboard fully open?
  const isKeyboardOpen = useDerivedValue(() =>
    keyboard.state.value === KeyboardState.OPEN
  )

  // Expand the sheet height when keyboard is open (chat-style)
  const sheetStyle = useAnimatedStyle(() => ({
    height: isKeyboardOpen.value
      ? SHEET_HEIGHT_EXPANDED
      : SHEET_HEIGHT_DEFAULT,
    // The translateY keeps the sheet above the keyboard
    transform: [{ translateY: -keyboard.height.value }],
  }))

  return <Animated.View style={sheetStyle}>{/* content */}</Animated.View>
}
```

### Full pattern: comment input with safe area

```tsx
import { useSafeAreaInsets } from 'react-native-safe-area-context'
import Animated, { useAnimatedKeyboard, useAnimatedStyle } from 'react-native-reanimated'

function CommentInput({ onSubmit }: { onSubmit: (text: string) => void }) {
  const insets = useSafeAreaInsets()
  const keyboard = useAnimatedKeyboard()
  const [text, setText] = useState('')

  // Bottom padding = max(keyboard height, safe area bottom)
  // Without this: bar buries under home indicator when keyboard closes
  const wrapperStyle = useAnimatedStyle(() => ({
    paddingBottom: Math.max(keyboard.height.value, insets.bottom),
  }))

  return (
    <Animated.View style={[styles.inputWrapper, wrapperStyle]}>
      <TextInput
        value={text}
        onChangeText={setText}
        returnKeyType="send"
        onSubmitEditing={() => { onSubmit(text); setText('') }}
        style={styles.input}
      />
      <Pressable onPress={() => { onSubmit(text); setText('') }}>
        <Text style={styles.sendLabel}>Send</Text>
      </Pressable>
    </Animated.View>
  )
}
```

### `useAnimatedKeyboard` vs `KeyboardAvoidingView`

| | `useAnimatedKeyboard` | `KeyboardAvoidingView` |
|---|---|---|
| Thread | UI thread — no bridge | JS thread (causes jank) |
| Customization | Full — spring, spring callbacks, derived values | None — height offset only |
| Safe area | Manual (+ `useSafeAreaInsets`) | Handled by `behavior="padding"` |
| Android | Works with `android:windowSoftInputMode="adjustResize"` in app.json | Same requirement |
| When to use | Custom sheets, chat inputs, form slides | Quick fixes and non-animated layouts |

Rules:
- On Android, set `"softwareKeyboardLayoutMode": "resize"` in `app.json` under `expo.android` — without this, `keyboard.height` stays 0.
- Never add `KeyboardAvoidingView` and `useAnimatedKeyboard` together — they fight each other.
- `keyboard.height.value` is `0` when the keyboard is closed. Do not hardcode a fallback — `Math.max(keyboard.height.value, insets.bottom)` handles both states correctly.
- `KeyboardState` enum: `CLOSED = 0`, `OPEN = 1`, `OPENING = 2`, `CLOSING = 3` — useful for driving appearance/disappearance transitions.
- For forms mid-screen (not bottom-fixed): use `KeyboardAvoidingView behavior="position"` — it's cleaner than manually translating every field.

### Scroll-to-bottom chat list (messages above input)

```tsx
function ChatScreen() {
  const keyboard = useAnimatedKeyboard()

  const scrollPadStyle = useAnimatedStyle(() => ({
    height: keyboard.height.value,
  }))

  return (
    <View style={{ flex: 1 }}>
      <ScrollView
        ref={scrollRef}
        keyboardShouldPersistTaps="handled"
        keyboardDismissMode="interactive"
      >
        {messages.map(m => <MessageBubble key={m.id} message={m} />)}
        <Animated.View style={scrollPadStyle} />
      </ScrollView>
      <ChatInput />
    </View>
  )
}
```

**`keyboardDismissMode="interactive"`** — scroll view dismisses the keyboard as you drag down, mirroring native Messages/WhatsApp UX. iOS only; falls back to `"on-drag"` on Android.

### Fade the send button in when keyboard is open

```tsx
const sendOpacity = useDerivedValue(() =>
  withTiming(keyboard.state.value === KeyboardState.OPEN ? 1 : 0, { duration: 150 })
)

const sendButtonStyle = useAnimatedStyle(() => ({
  opacity: sendOpacity.value,
  pointerEvents: sendOpacity.value > 0 ? 'auto' : 'none',
}))
```

`useDerivedValue` + `withTiming` on the UI thread — `pointerEvents: 'none'` prevents invisible taps while the button is fading out.

---

## CSS `@starting-style` — Enter Animations for DOM-Mounted Elements

Before `@starting-style`, animating an element's entry required JavaScript to detect mount or toggle a class. Now CSS handles it natively: declare the element's *from* state inside `@starting-style`, pair it with a `transition`, and the browser plays the enter animation when the element is inserted into the DOM or transitions from `display: none` to visible.

Chrome 117+, Firefox 129+, Safari 17.5+. Fully supported as of mid-2024.

### Basic: dialog enter + exit

```css
/* The dialog transitions both ways */
dialog[open] {
  opacity: 1;
  translate: 0 0;
  transition:
    opacity 0.25s ease-out,
    translate 0.25s ease-out,
    display 0.25s allow-discrete,   /* required for display:none ↔ block transition */
    overlay 0.25s allow-discrete;   /* keeps it in top-layer during exit */
}

/* Exit: target the closed state */
dialog:not([open]) {
  opacity: 0;
  translate: 0 8px;
}

/* Enter: the "from" state before the first frame */
@starting-style {
  dialog[open] {
    opacity: 0;
    translate: 0 8px;
  }
}
```

### Popover API enter/exit

The [Popover API](https://developer.mozilla.org/en-US/docs/Web/API/Popover_API) shows/hides elements with `popover` attribute and `popovertarget`. `@starting-style` pairs naturally:

```css
[popover] {
  opacity: 0;
  scale: 0.96;
  translate: 0 4px;
  transition:
    opacity 0.2s ease-out,
    scale 0.2s ease-out,
    translate 0.2s ease-out,
    display 0.2s allow-discrete,
    overlay 0.2s allow-discrete;
}

[popover]:popover-open {
  opacity: 1;
  scale: 1;
  translate: 0 0;
}

@starting-style {
  [popover]:popover-open {
    opacity: 0;
    scale: 0.96;
    translate: 0 4px;
  }
}
```

```html
<button popovertarget="menu">Open</button>
<div id="menu" popover><!-- menu content --></div>
```

### React: animating on mount without AnimatePresence

For elements that mount once and stay (notifications, toasts, banners) — no need for Framer Motion:

```tsx
// Just add to the DOM — CSS handles the enter animation automatically
function Toast({ message }: { message: string }) {
  return (
    <div className="toast">
      {message}
    </div>
  )
}
```

```css
.toast {
  opacity: 1;
  translate: 0 0;
  transition: opacity 0.3s ease-out, translate 0.3s ease-out;
}

@starting-style {
  .toast {
    opacity: 0;
    translate: 0 -8px;
  }
}
```

### Next.js / React 18+ use case: route segment enter

Each `page.tsx` that mounts on navigation fires `@starting-style` automatically — the segment enters animated without any Framer Motion wrapper:

```css
/* app/globals.css */
main {
  opacity: 1;
  transition: opacity 0.25s ease-out;
}

@starting-style {
  main {
    opacity: 0;
  }
}
```

### `transition-behavior: allow-discrete`

Required for animating discrete properties (`display`, `visibility`, `overlay`, `content-visibility`). Without it, `display: none` flips instantly and the exit animation never plays.

```css
.panel {
  transition:
    opacity 0.2s,
    display 0.2s allow-discrete;   /* allow-discrete enables the display transition */
}
```

### Decision: `@starting-style` vs Framer Motion AnimatePresence

| Scenario | Use |
|---|---|
| Static element added once (toast, notice, skeleton) | `@starting-style` — zero JS |
| Conditional React component mount/unmount | AnimatePresence — JS state drives it |
| Native dialog / Popover API | `@starting-style` — CSS-native, no JS |
| Complex orchestration (stagger, sequence, spring) | Framer Motion |
| Next.js route segment enter | `@starting-style` on `main` — simplest approach |
| Exit animation on unmount | AnimatePresence — `@starting-style` only handles enter |

Rules:
- `@starting-style` handles **enter only** — for exit, target the non-open/non-visible state (e.g. `dialog:not([open])`) or pair with AnimatePresence.
- `allow-discrete` is needed for `display` and `overlay` — without it, transitions on those properties are ignored.
- `overlay` keeps the element in the [top layer](https://developer.mozilla.org/en-US/docs/Glossary/Top_layer) during exit, preventing it from disappearing under other content before the transition finishes.
- Combine with `@supports` for older Safari: `@supports (transition-behavior: allow-discrete) { ... }` — fall back to instant show/hide.
- `@starting-style` works on any CSS change, not just DOM insertion — it also fires when `display: none` is removed, or when a class toggles the element visible.

---

## View Transitions API — Native Cross-Document & SPA Morphs (Web)

The browser's own cross-document transition and element-morph system. Chrome 111+ (March 2023), Firefox 131+ (October 2024), Safari 18+ (September 2024). Zero JS framework required for cross-document; `document.startViewTransition()` for SPAs.

### Cross-document transitions (MPA / Next.js App Router)

Add one line to CSS — every navigation gets a cross-fade automatically:

```css
/* app/globals.css */
@view-transition {
  navigation: auto;   /* opt in to cross-document transitions for same-origin navigation */
}
```

Customize the default cross-fade with `::view-transition-*` pseudos:

```css
/* Slide instead of cross-fade */
@keyframes slide-in  { from { transform: translateX(100%) } }
@keyframes slide-out { from { transform: translateX(0) } to { transform: translateX(-100%) } }

::view-transition-new(root) {
  animation: slide-in 0.35s cubic-bezier(0.25, 0.46, 0.45, 0.94);
}
::view-transition-old(root) {
  animation: slide-out 0.35s cubic-bezier(0.25, 0.46, 0.45, 0.94);
}
```

### Element morphs (`view-transition-name`)

Assign a name to an element — the browser interpolates its position, size, and appearance between pages. This is the "shared element transition" pattern with zero JS:

```css
/* List page */
.post-card[data-id="42"] {
  view-transition-name: post-hero-42;  /* must be unique per page */
}

/* Detail page */
.post-hero {
  view-transition-name: post-hero-42;
}
```

The browser matches by name and morphs between the two states. Works across full navigations.

### SPA: `document.startViewTransition()`

Wrap any state update that causes a visual change:

```tsx
import { useRouter } from 'next/navigation'

function NavLink({ href, children }: { href: string; children: React.ReactNode }) {
  const router = useRouter()

  const handleClick = (e: React.MouseEvent) => {
    e.preventDefault()

    if (!document.startViewTransition) {
      router.push(href)
      return
    }

    document.startViewTransition(() => {
      router.push(href)
    })
  }

  return <a href={href} onClick={handleClick}>{children}</a>
}
```

### React SPA: animated list item → detail morph

```tsx
// ListItem.tsx
function ListItem({ id, title }: { id: string; title: string }) {
  const router = useRouter()

  const navigate = () => {
    if (!document.startViewTransition) { router.push(`/item/${id}`); return }
    document.startViewTransition(() => router.push(`/item/${id}`))
  }

  return (
    <div
      style={{ viewTransitionName: `item-${id}` }}
      onClick={navigate}
      className="cursor-pointer"
    >
      {title}
    </div>
  )
}

// DetailPage.tsx
function DetailPage({ id, title }: { id: string; title: string }) {
  return (
    <div style={{ viewTransitionName: `item-${id}` }}>
      <h1>{title}</h1>
    </div>
  )
}
```

CSS to make the morph spring-quality:

```css
::view-transition-group(item-*) {
  animation-duration: 0.4s;
  animation-timing-function: cubic-bezier(0.34, 1.56, 0.64, 1);  /* spring-ish overshoot */
}
```

### `@supports` fallback

```css
/* Only apply if the browser supports view transitions */
@supports (view-transition-name: any) {
  @view-transition { navigation: auto; }
}
```

### Decision: View Transitions API vs Framer Motion

| Scenario | Use |
|---|---|
| Cross-document (MPA, Next.js App Router) navigation | View Transitions API — CSS only |
| SPA page change wrapping a router push | `startViewTransition()` + CSS |
| Hero/shared element morph between two routes | `view-transition-name` on both sides |
| Complex orchestration (stagger, timeline, spring) | Framer Motion |
| Animated presence (unmount exit) | AnimatePresence — VT has no unmount phase |
| Needs to work in React Native | Expo Router `sharedTransitionTag` (different API) |

Rules:
- `view-transition-name` values must be unique per page — two elements with the same name on one page break the transition.
- Avoid `view-transition-name: none` on an element you don't want to morph — omitting the property is cleaner.
- The `document.startViewTransition()` callback can be `async` — the browser pauses the old screenshot until the promise resolves.
- For yan.so (Next.js App Router): `@view-transition { navigation: auto }` in globals.css is enough for polished page changes with zero extra code.
- Do not name the `root` pseudo-element in both a cross-document and SPA transition on the same page — they conflict.

---

## Scroll-Driven Animations — `useScrollViewOffset` (Reanimated 3)

Scroll position as a shared value, driving any animated style on the UI thread. Zero re-renders, no `onScroll` JS callbacks per frame.

### `useScrollViewOffset` — the core hook

```tsx
import Animated, { useScrollViewOffset, useAnimatedStyle, interpolate, Extrapolation } from 'react-native-reanimated'
import { useRef } from 'react'

const scrollRef = useRef<Animated.ScrollView>(null)
const scrollY = useScrollViewOffset(scrollRef)

// scrollY.value tracks the scroll position in real time on the UI thread
const animatedStyle = useAnimatedStyle(() => ({
  opacity: interpolate(scrollY.value, [0, 100], [1, 0], Extrapolation.CLAMP),
}))

return (
  <Animated.ScrollView ref={scrollRef}>
    {/* content */}
  </Animated.ScrollView>
)
```

### Pattern 1: Parallax header

```tsx
const HEADER_HEIGHT = 300

function ParallaxScreen() {
  const scrollRef = useRef<Animated.ScrollView>(null)
  const scrollY = useScrollViewOffset(scrollRef)

  const headerStyle = useAnimatedStyle(() => ({
    // Image scrolls at half speed — classic parallax
    transform: [
      { translateY: interpolate(scrollY.value, [-HEADER_HEIGHT, 0, HEADER_HEIGHT], [-HEADER_HEIGHT / 2, 0, HEADER_HEIGHT / 2], Extrapolation.CLAMP) },
      // Slight scale on overscroll for a "rubber band" feel
      { scale: interpolate(scrollY.value, [-HEADER_HEIGHT, 0], [1.5, 1], Extrapolation.CLAMP) },
    ],
  }))

  return (
    <View style={{ flex: 1 }}>
      {/* Sticky header image */}
      <Animated.Image
        source={{ uri: imageUrl }}
        style={[{ position: 'absolute', top: 0, left: 0, right: 0, height: HEADER_HEIGHT }, headerStyle]}
        resizeMode="cover"
      />

      <Animated.ScrollView
        ref={scrollRef}
        scrollEventThrottle={1}
        contentContainerStyle={{ paddingTop: HEADER_HEIGHT }}
      >
        {/* content */}
      </Animated.ScrollView>
    </View>
  )
}
```

### Pattern 2: Collapsing navigation bar

The header fades out and shrinks as you scroll down; an opaque nav bar fades in:

```tsx
const NAV_SHOW_THRESHOLD = 80

function CollapsingHeader({ title }: { title: string }) {
  const scrollRef = useRef<Animated.ScrollView>(null)
  const scrollY = useScrollViewOffset(scrollRef)

  // Large hero title fades out
  const heroTitleStyle = useAnimatedStyle(() => ({
    opacity: interpolate(scrollY.value, [0, NAV_SHOW_THRESHOLD], [1, 0], Extrapolation.CLAMP),
    transform: [
      { translateY: interpolate(scrollY.value, [0, NAV_SHOW_THRESHOLD], [0, -20], Extrapolation.CLAMP) },
    ],
  }))

  // Compact sticky nav fades in
  const navBarStyle = useAnimatedStyle(() => ({
    opacity: interpolate(scrollY.value, [NAV_SHOW_THRESHOLD * 0.6, NAV_SHOW_THRESHOLD], [0, 1], Extrapolation.CLAMP),
  }))

  return (
    <View style={{ flex: 1 }}>
      {/* Fixed nav bar */}
      <Animated.View style={[styles.navBar, navBarStyle]} pointerEvents="none">
        <Text style={styles.navTitle}>{title}</Text>
      </Animated.View>

      <Animated.ScrollView ref={scrollRef} scrollEventThrottle={1}>
        {/* Hero section */}
        <View style={styles.hero}>
          <Animated.Text style={[styles.heroTitle, heroTitleStyle]}>{title}</Animated.Text>
        </View>

        {/* rest of content */}
      </Animated.ScrollView>
    </View>
  )
}
```

### Pattern 3: Scroll progress bar

```tsx
function ScrollProgressBar() {
  const scrollRef = useRef<Animated.ScrollView>(null)
  const scrollY = useScrollViewOffset(scrollRef)
  const [contentHeight, setContentHeight] = useState(1)
  const { height: windowHeight } = useWindowDimensions()

  const barStyle = useAnimatedStyle(() => {
    const maxScroll = contentHeight - windowHeight
    const progress = maxScroll > 0 ? scrollY.value / maxScroll : 0
    return {
      width: `${interpolate(progress, [0, 1], [0, 100], Extrapolation.CLAMP)}%`,
    }
  })

  return (
    <View style={{ flex: 1 }}>
      {/* Progress bar at the top */}
      <View style={{ height: 3, backgroundColor: '#27272a' }}>
        <Animated.View style={[{ height: 3, backgroundColor: '#fff' }, barStyle]} />
      </View>

      <Animated.ScrollView
        ref={scrollRef}
        scrollEventThrottle={1}
        onContentSizeChange={(_, h) => setContentHeight(h)}
      >
        {/* content */}
      </Animated.ScrollView>
    </View>
  )
}
```

### FlatList (useAnimatedScrollHandler)

`useScrollViewOffset` works only with `Animated.ScrollView`. For FlatList, use `useAnimatedScrollHandler`:

```tsx
import Animated, { useSharedValue, useAnimatedScrollHandler } from 'react-native-reanimated'

const AnimatedFlatList = Animated.createAnimatedComponent(FlatList)

function AnimatedList() {
  const scrollY = useSharedValue(0)

  const scrollHandler = useAnimatedScrollHandler((event) => {
    scrollY.value = event.contentOffset.y
  })

  const headerStyle = useAnimatedStyle(() => ({
    opacity: interpolate(scrollY.value, [0, 80], [1, 0], Extrapolation.CLAMP),
  }))

  return (
    <>
      <Animated.View style={headerStyle}>{/* header */}</Animated.View>
      <AnimatedFlatList
        onScroll={scrollHandler}
        scrollEventThrottle={1}
        data={items}
        renderItem={renderItem}
      />
    </>
  )
}
```

Rules:
- `scrollEventThrottle={1}` is needed to receive every scroll event — without it, on iOS you get throttled events and the animation lags. Use `16` when you only need occasional updates and want to reduce overhead.
- `useScrollViewOffset` requires an `Animated.ScrollView` ref — it won't work with a plain React Native `ScrollView`.
- `Extrapolation.CLAMP` prevents values from running past the defined range; `Extrapolation.EXTEND` lets them continue linearly.
- For parallax: the `translateY` input range should include negative values (overscroll) to handle rubber-band bounce gracefully.
- Avoid driving layout-affecting styles (width, height, padding) from scroll on every frame — prefer opacity and transform.
- FlatList + `useAnimatedScrollHandler`: pass `scrollEventThrottle={1}` and use `Animated.createAnimatedComponent(FlatList)`, not `Animated.FlatList` (which is deprecated).

---

## `useFrameCallback` — Per-Frame Physics Loop (Reanimated 3)

Reanimated's `useFrameCallback` runs a worklet on the UI thread before every frame — the equivalent of `requestAnimationFrame` but entirely on the UI thread with direct shared value access. No bridge, no `runOnJS` for reads/writes to shared values.

Use when `withSpring`, `withDecay`, or `withTiming` aren't enough: custom integrators, particle systems, audio-reactive motion, or anything that needs frame-delta time.

```tsx
import Animated, {
  useFrameCallback,
  useSharedValue,
  useAnimatedStyle,
} from 'react-native-reanimated'

// Simple oscillator — custom sine wave without withRepeat
function OscillatingDot() {
  const phase = useSharedValue(0)
  const y = useSharedValue(0)

  useFrameCallback((frameInfo) => {
    const dt = frameInfo.timeSincePreviousFrame ?? 16 // ms; null on first frame
    phase.value += dt * 0.003   // ~3 Hz
    y.value = Math.sin(phase.value) * 40
  })

  const style = useAnimatedStyle(() => ({
    transform: [{ translateY: y.value }],
  }))

  return <Animated.View style={[styles.dot, style]} />
}
```

```tsx
// Controllable: pause when active === false
function PausableOscillator({ active }: { active: boolean }) {
  const phase = useSharedValue(0)
  const y = useSharedValue(0)

  useFrameCallback((frameInfo) => {
    const dt = frameInfo.timeSincePreviousFrame ?? 16
    phase.value += dt * 0.002
    y.value = Math.sin(phase.value) * 60
  }, active) // second arg: isActive — SharedValue<boolean> or plain boolean

  const style = useAnimatedStyle(() => ({
    transform: [{ translateY: y.value }],
  }))

  return <Animated.View style={[styles.dot, style]} />
}
```

```tsx
// Custom gravity integrator — ball bounces on a floor
function BouncingBall() {
  const y    = useSharedValue(0)
  const vy   = useSharedValue(0)          // velocity px/ms
  const FLOOR       = 300
  const GRAVITY     = 0.0004             // px/ms²
  const RESTITUTION = 0.7                // energy kept on bounce

  useFrameCallback((frameInfo) => {
    const dt = frameInfo.timeSincePreviousFrame ?? 16
    vy.value += GRAVITY * dt
    y.value  += vy.value * dt

    if (y.value >= FLOOR) {
      y.value  = FLOOR
      vy.value = -Math.abs(vy.value) * RESTITUTION
    }
  })

  const style = useAnimatedStyle(() => ({
    transform: [{ translateY: y.value }],
  }))

  return <Animated.View style={[styles.ball, style]} />
}
```

Audio-reactive: combine `useFrameCallback` with `useAnimatedReaction` — the audio metering worklet writes into a shared value, `useFrameCallback` reads it each frame to drive particle scale/opacity without any JS re-renders.

Rules:
- `frameInfo.timeSincePreviousFrame` is `null` on the first frame — always default `?? 16`
- All shared value reads/writes inside the callback run on the UI thread — no `runOnJS` needed for those
- To push data to JS (e.g., `setState`, an array): `runOnJS(myFn)(value)`
- Pass `isActive = false` to pause — Reanimated stops scheduling the callback entirely, no timer overhead
- Don't let `phase` / angle values grow unboundedly — wrap with `% (Math.PI * 2)` to prevent float drift
- `useFrameCallback` keeps running when the component is off-screen unless you gate `isActive` — always tie it to visibility
- For simple repeating animations, prefer `withRepeat(withTiming(...))` — reach for `useFrameCallback` only when you need the time delta or cross-frame state

---

## CSS `animation-composition` — Stack Animations, Don't Replace

`animation-composition` controls what happens when a CSS animation runs on a property that already has a value (from a CSS rule, inline style, or another animation). Default `replace` overwrites everything. `add` and `accumulate` let animations layer.

Chrome 112+, Firefox 112+, Safari 16+.

```css
/* Problem: hover lift erases the JS-driven layout translateY,
   snapping the card to translateY(-4px) from translateY(0) */
.card {
  transform: translateY(var(--offset-y));  /* set by JS for layout */
}
.card:hover {
  animation: lift 200ms ease-out forwards;
}
@keyframes lift {
  to { transform: translateY(-4px); }  /* replaces --offset-y */
}

/* Fix: add the lift on top of whatever the underlying transform is */
.card:hover {
  animation: lift 200ms ease-out forwards;
  animation-composition: add;
}
@keyframes lift {
  to { transform: translateY(-4px); }  /* now adds -4px to --offset-y */
}
```

```css
/* Stagger entrance + continuous pulse — two animations, one element */
.badge {
  animation:
    enter 300ms ease-out both,
    pulse  2s   ease-in-out 300ms infinite;
  animation-composition: replace, add;  /* per-animation, comma-separated */
}

@keyframes enter {
  from { opacity: 0; transform: scale(0.8); }
  to   { opacity: 1; transform: scale(1);   }
}

@keyframes pulse {
  0%, 100% { transform: scale(0);    }
  50%       { transform: scale(0.06); }
}
/* Result: badge enters at full scale, then breathes +0 to +6% on top */
```

| `animation-composition` | Effect |
|-------------------------|--------|
| `replace` | Default — animation value replaces the base value entirely |
| `add` | Composes — for transforms, adds the matrices (translates stack, rotates sum) |
| `accumulate` | Merges same-type values — `scale(0.5)` + `scale(0.5)` → `scale(1)` rather than `scale(0.5)` |

When to use `add`:
- Hover/active effects layered on top of JS-driven position (spotlight cards, drag-and-drop)
- A continuous ambient animation that should stack on an entry animation
- Two independently authored animation layers that should compose cleanly

When to stay with `replace`: animations that target completely different properties, or when the base value is always `0` / identity. `replace` is simpler when composition doesn't matter.

---

## CSS `timeline-scope` — Cross-Element Scroll Timelines

By default, CSS scroll-driven animations only fire when the scroll container is an *ancestor* of the animated element. `timeline-scope` lifts a named timeline to a common ancestor so siblings and distant relatives can reference it.

Chrome 116+, Firefox 128+. No Safari support as of late 2026.

**The problem:** a sticky header with a progress bar that should animate based on a sibling `<main>` scrolling.

```css
/* Step 1: name the timeline on the scroller */
.content-area {
  overflow-y: scroll;
  scroll-timeline: --content-scroll block;
}

/* Step 2: lift the timeline to a common ancestor */
.page {
  timeline-scope: --content-scroll;
}

/* Step 3: any descendant of .page can now drive animations from --content-scroll */
.sticky-header .progress-bar {
  animation: grow-bar linear both;
  animation-timeline: --content-scroll;
  transform-origin: left center;
}

@keyframes grow-bar {
  from { transform: scaleX(0); }
  to   { transform: scaleX(1); }
}
```

```html
<div class="page">                        <!-- owns timeline-scope -->
  <header class="sticky-header">
    <div class="progress-bar"></div>      <!-- driven by sibling's scroll -->
  </header>
  <main class="content-area">            <!-- owns the scroll timeline -->
    <!-- long content -->
  </main>
</div>
```

**Sticky section dots** — sidebar indicator activates as each section enters:

```css
.app-shell {
  timeline-scope: --section-a, --section-b, --section-c;
}

.section-a { scroll-timeline: --section-a block; }
.section-b { scroll-timeline: --section-b block; }
.section-c { scroll-timeline: --section-c block; }

/* Dot activates when section-a is entering the viewport */
.nav-dot-a {
  animation: activate linear both;
  animation-timeline: --section-a;
  animation-range: entry 0% entry 50%;
}

@keyframes activate {
  to { background-color: var(--accent); scale: 1.2; }
}
```

Rules:
- `timeline-scope` must be on a *common ancestor* of both the scroller and the animated element — wrong ancestor = silent no-op
- Multiple timelines: comma-separated — `timeline-scope: --t1, --t2, --t3`
- Combine with `animation-range` to fire at specific scroll positions: `entry 0% cover 30%` means "from when the section starts entering to when it covers 30% of the viewport"
- No Safari yet — include a no-animation fallback: `@supports (animation-timeline: scroll()) { ... }` guards all scroll-driven animation blocks so Safari gets the static fallback naturally
- For Next.js App Router: put the `timeline-scope` and `scroll-timeline` rules in a CSS module or `globals.css`; no JS required

---

## Swipe-to-Reveal Row Action (React Native)

The iOS mail pattern — pan a list row left to reveal action buttons (Archive, Delete, etc.) underneath. Different from the card-swipe stack: the row does not leave the list; it snaps to a "revealed" position where buttons are tappable, then snaps back on dismiss.

```tsx
import Animated, {
  useSharedValue, useAnimatedStyle, withSpring,
  runOnJS, interpolate, Extrapolation,
} from 'react-native-reanimated'
import { Gesture, GestureDetector } from 'react-native-gesture-handler'
import { View, Text, Pressable, StyleSheet } from 'react-native'

const ACTION_WIDTH = 80   // px width of each action button
const SNAP_THRESHOLD = ACTION_WIDTH * 0.4  // how far to drag before snapping open

interface SwipeRowProps {
  children: React.ReactNode
  onArchive: () => void
  onDelete: () => void
}

function SwipeRow({ children, onArchive, onDelete }: SwipeRowProps) {
  const translateX  = useSharedValue(0)
  const startX      = useSharedValue(0)
  const isOpen      = useSharedValue(false)
  const REVEALED_X  = -(ACTION_WIDTH * 2)  // fully revealed = both buttons visible

  const pan = Gesture.Pan()
    .activeOffsetX([-8, 8])               // activate after 8px horizontal movement
    .failOffsetY([-10, 10])               // fail if clearly a vertical scroll
    .onStart(() => {
      startX.value = translateX.value
    })
    .onUpdate((e) => {
      // Clamp: can't drag right past 0, can't drag left past REVEALED_X
      const next = startX.value + e.translationX
      translateX.value = Math.max(REVEALED_X, Math.min(0, next))
    })
    .onEnd((e) => {
      'worklet'
      const pastThreshold = translateX.value < -SNAP_THRESHOLD
      const fastLeftSwipe = e.velocityX < -500

      if (pastThreshold || fastLeftSwipe) {
        // Snap open
        translateX.value = withSpring(REVEALED_X, { damping: 22, stiffness: 280 })
        isOpen.value = true
      } else {
        // Snap back closed
        translateX.value = withSpring(0, { damping: 22, stiffness: 280 })
        isOpen.value = false
      }
    })

  const rowStyle = useAnimatedStyle(() => ({
    transform: [{ translateX: translateX.value }],
  }))

  // Action container opacity fades in as row slides left
  const actionsStyle = useAnimatedStyle(() => ({
    opacity: interpolate(translateX.value, [0, REVEALED_X / 2], [0, 1], Extrapolation.CLAMP),
  }))

  const close = () => {
    translateX.value = withSpring(0, { damping: 22, stiffness: 280 })
    isOpen.value = false
  }

  return (
    <View style={styles.container}>
      {/* Actions rendered behind the row */}
      <Animated.View style={[styles.actions, actionsStyle]}>
        <Pressable
          style={[styles.action, styles.archiveAction]}
          onPress={() => { close(); onArchive() }}
        >
          <Text style={styles.actionLabel}>Archive</Text>
        </Pressable>
        <Pressable
          style={[styles.action, styles.deleteAction]}
          onPress={() => { close(); onDelete() }}
        >
          <Text style={styles.actionLabel}>Delete</Text>
        </Pressable>
      </Animated.View>

      {/* Row content slides left */}
      <GestureDetector gesture={pan}>
        <Animated.View style={[styles.row, rowStyle]}>
          {children}
        </Animated.View>
      </GestureDetector>
    </View>
  )
}

const styles = StyleSheet.create({
  container: { overflow: 'hidden' },
  row: { backgroundColor: '#111' },
  actions: {
    position: 'absolute', top: 0, right: 0, bottom: 0,
    flexDirection: 'row',
  },
  action: {
    width: ACTION_WIDTH,
    justifyContent: 'center', alignItems: 'center',
  },
  archiveAction: { backgroundColor: '#3f3f46' },
  deleteAction:  { backgroundColor: '#7f1d1d' },
  actionLabel: { color: '#fff', fontSize: 12, fontFamily: 'JetBrainsMono' },
})
```

**Competing with native scroll — use `Gesture.Race`:**

When the row is inside a `FlatList` or `ScrollView`, the horizontal pan competes with vertical scroll. Wrap `Gesture.Race(pan, Gesture.Native())` to let whichever fires first claim the touch:

```tsx
const scrollSafe = Gesture.Race(pan, Gesture.Native())

<GestureDetector gesture={scrollSafe}>
  <Animated.View style={rowStyle}>{children}</Animated.View>
</GestureDetector>
```

`Gesture.Native()` represents the containing scrollable's native gesture. If the user's first 8px of movement is more vertical than horizontal, `Gesture.Native()` wins and the `pan` is cancelled — no jank.

**Auto-close open row when another row is opened:**

Track the open row via a shared `Ref` in the parent list and call `close()` on the previous row:

```tsx
function SwipeList({ items }: { items: Item[] }) {
  const openRowRef = useRef<{ close: () => void } | null>(null)

  return (
    <FlatList
      data={items}
      renderItem={({ item }) => (
        <SwipeRow
          onOpen={(controls) => {
            openRowRef.current?.close()
            openRowRef.current = controls
          }}
          onArchive={() => archive(item.id)}
          onDelete={() => remove(item.id)}
        >
          <RowContent item={item} />
        </SwipeRow>
      )}
    />
  )
}
// In SwipeRow: expose close() via useImperativeHandle or pass it up in onOpen()
```

Rules:
- `activeOffsetX: [-8, 8]` prevents the gesture from activating on tiny accidental horizontal nudges
- `failOffsetY: [-10, 10]` yields to vertical scroll when the initial intent is clearly vertical
- Never render actions outside the row's `overflow: 'hidden'` container — they'll bleed into adjacent rows
- For a single action (delete only): set `REVEALED_X = -ACTION_WIDTH` and use full-width for the button
- **Full-drag-to-action** (drag all the way = confirms action immediately): compare `translateX.value < REVEALED_X * 0.9` in `onEnd` and call `runOnJS(onDelete)()` before snapping back

---

## `Gesture.Hover` — iPad Pointer & Cursor Interactions (React Native)

On iPad with a pointer (Magic Keyboard, mouse, Apple Pencil), `Gesture.Hover` fires `onHoverIn` / `onHoverOut` / `onChange` events. Zero on touch — safe to add alongside tap/pan gestures.

Use for hover states, cursor-aware lighting effects, tooltip triggers, and focus rings on interactive elements.

```tsx
import { Gesture, GestureDetector } from 'react-native-gesture-handler'
import Animated, {
  useSharedValue, useAnimatedStyle, withSpring,
} from 'react-native-reanimated'

// Hover lift + scale — card rises toward the cursor on iPad
function HoverCard({ children }: { children: React.ReactNode }) {
  const scale     = useSharedValue(1)
  const shadowY   = useSharedValue(2)

  const hover = Gesture.Hover()
    .onBegin(() => {
      scale.value   = withSpring(1.02, { damping: 18, stiffness: 300 })
      shadowY.value = withSpring(8,    { damping: 18, stiffness: 300 })
    })
    .onEnd(() => {
      scale.value   = withSpring(1,  { damping: 18, stiffness: 300 })
      shadowY.value = withSpring(2,  { damping: 18, stiffness: 300 })
    })

  const style = useAnimatedStyle(() => ({
    transform: [{ scale: scale.value }],
    shadowOffset: { width: 0, height: shadowY.value },
    shadowOpacity: 0.25,
    shadowRadius: shadowY.value * 1.5,
  }))

  return (
    <GestureDetector gesture={hover}>
      <Animated.View style={style}>{children}</Animated.View>
    </GestureDetector>
  )
}
```

**Cursor position tracking — spotlight/glow follows cursor inside a card:**

```tsx
import { Gesture, GestureDetector } from 'react-native-gesture-handler'
import Animated, {
  useSharedValue, useAnimatedStyle, withSpring, interpolate, Extrapolation,
} from 'react-native-reanimated'
import Svg, { RadialGradient, Stop, Rect, Defs } from 'react-native-svg'

function SpotlightCard({ width = 300, height = 180, children }) {
  const cursorX = useSharedValue(width / 2)
  const cursorY = useSharedValue(height / 2)
  const glowOpacity = useSharedValue(0)

  const hover = Gesture.Hover()
    .onBegin((e) => {
      glowOpacity.value = withSpring(1, { damping: 15 })
    })
    .onChange((e) => {
      // e.x, e.y: cursor position relative to the element
      cursorX.value = e.x
      cursorY.value = e.y
    })
    .onEnd(() => {
      glowOpacity.value = withSpring(0, { damping: 15 })
    })

  const glowStyle = useAnimatedStyle(() => ({
    opacity: glowOpacity.value,
    left: cursorX.value - 80,
    top:  cursorY.value - 80,
  }))

  return (
    <GestureDetector gesture={hover}>
      <Animated.View style={{ width, height, overflow: 'hidden' }}>
        {/* Glow follows cursor */}
        <Animated.View
          pointerEvents="none"
          style={[{
            position: 'absolute', width: 160, height: 160,
            borderRadius: 80, backgroundColor: 'rgba(255,255,255,0.06)',
          }, glowStyle]}
        />
        {children}
      </Animated.View>
    </GestureDetector>
  )
}
```

**Compose hover + tap — hover highlights, tap confirms:**

```tsx
const hover = Gesture.Hover()
  .onBegin(() => { bg.value = withSpring(1) })
  .onEnd(()   => { bg.value = withSpring(0) })

const tap = Gesture.Tap()
  .onEnd(() => { runOnJS(onPress)() })

// Simultaneous: both run independently, hover doesn't block tap
const composed = Gesture.Simultaneous(hover, tap)
```

Rules:
- `Gesture.Hover` only fires with a pointer; touch events are not hover events — safe to add on any element without affecting phone behavior
- `e.x` / `e.y` in `onChange` are relative to the gesture handler's view — no need to convert from screen coordinates
- Use `Gesture.Simultaneous` to run hover + tap together; `Gesture.Exclusive` would let only one fire
- On phone (no pointer): hover events never fire; animate the resting state statically
- `glowOpacity = withSpring(0)` in `onEnd` fades the spotlight out when the cursor leaves — always clean up on `onEnd`

---

## CSS Anchor Positioning — Zero-JS Positioned Overlays

The CSS Anchor Positioning API (Chrome 125+, Safari 18.1+) lets any element `position` itself relative to a named "anchor" element — no JS `getBoundingClientRect`, no Popper.js. Tooltips, dropdowns, and context menus that stay anchored to their trigger, with CSS-only repositioning when near viewport edges.

Pair with `@starting-style` for enter animations; the overlay enters only when it opens, with zero JS.

```css
/* 1. Name the trigger element as an anchor */
.trigger-btn {
  anchor-name: --my-anchor;
}

/* 2. Positioned overlay references the anchor */
.tooltip {
  position: absolute;
  position-anchor: --my-anchor;

  /* Align tooltip above the anchor, centered horizontally */
  top: anchor(top);
  bottom: calc(anchor(bottom) + 8px);
  left: anchor(center);
  translate: -50% -100%;

  /* Flip to below if not enough space above */
  position-try-fallbacks: flip-block;
}
```

**Dropdown menu — opens below the button, flips above when near bottom edge:**

```css
/* Trigger button */
.menu-btn {
  anchor-name: --menu-anchor;
}

/* Dropdown panel */
[popover].menu-panel {
  position: absolute;
  position-anchor: --menu-anchor;

  /* Default: below the button, left-aligned */
  top: calc(anchor(bottom) + 4px);
  left: anchor(left);
  min-width: anchor-size(width);  /* at least as wide as the button */

  /* If not enough space below, try above */
  position-try-fallbacks: flip-block;

  /* Enter/exit with @starting-style */
  opacity: 1;
  translate: 0 0;
  scale: 1;
  transition:
    opacity 0.15s ease-out,
    translate 0.15s ease-out,
    scale 0.15s ease-out,
    display 0.15s allow-discrete,
    overlay 0.15s allow-discrete;
}

[popover].menu-panel:not(:popover-open) {
  opacity: 0;
  translate: 0 -4px;
  scale: 0.97;
}

@starting-style {
  [popover].menu-panel:popover-open {
    opacity: 0;
    translate: 0 -4px;
    scale: 0.97;
  }
}
```

```html
<button class="menu-btn" popovertarget="my-menu">Options</button>
<div id="my-menu" class="menu-panel" popover>
  <button>Edit</button>
  <button>Delete</button>
</div>
<!-- No JavaScript needed — Popover API handles open/close, anchor positions it -->
```

**Tooltip on hover — CSS-only:**

```css
.has-tooltip { anchor-name: --tooltip-anchor; }

.tooltip-bubble {
  position: absolute;
  position-anchor: --tooltip-anchor;
  top: anchor(top);
  left: anchor(center);
  translate: -50% calc(-100% - 6px);

  position-try-fallbacks: flip-block, flip-inline;

  /* Visibility tied to :hover on the anchor — no JS */
  opacity: 0;
  scale: 0.95;
  transition: opacity 0.12s ease-out, scale 0.12s ease-out;
  pointer-events: none;
}

.has-tooltip:hover + .tooltip-bubble,
.has-tooltip:focus-visible + .tooltip-bubble {
  opacity: 1;
  scale: 1;
}
```

**`inset-area` shorthand** — instead of specifying all four positions:

```css
/* Alternative: use inset-area for common positions */
.tooltip {
  position: absolute;
  position-anchor: --my-anchor;
  inset-area: top center;        /* center-align above the anchor */
  margin-bottom: 6px;
}

/* inset-area values: top | bottom | left | right | center */
/* Two-word: "top center" = above, horizontally centered */
/* "bottom span-all" = below, full width of the containing block */
```

`position-try-fallbacks` — fallback positions when the element would overflow the viewport:
| Value | Behavior |
|-------|---------|
| `flip-block` | Try flipping from top to bottom (or bottom to top) |
| `flip-inline` | Try flipping from left to right |
| `flip-start` | Flip the logical start/end |
| `--custom-try` | Use a named `@position-try` rule for complex fallbacks |

**`@position-try` — custom fallback positions:**

```css
@position-try --menu-above {
  top: auto;
  bottom: calc(anchor(top) + 4px);
  left: anchor(left);
}

.menu-panel {
  position-try-fallbacks: --menu-above, flip-inline;
}
```

`@supports` guard — anchor positioning is new; fall back to fixed/absolute positioning for Firefox:

```css
/* Firefox fallback: fixed position near the trigger */
.tooltip-bubble {
  position: fixed;
  top: 4rem;        /* rough fallback */
  left: 50%;
  translate: -50% 0;
}

@supports (anchor-name: --a) {
  .tooltip-bubble {
    position: absolute;
    position-anchor: --tooltip-anchor;
    inset-area: top center;
    translate: 0 -6px;
  }
}
```

When to use anchor positioning vs JS:
| Use CSS anchor positioning | Use JS (Floating UI / Popper) |
|---------------------------|-------------------------------|
| Simple tooltip / dropdown | Complex measurement-dependent positioning |
| Native `<button>` + `popover` | React portals with dynamic anchor elements |
| CSS-only open/close (`popover` API) | JS-controlled visibility (useState) |
| Static anchor position | Anchor that moves on resize/scroll |

---

## Reanimated Layout Animations — Preset Table & Modifier Chain

`entering`/`exiting` on `Animated.View` accept built-in presets. The naming convention is `Action + Direction?` (e.g. `FadeIn`, `FadeInDown`, `SlideInLeft`, `BounceOutRight`). Direction = where the element comes FROM on enter.

### Built-in preset families

| Family | Entering examples | Feel |
|--------|------------------|------|
| `Fade` | `FadeIn` `FadeInDown` `FadeInUp` `FadeInLeft` `FadeInRight` | Subtle, versatile — default choice |
| `Slide` | `SlideInLeft` `SlideInRight` `SlideInUp` `SlideInDown` | Directional, strong — drawers, sheets |
| `Zoom` | `ZoomIn` `ZoomInDown` `ZoomInUp` `ZoomInRotate` | Expanding content, modals |
| `Bounce` | `BounceIn` `BounceInDown` `BounceInUp` `BounceInLeft` `BounceInRight` | Playful, delight moments |
| `Flip` | `FlipInXDown` `FlipInXUp` `FlipInYLeft` `FlipInYRight` | Card reveals, 3D feel |
| `Rotate` | `RotateInDownLeft` `RotateInDownRight` `RotateInUpLeft` `RotateInUpRight` | Whimsical, rotating icon entrance |
| `Roll` | `RollInLeft` `RollInRight` | Horizontal rolling |
| `LightSpeed` | `LightSpeedInRight` `LightSpeedInLeft` | Fast, swooping — notifications |
| `Pinwheel` | `PinwheelIn` | Particle-like, use sparingly |

All families have mirrored exiting variants (`FadeOut`, `FadeOutDown`, `BounceOutRight`, etc.).

**Direction rule:** `FadeInDown` = element starts above and moves down into position (it enters from above). Applies across all families.

### Modifier chain

Every preset is a class — chain modifiers before passing as a prop:

```tsx
import { FadeInDown, ZoomIn } from 'react-native-reanimated'
import { Easing, runOnJS } from 'react-native-reanimated'

// Duration
entering={FadeInDown.duration(400)}

// Delay — stagger with index
entering={FadeInDown.delay(index * 50).duration(300)}

// Springify — replace timing curve with spring physics
entering={FadeInDown.springify()}
entering={FadeInDown.springify().mass(0.8).stiffness(220).damping(18)}

// Easing — custom curve (non-spring only)
entering={FadeInDown.easing(Easing.out(Easing.back(1.5)))}

// withInitialValues — override the starting property values
entering={FadeInDown.withInitialValues({ transform: [{ translateY: -40 }], opacity: 0 })}

// withCallback — JS callback on completion (worklet required)
entering={FadeInDown.duration(300).withCallback((finished) => {
  'worklet'
  if (finished) runOnJS(onEnterComplete)()
})}
```

Chain `.springify()` before `.mass()` / `.stiffness()` / `.damping()`.

### Layout transition types

The `layout` prop animates position/size changes when the view reflows (items reorder, sizes change):

```tsx
import {
  LinearTransition,    // straight tween — reliable, use as default
  CurvedTransition,    // arcs through space — smooth but can feel odd in tight lists
  JumpingTransition,   // parabolic arc to new position — playful
  SequencedTransition, // first moves X then Y — stepped, structured
} from 'react-native-reanimated'

// Default: springify LinearTransition for natural physics
<Animated.View layout={LinearTransition.springify().damping(18)} />

// Slower, with delay
<Animated.View layout={LinearTransition.duration(300).delay(50)} />

// Playful reorder (Motamo collection editor)
<Animated.View layout={JumpingTransition.duration(400)} />
```

### Complete filtered-list example

```tsx
import Animated, {
  FadeInDown, FadeOut, LinearTransition, LayoutAnimationConfig
} from 'react-native-reanimated'

function FilteredList({ items, activeFilter }: { items: Item[]; activeFilter: string }) {
  const filtered = items.filter(item => activeFilter === 'all' || item.tag === activeFilter)

  return (
    // skipEntering: suppress enter animations on initial render;
    // new items that appear after filter change still animate in
    <LayoutAnimationConfig skipEntering>
      {filtered.map((item, index) => (
        <Animated.View
          key={item.id}
          entering={FadeInDown.delay(index * 40).duration(280).springify()}
          exiting={FadeOut.duration(180)}
          layout={LinearTransition.springify().damping(20)}
        >
          {/* item content */}
        </Animated.View>
      ))}
    </LayoutAnimationConfig>
  )
}
```

Rules:
- Put `entering`/`exiting`/`layout` on the `Animated.View` inside `renderItem`, never on the `FlatList` itself
- `LayoutAnimationConfig skipEntering` wraps the list — not each item
- For exit animations to work, items must have a stable `key` that disappears when removed
- `springify()` on `layout` makes reordering feel physical; `.damping(18)` is a good starting value
- For 100+ items use `@shopify/flash-list` wrapped with `Animated.createAnimatedComponent(FlashList)`

---

## CSS `interpolate-size` — Animate to `height: auto` Without JavaScript

Before this property, animating a container from `height: 0` to its natural height required JS to measure and set a pixel value. `interpolate-size: allow-keywords` tells the browser to interpolate to/from intrinsic size keywords (`auto`, `min-content`, `max-content`, `fit-content`). Chrome 129+, Safari 18.2+, Firefox 133+.

**CSS-only accordion with `<details>` — zero JS:**

```css
.accordion-item {
  interpolate-size: allow-keywords;
}

.accordion-content {
  height: 0;
  overflow: hidden;
  transition: height 300ms cubic-bezier(0.4, 0, 0.2, 1);
}

/* <details> uses the [open] attribute natively */
.accordion-item[open] .accordion-content {
  height: auto;  /* now transitions! */
}

/* Animate the disclosure arrow */
.accordion-item summary { list-style: none; cursor: pointer; }
.accordion-item summary::after {
  content: '›';
  display: inline-block;
  transition: rotate 200ms ease-out;
}
.accordion-item[open] summary::after { rotate: 90deg; }
```

```html
<details class="accordion-item">
  <summary>Question title</summary>
  <div class="accordion-content">
    <p>Answer content — expands to natural height, animated.</p>
  </div>
</details>
```

**JS-toggle version (for React state):**

```css
.panel {
  interpolate-size: allow-keywords;
  height: 0;
  overflow: hidden;
  transition: height 300ms ease-out;
}
.panel.is-open { height: auto; }
```

```tsx
<div className={`panel ${isOpen ? 'is-open' : ''}`}>
  {/* content */}
</div>
```

**Global enable on `:root`:**

```css
:root { interpolate-size: allow-keywords; }
```

Convenient but wide — every element on the page can now transition to `auto`. Scope to a container when possible.

**`@supports` fallback:**

```css
.accordion-content {
  /* Fallback: JS sets explicit pixel height */
  overflow: hidden;
  transition: height 300ms ease-out;
}

@supports (interpolate-size: allow-keywords) {
  .accordion-item { interpolate-size: allow-keywords; }
  /* height: auto is now animatable — no JS measuring needed */
}
```

**Known limitation — exit animation gap:**

`interpolate-size` makes `0 → auto` work, but `auto → 0` on *collapse* requires JS or a workaround. On close, the browser would need to interpolate FROM `auto` back to `0` — that direction works too, but only if the element's `height` property is animated, not just toggled. In practice: toggling a class on/off works for both expand and collapse in Chrome/Firefox 133+, but test in Safari.

| Use `interpolate-size` | Use JS `getBoundingClientRect` measurement |
|------------------------|------------------------------------------|
| Static content inside the expanding element | Content changes height after mount (async data) |
| `<details>` / `<summary>` native accordion | Needs `ResizeObserver` to track size changes |
| Simple show/hide with natural height | Need precise control over intermediate heights |
| No IE11/old Safari requirement | Must support older browsers reliably |

---

## Lottie + Rive — Designer-Authored Animations

Use these when a designer or motion tool (After Effects, Rive editor) owns the animation — not coded by hand. Pick the right one:

| | Lottie | Rive |
|---|---|---|
| Source | After Effects via Bodymovin plugin, or [lottiefiles.com](https://lottiefiles.com) | Rive editor ([rive.app](https://rive.app)) |
| Format | `.json` or `.lottie` (compressed) | `.riv` binary |
| Interactivity | Playback control only (play/pause/scrub/speed) | Full state machine: enter/exit states, inputs, blend |
| File size | Medium–large (JSON is verbose; `.lottie` is ~10× smaller) | Compact binary |
| When to use | Illustration loops, loading spinners, one-shot reveals | Buttons, toggles, avatars, game UIs with reactive states |

### Lottie — React Native (`lottie-react-native`)

```bash
npx expo install lottie-react-native
```

```tsx
import LottieView from 'lottie-react-native'
import { useRef } from 'react'

export function SuccessAnimation({ onComplete }: { onComplete?: () => void }) {
  const ref = useRef<LottieView>(null)

  return (
    <LottieView
      ref={ref}
      source={require('@/assets/animations/success.json')}
      autoPlay
      loop={false}
      speed={1.2}
      style={{ width: 120, height: 120 }}
      onAnimationFinish={onComplete}
      // resizeMode: 'contain' (default) | 'cover' | 'center'
    />
  )
}
```

**Scrub Lottie progress with a gesture (Reanimated 3):**

`LottieView` exposes a `progress` prop that accepts an `Animated.Value` or `useSharedValue`. Drive it from a pan gesture or scroll position to create interactive Lottie animations.

```tsx
import LottieView from 'lottie-react-native'
import Animated, {
  useSharedValue, useAnimatedProps, useAnimatedStyle,
  withSpring, interpolate, Extrapolation,
} from 'react-native-reanimated'
import { Gesture, GestureDetector } from 'react-native-gesture-handler'

const AnimatedLottie = Animated.createAnimatedComponent(LottieView)

export function ScrubLottie() {
  const progress = useSharedValue(0)

  const pan = Gesture.Pan()
    .onUpdate((e) => {
      // Map horizontal drag 0–300px → 0–1 progress
      progress.value = interpolate(e.translationX, [0, 300], [0, 1], Extrapolation.CLAMP)
    })
    .onEnd(() => {
      // Snap to nearest end: 0 or 1
      progress.value = withSpring(progress.value > 0.5 ? 1 : 0)
    })

  const animatedProps = useAnimatedProps(() => ({
    progress: progress.value,
  }))

  return (
    <GestureDetector gesture={pan}>
      <AnimatedLottie
        source={require('@/assets/animations/loader.json')}
        animatedProps={animatedProps}
        loop={false}
        style={{ width: 200, height: 200 }}
      />
    </GestureDetector>
  )
}
```

**Scroll-driven Lottie (scroll reveals a once-per-session animation):**

```tsx
import { useScrollViewOffset } from 'react-native-reanimated'
import { useAnimatedProps } from 'react-native-reanimated'
import { interpolate, Extrapolation } from 'react-native-reanimated'
import Animated from 'react-native-reanimated'
import LottieView from 'lottie-react-native'
import { useRef } from 'react'

const AnimatedLottie = Animated.createAnimatedComponent(LottieView)

export function ScrollRevealLottie({ scrollRef }: { scrollRef: React.RefObject<Animated.ScrollView> }) {
  const scrollOffset = useScrollViewOffset(scrollRef)

  const animatedProps = useAnimatedProps(() => ({
    // Progress 0→1 as user scrolls from 200px to 600px
    progress: interpolate(scrollOffset.value, [200, 600], [0, 1], Extrapolation.CLAMP),
  }))

  return (
    <AnimatedLottie
      source={require('@/assets/animations/hero.json')}
      animatedProps={animatedProps}
      loop={false}
      style={{ width: 300, height: 300 }}
    />
  )
}
```

**Rules for Lottie in React Native:**
- Use `.lottie` (compressed dotLottie) over `.json` when the source supports it — typically 5–10× smaller, parsed faster.
- Always `preload` on mount if the animation plays on-demand: `ref.current?.play()` is instant if the asset is already decoded.
- `autoPlay={false}` + `play()` in a `useEffect` gives control over when the first frame shows — prevents flash.
- Don't drive `progress` with React state — it causes a JS render on every frame. Use `Animated.createAnimatedComponent(LottieView)` + `useAnimatedProps` instead.
- On Android: Lottie renders on the main JS thread by default; for complex animations, use `renderMode="HARDWARE"` prop if available in your version.

### Lottie — Web (`@lottiefiles/dotlottie-react`)

The modern web player — handles `.lottie` compressed files, smaller than `lottie-web` alone.

```bash
npm install @lottiefiles/dotlottie-react
```

```tsx
import { DotLottieReact } from '@lottiefiles/dotlottie-react'

export function LottieLoader() {
  return (
    <DotLottieReact
      src="/animations/loader.lottie"
      loop
      autoplay
      style={{ width: 80, height: 80 }}
    />
  )
}

// Imperative control via ref:
import { DotLottieReact, type DotLottie } from '@lottiefiles/dotlottie-react'
import { useRef } from 'react'

export function ControlledLottie() {
  const dotLottieRef = useRef<DotLottie>(null)

  return (
    <>
      <DotLottieReact
        dotLottieRefCallback={(ref) => { dotLottieRef.current = ref }}
        src="/animations/success.lottie"
        loop={false}
        style={{ width: 120, height: 120 }}
      />
      <button onClick={() => dotLottieRef.current?.play()}>Play</button>
      <button onClick={() => dotLottieRef.current?.pause()}>Pause</button>
      <button onClick={() => dotLottieRef.current?.seek(0.5)}>Seek 50%</button>
    </>
  )
}
```

### Rive — React Native (`rive-react-native`)

Rive is the right choice when the animation has interactive states — a button that springs between idle/hover/pressed, a character that walks vs. runs based on input, a gauge that fills.

```bash
npx expo install rive-react-native
```

```tsx
import Rive, { Alignment, Fit, RiveRef } from 'rive-react-native'
import { useRef } from 'react'

export function RiveButton() {
  const riveRef = useRef<RiveRef>(null)

  return (
    <Rive
      ref={riveRef}
      resourceName="button"          // loads from assets/button.riv
      artboardName="Button"
      stateMachineName="ButtonSM"
      style={{ width: 200, height: 80 }}
      fit={Fit.Contain}
      alignment={Alignment.Center}
      onPlay={() => console.log('playing')}
    />
  )
}
```

**Driving Rive state machine inputs from React Native:**

```tsx
import Rive, { RiveRef } from 'rive-react-native'
import { useRef } from 'react'
import { Pressable } from 'react-native'

export function RiveToggle() {
  const riveRef = useRef<RiveRef>(null)

  const handlePress = () => {
    // Boolean input in the state machine
    riveRef.current?.setInputState('ButtonSM', 'isPressed', true)
    setTimeout(() => {
      riveRef.current?.setInputState('ButtonSM', 'isPressed', false)
    }, 300)
  }

  const handleHover = (active: boolean) => {
    riveRef.current?.setInputState('ButtonSM', 'isHovered', active)
  }

  return (
    <Pressable
      onPress={handlePress}
      onHoverIn={() => handleHover(true)}   // iPad pointer events
      onHoverOut={() => handleHover(false)}
    >
      <Rive
        ref={riveRef}
        resourceName="button"
        stateMachineName="ButtonSM"
        style={{ width: 200, height: 80 }}
      />
    </Pressable>
  )
}
```

**Rive input types:**

| Input type | Method | Use for |
|---|---|---|
| Boolean | `setInputState(sm, 'name', true/false)` | Toggle states, hover, focus |
| Number | `setInputState(sm, 'name', 0.75)` | Progress bars, gauges, sliders |
| Trigger | `fireState(sm, 'name')` | One-shot events: tap, complete, error |

### Rive — Web (`@rive-app/react-canvas`)

```bash
npm install @rive-app/react-canvas
```

```tsx
import { useRive, useStateMachineInput } from '@rive-app/react-canvas'

export function RiveAvatar() {
  const { RiveComponent, rive } = useRive({
    src: '/animations/avatar.riv',
    artboard: 'Avatar',
    stateMachines: ['AvatarSM'],
    autoplay: true,
  })

  // React to a number input (e.g. scroll progress → mouth curve)
  const moodInput = useStateMachineInput(rive, 'AvatarSM', 'mood')

  const handleScroll = (progress: number) => {
    if (moodInput) moodInput.value = progress * 100  // 0–100
  }

  return <RiveComponent style={{ width: 200, height: 200 }} />
}
```

**Decision table — Lottie vs Rive vs CSS/Reanimated:**

| Scenario | Tool |
|---|---|
| Loading spinner, confetti burst, success checkmark — plays once or loops | Lottie |
| Complex illustration with 20+ layers, AE motion curves | Lottie |
| Button with idle/hover/pressed states | Rive |
| Character that reacts to user input in real time | Rive |
| Simple micro-interaction on a single element | CSS spring() / Reanimated |
| Entrance/exit of UI components | Reanimated Layout Animations / Framer Motion |
| Animation that must respond to live data (scroll, audio, gesture) | Reanimated + `useAnimatedProps` |
| Designer needs to iterate without code changes | Lottie or Rive (either lets them update the asset) |

---

## `useMotionValueEvent` — MotionValue Subscriptions with Auto-Cleanup (Framer Motion)

The footgun: `motionValue.on('change', handler)` returns an unsubscribe function you must call in `useEffect` cleanup. Miss it and you get stale closures and memory leaks. `useMotionValueEvent` wraps this with React lifecycle automatically.

```tsx
import { useMotionValue, useMotionValueEvent, useScroll } from 'framer-motion'
import { useState } from 'react'

// Collapse a header after 80px of scroll — no useEffect, no manual cleanup
function StickyHeader() {
  const { scrollY } = useScroll()
  const [collapsed, setCollapsed] = useState(false)

  useMotionValueEvent(scrollY, 'change', (latest) => {
    setCollapsed(latest > 80)
  })

  return (
    <header style={{ height: collapsed ? 48 : 80, transition: 'height 0.2s ease-out' }}>
      …
    </header>
  )
}
```

**Events:** `'change'` fires every frame; `'animationStart'`, `'animationComplete'`, `'animationCancel'` fire at lifecycle boundaries.

```tsx
// Log when a spring settles — 'animationComplete' fires once, not every frame
useMotionValueEvent(springValue, 'animationComplete', () => {
  analytics.track('spring_settled', { value: springValue.get() })
})

// Drive a tooltip that only appears while the cursor is moving fast
const mouseX = useMotionValue(0)

useMotionValueEvent(mouseX, 'change', (latest) => {
  const velocity = mouseX.getVelocity()
  setTooltipVisible(Math.abs(velocity) > 200)
})
```

**Rules:**
- Always prefer `useMotionValueEvent` over `.on('change', ...)` inside components — it handles cleanup for you.
- `useMotionValueEvent` inside a component renders synchronously with React; calling `setState` inside it is fine (React batches the update).
- For reads that don't need to trigger re-renders, use `motionValue.on('change', cb)` in a `useEffect` (manual cleanup) or `motionValue.get()` called imperatively.
- `'animationComplete'` fires after `withSpring`/`withDecay` settle; it will not fire if you interrupt the animation mid-flight (you get `'animationCancel'` instead).

---

## `useVelocity` — Physics-Based Visual Response to Motion Speed (Framer Motion)

`useVelocity` derives the instantaneous velocity (px/s) of any `MotionValue`. Combined with `useTransform` and `useSpring`, it creates the "rubber band" and "momentum stretch" effects that make motion feel physical — the Emil Kowalski drag-tilt pattern.

```tsx
import { motion, useMotionValue, useVelocity, useTransform, useSpring } from 'framer-motion'

// Drag card that skews in the direction of motion (rubber band drag)
function DragCard({ children }: { children: React.ReactNode }) {
  const x = useMotionValue(0)
  const xVelocity = useVelocity(x)

  // Smooth the noisy velocity signal first
  const smoothVelocity = useSpring(xVelocity, { stiffness: 300, damping: 40 })
  // Map velocity → skewX: ±1000 px/s → ±10°
  const skewX = useTransform(smoothVelocity, [-1000, 0, 1000], [-10, 0, 10])

  return (
    <motion.div
      drag="x"
      dragConstraints={{ left: -200, right: 200 }}
      style={{ x, skewX }}
      className="cursor-grab active:cursor-grabbing"
    >
      {children}
    </motion.div>
  )
}
```

**Scroll-stretch title** — horizontal scale follows scroll velocity:
```tsx
import { useScroll, useVelocity, useTransform, useSpring, motion } from 'framer-motion'

function StretchTitle() {
  const { scrollY } = useScroll()
  const scrollVelocity = useVelocity(scrollY)
  const smoothed = useSpring(scrollVelocity, { stiffness: 400, damping: 50 })

  // Fast scroll → scale up; slow/stopped → 1.0
  const scaleX = useTransform(smoothed, [-2000, 0, 2000], [0.85, 1, 1.15])

  return (
    <motion.h1 style={{ scaleX, originX: 0.5 }} className="font-mono">
      Motion stretches me
    </motion.h1>
  )
}
```

**Velocity-reactive blur** — motion blur approximation with CSS filter:
```tsx
function VelocityBlur({ children }: { children: React.ReactNode }) {
  const y = useMotionValue(0)
  const yVelocity = useVelocity(y)
  const smoothV = useSpring(yVelocity, { stiffness: 500, damping: 50 })

  // Map absolute velocity → blur radius: 0px at rest, 4px at 1000px/s
  const blurPx = useTransform(smoothV, (v) => Math.min(Math.abs(v) / 250, 4))
  const filter = useTransform(blurPx, (px) => `blur(${px.toFixed(2)}px)`)

  return (
    <motion.div drag="y" style={{ y, filter }}>
      {children}
    </motion.div>
  )
}
```

**Rules:**
- `useVelocity` returns a `MotionValue<number>` (px/s) — always wrap in `useSpring` before mapping to style. Raw velocity is noisy.
- Spring params for smoothing: `stiffness: 300–500`, `damping: 40–60`. Higher stiffness = faster response; higher damping = less lag tail.
- `useVelocity(useVelocity(x))` gives acceleration — useful for warp / fisheye effects.
- Works on any `MotionValue`, not just spatial: you can derive velocity of a progress value, a color channel, or a rotation.
- `motionValue.getVelocity()` is the imperative read (useful inside `useMotionValueEvent` — see section above).

---

## CSS Scroll-Driven Animations — `scroll()` and `view()` Timelines

No JavaScript, no `useScroll`, no IntersectionObserver. These run on the compositor thread — zero main-thread cost. Browser support: Chrome 115+, Firefox 115+, Safari 18+ (partial). Always guard with `@supports`.

### `animation-timeline: scroll()` — progress from container scroll position

Ties animation progress to how far a scroll container has scrolled. 0% = top, 100% = bottom.

```css
/* Reading progress bar — zero JS */
@keyframes grow {
  from { transform: scaleX(0); }
  to   { transform: scaleX(1); }
}

.progress-bar {
  position: fixed;
  top: 0; left: 0; width: 100%; height: 3px;
  background: var(--accent);
  transform-origin: left;
  animation: grow linear both;
  animation-timeline: scroll();   /* nearest scroll ancestor = <html> by default */
}
```

`scroll(axis scroller)` optional args:
- **axis**: `block` (default = vertical), `inline` (horizontal), `x`, `y`
- **scroller**: `root` (page), `nearest` (closest scrollable ancestor), `self`

### `animation-timeline: view()` — progress from element's viewport visibility

Animation progress = how far the element has traveled through the viewport. 0% = just entering, 100% = just exiting. Each element has its own independent timeline.

```css
/* Fade in every section as it enters — no scroll event listener */
@keyframes fade-up {
  from { opacity: 0; translate: 0 20px; }
  to   { opacity: 1; translate: none; }
}

.section {
  animation: fade-up ease-out both;
  animation-timeline: view();
  animation-range: entry 0% entry 40%;
}
```

### `animation-range` — which phase drives the animation

| Keyword | Meaning | Use for |
|---|---|---|
| `entry 0%` | Element's leading edge crosses viewport bottom | Start entrance |
| `entry 100%` | Element fully inside viewport | End entrance |
| `exit 0%` | Element's leading edge crosses viewport top | Start exit |
| `exit 100%` | Element fully gone above | End exit |
| `cover 0%` | Same as `entry 0%` | Full journey start |
| `cover 100%` | Same as `exit 100%` | Full journey end |
| `contain` | While fully inside viewport | In-viewport effects |

```css
/* Entrance only — stop once fully visible */
.reveal-card {
  animation: fade-up ease-out both;
  animation-timeline: view();
  animation-range: entry 0% entry 60%;
}

/* Full parallax — element in view the entire time */
.parallax-bg {
  animation: parallax linear both;
  animation-timeline: view();
  animation-range: cover 0% cover 100%;
}

@keyframes parallax {
  from { transform: translateY(-15%); }
  to   { transform: translateY(15%); }
}

/* Exit: fade out as element leaves */
.fade-out-on-exit {
  animation: fade-down ease-in both;
  animation-timeline: view();
  animation-range: exit 0% exit 100%;
}
@keyframes fade-down {
  to { opacity: 0; translate: 0 -12px; }
}
```

### Stagger — no JavaScript needed

With `view()`, each element's timeline fires when that element enters the viewport — natural stagger from DOM order and position, no `delay` or JS needed.

```css
/* Each item fades in as it scrolls into view — natural stagger from position */
.list-item {
  animation: fade-up ease-out both;
  animation-timeline: view();
  animation-range: entry 0% entry 50%;
}
```

For artificial inline stagger (all items enter at the same scroll position): combine a CSS custom property with `@keyframes` delay — but prefer the natural position-based stagger above.

### React / Next.js — no-JS pattern

Write the CSS in `globals.css` or a CSS module. No JavaScript, no library import.

```css
/* app/globals.css */
.scroll-reveal {
  animation: fade-up ease-out both;
  animation-timeline: view();
  animation-range: entry 0% entry 40%;
}

@keyframes fade-up {
  from { opacity: 0; translate: 0 20px; }
  to   { opacity: 1; translate: none; }
}

@media (prefers-reduced-motion: reduce) {
  .scroll-reveal { animation: none; }
}
```

```tsx
// app/sections/Hero.tsx
export function Hero() {
  return <section className="scroll-reveal">…</section>
}
```

### Browser fallback

Browsers without scroll-driven support will render the element in its `from` state (invisible) unless you add the `@supports` guard with a visible base state:

```css
/* Safe pattern: visible by default, animate only when supported */
.scroll-reveal {
  opacity: 1;      /* base state — visible on all browsers */
  translate: none;
}

@supports (animation-timeline: scroll()) {
  .scroll-reveal {
    animation: fade-up ease-out both;
    animation-timeline: view();
    animation-range: entry 0% entry 40%;
  }
  /* animation: both causes "from" to apply immediately — element is hidden until scroll */
}
```

**Decision: CSS scroll-driven vs Framer Motion `useScroll`:**

| Scenario | Use |
|---|---|
| Simple reveal, stagger list, parallax background | CSS scroll-driven — zero JS |
| Spring physics on scroll position | Framer Motion `useScroll` + `useTransform` |
| React state must react to scroll | Framer Motion `useMotionValueEvent` |
| Progress bar driven by sibling's scroll | CSS `timeline-scope` (see section above) |
| React Native scroll animations | Reanimated 3 `useScrollViewOffset` |
| Need Safari 17 or Firefox < 115 | Framer Motion |

---

## `useDerivedValue` — Pure Reactive Computation on the UI Thread (Reanimated 3)

`useDerivedValue` runs a worklet **on the UI thread** whenever its shared value dependencies change. Use it to transform shared values without touching the React render cycle. The key distinction: `useDerivedValue` returns a new `SharedValue` you can pass to other hooks or use in multiple `useAnimatedStyle` calls; `useAnimatedStyle` returns a style object for one component only.

```tsx
import { useSharedValue, useDerivedValue, useAnimatedStyle, withSpring } from 'react-native-reanimated'

// scrollY drives two separate components without duplicating the derivation
const headerOpacity = useDerivedValue(() =>
  // runs on UI thread — no bridge cost, no React re-render
  scrollY.value > 80 ? withSpring(0) : withSpring(1)
)

const headerStyle  = useAnimatedStyle(() => ({ opacity: headerOpacity.value }))
const avatarStyle  = useAnimatedStyle(() => ({ opacity: headerOpacity.value }))
```

**When to use `useDerivedValue` vs computing inside `useAnimatedStyle`:**

| Scenario | Use |
|---|---|
| One style, one component | Compute directly in `useAnimatedStyle` |
| Same derived value used in 2+ `useAnimatedStyle` calls | `useDerivedValue` — compute once, share |
| Need to pass the derived value as a prop or dependency | `useDerivedValue` returns a `SharedValue` |
| Multi-step chain (scroll → progress → several outputs) | `useDerivedValue` at each step keeps things readable |

**Chaining derived values:**

```tsx
// scrollY → 0–1 progress → header opacity + tab bar translate + parallax offset
const scrollProgress = useDerivedValue(() =>
  Math.min(scrollY.value / COLLAPSE_DISTANCE, 1)
)

const headerOpacity    = useDerivedValue(() => 1 - scrollProgress.value)
const tabBarTranslateY = useDerivedValue(() => scrollProgress.value * TAB_H)
const parallaxOffset   = useDerivedValue(() => scrollProgress.value * -30)

const tabBarStyle = useAnimatedStyle(() => ({
  transform: [{ translateY: tabBarTranslateY.value }],
}))
```

**Gotcha — only shared value reads trigger re-computation:**

```tsx
// WRONG — `items.length` is a plain JS value; changing it won't re-run the worklet
const height = useDerivedValue(() => items.length * ROW_H)

// CORRECT — read from a SharedValue inside the worklet
const height = useDerivedValue(() => itemCount.value * ROW_H)
```

React state does not trigger `useDerivedValue`. Sync state into a `useSharedValue` via `useEffect`, then derive from that.

---

## `interpolate` / `interpolateColor` — Range Mapping (Reanimated 3)

The core building block for scroll-driven and gesture-driven animations. Maps an input range to an output range — scroll position to opacity, gesture progress to scale, any value to any value. Runs on the UI thread inside worklets.

### `interpolate` — numeric ranges

```tsx
import { interpolate, Extrapolation } from 'react-native-reanimated'

// scrollY 0–200 → opacity 1–0 (header fades out as you scroll)
const headerStyle = useAnimatedStyle(() => ({
  opacity: interpolate(
    scrollY.value,
    [0, 200],             // input range
    [1, 0],               // output range
    Extrapolation.CLAMP   // clamp: prevent going below 0 when scroll > 200
  ),
}))
```

**Multiple segments — non-linear mapping:**

```tsx
// Scale: normal at 0, tiny grow at 50, shrinks on deep scroll
const cardStyle = useAnimatedStyle(() => ({
  transform: [{
    scale: interpolate(
      scrollY.value,
      [-50,   0,    50,  200],
      [1.05,  1,   0.95, 0.8],
      Extrapolation.CLAMP
    ),
  }],
}))
```

**`Extrapolation` options:**

| Value | Behavior beyond the input range |
|---|---|
| `Extrapolation.CLAMP` | Holds the first/last output value — almost always correct |
| `Extrapolation.EXTEND` | Continues linearly past the range |
| `Extrapolation.IDENTITY` | Returns the input value unchanged |

For independent left/right: `{ extrapolateLeft: Extrapolation.CLAMP, extrapolateRight: Extrapolation.EXTEND }`.

### `interpolateColor` — smooth color transitions

```tsx
import { interpolateColor } from 'react-native-reanimated'

// Background shifts dark as you scroll
const backgroundStyle = useAnimatedStyle(() => ({
  backgroundColor: interpolateColor(
    scrollY.value,
    [0, 300],
    ['#ffffff', '#09090b']
  ),
}))

// Tri-stop accent shift
const accentStyle = useAnimatedStyle(() => ({
  color: interpolateColor(
    progress.value,
    [0, 0.5, 1],
    ['#3b82f6', '#8b5cf6', '#ec4899']
  ),
}))
```

`interpolateColor` defaults to `'RGB'`. Pass `{ gamma: 2.2 }` as a fourth argument for perceptually smoother transitions.

**Common patterns:**

```tsx
// Collapsible header — height + opacity from one scroll value
const HEADER_MAX = 120, HEADER_MIN = 56

const headerStyle = useAnimatedStyle(() => {
  const h       = interpolate(scrollY.value, [0, 80], [HEADER_MAX, HEADER_MIN], Extrapolation.CLAMP)
  const opacity = interpolate(scrollY.value, [0, 60], [1, 0], Extrapolation.CLAMP)
  return { height: h, opacity }
})

// Pull-to-refresh indicator
const refreshStyle = useAnimatedStyle(() => ({
  transform: [{
    scale: interpolate(overscroll.value, [0, 80], [0, 1], Extrapolation.CLAMP),
  }],
  opacity: interpolate(overscroll.value, [0, 40], [0, 1], Extrapolation.CLAMP),
}))
```

**`interpolate` vs Framer Motion `useTransform`:**
Same concept, different syntax. In Reanimated: `interpolate(sv.value, inputRange, outputRange)` inside `useAnimatedStyle`. In Framer Motion: `useTransform(motionValue, inputRange, outputRange)` returns a derived `MotionValue`.

---

## Animated Tab Bar Badge — Notification Count (Expo Router + Reanimated 3)

Add-on to the `CustomTabBar` above. The badge springs in when `count > 0` and springs out when it clears. Number changes animate with a quick vertical flip.

```tsx
// components/AnimatedBadge.tsx
import React, { useEffect } from 'react'
import { StyleSheet } from 'react-native'
import Animated, {
  useSharedValue, useAnimatedStyle,
  withSpring, withSequence, withTiming,
  interpolate, Extrapolation,
} from 'react-native-reanimated'

export function AnimatedBadge({ count }: { count: number }) {
  const scale = useSharedValue(0)
  const flipY = useSharedValue(0)  // 0 = visible, -1 = coming from below, 1 = exiting up

  // Spring in when count appears; spring out when cleared
  useEffect(() => {
    scale.value = count > 0
      ? withSpring(1, { damping: 14, stiffness: 280 })
      : withSpring(0, { damping: 18, stiffness: 220 })
  }, [count > 0])

  // Flip the number on count change (while badge is already visible)
  useEffect(() => {
    if (count <= 0) return
    flipY.value = withSequence(
      withTiming(1,  { duration: 80 }),   // old number exits upward
      withTiming(-1, { duration: 0  }),   // snap new number in from below
      withSpring(0,  { damping: 20, stiffness: 400 })  // settle
    )
  }, [count])

  const containerStyle = useAnimatedStyle(() => ({
    transform: [{ scale: scale.value }],
  }))

  const numberStyle = useAnimatedStyle(() => ({
    transform: [{
      translateY: interpolate(flipY.value, [-1, 0, 1], [6, 0, -6], Extrapolation.CLAMP),
    }],
    opacity: interpolate(flipY.value, [-1, -0.3, 0, 0.3, 1], [0, 1, 1, 1, 0]),
  }))

  if (count <= 0) return null  // hooks ran above; safe early return

  return (
    <Animated.View style={[styles.badge, containerStyle]}>
      <Animated.Text style={[styles.text, numberStyle]}>
        {count > 99 ? '99+' : count}
      </Animated.Text>
    </Animated.View>
  )
}

const styles = StyleSheet.create({
  badge: {
    position: 'absolute',
    top: -4, right: -6,
    minWidth: 16, height: 16,
    paddingHorizontal: 3,
    borderRadius: 8,
    backgroundColor: '#ef4444',
    alignItems: 'center', justifyContent: 'center',
    zIndex: 1,
  },
  text: {
    color: '#fff',
    fontSize: 10,
    fontWeight: '600',
    lineHeight: 12,
  },
})
```

Wire it into `TabItem` in `CustomTabBar`:

```tsx
function TabItem({ scale, focused, options, onPress, badgeCount }: {
  scale: SharedValue<number>
  focused: boolean
  options: BottomTabBarProps['descriptors'][string]['options']
  onPress: () => void
  badgeCount?: number
}) {
  const style = useAnimatedStyle(() => ({ transform: [{ scale: scale.value }] }))
  return (
    <Pressable style={styles.tab} onPress={onPress} hitSlop={8}>
      <Animated.View style={[style, { position: 'relative' }]}>
        {options.tabBarIcon?.({ focused, color: focused ? '#e4e4e7' : '#52525b', size: 22 })}
        {badgeCount !== undefined && <AnimatedBadge count={badgeCount} />}
      </Animated.View>
    </Pressable>
  )
}
```

Pass badge counts from your store in `CustomTabBar`:

```tsx
const badgeCounts: Record<string, number> = {
  inbox: unreadCount,  // from Zustand / Supabase realtime subscription
}

// Inside route.map:
<TabItem
  key={route.key}
  scale={scales[i]}
  focused={focused}
  options={options}
  onPress={handlePress}
  badgeCount={badgeCounts[route.name]}
/>
```

Key points:
- **Two separate `useEffect` calls** — one for `count > 0` (spring in/out), one for the count value (flip). Combining them causes the flip to fire when the badge first appears.
- **`if (count <= 0) return null` after all hooks** — hooks run unconditionally; the early return is safe only after both `useEffect` calls.
- **`minWidth` not `width`** — `minWidth: 16` with `paddingHorizontal: 3` lets the badge expand naturally for two-digit counts.
- **Spring to `scale: 0`, not `display: none`** — the spring-out must be able to play; set `count` to 0 and let the hook animate out before the component disappears.

---

## `withSequence` / `withDelay` / `withRepeat` — Composing Animations (Reanimated 3)

The three orchestration primitives. They wrap individual `withSpring`/`withTiming` calls and compose into multi-step animation chains, all running on the UI thread.

### `withSequence` — play animations one after another

```tsx
import { withSequence, withTiming, withSpring } from 'react-native-reanimated'

// Bump scale up, then spring back — single assignment
scale.value = withSequence(
  withTiming(1.15, { duration: 80 }),  // quick grow
  withSpring(1, { damping: 14, stiffness: 300 })  // spring settle
)

// Badge flip from AnimatedBadge: exit → snap → enter
flipY.value = withSequence(
  withTiming(1,  { duration: 80 }),   // old number exits upward
  withTiming(-1, { duration: 0  }),   // instant snap to below
  withSpring(0,  { damping: 20, stiffness: 400 })  // spring in
)
```

Each argument to `withSequence` runs only after the previous one completes. If the shared value is reassigned mid-sequence, the sequence cancels.

### `withDelay` — wait, then animate

```tsx
import { withDelay, withTiming } from 'react-native-reanimated'

// Stagger children: each item delays 60ms more than the previous
items.forEach((_, i) => {
  opacity[i].value = withDelay(i * 60, withTiming(1, { duration: 300 }))
})
```

`withDelay(ms, animation)` nests — wrap any animation with it. Combine with `withSequence` for staged stagger-then-move effects:

```tsx
translateY.value = withDelay(
  index * 50,
  withSequence(
    withTiming(-8, { duration: 120 }),
    withSpring(0, { damping: 12, stiffness: 180 })
  )
)
```

### `withRepeat` — loop an animation

```tsx
import { withRepeat, withTiming, withSequence } from 'react-native-reanimated'

// Pulse indefinitely (reverse: true means ping-pong back to start)
opacity.value = withRepeat(
  withTiming(0.4, { duration: 800 }),
  -1,     // -1 = infinite; positive int = exact count
  true    // reverse: ping-pong instead of snapping back
)

// Shimmer skeleton: translate from -1 to 1 screen width, repeat
translateX.value = withRepeat(
  withTiming(SCREEN_W, { duration: 1200 }),
  -1,
  false  // don't reverse — always LTR sweep
)

// Three attention shakes then stop
translateX.value = withSequence(
  withRepeat(withTiming(6, { duration: 60 }), 3, true),
  withTiming(0, { duration: 80 })
)
```

### Interruption behaviour

Assigning a new value mid-sequence cancels the sequence immediately — no need to cancel manually. This makes gestures and state changes feel responsive:

```tsx
// User taps again mid-animation — just re-assign; old sequence is gone
onPress={() => {
  scale.value = withSequence(
    withTiming(0.92, { duration: 80 }),
    withSpring(1, { damping: 14, stiffness: 300 })
  )
}}
```

`cancelAnimation(sv)` stops all pending animations and leaves the value at its current position. Use it when unmounting a component that's mid-animation to avoid the "component unmounted" warning.

```tsx
import { cancelAnimation } from 'react-native-reanimated'

useEffect(() => {
  return () => cancelAnimation(shimmerX)  // cleanup on unmount
}, [])
```

---

## `useAnimatedReaction` — UI-Thread Side Effects (Reanimated 3)

The companion to `useDerivedValue`. Where `useDerivedValue` computes a new shared value, `useAnimatedReaction` fires a side-effect worklet when a value changes. Use it to trigger haptics, bridge to `setState`, or fire analytics events when an animated threshold is crossed — all from the UI thread.

```tsx
import { useAnimatedReaction, runOnJS } from 'react-native-reanimated'

useAnimatedReaction(
  () => scrollY.value,            // selector: runs on UI thread, return the value to watch
  (current, previous) => {
    'worklet'
    // `previous` is null on the first run, then the previous selector result
    if (current > 100 && (previous ?? 0) <= 100) {
      runOnJS(setHeaderCollapsed)(true)
    }
    if (current <= 100 && (previous ?? 0) > 100) {
      runOnJS(setHeaderCollapsed)(false)
    }
  }
)
```

### Full signature

```tsx
useAnimatedReaction(
  prepare,    // () => T — selector worklet, runs on UI thread
  react,      // (current: T, previous: T | null) => void — reaction worklet
  deps?       // dependency array — reruns when deps change (like useEffect)
)
```

### Common patterns

**Haptics on gesture snap:**

```tsx
import * as Haptics from 'expo-haptics'

useAnimatedReaction(
  () => snapIndex.value,
  (current, previous) => {
    if (current !== previous && previous !== null) {
      runOnJS(Haptics.impactAsync)(Haptics.ImpactFeedbackStyle.Light)
    }
  }
)
```

**Analytics event on scroll depth:**

```tsx
const fired25 = useSharedValue(false)

useAnimatedReaction(
  () => scrollY.value / CONTENT_HEIGHT,
  (progress) => {
    if (progress >= 0.25 && !fired25.value) {
      fired25.value = true
      runOnJS(trackScrollDepth)(25)
    }
  }
)
```

**Tab change triggers a Reanimated transition (no bridge needed):**

```tsx
// When activeIndex changes, animate the indicator directly on the UI thread
useAnimatedReaction(
  () => activeIndex.value,
  (index) => {
    indicatorX.value = withSpring(index * TAB_WIDTH, { damping: 18, stiffness: 250 })
  }
)
```

### Rules and gotchas

| Do | Don't |
|---|---|
| Use for threshold-based side effects | Use for derived styles — that's `useAnimatedStyle` |
| Use `runOnJS` for any JS function call | Call JS functions directly inside the reaction |
| Use `previous` to detect the crossing direction | Forget `previous` starts as `null` on first run |
| Mirror React state into shared values via `useEffect` before reacting to them | React to plain JS variables expecting them to be live |

**`previous` is `null` on the first run** — always guard with `previous !== null` or `?? fallback` to avoid spurious triggers on mount.

**`useAnimatedReaction` vs `useEffect`:**

| `useEffect` | `useAnimatedReaction` |
|---|---|
| JS thread | UI thread |
| Re-renders trigger it | Shared value changes trigger it |
| Access React state directly | Need `runOnJS` to reach React state |
| Good for one-time setup | Good for continuous threshold monitoring |

---

## Expand / Collapse to Unknown Height (Reanimated 3)

The React Native equivalent of CSS `interpolate-size`. When content height isn't known at render time — accordions, expandable rows, "read more" cards, expandable notifications — measure it once with `onLayout`, then animate the outer container.

### Pattern: measure once, animate with spring

```tsx
import Animated, {
  useSharedValue, useAnimatedStyle, withSpring,
} from 'react-native-reanimated'
import { LayoutChangeEvent, View, Pressable, Text } from 'react-native'
import { useState, useEffect } from 'react'

function ExpandableCard({ title, children }: { title: string; children: React.ReactNode }) {
  const [expanded, setExpanded] = useState(false)
  const measuredHeight = useSharedValue(0)
  const animatedHeight = useSharedValue(0)
  const isExpanded = useSharedValue(false)

  const onContentLayout = (e: LayoutChangeEvent) => {
    const h = e.nativeEvent.layout.height
    if (measuredHeight.value === 0 && h > 0) {
      measuredHeight.value = h
    }
  }

  const handleToggle = () => {
    const next = !expanded
    setExpanded(next)
    isExpanded.value = next
    animatedHeight.value = withSpring(next ? measuredHeight.value : 0, {
      damping: 20,
      stiffness: 200,
      overshootClamping: true,  // prevent height going negative on collapse
    })
  }

  const containerStyle = useAnimatedStyle(() => ({
    height: animatedHeight.value,
    overflow: 'hidden',
  }))

  return (
    <View>
      <Pressable onPress={handleToggle}>
        <Text>{title}</Text>
      </Pressable>
      <Animated.View style={containerStyle}>
        {/* Inner View sizes naturally; outer Animated.View clips it */}
        <View onLayout={onContentLayout}>{children}</View>
      </Animated.View>
    </View>
  )
}
```

**Why `overshootClamping: true` on collapse?** A spring that overshoots below 0 makes `height` briefly negative — `overflow: 'hidden'` clips it into a snap, not a smooth settle.

### Gotchas

| Issue | Fix |
|---|---|
| `measuredHeight` is 0 on first toggle | Guard `if (h > 0)` in `onContentLayout` — `onLayout` fires before the first press, so the value is ready |
| Content reflows when it dynamically changes (text wraps, image loads) | Reset `measuredHeight.value = 0` so the next `onLayout` re-measures the new height |
| Jank on very first open (content visible before spring starts) | The `overflow: 'hidden'` on `containerStyle` clips during spring — no flash; `animatedHeight` starts at 0 |
| `expanded` JS state is out of sync with the shared value | Don't read `expanded` inside worklets — use `isExpanded` shared value instead |

### Paired: animated chevron (derived from shared value)

```tsx
import { useDerivedValue, useAnimatedStyle, withSpring } from 'react-native-reanimated'

// isExpanded is the useSharedValue<boolean> from above
const rotation = useDerivedValue(() =>
  withSpring(isExpanded.value ? 180 : 0, { damping: 18, stiffness: 250 })
)

const chevronStyle = useAnimatedStyle(() => ({
  transform: [{ rotate: `${rotation.value}deg` }],
}))

// <Animated.View style={chevronStyle}><ChevronDown size={16} /></Animated.View>
```

**Don't** derive rotation from JS `useState` — it isn't reactive on the UI thread. Always bridge via a `useSharedValue` as shown above.

---

## Double-Tap to Like — `Gesture.Exclusive` + Heart Burst (Reanimated 3)

The canonical Instagram-style double-tap: a heart bursts at the tap location, then fades. Without `Gesture.Exclusive`, the single-tap handler fires immediately — the OS doesn't wait to see if a second tap follows. `Gesture.Exclusive(doubleTap, singleTap)` holds the single-tap until the double-tap window closes (~300ms), then dispatches whichever matched.

```tsx
import Animated, {
  useSharedValue, useAnimatedStyle, withSpring, withTiming,
  withSequence, runOnJS,
} from 'react-native-reanimated'
import { Gesture, GestureDetector } from 'react-native-gesture-handler'
import { View, StyleSheet } from 'react-native'
import { useState } from 'react'

function LikeableCard({ children }: { children: React.ReactNode }) {
  const [liked, setLiked] = useState(false)
  const heartScale = useSharedValue(0)
  const heartOpacity = useSharedValue(0)
  const [tapPos, setTapPos] = useState({ x: 0, y: 0 })

  const doubleTap = Gesture.Tap()
    .numberOfTaps(2)
    .onStart((e) => {
      runOnJS(setTapPos)({ x: e.x, y: e.y })
      runOnJS(setLiked)(true)
      // Burst: scale up fast, then settle back to 0
      heartScale.value = withSequence(
        withSpring(1.4, { damping: 10, stiffness: 400 }),
        withSpring(1.0, { damping: 14, stiffness: 300 }),
        withTiming(0, { duration: 400 })
      )
      heartOpacity.value = withSequence(
        withTiming(1, { duration: 60 }),
        withTiming(0, { duration: 400 })
      )
    })

  // Single-tap fires ONLY when double-tap was NOT recognized
  const singleTap = Gesture.Tap()
    .numberOfTaps(1)
    .onStart(() => {
      // e.g. navigate to detail — only fires when it wasn't a double-tap
    })

  // Exclusive: if doubleTap wins, singleTap is cancelled and never fires
  const composed = Gesture.Exclusive(doubleTap, singleTap)

  const heartStyle = useAnimatedStyle(() => ({
    transform: [{ scale: heartScale.value }],
    opacity: heartOpacity.value,
  }))

  return (
    <GestureDetector gesture={composed}>
      <View style={styles.card}>
        {children}
        {/* Heart overlay — positioned at tap location */}
        <Animated.Text
          style={[styles.heart, heartStyle, { left: tapPos.x - 24, top: tapPos.y - 24 }]}
        >
          ❤️
        </Animated.Text>
      </View>
    </GestureDetector>
  )
}

const styles = StyleSheet.create({
  card: { overflow: 'hidden' },
  heart: { position: 'absolute', fontSize: 48, pointerEvents: 'none' },
})
```

### `Gesture.Exclusive` rule

`Gesture.Exclusive(a, b, ...)` — the **first** gesture to activate wins; all others are immediately cancelled. Priority is the order you pass them: first argument = highest priority.

| Composition | Behaviour |
|---|---|
| `Gesture.Simultaneous(a, b)` | Both run at the same time — pan + pinch, tap + rotate |
| `Gesture.Exclusive(a, b)` | First to activate wins, rest are cancelled — double-tap vs single-tap |
| `Gesture.Race(a, b)` | First to **begin** wins — pan vs native scroll conflict |

**Key rule for double-tap vs single-tap**: always put `doubleTap` first in `Exclusive`. If you put `singleTap` first, it activates before the second tap arrives and the double-tap is never recognized.

### Lightweight variant (no tap location, shared state)

When you only need a quick scale burst on the item (no floating heart at cursor position):

```tsx
const doubleTap = Gesture.Tap()
  .numberOfTaps(2)
  .onStart(() => {
    scale.value = withSequence(
      withSpring(1.15, { damping: 10, stiffness: 500 }),
      withSpring(1.0, { damping: 14, stiffness: 300 })
    )
    runOnJS(setLiked)((prev) => !prev)
  })
```

---

## Animated Expo SplashScreen — Fade Out Native → Custom Intro

Expo's native splash screen (from `app.json`) shows before JavaScript loads. The pattern: keep the native splash visible with `SplashScreen.preventAutoHideAsync()`, render your own animated layer underneath it, then `SplashScreen.hideAsync()` once assets load — users see only the custom animation, not a flash between native and JS splash.

```tsx
// app/_layout.tsx
import { useEffect } from 'react'
import * as SplashScreen from 'expo-splash-screen'
import { useFonts } from 'expo-font'
import Animated, { useSharedValue, useAnimatedStyle, withTiming, runOnJS } from 'react-native-reanimated'
import { View, StyleSheet } from 'react-native'

SplashScreen.preventAutoHideAsync()

export default function RootLayout() {
  const [fontsLoaded] = useFonts({ 'JetBrainsMono-Variable': require('../assets/fonts/JetBrainsMono.ttf') })
  const splashOpacity = useSharedValue(1)

  useEffect(() => {
    if (!fontsLoaded) return

    const hideSplash = async () => {
      await SplashScreen.hideAsync()  // dismisses the NATIVE splash
      // Now fade out OUR custom layer
      splashOpacity.value = withTiming(0, { duration: 600 })
    }

    hideSplash()
  }, [fontsLoaded])

  const overlayStyle = useAnimatedStyle(() => ({
    opacity: splashOpacity.value,
    // pointerEvents: 'none' once fading to let touches reach the app underneath
  }))

  return (
    <View style={styles.root}>
      {/* App renders here behind the overlay */}
      <Stack />
      {/* Custom splash overlay — fades out after assets load */}
      <Animated.View style={[StyleSheet.absoluteFill, styles.splash, overlayStyle]} pointerEvents="none">
        <SplashLogo />  {/* your brand animation here */}
      </Animated.View>
    </View>
  )
}

const styles = StyleSheet.create({
  root: { flex: 1 },
  splash: { backgroundColor: '#0a0a0a', alignItems: 'center', justifyContent: 'center', zIndex: 999 },
})
```

### Sequenced logo animation on the custom splash

```tsx
function SplashLogo() {
  const scale = useSharedValue(0.85)
  const opacity = useSharedValue(0)

  useEffect(() => {
    // Stagger: fade in, then scale up with spring
    opacity.value = withTiming(1, { duration: 300 })
    scale.value = withDelay(100, withSpring(1, { damping: 14, stiffness: 200 }))
  }, [])

  const style = useAnimatedStyle(() => ({
    opacity: opacity.value,
    transform: [{ scale: scale.value }],
  }))

  return <Animated.Text style={[styles.logoText, style]}>y</Animated.Text>
}
```

### Gotchas

| Issue | Fix |
|---|---|
| Flash of white between native splash and JS layer | Ensure native splash `backgroundColor` in `app.json` matches your JS overlay background exactly |
| Native splash hides before fonts load | Don't call `hideAsync()` until `fontsLoaded && assetsLoaded` |
| Animation runs but nothing visible | Check that `zIndex: 999` and `position: 'absolute'` are both set on the overlay |
| `SplashScreen.hideAsync()` called twice (Strict Mode) | Wrap in a ref guard: `if (hidden.current) return; hidden.current = true; await hideAsync()` |

**Timing rule**: hide the native splash as soon as minimum assets are loaded. Don't wait for all network data — the custom animated overlay buys you the extra 600ms cover without the user noticing.

---

## Native Time Picker (`@react-native-community/datetimepicker`)

For **settings and preferences screens** (notification time, reminder hour, schedule), use the platform's native picker — zero Reanimated, full OS integration.

```bash
npx expo install @react-native-community/datetimepicker
```

### iOS — `display="compact"` (inline row picker)

```tsx
import DateTimePicker from '@react-native-community/datetimepicker'
import { Platform, View, Text, TouchableOpacity, StyleSheet } from 'react-native'
import { useState } from 'react'

function defaultReminderTime() {
  const d = new Date()
  d.setHours(8, 0, 0, 0)
  return d
}

export function ReminderTimeSetting() {
  const [time, setTime] = useState(defaultReminderTime)
  const [showAndroidPicker, setShowAndroidPicker] = useState(false)

  return (
    <View style={s.row}>
      <Text style={s.label}>Reminder time</Text>

      {/* iOS: compact inline spinner — renders inside the row, no modal */}
      {Platform.OS === 'ios' && (
        <DateTimePicker
          value={time}
          mode="time"
          display="compact"
          accentColor="#292A26"
          onChange={(_event, selectedDate) => {
            if (selectedDate) setTime(selectedDate)
          }}
        />
      )}

      {/* Android: show current value; tap opens the system modal */}
      {Platform.OS !== 'ios' && (
        <TouchableOpacity activeOpacity={0.6} onPress={() => setShowAndroidPicker(true)}>
          <Text style={s.value}>
            {time.toLocaleTimeString([], { hour: 'numeric', minute: '2-digit' })}
          </Text>
        </TouchableOpacity>
      )}

      {showAndroidPicker && (
        <DateTimePicker
          value={time}
          mode="time"
          onChange={(event, selectedDate) => {
            setShowAndroidPicker(false)
            if (event.type === 'set' && selectedDate) setTime(selectedDate)
          }}
        />
      )}
    </View>
  )
}
```

**`display` values for `mode="time"`:**

| `display` | iOS | Android | Use |
|-----------|-----|---------|-----|
| `"compact"` | Inline tap-to-expand time control | — | Settings rows |
| `"spinner"` | Full drum-roll columns | Full drum-roll | Custom UI sheets |
| `"clock"` | — | Analog clock face | Form-like pickers |
| `"default"` | Same as `"compact"` | Same as `"clock"` | Avoid — unpredictable per OS version |

**Key rules:**
- `event.type === 'set'` guards against Android "dismiss" — without this check, dismissing without selecting clears the value.
- iOS `onChange` fires on every wheel movement (not just confirm) — always null-check `selectedDate`.
- `accentColor` tints the iOS compact control and spinner highlight color.
- **Never** wrap the iOS `DateTimePicker` in a `TouchableOpacity` — it handles its own tap to expand.
- For Android: the picker is a system modal dialog, not an inline element. Show it imperatively on press and hide it in `onChange`.

**When to use native DateTimePicker vs custom wheel picker:**
- **Native** (`@react-native-community/datetimepicker`): settings rows, notification preferences, time inputs in forms — integrates with OS accessibility, keyboard, and locale formatting for free.
- **Custom Reanimated wheel** (see below): fullscreen pickers with custom styling where native OS chrome doesn't fit the design, or when you need to match the app's visual language exactly.

---

## Drum-Roll / Wheel Picker (Reanimated 3)

The iOS-style scrollable column picker — time pickers, duration selectors, number dials. Uses a `ScrollView` with `snapToInterval`, `useScrollViewOffset` for position tracking, and `interpolate` to scale/fade non-selected items. Haptics on each selection change.

**Use this when you need full visual control** — custom font, custom colors, no OS chrome, deeply integrated into the screen design. For settings screens, prefer native `DateTimePicker` above.

### Core pattern

```tsx
import Animated, {
  useSharedValue, useAnimatedStyle, interpolate, Extrapolation,
  useAnimatedScrollHandler, useAnimatedRef, runOnJS,
} from 'react-native-reanimated'
import { ScrollView, View, Text, StyleSheet } from 'react-native'
import * as Haptics from 'expo-haptics'
import { useCallback, useRef } from 'react'

const ITEM_HEIGHT = 44
const VISIBLE_ITEMS = 5                        // must be odd — the center slot is selected
const PICKER_HEIGHT = ITEM_HEIGHT * VISIBLE_ITEMS

interface WheelPickerProps {
  items: string[]
  selectedIndex: number
  onSelect: (index: number) => void
}

export function WheelPicker({ items, selectedIndex, onSelect }: WheelPickerProps) {
  const scrollRef = useAnimatedRef<Animated.ScrollView>()
  const scrollY = useSharedValue(selectedIndex * ITEM_HEIGHT)
  const lastIndex = useRef(selectedIndex)

  const scrollHandler = useAnimatedScrollHandler({
    onScroll: (e) => {
      scrollY.value = e.contentOffset.y
    },
    onMomentumEnd: (e) => {
      // Snap index is determined by scroll position, not by gesture end
      const index = Math.round(e.contentOffset.y / ITEM_HEIGHT)
      if (index !== lastIndex.current) {
        lastIndex.current = index
        runOnJS(onSelect)(Math.max(0, Math.min(index, items.length - 1)))
        runOnJS(Haptics.selectionAsync)()
      }
    },
  })

  return (
    <View style={styles.container}>
      {/* Selection highlight — sits behind the scrolling items */}
      <View style={styles.selectionMask} pointerEvents="none" />

      <Animated.ScrollView
        ref={scrollRef}
        onScroll={scrollHandler}
        scrollEventThrottle={16}
        snapToInterval={ITEM_HEIGHT}
        decelerationRate="fast"             // iOS fast decel = snappy picker feel
        showsVerticalScrollIndicator={false}
        // Pad top+bottom so the first and last items can reach center
        contentContainerStyle={{ paddingVertical: ITEM_HEIGHT * Math.floor(VISIBLE_ITEMS / 2) }}
        contentOffset={{ x: 0, y: selectedIndex * ITEM_HEIGHT }}
      >
        {items.map((label, i) => (
          <PickerItem
            key={label}
            label={label}
            index={i}
            scrollY={scrollY}
          />
        ))}
      </Animated.ScrollView>
    </View>
  )
}

function PickerItem({
  label, index, scrollY,
}: { label: string; index: number; scrollY: Animated.SharedValue<number> }) {
  const style = useAnimatedStyle(() => {
    // Distance of this item from the center slot, in items
    const offset = (scrollY.value / ITEM_HEIGHT) - index
    const absOffset = Math.abs(offset)

    const scale   = interpolate(absOffset, [0, 1, 2], [1, 0.88, 0.76], Extrapolation.CLAMP)
    const opacity = interpolate(absOffset, [0, 1, 2], [1, 0.55, 0.25], Extrapolation.CLAMP)

    return { transform: [{ scale }], opacity }
  })

  return (
    <Animated.View style={[styles.item, style]}>
      <Text style={styles.label}>{label}</Text>
    </Animated.View>
  )
}

const styles = StyleSheet.create({
  container: {
    height: PICKER_HEIGHT,
    overflow: 'hidden',
    position: 'relative',
  },
  selectionMask: {
    position: 'absolute',
    top: ITEM_HEIGHT * Math.floor(VISIBLE_ITEMS / 2),
    left: 0,
    right: 0,
    height: ITEM_HEIGHT,
    borderTopWidth: StyleSheet.hairlineWidth,
    borderBottomWidth: StyleSheet.hairlineWidth,
    borderColor: 'rgba(255,255,255,0.15)',
  },
  item: {
    height: ITEM_HEIGHT,
    alignItems: 'center',
    justifyContent: 'center',
  },
  label: {
    fontFamily: 'JetBrainsMono-Variable',
    fontSize: 20,
    color: '#fff',
  },
})
```

### Two-column time picker (hours + minutes)

```tsx
// Generate arrays of display strings
const HOURS   = Array.from({ length: 12 }, (_, i) => String(i + 1).padStart(2, '0'))
const MINUTES = Array.from({ length: 60 }, (_, i) => String(i).padStart(2, '0'))

function TimePicker({ value, onChange }: {
  value: { hour: number; minute: number }
  onChange: (v: { hour: number; minute: number }) => void
}) {
  return (
    <View style={{ flexDirection: 'row', gap: 8, alignItems: 'center' }}>
      <WheelPicker
        items={HOURS}
        selectedIndex={value.hour - 1}
        onSelect={(i) => onChange({ ...value, hour: i + 1 })}
      />
      <Text style={{ color: '#fff', fontSize: 24, fontFamily: 'JetBrainsMono-Variable' }}>:</Text>
      <WheelPicker
        items={MINUTES}
        selectedIndex={value.minute}
        onSelect={(i) => onChange({ ...value, minute: i })}
      />
    </View>
  )
}
```

### Programmatic scroll (setting value from outside)

```tsx
// Scroll to an index without user interaction — e.g. "set to current time"
import { scrollTo } from 'react-native-reanimated'

function scrollToIndex(ref: AnimatedRef<Animated.ScrollView>, index: number, animated = true) {
  scrollTo(ref, 0, index * ITEM_HEIGHT, animated)
}

// Call from a useEffect when default value changes:
useEffect(() => {
  scrollToIndex(scrollRef, selectedIndex, false) // false = no animation on initial set
}, [])
```

### Gotchas

| Issue | Fix |
|---|---|
| Picker doesn't snap cleanly | Confirm `snapToInterval={ITEM_HEIGHT}` and `decelerationRate="fast"` are both set |
| First/last item can't reach center | Add `paddingVertical` of `ITEM_HEIGHT * floor(VISIBLE_ITEMS / 2)` to `contentContainerStyle` |
| Haptic fires on mount (index 0) | Guard with `if (index !== lastIndex.current)` before calling `selectionAsync` |
| `scrollTo` worklet not available | Import from `react-native-reanimated`, not from RN — `scrollTo` is a Reanimated worklet |
| Android: no momentum snap | Set `snapToInterval` + `snapToAlignment="center"` — Android needs both |

### Aesthetic tuning

- **`VISIBLE_ITEMS: 5`** is standard. 3 is tighter (better for modals). 7 is better for long lists.
- **Scale range `[1, 0.88, 0.76]`** — the drop-off makes unselected items recede. Flatten to `[1, 0.94, 0.88]` for a subtler effect.
- **JetBrains Mono variable font** — weight-animate the selected item by deriving `fontVariationSettings` from `scrollY` offset; center item gets `'wght' 700`, off-center items get `'wght' 400`. Requires `@expo-google-fonts/jetbrains-mono` or the variable `.ttf` loaded via `useFonts`.
- **Haptics**: `selectionAsync()` is the right type here (not `impactAsync`) — it maps to UISelectionFeedbackGenerator on iOS, which is the same feedback the system picker uses.

---

## Animated Skeleton Loader (Expo / React Native)

A `LinearGradient` that sweeps across shaped placeholders. Use in place of spinners while content loads — more informative, less intrusive. Driven entirely by Reanimated 3 on the UI thread; zero JS renders per frame.

```tsx
import { useEffect } from 'react'
import { View, StyleSheet, useWindowDimensions } from 'react-native'
import Animated, {
  useSharedValue, useAnimatedStyle,
  withRepeat, withTiming, Easing, cancelAnimation,
} from 'react-native-reanimated'
import { LinearGradient } from 'expo-linear-gradient'

const SHIMMER_DURATION = 1100  // ms per sweep — faster feels more energetic

function ShimmerOverlay() {
  const { width } = useWindowDimensions()
  const translateX = useSharedValue(-width)

  useEffect(() => {
    translateX.value = withRepeat(
      withTiming(width, { duration: SHIMMER_DURATION, easing: Easing.linear }),
      -1,
      false,  // always LTR, no reverse
    )
    return () => cancelAnimation(translateX)
  }, [width])

  const style = useAnimatedStyle(() => ({
    transform: [{ translateX: translateX.value }],
  }))

  return (
    <Animated.View style={[StyleSheet.absoluteFill, style]}>
      <LinearGradient
        colors={['transparent', 'rgba(255,255,255,0.08)', 'transparent']}
        start={{ x: 0, y: 0 }}
        end={{ x: 1, y: 0 }}
        style={{ flex: 1 }}
      />
    </Animated.View>
  )
}

// A single skeleton "bone" — wrap in overflow:hidden to clip the shimmer
function SkeletonBone({ width, height, borderRadius = 6, style }: {
  width: number | string
  height: number
  borderRadius?: number
  style?: object
}) {
  return (
    <View style={[{ width, height, borderRadius, backgroundColor: '#1e1e1e', overflow: 'hidden' }, style]}>
      <ShimmerOverlay />
    </View>
  )
}

// Compose into a card skeleton that matches your real layout
function QuoteCardSkeleton() {
  return (
    <View style={{ gap: 10, padding: 16 }}>
      <SkeletonBone width="60%" height={14} />
      <SkeletonBone width="100%" height={14} />
      <SkeletonBone width="80%" height={14} />
      <SkeletonBone width={48} height={48} borderRadius={24} style={{ marginTop: 8 }} />
    </View>
  )
}
```

**Dark-mode color**: `'#1e1e1e'` for the bone background and `rgba(255,255,255,0.08)` for the shimmer highlight work for Yan's phosphor/terminal aesthetic. For a lighter theme swap to `'#e8e8e8'` bone and `rgba(255,255,255,0.6)` shimmer.

**Performance rules:**
- One `ShimmerOverlay` per screen, not per bone — if all bones share the same phase, use a single `useSharedValue` at the parent level and pass the animated style down via context or a prop.
- `cancelAnimation` in the `useEffect` cleanup prevents the "cannot update unmounted component" warning on fast navigation.
- `LinearGradient` from `expo-linear-gradient` is GPU-composited; the shimmer runs at 60fps without JS involvement.
- Use `overflow: 'hidden'` on each bone, not on the shimmer itself — clipping at the bone keeps compositing efficient.

**List usage**: render `<QuoteCardSkeleton />` as the `ListEmptyComponent` while your Supabase query is in-flight, then swap to the real list when data arrives. Use `AnimatePresence` or `entering={FadeIn}` on the real list so the swap isn't a snap.

---

## `react-native-keyboard-controller` — Jitter-Free Keyboard UI (Expo / React Native)

The standard `KeyboardAvoidingView` guesses offset; `useAnimatedKeyboard` from Reanimated tracks the frame but still runs through the bridge. `react-native-keyboard-controller` by Kiryl Ziusko solves both: it drives keyboard UI through Reanimated shared values that update synchronously on the UI thread, and provides `KeyboardStickyView` — a view that is **natively mounted to the keyboard frame**, so an input bar never lags or jumps.

```bash
npx expo install react-native-keyboard-controller
```

### Setup — `KeyboardProvider`

Wrap your root (or the screen root) once:

```tsx
// app/_layout.tsx
import { KeyboardProvider } from 'react-native-keyboard-controller'

export default function RootLayout() {
  return (
    <KeyboardProvider>
      <Stack />
    </KeyboardProvider>
  )
}
```

### `KeyboardStickyView` — the killer feature

Mounts a view whose bottom edge tracks the keyboard's top edge during the animation — in native, with no JS interpolation. The input bar in a chat screen moves in perfect sync, with zero lag.

```tsx
import { KeyboardStickyView } from 'react-native-keyboard-controller'
import { useSafeAreaInsets } from 'react-native-safe-area-context'

function ChatScreen() {
  const { bottom } = useSafeAreaInsets()

  return (
    <View style={{ flex: 1 }}>
      <MessageList />

      {/* Sticks directly to the top of the keyboard — no layout math needed */}
      <KeyboardStickyView offset={{ closed: bottom, opened: 0 }}>
        <ReplyBar />
      </KeyboardStickyView>
    </View>
  )
}
```

`offset`:
- `closed` — extra bottom offset when keyboard is hidden (safe area inset)
- `opened` — extra bottom offset when keyboard is visible (usually 0)

The `offset` accepts both static numbers and Reanimated shared values for dynamic adjustments.

### `useKeyboardHandler` — synchronous keyboard frame values

Gives you the keyboard height **on the UI thread** at every frame of the animation — the same precision as `useAnimatedKeyboard`, but via worklet callbacks. Useful for custom keyboard-driven animations beyond what `KeyboardStickyView` handles.

```tsx
import { useKeyboardHandler } from 'react-native-keyboard-controller'
import { useSharedValue, useAnimatedStyle, interpolate } from 'react-native-reanimated'

function useSyncKeyboardHeight() {
  const height = useSharedValue(0)

  useKeyboardHandler(
    {
      onMove: (e) => {
        'worklet'
        height.value = e.height  // tracks every frame of the keyboard animation
      },
      onEnd: (e) => {
        'worklet'
        height.value = e.height  // settles at final keyboard height
      },
    },
    [],
  )

  return height
}

// Usage — fade a CTA button out as keyboard rises
function CommentScreen() {
  const keyboardHeight = useSyncKeyboardHeight()

  const ctaStyle = useAnimatedStyle(() => ({
    opacity: interpolate(keyboardHeight.value, [0, 200], [1, 0], 'clamp'),
    transform: [{ translateY: interpolate(keyboardHeight.value, [0, 200], [0, 20], 'clamp') }],
  }))

  return (
    <View style={{ flex: 1 }}>
      {/* ... content ... */}
      <Animated.View style={ctaStyle}>
        <SubmitButton />
      </Animated.View>
      <KeyboardStickyView offset={{ closed: 0, opened: 0 }}>
        <CommentInput />
      </KeyboardStickyView>
    </View>
  )
}
```

`e` in the handler: `{ height: number, duration: number, timestamp: number, target: number, type: 'shown' | 'hidden' }`.

### `KeyboardAwareScrollView` — no-config keyboard scroll adjustment

Replaces `KeyboardAvoidingView` for scroll containers. Automatically scrolls the focused input into view when the keyboard opens. No `behavior` prop to guess, no `keyboardVerticalOffset` to tune.

```tsx
import { KeyboardAwareScrollView } from 'react-native-keyboard-controller'

function ProfileForm() {
  return (
    <KeyboardAwareScrollView
      bottomOffset={16}       // extra gap between focused input and keyboard top
      disableScrollOnKeyboardHide  // don't scroll back when keyboard closes
    >
      <TextInput placeholder="Name" style={styles.input} />
      <TextInput placeholder="Bio" multiline style={styles.input} />
      <TextInput placeholder="Website" style={styles.input} />
    </KeyboardAwareScrollView>
  )
}
```

### Decision: `react-native-keyboard-controller` vs `useAnimatedKeyboard`

| Situation | Use |
|-----------|-----|
| Input bar must track keyboard with zero jitter (chat, comment) | `KeyboardStickyView` from `keyboard-controller` |
| Scroll view with multiple inputs (forms, settings) | `KeyboardAwareScrollView` |
| Custom animation driven by keyboard frame (fade, slide non-input elements) | `useKeyboardHandler` from `keyboard-controller` |
| Simple one-screen adjust, no extra install | `useAnimatedKeyboard` from Reanimated |
| Legacy `KeyboardAvoidingView` already in place | Migrate to `KeyboardAwareScrollView` — same intent, more reliable |

**iOS vs Android**: `keyboard-controller` normalizes both platforms — the `height` from `useKeyboardHandler` is the actual keyboard frame height on both OS, eliminating the iOS `behavior="padding"` / Android `behavior="height"` guess.

---

## `SharedTransition` — Hero Animations Between Screens (Reanimated 3 + Expo Router)

`SharedTransition` morphs a view from its position on screen A to its position on screen B during navigation — the iOS "hero" effect in pure JS. Source and destination views share a `sharedTransitionTag`; Reanimated captures both layouts and interpolates between them.

> **Stack requirement**: `SharedTransition` works reliably only with the **JS stack navigator** (`@react-navigation/stack`). The native stack (`react-native-screens`, the Expo Router v4 default) does not support layout-capture across screens. See the [Expo Router Screen Transitions](#expo-router-screen-transitions) section for how to swap to the JS stack.

```bash
npx expo install react-native-reanimated  # 3.6+ required
npm install @react-navigation/stack       # JS stack needed
```

### Basic usage — card → detail

Give the **same tag** to the transitioning view in both screens. Reanimated does the rest.

```tsx
// app/(stack)/feed.tsx — list screen
import Animated from 'react-native-reanimated'
import { router } from 'expo-router'

function QuoteCard({ item }: { item: Quote }) {
  return (
    <Pressable onPress={() => router.push(`/detail/${item.id}`)}>
      {/* Tag must be unique per item — include the id */}
      <Animated.View sharedTransitionTag={`card-${item.id}`} style={styles.card}>
        <Animated.Image
          source={{ uri: item.coverUrl }}
          sharedTransitionTag={`cover-${item.id}`}
          style={styles.cardImage}
        />
        <Text style={styles.title}>{item.title}</Text>
      </Animated.View>
    </Pressable>
  )
}

// app/(stack)/detail/[id].tsx — detail screen
import Animated from 'react-native-reanimated'
import { useLocalSearchParams } from 'expo-router'

export default function DetailScreen() {
  const { id } = useLocalSearchParams<{ id: string }>()

  return (
    <View style={{ flex: 1 }}>
      {/* Same tags — Reanimated morphs from list position to here */}
      <Animated.View sharedTransitionTag={`card-${id}`} style={styles.hero}>
        <Animated.Image
          source={{ uri: quote.coverUrl }}
          sharedTransitionTag={`cover-${id}`}
          style={styles.heroImage}
        />
      </Animated.View>
      {/* Rest of detail content — does NOT need a tag */}
      <ScrollView>
        <Text>{quote.body}</Text>
      </ScrollView>
    </View>
  )
}
```

### Custom transition — spring physics

The default cross-fade with size/position interpolation is linear. Override it with `SharedTransition.custom()` to use spring:

```tsx
import { SharedTransition, withSpring } from 'react-native-reanimated'

// Define once — reuse across screens
export const springTransition = SharedTransition.custom((values) => {
  'worklet'
  return {
    originX: withSpring(values.targetOriginX, { damping: 22, stiffness: 200 }),
    originY: withSpring(values.targetOriginY, { damping: 22, stiffness: 200 }),
    width:   withSpring(values.targetWidth,   { damping: 22, stiffness: 200 }),
    height:  withSpring(values.targetHeight,  { damping: 22, stiffness: 200 }),
  }
})

// Apply via sharedTransitionStyle on both source and destination
<Animated.View
  sharedTransitionTag={`card-${item.id}`}
  sharedTransitionStyle={springTransition}
  style={styles.card}
>
```

`values` in the worklet:

| Key | Meaning |
|-----|---------|
| `currentOriginX` / `currentOriginY` | Current screen position (px) |
| `targetOriginX` / `targetOriginY` | Destination position (px) |
| `currentWidth` / `currentHeight` | Starting size |
| `targetWidth` / `targetHeight` | Destination size |

You can return any subset of `{ originX, originY, width, height }` — Reanimated defaults the rest.

### Gotchas

| Problem | Cause | Fix |
|---------|-------|-----|
| No transition — element jumps instantly | Native stack active | Switch to JS stack (`@react-navigation/stack`) |
| Element clips during transition | Clipping parent (`overflow: hidden`) | Ensure no clipped ancestor above the tagged view |
| Wrong element animates in a list | Duplicate tags | Always include item ID in the tag string |
| Child image morphs but container doesn't (or vice versa) | Tags are independent | Give separate tags to container and image if you want both to morph |
| Back navigation doesn't animate | `goBack()` on native stack | Confirm you're on the JS stack; both push and pop are animated automatically |
| Flash / white frame on transition start | Screen background renders before transition frame | Add `backgroundColor: 'transparent'` to the destination screen's container during capture |

### When to use SharedTransition vs alternatives

| Scenario | Use |
|----------|-----|
| Card → full-screen detail (image hero) | `SharedTransition` |
| Modal sheet expanding from a button | `Animated.SplashScreen` fade + native `formSheet` modal |
| Tab switch with active indicator | `layoutId` (Framer Motion / web), or `useSharedValue` + `useDerivedValue` tab indicator |
| Conditional layout morph on same screen | Reanimated layout animations (`entering`/`exiting` presets) |

---

## iOS Adaptive Sheet Detents (Expo Router + React Navigation)

`sheetAllowedDetents` controls which sizes an iOS sheet can snap to. Available in Expo Router (SDK 51+) via React Navigation 6.1 — pass as `Stack.Screen` options. Android ignores all `sheet*` props silently.

### Setting detents

```tsx
// app/(modal)/_layout.tsx
<Stack.Screen
  name="filter-panel"
  options={{
    presentation: 'formSheet',
    sheetAllowedDetents: [0.4, 1.0],       // 40% and full height
    sheetInitialDetentIndex: 0,             // start at first detent (40%)
    sheetGrabberVisible: true,              // iOS grabber pill at top
    sheetExpandsWhenScrolledToEdge: true,   // scroll to top → expand to next detent
    sheetCornerRadius: 20,                  // rounded corners (default: system radius)
    sheetLargestUndimmedDetentIndex: 0,     // parent NOT dimmed at first detent; dimmed at full
    headerShown: false,
  }}
/>
```

`sheetAllowedDetents` accepts:
- An array of fractions `[0.4, 1.0]` — sheet can live at 40% or 100% height
- `'fitToContents'` — sheet height matches its content (great for action sheets, pickers)
- `'all'` — any drag position is a valid detent (least common; use arrays for snapping)

| Option | Effect |
|--------|--------|
| `sheetAllowedDetents` | Snap positions (fractions 0–1, `'fitToContents'`, or `'all'`) |
| `sheetInitialDetentIndex` | Which detent to open at (0-indexed into the array) |
| `sheetGrabberVisible` | Show the grabber pill (default `false`) |
| `sheetExpandsWhenScrolledToEdge` | Scroll at top → expand to next detent (default `true`) |
| `sheetCornerRadius` | Corner radius; set to `-1` for system default |
| `sheetLargestUndimmedDetentIndex` | Parent is undimmed at detents ≤ this index |

### Common patterns

**Contact/location picker — starts compact, expands on scroll:**
```tsx
options={{
  presentation: 'formSheet',
  sheetAllowedDetents: [0.5, 1.0],
  sheetInitialDetentIndex: 0,
  sheetExpandsWhenScrolledToEdge: true,
  sheetGrabberVisible: true,
  sheetLargestUndimmedDetentIndex: 0, // parent still interactive at half height
}}
```

**Action sheet — fits content, no dimming:**
```tsx
options={{
  presentation: 'formSheet',
  sheetAllowedDetents: 'fitToContents',
  sheetGrabberVisible: true,
  sheetLargestUndimmedDetentIndex: 0, // never dims parent
}}
```

**Full editor — always full screen, no detent handle:**
```tsx
options={{
  presentation: 'formSheet',
  sheetAllowedDetents: [1.0],
  sheetGrabberVisible: false,
  sheetInitialDetentIndex: 0,
}}
```

### Animate content to detent changes

React Navigation doesn't expose the current detent as a JS value. To animate content based on detent, use a scroll position proxy — `sheetExpandsWhenScrolledToEdge: true` means the sheet is at full height when the inner `ScrollView` is scrolled, so listen to scroll:

```tsx
import Animated, {
  useAnimatedScrollHandler, useSharedValue, useAnimatedStyle, interpolate,
} from 'react-native-reanimated'

export default function FilterPanel() {
  const scrollY = useSharedValue(0)

  const onScroll = useAnimatedScrollHandler({ onScroll: (e) => {
    scrollY.value = e.contentOffset.y
  }})

  // Fade in a "Show results" CTA only after user has scrolled (= interacted with full sheet)
  const ctaStyle = useAnimatedStyle(() => ({
    opacity: interpolate(scrollY.value, [0, 40], [0, 1], 'clamp'),
  }))

  return (
    <Animated.ScrollView onScroll={onScroll} scrollEventThrottle={16}>
      {/* filter content */}
      <Animated.View style={ctaStyle}>
        <CTAButton />
      </Animated.View>
    </Animated.ScrollView>
  )
}
```

### Gotchas

| Problem | Cause | Fix |
|---------|-------|-----|
| Props ignored on Android | Android doesn't support UISheetPresentationController | Wrap in Platform.OS === 'ios' checks for conditional behavior |
| Sheet won't expand past first detent | `sheetExpandsWhenScrolledToEdge: false` | Set to `true` or remove (it's the default) |
| `'fitToContents'` taller than screen | Content includes a ScrollView with flex:1 | Give the ScrollView a `maxHeight` |
| Dimming unexpectedly strong | `sheetLargestUndimmedDetentIndex` unset | Set it to the index of your compact detent |
| Sheet ignores `sheetAllowedDetents` array | Using SDK < 51 or React Navigation < 6.1 | Upgrade; older SDKs only support `'all'` |

---

## `AnimatedFlashList` — High-Performance Animated Lists (Expo / React Native)

`@shopify/flash-list` is the drop-in `FlatList` replacement for 50+ item lists. It recycles cells like a UITableView, giving 10–60× better scroll performance. Wrapping it with `Animated.createAnimatedComponent` enables Reanimated 3 `entering`/`exiting` presets on each item and `useAnimatedStyle` on the list itself.

### Setup

```bash
npx expo install @shopify/flash-list
```

```tsx
import { FlashList } from '@shopify/flash-list'
import Animated from 'react-native-reanimated'

// Create once, outside the component — not inside render
const AnimatedFlashList = Animated.createAnimatedComponent(FlashList)
```

> `Animated.createAnimatedComponent` must be called **outside** any component — calling it inside a render function creates a new type on every render, breaking reconciliation.

### Basic animated list

```tsx
import { FadeInDown } from 'react-native-reanimated'

function QuoteList({ quotes }: { quotes: Quote[] }) {
  return (
    <AnimatedFlashList
      data={quotes}
      estimatedItemSize={88}       // Required — without this FlashList can't virtualize correctly
      keyExtractor={(item) => item.id}
      renderItem={({ item, index }) => (
        <Animated.View
          entering={FadeInDown.delay(index * 30).duration(300).springify()}
        >
          <QuoteCard quote={item} />
        </Animated.View>
      )}
    />
  )
}
```

### Stagger entry animations — cap the delay

Staggering by `index * delay` looks great but becomes slow when the list is long. Cap the stagger at the visible item count so only the first screenful staggers:

```tsx
const STAGGER_LIMIT = 8  // only first 8 items stagger; rest appear instantly

renderItem={({ item, index }) => (
  <Animated.View
    entering={
      index < STAGGER_LIMIT
        ? FadeInDown.delay(index * 40).duration(280)
        : FadeInDown.duration(0)  // instant — avoids a 1-second delay on item #25
    }
  >
    <QuoteCard quote={item} />
  </Animated.View>
)}
```

### Scroll-driven header animation

`AnimatedFlashList` accepts `onScroll` — wire it to `useAnimatedScrollHandler` and animate a header based on scroll position:

```tsx
import Animated, {
  useAnimatedScrollHandler, useSharedValue, useAnimatedStyle,
  interpolate, Extrapolation,
} from 'react-native-reanimated'

const AnimatedFlashList = Animated.createAnimatedComponent(FlashList)

function FeedWithCollapsingHeader({ items }: { items: Item[] }) {
  const scrollY = useSharedValue(0)

  const onScroll = useAnimatedScrollHandler({
    onScroll: (e) => { scrollY.value = e.contentOffset.y },
  })

  const HEADER_H = 120
  const headerStyle = useAnimatedStyle(() => ({
    height: interpolate(scrollY.value, [0, HEADER_H], [HEADER_H, 0], Extrapolation.CLAMP),
    opacity: interpolate(scrollY.value, [0, HEADER_H * 0.5], [1, 0], Extrapolation.CLAMP),
  }))

  return (
    <View style={{ flex: 1 }}>
      <Animated.View style={[styles.header, headerStyle]}>
        <HeaderContent />
      </Animated.View>

      <AnimatedFlashList
        data={items}
        estimatedItemSize={72}
        onScroll={onScroll}
        scrollEventThrottle={16}
        renderItem={({ item }) => <ItemRow item={item} />}
        keyExtractor={(item) => item.id}
      />
    </View>
  )
}
```

### `useScrollViewOffset` with FlashList

`useScrollViewOffset` requires a `ScrollView` ref. FlashList is not a `ScrollView` — use `useAnimatedScrollHandler` instead (as above). This is the most common migration gotcha when switching from `FlatList`.

```tsx
// ❌ Won't work with FlashList
const ref = useAnimatedRef<FlashList<Item>>()
const offset = useScrollViewOffset(ref)  // throws — FlashList is not a ScrollView

// ✅ Use onScroll handler instead
const scrollY = useSharedValue(0)
const onScroll = useAnimatedScrollHandler({ onScroll: (e) => { scrollY.value = e.contentOffset.y } })
<AnimatedFlashList onScroll={onScroll} scrollEventThrottle={16} ... />
```

### `renderItem` must be stable

FlashList recycles cells aggressively. If `renderItem` is not memoized, re-renders inside the item cause FlashList to re-measure and re-lay out cells — negating the performance benefit:

```tsx
// ✅ Memoize renderItem
const renderItem = useCallback(({ item }: { item: Quote }) => (
  <Animated.View entering={FadeInDown.duration(300)}>
    <QuoteCard quote={item} />
  </Animated.View>
), [])  // empty deps unless renderItem truly depends on changing state

<AnimatedFlashList renderItem={renderItem} ... />
```

### `drawDistance` — tune off-screen rendering for entry animations

By default FlashList renders cells slightly outside the visible area. If items animate `entering` from below, increase `drawDistance` so cells start their animation before they're visible:

```tsx
<AnimatedFlashList
  drawDistance={200}   // render 200px ahead of the visible window (default: 250 on Android, 400 on iOS)
  estimatedItemSize={88}
  ...
/>
```

Lower `drawDistance` = better memory; higher = less pop-in for animated entries. `250`–`400` is the sweet spot for most lists.

### `exiting` animations — caveat

`exiting` presets on items work, but FlashList recycles the cell before the exit animation completes unless you hold the cell with `useAnimatedStyle`. For delete animations, animate the item's `height` to 0 first, then remove it from `data`:

```tsx
// In the item component
function QuoteItem({ quote, onDelete }: Props) {
  const height = useSharedValue(ITEM_HEIGHT)

  const handleDelete = () => {
    height.value = withTiming(0, { duration: 220 }, (finished) => {
      if (finished) runOnJS(onDelete)(quote.id)  // remove from data only after animation
    })
  }

  const style = useAnimatedStyle(() => ({ height: height.value, overflow: 'hidden' }))

  return (
    <Animated.View style={style}>
      <QuoteCard quote={quote} onDelete={handleDelete} />
    </Animated.View>
  )
}
```

### Quick-reference

| Property | Required | Notes |
|----------|----------|-------|
| `estimatedItemSize` | Yes | Average item height in px. Without it, FlashList logs a warning and performance degrades. |
| `keyExtractor` | Yes | Must return a stable unique string — same as FlatList. |
| `renderItem` | Yes | Wrap in `useCallback` to prevent cell recycling jank. |
| `scrollEventThrottle` | Yes (for `onScroll`) | Set to `16` (60fps). |
| `drawDistance` | No | Increase if entry animations pop in; decrease to save memory. |
| `numColumns` | No | Works; `estimatedItemSize` = item height (not row height). |

---

## Swipe-to-Dismiss Card (Reanimated 3 + Gesture Handler)

Swipe a card completely off-screen — Tinder-style, notification-dismiss style. Unlike swipe-to-reveal (which snaps to a "revealed" position), here the card *leaves* the screen. Features: velocity-aware threshold, natural rotation, haptic on dismiss, stack hint card beneath.

```tsx
import Animated, {
  useSharedValue, useAnimatedStyle, withSpring, withTiming,
  interpolate, Extrapolation, runOnJS,
} from 'react-native-reanimated'
import { Gesture, GestureDetector } from 'react-native-gesture-handler'
import * as Haptics from 'expo-haptics'
import { Dimensions, StyleSheet, View } from 'react-native'

const { width: SCREEN_W } = Dimensions.get('window')
const SWIPE_THRESHOLD = SCREEN_W * 0.35   // 35% of screen width to auto-dismiss
const VELOCITY_THRESHOLD = 800            // px/s — fast swipe dismisses immediately

interface SwipeCardProps {
  children: React.ReactNode
  onDismiss: (direction: 'left' | 'right') => void
  style?: object
}

export function SwipeCard({ children, onDismiss, style }: SwipeCardProps) {
  const translateX = useSharedValue(0)
  const translateY = useSharedValue(0)
  const startX     = useSharedValue(0)
  const startY     = useSharedValue(0)

  const dismiss = (direction: 'left' | 'right') => {
    Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Medium)
    onDismiss(direction)
  }

  const pan = Gesture.Pan()
    .onStart(() => {
      startX.value = translateX.value
      startY.value = translateY.value
    })
    .onUpdate((e) => {
      translateX.value = startX.value + e.translationX
      translateY.value = startY.value + e.translationY * 0.3  // resist vertical drag
    })
    .onEnd((e) => {
      'worklet'
      const absX    = Math.abs(translateX.value)
      const fastX   = Math.abs(e.velocityX) > VELOCITY_THRESHOLD
      const shouldDismiss = absX > SWIPE_THRESHOLD || fastX

      if (shouldDismiss) {
        const dir = translateX.value > 0 ? 1 : -1
        const targetX = dir * (SCREEN_W * 1.4)
        translateX.value = withTiming(targetX, { duration: 280 })
        translateY.value = withTiming(translateY.value + e.velocityY * 0.1, { duration: 280 }, () => {
          runOnJS(dismiss)(dir > 0 ? 'right' : 'left')
        })
      } else {
        // Snap back
        translateX.value = withSpring(0, { damping: 20, stiffness: 220 })
        translateY.value = withSpring(0, { damping: 20, stiffness: 220 })
      }
    })

  const cardStyle = useAnimatedStyle(() => {
    // Rotate up to ±15° based on how far it's dragged
    const rotate = interpolate(
      translateX.value,
      [-SCREEN_W * 0.5, 0, SCREEN_W * 0.5],
      [-15, 0, 15],
      Extrapolation.CLAMP,
    )
    // Fade out as card leaves the visible area
    const opacity = interpolate(
      Math.abs(translateX.value),
      [0, SCREEN_W * 0.6],
      [1, 0],
      Extrapolation.CLAMP,
    )
    return {
      transform: [
        { translateX: translateX.value },
        { translateY: translateY.value },
        { rotate: `${rotate}deg` },
      ],
      opacity,
    }
  })

  return (
    <GestureDetector gesture={pan}>
      <Animated.View style={[styles.card, style, cardStyle]}>
        {children}
      </Animated.View>
    </GestureDetector>
  )
}

const styles = StyleSheet.create({
  card: {
    borderRadius: 16,
    backgroundColor: '#fff',
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 4 },
    shadowOpacity: 0.12,
    shadowRadius: 12,
    elevation: 6,
  },
})
```

### Stack hint — card beneath the active card

Show the next card peeking behind the active one — it scales up as the top card leaves:

```tsx
interface StackHintProps {
  topCardX: SharedValue<number>  // the active card's translateX
}

function StackHint({ topCardX, children }: StackHintProps & { children: React.ReactNode }) {
  const style = useAnimatedStyle(() => {
    const dragProgress = Math.min(Math.abs(topCardX.value) / SCREEN_W, 1)
    return {
      transform: [{ scale: interpolate(dragProgress, [0, 1], [0.92, 1], Extrapolation.CLAMP) }],
      opacity:   interpolate(dragProgress, [0, 0.5], [0.6, 1], Extrapolation.CLAMP),
    }
  })
  return <Animated.View style={[StyleSheet.absoluteFill, style]}>{children}</Animated.View>
}
```

### Swipe direction indicators (like/nope labels)

```tsx
function SwipeIndicators({ translateX }: { translateX: SharedValue<number> }) {
  const likeStyle = useAnimatedStyle(() => ({
    opacity: interpolate(translateX.value, [0, 80], [0, 1], Extrapolation.CLAMP),
    transform: [{ rotate: '-20deg' }],
  }))
  const nopeStyle = useAnimatedStyle(() => ({
    opacity: interpolate(translateX.value, [-80, 0], [1, 0], Extrapolation.CLAMP),
    transform: [{ rotate: '20deg' }],
  }))

  return (
    <>
      <Animated.Text style={[styles.likeLabel, likeStyle]}>LIKE</Animated.Text>
      <Animated.Text style={[styles.nopeLabel, nopeStyle]}>NOPE</Animated.Text>
    </>
  )
}
```

### Gotchas

| Problem | Cause | Fix |
|---------|-------|-----|
| Card snaps back after a fast swipe | Velocity not checked | Add `Math.abs(e.velocityX) > VELOCITY_THRESHOLD` condition |
| Rotation feels wrong | Rotate origin defaults to center | Reanimated transforms rotate around the view's center — this is correct; don't add `transformOrigin` |
| Vertical drag is too sensitive | `translationY` applied 1:1 | Multiply `translationY` by 0.2–0.4 to resist vertical movement |
| `onDismiss` fires before animation ends | `runOnJS` called too early | Put `runOnJS(onDismiss)` inside the `withTiming` callback (`(finished) => { if (finished) ... }`) |
| Card stays rendered after dismiss | `onDismiss` doesn't remove it | In the parent, filter the item from the data array in `onDismiss`; wrap the card in a conditional render |

---

## Animated Gradient Background (expo-linear-gradient + Reanimated 3)

The gradient's `colors` array can be animated with `useAnimatedProps` and `interpolateColor`. This powers mood transitions, theme shifts, and time-of-day backgrounds without JS-thread bridging.

```tsx
import Animated, {
  useSharedValue, useAnimatedProps, withTiming, interpolateColor,
  Easing,
} from 'react-native-reanimated'
import { LinearGradient } from 'expo-linear-gradient'
import { StyleSheet } from 'react-native'

// Must be created outside any component — same rule as AnimatedFlashList
const AnimatedLinearGradient = Animated.createAnimatedComponent(LinearGradient)

// Define gradient stops as tuples: [color at progress=0, color at progress=1]
const GRADIENT_STOPS: [string, string][] = [
  ['#1a1a2e', '#0f0f1a'],  // top stop
  ['#16213e', '#0d1b2a'],  // mid stop
  ['#0f3460', '#1a0a2e'],  // bottom stop
]

interface AnimatedGradientBgProps {
  progress: Animated.SharedValue<number>  // 0 → palette A, 1 → palette B
  start?: { x: number; y: number }
  end?: { x: number; y: number }
}

export function AnimatedGradientBg({
  progress,
  start = { x: 0, y: 0 },
  end   = { x: 1, y: 1 },
}: AnimatedGradientBgProps) {
  const animatedProps = useAnimatedProps(() => ({
    colors: GRADIENT_STOPS.map(([from, to]) =>
      interpolateColor(progress.value, [0, 1], [from, to])
    ) as [string, string, string],
  }))

  return (
    <AnimatedLinearGradient
      animatedProps={animatedProps}
      start={start}
      end={end}
      style={StyleSheet.absoluteFill}
    />
  )
}
```

**Using it:**
```tsx
export default function HomeScreen() {
  const gradientProgress = useSharedValue(0)

  // Transition to "night" palette on a user action
  const goNight = () => {
    gradientProgress.value = withTiming(1, {
      duration: 1200,
      easing: Easing.inOut(Easing.cubic),
    })
  }

  return (
    <View style={{ flex: 1 }}>
      <AnimatedGradientBg progress={gradientProgress} />
      {/* rest of screen content */}
    </View>
  )
}
```

### Looping ambient gradient (time-of-day background)

```tsx
import { useEffect } from 'react'
import { withRepeat, withSequence } from 'react-native-reanimated'

// Breathe between two palettes on a 6-second cycle
const gradientProgress = useSharedValue(0)

useEffect(() => {
  gradientProgress.value = withRepeat(
    withSequence(
      withTiming(1, { duration: 6000, easing: Easing.inOut(Easing.sin) }),
      withTiming(0, { duration: 6000, easing: Easing.inOut(Easing.sin) }),
    ),
    -1,  // infinite
    false,
  )
}, [])
```

### More than two palette states — use `interpolateColor` with multi-stop input range

```tsx
// Three palette phases: dawn → noon → dusk
const DAWN_TOP  = '#ff9a9e'
const NOON_TOP  = '#a1c4fd'
const DUSK_TOP  = '#f093fb'

const animatedProps = useAnimatedProps(() => ({
  colors: [
    interpolateColor(progress.value, [0, 0.5, 1], [DAWN_TOP, NOON_TOP, DUSK_TOP]),
    // ...more stops
  ] as [string, string],
}))
```

### Alternative: fade between two stacked LinearGradients

When the two palettes share no color stops and `interpolateColor` produces muddy intermediates, stack two `LinearGradient` components and animate opacity instead:

```tsx
function CrossfadeGradient({ phase }: { phase: 'day' | 'night' }) {
  const opacity = useSharedValue(phase === 'night' ? 1 : 0)

  useEffect(() => {
    opacity.value = withTiming(phase === 'night' ? 1 : 0, { duration: 1000 })
  }, [phase])

  const nightStyle = useAnimatedStyle(() => ({ opacity: opacity.value }))

  return (
    <View style={StyleSheet.absoluteFill}>
      <LinearGradient colors={['#a1c4fd', '#c2e9fb']} style={StyleSheet.absoluteFill} />
      <Animated.View style={[StyleSheet.absoluteFill, nightStyle]}>
        <LinearGradient colors={['#1a1a2e', '#16213e']} style={StyleSheet.absoluteFill} />
      </Animated.View>
    </View>
  )
}
```

### Gotchas

| Problem | Cause | Fix |
|---------|-------|-----|
| TypeScript error on `colors` prop | `interpolateColor` returns `string \| number`, but `colors` expects `string[]` | Cast: `as [string, string, ...string[]]` |
| Colors animate but gradient flickers | `AnimatedLinearGradient` created inside component | Move `Animated.createAnimatedComponent(LinearGradient)` outside component, to module scope |
| Gradient direction doesn't animate | `start`/`end` can't be animated via `animatedProps` | These are static — only `colors` and `locations` are animatable |
| Muddy mid-transition colors | `interpolateColor` travels through HSL, can produce unexpected hues | Switch to the crossfade-stack approach for high-contrast palette changes |
| Background visible through content | Content renders over gradient | Ensure content is above the gradient in the z-order; use `zIndex` or render order in JSX |

---

## `expo-symbols` — SF Symbol Animations (iOS Native, Zero JS)

`expo-symbols` exposes native SF Symbol rendering and animation to Expo apps. On iOS/tvOS the symbols are rendered natively by the OS — no JavaScript animation loop, no Reanimated, no bridge overhead. On Android and web it falls back to Material Symbols (animation spec is iOS-only).

```bash
npx expo install expo-symbols
```

```tsx
import { SymbolView } from 'expo-symbols'

// Basic — renders "heart.fill" at 28×28 in the tint color
<SymbolView
  name="heart.fill"
  style={{ width: 28, height: 28 }}
  tintColor="#ff6b6b"
/>
```

### `animationSpec` — the animation prop

```tsx
import { SymbolView } from 'expo-symbols'

// Bounce once on mount — OS-native spring, no JS
<SymbolView
  name="checkmark.circle.fill"
  style={{ width: 32, height: 32 }}
  tintColor="#4ade80"
  animationSpec={{
    effect: {
      type: 'bounce',       // 'bounce' | 'pulse' | 'variableColor' | 'scale'
    },
    repeating: false,       // true = loops forever
  }}
/>

// Pulse — breathing glow, great for "recording" or "listening" indicators
<SymbolView
  name="mic.fill"
  style={{ width: 28, height: 28 }}
  animationSpec={{
    effect: { type: 'pulse' },
    repeating: true,
  }}
/>

// Variable color — sequentially illuminates the layers of multi-layer symbols
// Best on symbols like "speaker.wave.3.fill", "wifi", "chart.bar.fill"
<SymbolView
  name="speaker.wave.3.fill"
  style={{ width: 28, height: 28 }}
  animationSpec={{
    effect: { type: 'variableColor' },
    repeating: true,
    repeatCount: -1,          // -1 = infinite (iOS 17+)
  }}
/>
```

### Trigger animation on state change

The `animationSpec` is re-applied when it changes — wrap in `useMemo` keyed to the trigger state so a new object reference fires a new animation:

```tsx
import { SymbolView } from 'expo-symbols'
import { useMemo, useState } from 'react'

function LikeButton() {
  const [liked, setLiked] = useState(false)

  const animSpec = useMemo(() => ({
    effect: { type: liked ? 'bounce' : 'pulse' as const },
    repeating: !liked,
  }), [liked])

  return (
    <Pressable onPress={() => setLiked(v => !v)}>
      <SymbolView
        name={liked ? 'heart.fill' : 'heart'}
        style={{ width: 28, height: 28 }}
        tintColor={liked ? '#ff6b6b' : '#888'}
        animationSpec={animSpec}
      />
    </Pressable>
  )
}
```

### Available effect types

| Type | Feel | Good for |
|------|------|---------|
| `'bounce'` | Single spring pop | Confirmation, success, like |
| `'pulse'` | Soft opacity pulse loop | "Live", recording, loading |
| `'variableColor'` | Layer-by-layer fill sweep | Signal strength, bars, wifi |
| `'scale'` | Scales up then back | Tap feedback, attention grab |

### Rules

- `animationSpec` is **iOS/tvOS only** — Android and web render the Material Symbol glyph statically. No crash on Android; just no animation.
- Symbols render at whatever `style.width/height` you give them. `resizeMode` is `'scaleToFill'` by default — use explicit dimensions.
- Use `name` values from the SF Symbols app (macOS, free from Apple) — over 5,000 symbols in iOS 17+.
- Pair with `Pressable onPressIn` → `setAnimKey(k => k + 1)` and use `animKey` as a key on `SymbolView` to replay a one-shot animation imperatively.
- Prefer `expo-symbols` over icon libraries for SF Symbol names — it renders the actual OS vector, not an SVG copy.

---

## Staggered Character / Word Entrance (Reanimated 3)

Split text into an array and animate each piece with an `entering` preset + `.delay(i * stride)`. This is cleaner than a single `Animated.Text` timeout loop — each span runs entirely on the UI thread, respects `reduceMotion`, and is interruptible.

### Per-word stagger (line of text)

```tsx
import Animated, { FadeInDown, ReduceMotion } from 'react-native-reanimated'
import { View, Text, StyleSheet } from 'react-native'

interface StaggeredLineProps {
  text: string
  style?: object
  stride?: number  // ms between each word — 40–80ms is the sweet spot
}

export function StaggeredLine({ text, style, stride = 50 }: StaggeredLineProps) {
  const words = text.split(' ')

  return (
    <View style={styles.row}>
      {words.map((word, i) => (
        <Animated.Text
          key={i}
          entering={FadeInDown
            .delay(i * stride)
            .springify()
            .damping(18)
            .stiffness(220)
            .reduceMotion(ReduceMotion.System)
          }
          style={[styles.word, style]}
        >
          {word}{i < words.length - 1 ? ' ' : ''}
        </Animated.Text>
      ))}
    </View>
  )
}

const styles = StyleSheet.create({
  row:  { flexDirection: 'row', flexWrap: 'wrap' },
  word: { fontSize: 20, fontFamily: 'JetBrainsMono-Regular' },
})
```

### Per-character stagger (kinetic type reveal)

Use for headlines, quotes, or dramatic reveals — not body text (too many `Animated.Text` nodes).

```tsx
interface StaggeredTextProps {
  text: string
  style?: object
  stride?: number  // 20–35ms per character
}

export function StaggeredChars({ text, style, stride = 25 }: StaggeredTextProps) {
  return (
    <View style={{ flexDirection: 'row', flexWrap: 'wrap' }}>
      {[...text].map((char, i) => (
        <Animated.Text
          key={i}
          entering={FadeInDown
            .delay(i * stride)
            .duration(300)
            .reduceMotion(ReduceMotion.System)
          }
          style={style}
        >
          {char === ' ' ? ' ' : char}  {/* non-breaking space to preserve gaps */}
        </Animated.Text>
      ))}
    </View>
  )
}
```

### Cap the stagger for long strings

A 60-character string at 25ms/char = 1500ms total delay on the last character — far too long. Cap the total:

```tsx
const MAX_STAGGER_TOTAL = 400  // ms — last character animates by this time

function getStride(text: string, maxTotal = MAX_STAGGER_TOTAL) {
  return Math.min(25, maxTotal / Math.max(text.length - 1, 1))
}
```

### Triggered reveal (not on-mount)

Pass a `trigger` boolean to `key` — a key change forces Reanimated to remount and replay the `entering` animation:

```tsx
function RevealQuote({ text, visible }: { text: string; visible: boolean }) {
  const words = text.split(' ')

  if (!visible) return null

  return (
    <View style={{ flexDirection: 'row', flexWrap: 'wrap' }}>
      {words.map((word, i) => (
        <Animated.Text
          key={`${text}-${i}`}  // text change → remount → replay
          entering={FadeInDown.delay(i * 50).springify().damping(18).reduceMotion(ReduceMotion.System)}
          style={styles.word}
        >
          {word}{' '}
        </Animated.Text>
      ))}
    </View>
  )
}
```

### Rules

- Use **word-level stagger** for sentences and body text. Character-level for 1–3 word headlines only.
- **stride 40–70ms** for words, **20–30ms** for characters. Emil's rule: snappy enough that the last item arrives within 300–500ms total.
- Always add `.reduceMotion(ReduceMotion.System)` — 60-character stagger with no reduce-motion handling would scroll through 1.5 seconds of animation for users who need it.
- `[...text]` (spread) correctly handles emoji and multi-codepoint characters; `.split('')` does not.
- Each `Animated.Text` is its own view — avoid this for 200+ character blocks (layout cost). For longer text, use a single `Animated.Text` with `entering={FadeIn}` instead.
- Pair with **JetBrains Mono** at variable weight: set a heavier weight on-enter, animate to target weight after the stagger completes (`cancelAnimation` delay or `setTimeout` on JS thread).

---

## Animated Async Button (Reanimated 3)

The state machine: **idle → loading → success/error → idle**. Button width contracts to a circle (spinner visible), then expands back with result feedback. Used for Supabase mutations, form submissions, any async action that needs inline feedback without a modal or toast.

### Core pattern

```tsx
import { useState } from 'react'
import { Pressable, ActivityIndicator, Text, StyleSheet } from 'react-native'
import Animated, {
  useSharedValue, useAnimatedStyle, useDerivedValue,
  withSpring, withTiming, withSequence,
  interpolate, interpolateColor, runOnJS,
  ReduceMotion,
} from 'react-native-reanimated'
import * as Haptics from 'expo-haptics'

type Phase = 'idle' | 'loading' | 'success' | 'error'

const FULL_WIDTH = 240
const HEIGHT     = 52

function AsyncButton({ label, onPress }: {
  label: string
  onPress: () => Promise<void>
}) {
  const [phase, setPhase] = useState<Phase>('idle')

  // 1 = full width, 0 = circle
  const widthFraction = useSharedValue(1)
  // 0 = idle/loading (zinc), 1 = success (green), -1 = error (red)
  const colorProgress = useSharedValue(0)
  const shakeX        = useSharedValue(0)
  const successScale  = useSharedValue(1)

  const containerStyle = useAnimatedStyle(() => ({
    width: interpolate(widthFraction.value, [0, 1], [HEIGHT, FULL_WIDTH]),
    borderRadius: interpolate(widthFraction.value, [0, 1], [HEIGHT / 2, 14]),
    backgroundColor: interpolateColor(
      colorProgress.value,
      [-1, 0, 1],
      ['#ef4444', '#18181b', '#22c55e'],
    ),
    transform: [
      { translateX: shakeX.value },
      { scale: successScale.value },
    ],
    overflow: 'hidden',
  }))

  async function trigger() {
    if (phase !== 'idle') return
    runOnJS(setPhase)('loading')

    // Contract to circle
    widthFraction.value = withSpring(0, {
      damping: 20, stiffness: 350, reduceMotion: ReduceMotion.System,
    })

    try {
      await onPress()
      runOnJS(setPhase)('success')
      colorProgress.value = withTiming(1, { duration: 180 })
      successScale.value = withSequence(
        withSpring(1.1,  { damping: 8,  stiffness: 400, reduceMotion: ReduceMotion.System }),
        withSpring(1,    { damping: 14, stiffness: 300, reduceMotion: ReduceMotion.System }),
      )
      Haptics.notificationAsync(Haptics.NotificationFeedbackType.Success)
      await new Promise<void>(r => setTimeout(r, 1400))
    } catch {
      runOnJS(setPhase)('error')
      colorProgress.value = withTiming(-1, { duration: 150 })
      // Shake: alternating translateX, progressively smaller
      shakeX.value = withSequence(
        withTiming(-8, { duration: 55 }),
        withTiming( 8, { duration: 55 }),
        withTiming(-6, { duration: 55 }),
        withTiming( 6, { duration: 55 }),
        withTiming( 0, { duration: 55 }),
      )
      Haptics.notificationAsync(Haptics.NotificationFeedbackType.Error)
      await new Promise<void>(r => setTimeout(r, 1100))
    }

    // Revert color and expand
    colorProgress.value = withTiming(0, { duration: 300 })
    widthFraction.value = withSpring(1, {
      damping: 18, stiffness: 220, reduceMotion: ReduceMotion.System,
    })
    runOnJS(setPhase)('idle')
  }

  return (
    <Animated.View style={[styles.container, containerStyle]}>
      <Pressable onPress={trigger} style={styles.inner} disabled={phase !== 'idle'}>
        {phase === 'idle'    && <Text style={styles.label}>{label}</Text>}
        {phase === 'loading' && <ActivityIndicator color="#fff" size="small" />}
        {phase === 'success' && <Text style={styles.icon}>✓</Text>}
        {phase === 'error'   && <Text style={styles.icon}>✕</Text>}
      </Pressable>
    </Animated.View>
  )
}

const styles = StyleSheet.create({
  container: { alignSelf: 'center', height: HEIGHT },
  inner:     { flex: 1, alignItems: 'center', justifyContent: 'center' },
  label:     { color: '#fff', fontFamily: 'JetBrainsMono', fontSize: 15, fontWeight: '500' },
  icon:      { color: '#fff', fontSize: 20 },
})
```

### Rules

- **Guard `if (phase !== 'idle') return`** — prevents double-tap from firing while in flight.
- **`runOnJS(setPhase)(...)` only** — never call React setState directly in a worklet. All state changes from Reanimated must go through `runOnJS`.
- **Shake uses `translateX`, not `scale`** — `scale` communicates emphasis; `translateX` communicates "wrong." Progressively smaller oscillations (8→8→6→6→0) feel physical, not mechanical.
- **`Pressable` inside `Animated.View`**, not the other way around — the pressable handles tap, the view handles visual state.
- **`disabled={phase !== 'idle'}`** — prevents double-tap at the React level even if the guard is bypassed.
- **`interpolateColor` on `colorProgress`** — a single shared value maps to three colors cleanly. No conditional backgroundColor.
- **`ReduceMotion.System`** on contraction/expansion springs — snaps immediately when reduced motion is enabled. The color transition and haptics still run (they communicate state without motion).
- **Haptics pair with animation phases** — `notificationAsync(Success)` on success, `notificationAsync(Error)` on error. Fires with the visual, not before or after.
- For web (Framer Motion), use `animate` with variants on a `motion.button` and `AnimatePresence` for the spinner/checkmark content swap:

```tsx
// Web equivalent — Framer Motion
function AsyncButtonWeb({ label, onPress }: { label: string; onPress: () => Promise<void> }) {
  const [phase, setPhase] = useState<Phase>('idle')
  const isExpanded = phase === 'idle' || phase === 'success' || phase === 'error'

  async function trigger() {
    if (phase !== 'idle') return
    setPhase('loading')
    try {
      await onPress()
      setPhase('success')
      await new Promise<void>(r => setTimeout(r, 1400))
    } catch {
      setPhase('error')
      await new Promise<void>(r => setTimeout(r, 1100))
    }
    setPhase('idle')
  }

  const bgColor = { idle: '#18181b', loading: '#18181b', success: '#22c55e', error: '#ef4444' }

  return (
    <motion.button
      onClick={trigger}
      disabled={phase !== 'idle'}
      animate={{
        width: isExpanded ? 240 : 52,
        borderRadius: isExpanded ? 14 : 26,
        backgroundColor: bgColor[phase],
        x: phase === 'error' ? [0, -8, 8, -6, 6, 0] : 0,
      }}
      transition={{
        width:    { type: 'spring', stiffness: 350, damping: 20 },
        x:        { duration: 0.28, times: [0, 0.2, 0.4, 0.6, 0.8, 1] },
        default:  { duration: 0.2 },
      }}
      style={{ height: 52, overflow: 'hidden' }}
    >
      <AnimatePresence mode="wait">
        <motion.span
          key={phase}
          initial={{ opacity: 0, scale: 0.8 }}
          animate={{ opacity: 1, scale: phase === 'success' ? [1, 1.15, 1] : 1 }}
          exit={{ opacity: 0, scale: 0.8 }}
          transition={{ duration: 0.15 }}
        >
          {phase === 'idle' && label}
          {phase === 'loading' && <Spinner />}
          {phase === 'success' && '✓'}
          {phase === 'error' && '✕'}
        </motion.span>
      </AnimatePresence>
    </motion.button>
  )
}
```

---

## Shimmer / Gradient Sweep Text

A bright highlight that sweeps across text — loading placeholder tone, section headers in ambient mode, the phosphor glow aesthetic. Keep it to headlines and decorative moments; never on body text.

### Web — pure CSS (zero JS)

```css
/* Bright stripe sweeps left → right, loops */
@keyframes shimmer-sweep {
  from { background-position: -200% center; }
  to   { background-position:  200% center; }
}

.shimmer-text {
  /* Gradient: base → highlight → base, wide enough that the stripe is distinct */
  background: linear-gradient(
    90deg,
    #52525b 35%,    /* zinc-600 — base color */
    #d4d4d8 50%,    /* zinc-300 — highlight */
    #52525b 65%
  );
  background-size: 200% auto;
  background-clip: text;
  -webkit-background-clip: text;
  color: transparent;
  animation: shimmer-sweep 2.4s linear infinite;
}

/* Loading placeholder variant — subtle, not glitzy */
.shimmer-placeholder {
  background: linear-gradient(
    90deg,
    #27272a 40%,   /* zinc-800 */
    #3f3f46 50%,   /* zinc-700 */
    #27272a 60%
  );
  background-size: 300% auto;
  animation: shimmer-sweep 1.6s ease-in-out infinite;
  /* Apply to a rounded <div> for a skeleton text block */
  border-radius: 4px;
}

/* Reduced motion: remove sweep, keep base color */
@media (prefers-reduced-motion: reduce) {
  .shimmer-text, .shimmer-placeholder {
    animation: none;
    background: none;
    color: #52525b;
  }
}
```

### Web — cursor-proximity shimmer (Framer Motion)

Highlight moves to follow the cursor — the glow chases where the user is looking. Zero re-renders.

```tsx
import { useRef } from 'react'
import { useMotionValue, useMotionTemplate, motion } from 'framer-motion'
import { useReducedMotion } from 'framer-motion'

function ProximityShimmer({ children, className }: { children: string; className?: string }) {
  const ref = useRef<HTMLSpanElement>(null)
  const bgX = useMotionValue(50)       // percentage across the element
  const prefersReduced = useReducedMotion()

  const handleMouseMove = (e: React.MouseEvent) => {
    if (!ref.current || prefersReduced) return
    const { left, width } = ref.current.getBoundingClientRect()
    bgX.set(((e.clientX - left) / width) * 100)
  }

  // Gradient: a 30%-wide highlight window centered at bgX%
  // Uses calc() so it's recomputed on the compositor — no JS per frame
  const bg = useMotionTemplate`linear-gradient(
    90deg,
    #52525b calc(${bgX}% - 15%),
    #e4e4e7 ${bgX}%,
    #52525b calc(${bgX}% + 15%)
  )`

  if (prefersReduced) return <span className={className}>{children}</span>

  return (
    <motion.span
      ref={ref}
      onMouseMove={handleMouseMove}
      onMouseLeave={() => bgX.set(50)}  // reset to center on leave
      style={{
        backgroundImage: bg,
        backgroundClip: 'text',
        WebkitBackgroundClip: 'text',
        color: 'transparent',
        display: 'inline-block',
      } as React.CSSProperties}
      className={className}
    >
      {children}
    </motion.span>
  )
}
```

### React Native — MaskedView + animated gradient

```tsx
import { useEffect } from 'react'
import { Text, TextStyle } from 'react-native'
import Animated, {
  useSharedValue, useAnimatedProps,
  withRepeat, withTiming, Easing,
  ReduceMotion,
} from 'react-native-reanimated'
import { LinearGradient } from 'expo-linear-gradient'
import MaskedView from '@react-native-masked-view/masked-view'

// Must be module-scope — Animated.createAnimatedComponent inside a component causes
// a new class on every render, breaking the animation
const AnimatedGradient = Animated.createAnimatedComponent(LinearGradient)

function ShimmerText({ children, style }: { children: string; style?: TextStyle }) {
  const sweep = useSharedValue(-1) // -1 = gradient entirely off-left; 1 = entirely off-right

  useEffect(() => {
    sweep.value = withRepeat(
      withTiming(1, {
        duration: 1800,
        easing: Easing.linear,
        reduceMotion: ReduceMotion.System,
      }),
      -1,
      false, // no reverse — restart from -1 each loop
    )
  }, [])

  const gradientProps = useAnimatedProps(() => ({
    // start and end define the gradient's left/right edges in normalized [0,1] space
    // Sweep the gradient window (width = 1.0) across the full range [-0.5, 1.5]
    start: { x: sweep.value * 0.5 + 0.25, y: 0 },
    end:   { x: sweep.value * 0.5 + 0.75, y: 0 },
  }))

  const fontSize = style?.fontSize ?? 16
  const lineHeight = fontSize * 1.4

  return (
    <MaskedView
      maskElement={<Text style={[style, { color: '#000' }]}>{children}</Text>}
    >
      <AnimatedGradient
        animatedProps={gradientProps}
        colors={['#3f3f46', '#d4d4d8', '#3f3f46']}
        locations={[0.2, 0.5, 0.8]}
        start={{ x: 0, y: 0 }}
        end={{ x: 1, y: 0 }}
        style={{ width: '100%', height: lineHeight }}
      />
    </MaskedView>
  )
}
```

### Rules

- **CSS first on web** — `background-clip: text` + `@keyframes` is GPU-composited and zero-dependency. Only reach for Framer Motion when the shimmer is cursor-reactive or tied to other motion values.
- **Never on body text** — shimmer on paragraph text is exhausting. Headlines, loading skeletons, and decorative type only.
- **`background-size: 200% auto`** (CSS) — without it, the gradient is static. `200%` gives the stripe enough room to travel across the element's full width.
- **Window width ~30% of element** — the gradient band `base 35%, highlight 50%, base 65%`. Too narrow (`48%–52%`) makes the shine invisible; too wide (`0%, 50%, 100%`) is garish.
- **React Native: `Animated.createAnimatedComponent(LinearGradient)` at module scope** — if declared inside the component function, a new animated component class is created on every render, breaking the animation and causing flicker.
- **React Native: `MaskedView` requires `@react-native-masked-view/masked-view`** — not in Expo's default package set; `npx expo install @react-native-masked-view/masked-view`.
- **`ReduceMotion.System`** on the timing — snaps to resting gradient immediately.
- For loading skeletons (not text), skip `MaskedView` entirely — use a plain `Animated.View` with `backgroundColor` interpolating between two gray shades:

```tsx
// Simpler skeleton block — no mask needed
const shimmerColor = useAnimatedStyle(() => ({
  backgroundColor: interpolateColor(
    sweep.value,
    [-1, 0, 1],
    ['#27272a', '#3f3f46', '#27272a'],
  ),
}))
// Apply to a View with height/borderRadius — no text, no mask overhead
```

---

## Frosted Glass Scroll Header (expo-blur + Reanimated 3)

The iOS standard: a header that starts transparent and gains blur + background opacity as the user scrolls. The blur intensifies progressively — it doesn't snap on. `expo-blur`'s `intensity` prop is not a style so it needs `useAnimatedProps`.

```tsx
import { useRef } from 'react'
import { StyleSheet, View } from 'react-native'
import Animated, {
  useAnimatedProps, useAnimatedStyle, useScrollViewOffset,
  useAnimatedRef, interpolate, Extrapolation,
} from 'react-native-reanimated'
import { BlurView } from 'expo-blur'
import { useSafeAreaInsets } from 'react-native-safe-area-context'

const AnimatedBlur = Animated.createAnimatedComponent(BlurView)
// Module scope — never createAnimatedComponent inside a component

const BLUR_START = 0    // scroll offset where blur begins
const BLUR_END   = 72   // offset where blur reaches max intensity

function FrostedHeader({ title }: { title: string }) {
  const { top } = useSafeAreaInsets()
  const scrollRef = useAnimatedRef<Animated.ScrollView>()
  const scrollOffset = useScrollViewOffset(scrollRef)

  // expo-blur intensity is a prop — requires useAnimatedProps
  const blurProps = useAnimatedProps(() => ({
    intensity: interpolate(
      scrollOffset.value,
      [BLUR_START, BLUR_END],
      [0, 55],
      Extrapolation.CLAMP,
    ),
  }))

  // Semi-transparent background fades in alongside blur (belt-and-suspenders for Android)
  const bgStyle = useAnimatedStyle(() => ({
    opacity: interpolate(
      scrollOffset.value,
      [BLUR_START, BLUR_END],
      [0, 1],
      Extrapolation.CLAMP,
    ),
  }))

  // Bottom border fades in when scrolled — signals there's content above
  const borderStyle = useAnimatedStyle(() => ({
    opacity: interpolate(
      scrollOffset.value,
      [BLUR_START / 2, BLUR_END / 2],
      [0, 1],
      Extrapolation.CLAMP,
    ),
  }))

  return (
    <View style={{ flex: 1 }}>
      {/* Scroll content */}
      <Animated.ScrollView
        ref={scrollRef}
        scrollEventThrottle={16}
        contentContainerStyle={{ paddingTop: top + 56 }}
      >
        {/* … page content */}
      </Animated.ScrollView>

      {/* Header sits above the scroll content, absolutely positioned */}
      <View
        style={[styles.header, { paddingTop: top }]}
        pointerEvents="none"
      >
        {/* Blur layer (iOS) */}
        <AnimatedBlur
          animatedProps={blurProps}
          tint="dark"
          style={StyleSheet.absoluteFill}
        />
        {/* Dark tint (Android fallback + depth on iOS) */}
        <Animated.View
          style={[StyleSheet.absoluteFill, styles.headerBg, bgStyle]}
        />
        {/* Bottom border */}
        <Animated.View style={[styles.border, borderStyle]} />
      </View>
    </View>
  )
}

const styles = StyleSheet.create({
  header: {
    position: 'absolute',
    top: 0, left: 0, right: 0,
    height: 56 + /* safe-area injected via paddingTop */ 0,
    overflow: 'hidden',
    zIndex: 10,
  },
  headerBg: {
    backgroundColor: 'rgba(10,10,10,0.72)',
  },
  border: {
    position: 'absolute',
    bottom: 0, left: 0, right: 0,
    height: StyleSheet.hairlineWidth,
    backgroundColor: 'rgba(255,255,255,0.08)',
  },
})
```

### Rules

- **`AnimatedBlur` at module scope** — `createAnimatedComponent(BlurView)` inside a component creates a new class every render and breaks the animation.
- **`expo-blur` is iOS-only for real blur** — on Android, `BlurView` renders a plain background. Always pair with the `headerBg` opacity layer so Android gets the right feel without blur.
- **`scrollEventThrottle={16}`** — required even with `useScrollViewOffset`; without it the native driver doesn't dispatch scroll events at 60fps.
- **`pointerEvents="none"` on the header** — the content underneath should still be tappable. Only add it back if the header has interactive elements.
- **`BLUR_END: 72`** — set to roughly 1–1.5× the header height so the effect completes right as the first content row passes behind it.
- **Don't set `intensity` above 70** — above 70 on iOS the blur becomes opaque white/grey and reads as a bug, not glass.
- **`tint`** options: `"dark"` (zinc-on-zinc), `"light"` (white glass), `"extraLight"`, `"systemChromeMaterial"` (best-match iOS system material).

---

## `InteractionManager.runAfterInteractions` — Defer Work Until Navigation Settles

React Native's navigation transitions are JS-driven. Expensive initial-render animations (skeleton → content, staggered list entry, heavy scroll-driven setup) that start simultaneously with a screen push compete with the transition animation and make both look janky.

`InteractionManager.runAfterInteractions` queues a task until all ongoing interactions (gestures, transitions) are done.

```tsx
import { useEffect } from 'react'
import { InteractionManager } from 'react-native'
import Animated, {
  useSharedValue, withTiming, withDelay, Easing,
} from 'react-native-reanimated'

function ArticleScreen() {
  const contentOpacity = useSharedValue(0)
  const contentY       = useSharedValue(16)

  useEffect(() => {
    // Don't start the content entrance until the push transition finishes
    const task = InteractionManager.runAfterInteractions(() => {
      contentOpacity.value = withTiming(1, { duration: 280, easing: Easing.out(Easing.cubic) })
      contentY.value       = withTiming(0, { duration: 280, easing: Easing.out(Easing.cubic) })
    })
    return () => task.cancel()   // cancel if component unmounts before it fires
  }, [])

  const style = useAnimatedStyle(() => ({
    opacity: contentOpacity.value,
    transform: [{ translateY: contentY.value }],
  }))

  return <Animated.View style={style}>{/* article content */}</Animated.View>
}
```

### With a loading state (skeleton → content)

```tsx
useEffect(() => {
  const task = InteractionManager.runAfterInteractions(async () => {
    const data = await fetchArticle(id)   // safe — transition is done, no jank risk
    setArticle(data)
    contentOpacity.value = withTiming(1, { duration: 220 })
  })
  return () => task.cancel()
}, [id])
```

### Rules

- **Always `return () => task.cancel()`** — if the user navigates back before the callback fires, the component unmounts and the callback must not run; cancelling prevents setState-on-unmounted-component warnings and ghost animations.
- **Only for initial-mount animations** — ongoing interaction animations (gestures, scroll-linked) must NOT be deferred. `InteractionManager` is for the first-render setup only.
- **Pairs with Expo Router's Stack transitions** — Expo Router's native slide transitions are registered as interactions. `runAfterInteractions` fires ~16ms after the transition animation completes, not after any JS tick.
- **Don't defer data fetches that must start immediately** — if data latency is the bottleneck, fetch immediately and only defer the *reveal animation* to after the transition. The pattern above fetches after, which is simpler but slower; for fast APIs it's fine.
- **Stagger entry animations also benefit** — if you have 10 cards entering with staggered `withDelay`, starting them inside `runAfterInteractions` means the stagger begins crisp, not buried under a mid-transition frame budget.
- **`InteractionManager.createInteractionHandle()`** — the inverse: tell React Native "I'm about to do something interactive" so other work doesn't start. Use when you trigger a programmatic animation that should block other work from starting (rare).

## Contemplative Screen Entrance Choreography (Reanimated 3)

For apps where content deserves attention — question viewers, journals, reflection prompts, quote apps — the entrance should be a slow, sequenced reveal, not a task-app pop-in. Each element group has a role; they enter in waves, not simultaneously.

**Pattern: role-driven wave sequence**
1. **Primary content** (question text, main idea) — enters first, 0ms delay, 450ms ease-in-out
2. **Context layer** (source, author, date) — enters second, 220ms delay, 400ms ease-in-out
3. **Actions** (save, share, navigate) — enters last, 440ms delay, 350ms ease-out

This is NOT a 20-60ms stagger (task-app timing). Use 200ms+ group offsets. The slowness is intentional — it signals "this deserves your attention", not "complete this action."

```tsx
import Animated, {
  useSharedValue, useAnimatedStyle, withTiming, withDelay,
  Easing,
} from 'react-native-reanimated'
import { useFocusEffect } from 'expo-router'
import { useCallback } from 'react'
import { InteractionManager } from 'react-native'

const CONTEMPLATIVE = { easing: Easing.inOut(Easing.cubic) } as const

function useContemplatveEntrance(delayMs = 0, durationMs = 420) {
  const opacity    = useSharedValue(0)
  const translateY = useSharedValue(10)

  useFocusEffect(
    useCallback(() => {
      const task = InteractionManager.runAfterInteractions(() => {
        opacity.value    = withDelay(delayMs, withTiming(1, { duration: durationMs, ...CONTEMPLATIVE }))
        translateY.value = withDelay(delayMs, withTiming(0, { duration: durationMs, ...CONTEMPLATIVE }))
      })
      return () => {
        task.cancel()
        opacity.value    = 0
        translateY.value = 10
      }
    }, [])
  )

  return useAnimatedStyle(() => ({
    opacity: opacity.value,
    transform: [{ translateY: translateY.value }],
  }))
}

// Usage — question detail screen
export default function QuestionScreen({ question }: { question: Question }) {
  const questionStyle = useContemplatveEntrance(0, 450)    // primary: in first
  const sourceStyle   = useContemplatveEntrance(220, 400)  // context: second wave
  const actionsStyle  = useContemplatveEntrance(440, 350)  // actions: last wave

  return (
    <View style={{ flex: 1, padding: 24 }}>
      {/* Primary: the question itself */}
      <Animated.View style={questionStyle}>
        <Text style={styles.questionText}>{question.text}</Text>
      </Animated.View>

      {/* Context: source, collection, date */}
      <Animated.View style={[sourceStyle, { marginTop: 24 }]}>
        <Text style={styles.sourceMeta}>{question.source} · {question.date}</Text>
      </Animated.View>

      {/* Actions: save to collection, share */}
      <Animated.View style={[actionsStyle, { marginTop: 'auto' }]}>
        <ActionBar question={question} />
      </Animated.View>
    </View>
  )
}
```

**Why `Easing.inOut(Easing.cubic)` over ease-out here**: ease-out feels responsive (UI snapping to your intent). ease-in-out feels like content *appearing* on its own — the easing matches the contemplative register. Use ease-out for buttons, ease-in-out for content.

**Why `InteractionManager` + `useFocusEffect`**: the transition animation (screen push) must finish before the content entrance begins. Without `InteractionManager`, the content fadeIn and the screen slide compete for frame budget. `useFocusEffect` ensures the animation replays every visit — a returning user sees the content settle again, reinforcing the deliberate pace.

**When to use fast stagger instead**: if the screen shows a list of questions (feed/collection), use 20-40ms stagger with 250ms duration. Fast stagger is for scanning; slow wave entrance is for reading a single item. Never apply contemplative timing to list rows — it makes the feed feel broken.

### Rules

- **Never exceed 500ms** for the first wave — 450ms is the sweet spot. Beyond that it feels like a load delay.
- **Keep `translateY` small (8-12px)** — the content isn't entering from off-screen, it's materializing. A large translateY looks like a task app.
- **Pair with `useFocusEffect` + `InteractionManager`** — both are required. One without the other causes either replay issues or jank.
- **The exit is usually instant** — just reset values in the cleanup return. A slow fade-out on navigation back is jarring; the user is already moving to the next screen.

---

## Animated Pagination Dots (Reanimated 3)

The iOS-standard scroll position indicator for horizontal pagers, card decks, and onboarding flows. The active dot expands horizontally (pill shape); inactive dots shrink to a circle. Driven entirely by a scroll offset shared value — no `useState`, no JS-side index tracking.

**When to use**: horizontal `FlatList`/`ScrollView` with `pagingEnabled`, card swipe stacks (motamo question deck, onboarding), any sequence where the user needs to know position and count at a glance.

```tsx
import Animated, {
  useSharedValue, useAnimatedScrollHandler, useAnimatedStyle,
  interpolate, Extrapolation, withSpring,
} from 'react-native-reanimated'
import { FlatList, View, StyleSheet, useWindowDimensions } from 'react-native'

// --- Dot constants ---
const DOT_SIZE     = 7    // inactive dot diameter
const DOT_ACTIVE_W = 20   // active dot pill width
const DOT_SPACING  = 6    // gap between dots
const DOT_COLOR    = 'rgba(255,255,255,0.35)'
const DOT_ACTIVE_C = '#fff'

// --- Single dot ---
function Dot({ index, scrollX, pageWidth }: {
  index: number
  scrollX: Animated.SharedValue<number>
  pageWidth: number
}) {
  const style = useAnimatedStyle(() => {
    const input = [(index - 1) * pageWidth, index * pageWidth, (index + 1) * pageWidth]

    const width = interpolate(
      scrollX.value,
      input,
      [DOT_SIZE, DOT_ACTIVE_W, DOT_SIZE],
      Extrapolation.CLAMP,
    )
    const opacity = interpolate(
      scrollX.value,
      input,
      [0.35, 1, 0.35],
      Extrapolation.CLAMP,
    )
    return { width, opacity }
  })

  return <Animated.View style={[styles.dot, style]} />
}

// --- Indicator row ---
export function PaginationDots({
  count,
  scrollX,
  pageWidth,
}: {
  count: number
  scrollX: Animated.SharedValue<number>
  pageWidth: number
}) {
  return (
    <View style={styles.row}>
      {Array.from({ length: count }, (_, i) => (
        <Dot key={i} index={i} scrollX={scrollX} pageWidth={pageWidth} />
      ))}
    </View>
  )
}

// --- Pager screen ---
export function CardPager({ pages }: { pages: Page[] }) {
  const { width } = useWindowDimensions()
  const scrollX   = useSharedValue(0)

  const onScroll = useAnimatedScrollHandler({
    onScroll: (e) => {
      scrollX.value = e.contentOffset.x
    },
  })

  return (
    <View style={{ flex: 1 }}>
      <Animated.FlatList
        data={pages}
        horizontal
        pagingEnabled
        showsHorizontalScrollIndicator={false}
        onScroll={onScroll}
        scrollEventThrottle={16}
        keyExtractor={(_, i) => String(i)}
        renderItem={({ item }) => (
          <View style={{ width }}>
            <PageCard page={item} />
          </View>
        )}
      />
      <PaginationDots count={pages.length} scrollX={scrollX} pageWidth={width} />
    </View>
  )
}

const styles = StyleSheet.create({
  dot: {
    height: DOT_SIZE,
    borderRadius: DOT_SIZE / 2,
    backgroundColor: DOT_ACTIVE_C,
    marginHorizontal: DOT_SPACING / 2,
  },
  row: {
    flexDirection: 'row',
    justifyContent: 'center',
    alignItems: 'center',
    paddingVertical: 16,
  },
})
```

### Variant: dots driven by swipe card index (not scroll offset)

For a manual swipe-stack (not a `FlatList` with `pagingEnabled`), drive dots from an integer `activeIndex` shared value instead of `scrollX`. Interpolate over `[-1, 0, 1]` relative to current index:

```tsx
function Dot({ index, activeIndex }: {
  index: number
  activeIndex: Animated.SharedValue<number>
}) {
  const style = useAnimatedStyle(() => {
    const delta = activeIndex.value - index
    const width = interpolate(Math.abs(delta), [0, 1], [DOT_ACTIVE_W, DOT_SIZE], Extrapolation.CLAMP)
    const opacity = interpolate(Math.abs(delta), [0, 1], [1, 0.35], Extrapolation.CLAMP)
    return { width, opacity }
  })
  return <Animated.View style={[styles.dot, style]} />
}

// In the swipe-card gesture onEnd: activeIndex.value = newIndex (integer)
// Or use withSpring for a soft snap: activeIndex.value = withSpring(newIndex, { damping: 20 })
```

### Rules

- **`scrollEventThrottle={16}`** — required. Without it, the native driver batches scroll events and dots stutter.
- **Never interpolate over `count` values in one `interpolate` call** — it gets slow for large arrays. Only interpolate the `[-1, 0, 1]` relative window; each dot does its own calculation.
- **Keep `DOT_ACTIVE_W` ≤ 3× `DOT_SIZE`** — wider pills look like a progress bar, not a position indicator.
- **For dark-on-light screens** — flip: `DOT_COLOR = 'rgba(0,0,0,0.25)'`, `DOT_ACTIVE_C = 'rgba(0,0,0,0.75)'`. Never use pure black — it reads as an error state.
- **Cap visible dots at ~7** — if `count > 7`, switch to a mini-map (a strip that scrolls) or a plain `n / total` counter. Expanding dots beyond 7 items become hard to scan.
- **Contemplative pager spacing** — in a question/reflection context, increase `DOT_SPACING` to 10 and reduce `DOT_SIZE` to 5 for a more airy, less app-like indicator row.

---

## 3D Flip Card (Reanimated 3)

The question-reveal / flashcard pattern: tap a card to flip it and show the back face. Uses two stacked `Animated.View` layers with `backfaceVisibility: 'hidden'` and `rotateY` driven by a shared value. No library needed beyond Reanimated 3.

**Key mechanics:**
- Front face: `rotateY` goes `0deg → 180deg` (disappears mid-flip)
- Back face: `rotateY` starts at `180deg`, goes `180deg → 360deg` (appears mid-flip)
- `backfaceVisibility: 'hidden'` hides each face when it's rotated past 90°
- `perspective` must be set on the **outer wrapper** (not on the face) for RN 3D to render correctly

```tsx
import Animated, {
  useSharedValue, useAnimatedStyle, withSpring,
  interpolate, Extrapolation,
} from 'react-native-reanimated'
import { Pressable, StyleSheet, View } from 'react-native'

const SPRING = { damping: 18, stiffness: 300 } as const  // confident, not bouncy
// Contemplative variant: { damping: 22, stiffness: 180 } — slower, more deliberate

function FlipCard({
  front,
  back,
  width = 320,
  height = 200,
}: {
  front: React.ReactNode
  back: React.ReactNode
  width?: number
  height?: number
}) {
  const rotation = useSharedValue(0)  // 0 = front showing, 1 = back showing

  const frontStyle = useAnimatedStyle(() => {
    const rotateY = interpolate(rotation.value, [0, 1], [0, 180], Extrapolation.CLAMP)
    return {
      transform: [{ rotateY: `${rotateY}deg` }],
      backfaceVisibility: 'hidden',
    }
  })

  const backStyle = useAnimatedStyle(() => {
    const rotateY = interpolate(rotation.value, [0, 1], [180, 360], Extrapolation.CLAMP)
    return {
      transform: [{ rotateY: `${rotateY}deg` }],
      backfaceVisibility: 'hidden',
    }
  })

  const flip = () => {
    rotation.value = withSpring(rotation.value === 0 ? 1 : 0, SPRING)
  }

  return (
    <Pressable onPress={flip}>
      {/* perspective on the outer wrapper — required for RN 3D */}
      <View style={[styles.wrapper, { width, height, perspective: 1000 }]}>
        <Animated.View style={[StyleSheet.absoluteFill, styles.face, frontStyle]}>
          {front}
        </Animated.View>
        <Animated.View style={[StyleSheet.absoluteFill, styles.face, backStyle]}>
          {back}
        </Animated.View>
      </View>
    </Pressable>
  )
}

const styles = StyleSheet.create({
  wrapper: {
    position: 'relative',
  },
  face: {
    borderRadius: 16,
    overflow: 'hidden',
    // Each face must have a background — without it, the hidden face bleeds through
    backgroundColor: '#1a1a1a',
  },
})
```

**Usage:**
```tsx
<FlipCard
  front={<QuestionFace question={q} />}
  back={<AnswerFace answer={q.answer} />}
/>
```

### Variants

**Horizontal vs vertical flip** — change the axis:
```tsx
// Vertical flip (flip up like a page turn)
const frontStyle = useAnimatedStyle(() => ({
  transform: [{ rotateX: `${interpolate(rotation.value, [0, 1], [0, 180])}deg` }],
  backfaceVisibility: 'hidden',
}))
const backStyle = useAnimatedStyle(() => ({
  transform: [{ rotateX: `${interpolate(rotation.value, [0, 1], [180, 360])}deg` }],
  backfaceVisibility: 'hidden',
}))
```

**Flip with haptic on reveal:**
```tsx
import * as Haptics from 'expo-haptics'

const flip = () => {
  const target = rotation.value === 0 ? 1 : 0
  rotation.value = withSpring(target, SPRING, (finished) => {
    if (finished && target === 1) {
      // Haptic fires when the back face is fully revealed
      runOnJS(Haptics.impactAsync)(Haptics.ImpactFeedbackStyle.Light)
    }
  })
}
```

**Programmatic flip from outside the component (ref pattern):**
```tsx
import { useImperativeHandle, forwardRef } from 'react'

type FlipCardRef = { flip: () => void }

const FlipCard = forwardRef<FlipCardRef, FlipCardProps>(({ front, back, width, height }, ref) => {
  const rotation = useSharedValue(0)

  useImperativeHandle(ref, () => ({
    flip: () => { rotation.value = withSpring(rotation.value === 0 ? 1 : 0, SPRING) },
  }))

  // ... rest of component
})

// Usage: const cardRef = useRef<FlipCardRef>(null); cardRef.current?.flip()
```

### Rules

- **`backfaceVisibility: 'hidden'` on the face, NOT the wrapper** — if set on the wrapper, both faces hide simultaneously and you see nothing.
- **`perspective` on the outer wrapper** — in React Native, perspective is applied via `transform: [{ perspective: 1000 }]` or the `perspective` style prop. Without it, the rotation looks flat (2D slide) instead of 3D.
- **1000px is the standard perspective value** — lower (500px) = more dramatic; higher (1500px) = subtler depth. For contemplative cards at close viewing distance, 800–1000px reads naturally.
- **Both faces need a background color** — a transparent face lets the other face render through. Set `backgroundColor` on each `styles.face`.
- **Card height must be fixed** — the front and back share the same `Pressable` footprint. Use `useWindowDimensions` for full-width cards.
- **Don't animate `borderRadius` on the faces** — it re-triggers layout. Set it once in `StyleSheet`.
- **For contemplative use (question → answer reveal)**: slow the spring: `{ damping: 22, stiffness: 180 }` and add a 100ms `withDelay` on the back face reveal to let the transition feel deliberate, not reactive.

---

## Animated Presence / Status Indicator (Reanimated 3)

A pulsing glow dot for "online", "recording", "live", or "new" state — terminal-aesthetic, no libraries beyond Reanimated 3. The pulse is a ring that expands and fades out from the dot's center, like a ripple. Two variants: single-pulse on change, continuous-pulse while active.

```tsx
import Animated, {
  useSharedValue, useAnimatedStyle,
  withTiming, withSequence, withRepeat,
  Easing, cancelAnimation, useEffect,
} from 'react-native-reanimated'
import { View, StyleSheet } from 'react-native'

type PresenceStatus = 'online' | 'offline' | 'recording'

const STATUS_COLOR: Record<PresenceStatus, string> = {
  online:    '#4ade80',  // green — calm presence
  offline:   '#52525b',  // zinc — no glow
  recording: '#f87171',  // red — active state
}

interface StatusDotProps {
  status: PresenceStatus
  size?: number
}

export function StatusDot({ status, size = 8 }: StatusDotProps) {
  const color = STATUS_COLOR[status]
  const ringScale   = useSharedValue(1)
  const ringOpacity = useSharedValue(0)

  useEffect(() => {
    if (status === 'offline') {
      cancelAnimation(ringScale)
      cancelAnimation(ringOpacity)
      ringScale.value   = 1
      ringOpacity.value = 0
      return
    }

    // Ring expands from 1× to 2.8× and fades — 1.6s cycle
    ringScale.value = withRepeat(
      withSequence(
        withTiming(2.8, { duration: 1200, easing: Easing.out(Easing.quad) }),
        withTiming(1,   { duration: 0 }),
      ),
      -1,
      false,
    )
    ringOpacity.value = withRepeat(
      withSequence(
        withTiming(0.5, { duration: 200, easing: Easing.out(Easing.quad) }),
        withTiming(0,   { duration: 1000, easing: Easing.in(Easing.quad) }),
        withTiming(0,   { duration: 0 }),
      ),
      -1,
      false,
    )
  }, [status])

  const ringStyle = useAnimatedStyle(() => ({
    transform: [{ scale: ringScale.value }],
    opacity:   ringOpacity.value,
  }))

  return (
    <View style={[styles.container, { width: size, height: size }]}>
      <Animated.View
        style={[
          StyleSheet.absoluteFill,
          styles.ring,
          { borderColor: color, borderRadius: size / 2 },
          ringStyle,
        ]}
      />
      <View style={[styles.dot, { width: size, height: size, borderRadius: size / 2, backgroundColor: color }]} />
    </View>
  )
}

const styles = StyleSheet.create({
  container: { position: 'relative', alignItems: 'center', justifyContent: 'center' },
  ring:      { position: 'absolute', borderWidth: 1.5 },
  dot:       {},
})
```

**Usage:**
```tsx
<StatusDot status="online" size={8} />
<StatusDot status="recording" size={10} />
<StatusDot status="offline" size={8} />
```

### Single-pulse on mount (notification dot — fires once to draw attention)

```tsx
function NotificationDot({ count }: { count: number }) {
  const scale  = useSharedValue(0)
  const ringS  = useSharedValue(1)
  const ringO  = useSharedValue(0)

  useEffect(() => {
    if (count === 0) { scale.value = withTiming(0, { duration: 150 }); return }

    // Pop in
    scale.value = withSequence(
      withTiming(1.3, { duration: 180, easing: Easing.out(Easing.back(2)) }),
      withTiming(1,   { duration: 100 }),
    )
    // Single ring pulse to draw the eye
    ringS.value = withSequence(withTiming(2.5, { duration: 500 }), withTiming(1, { duration: 0 }))
    ringO.value = withSequence(
      withTiming(0.6, { duration: 100 }),
      withTiming(0,   { duration: 400 }),
    )
  }, [count])

  const dotStyle  = useAnimatedStyle(() => ({ transform: [{ scale: scale.value }] }))
  const ringStyle = useAnimatedStyle(() => ({ transform: [{ scale: ringS.value }], opacity: ringO.value }))

  if (count === 0) return null
  return (
    <View style={{ position: 'relative', alignItems: 'center', justifyContent: 'center' }}>
      <Animated.View style={[{ width: 18, height: 18, borderRadius: 9, position: 'absolute', borderWidth: 1.5, borderColor: '#f87171' }, ringStyle]} />
      <Animated.View style={[{ width: 18, height: 18, borderRadius: 9, backgroundColor: '#f87171', alignItems: 'center', justifyContent: 'center' }, dotStyle]}>
        <Animated.Text style={{ color: '#fff', fontSize: 10, fontFamily: 'JetBrainsMono', fontVariationSettings: "'wght' 600" }}>
          {count > 9 ? '9+' : count}
        </Animated.Text>
      </Animated.View>
    </View>
  )
}
```

### Rules

- **Ring border, not fill** — an expanding ring reads as a ripple/pulse. An expanding filled circle looks like a scale bug.
- **`cancelAnimation` on status change to `offline`** — otherwise the ring keeps pulsing in a "stopped" state.
- **Dot size 6–10pt** — smaller than 6 is invisible at distance; larger than 10 competes with the content it's decorating.
- **Pulse period: 1.4–2s** — faster feels urgent (use for `recording`/`error`), slower feels ambient (use for `online`/`syncing`).
- **Never animate `backgroundColor` for the status color change** — it re-paints. Keep color static per status; mount/unmount handles the transition visually.

---

## Animated Icon Toggle (Reanimated 3)

Stateful icons that transition visually on toggle — bookmarks, hearts, play/pause, chevrons, hamburger menus. Three patterns in increasing complexity: crossfade, rotation, and scale+glow.

### Crossfade toggle (outline → filled, e.g. bookmark, heart, star)

Two icon layers at the same position; `opacity` drives which is "active." Scale undershoots slightly on deactivate, overshoot on activate — the micro-spring gives it life.

```tsx
import Animated, {
  useSharedValue, useAnimatedStyle,
  withSpring, withTiming, interpolate,
  Extrapolation,
} from 'react-native-reanimated'
import { Pressable, View } from 'react-native'
import { BookmarkSimple, Bookmark } from 'phosphor-react-native'

interface BookmarkToggleProps {
  saved: boolean
  onToggle: () => void
  size?: number
}

export function BookmarkToggle({ saved, onToggle, size = 22 }: BookmarkToggleProps) {
  const progress = useSharedValue(saved ? 1 : 0)
  const scale    = useSharedValue(1)

  // Sync to prop changes from outside
  React.useEffect(() => {
    progress.value = withSpring(saved ? 1 : 0, { damping: 18, stiffness: 300 })
  }, [saved])

  const outlineStyle = useAnimatedStyle(() => ({
    opacity:   interpolate(progress.value, [0, 1], [1, 0], Extrapolation.CLAMP),
    transform: [{ scale: interpolate(progress.value, [0, 1], [1, 0.6], Extrapolation.CLAMP) }],
    position:  'absolute',
  }))

  const filledStyle = useAnimatedStyle(() => ({
    opacity:   interpolate(progress.value, [0, 1], [0, 1], Extrapolation.CLAMP),
    transform: [{ scale: interpolate(progress.value, [0, 1], [0.6, 1], Extrapolation.CLAMP) }],
    position:  'absolute',
  }))

  const containerStyle = useAnimatedStyle(() => ({
    transform: [{ scale: scale.value }],
  }))

  const handlePress = () => {
    // Spring pop on press
    scale.value = withSpring(1, { damping: 15, stiffness: 500 }, () => {
      scale.value = withSpring(1)
    })
    scale.value = withSpring(0.8, { damping: 15, stiffness: 500 })
    onToggle()
  }

  return (
    <Pressable onPress={handlePress} hitSlop={8}>
      <Animated.View style={[{ width: size, height: size, alignItems: 'center', justifyContent: 'center' }, containerStyle]}>
        <Animated.View style={outlineStyle}>
          <BookmarkSimple size={size} color="#a1a1aa" weight="regular" />
        </Animated.View>
        <Animated.View style={filledStyle}>
          <Bookmark size={size} color="#d4a97a" weight="fill" />
        </Animated.View>
      </Animated.View>
    </Pressable>
  )
}
```

### Rotation toggle (chevron, expand/collapse arrow, sort direction)

Single icon that rotates. `rotate` + `useAnimatedStyle`. Applies to: accordion chevron, sort indicator, expand button.

```tsx
import Animated, {
  useSharedValue, useAnimatedStyle,
  withSpring,
} from 'react-native-reanimated'
import { Pressable } from 'react-native'
import { CaretDown } from 'phosphor-react-native'

interface ChevronToggleProps {
  expanded: boolean
  onToggle: () => void
  color?: string
}

export function ChevronToggle({ expanded, onToggle, color = '#a1a1aa' }: ChevronToggleProps) {
  const rotation = useSharedValue(expanded ? 180 : 0)

  React.useEffect(() => {
    rotation.value = withSpring(expanded ? 180 : 0, { damping: 18, stiffness: 250 })
  }, [expanded])

  const style = useAnimatedStyle(() => ({
    transform: [{ rotate: `${rotation.value}deg` }],
  }))

  return (
    <Pressable onPress={onToggle} hitSlop={8}>
      <Animated.View style={style}>
        <CaretDown size={16} color={color} />
      </Animated.View>
    </Pressable>
  )
}
```

**Flip direction** (sort asc → desc):
```tsx
// Same pattern — 0deg = ascending (▲), 180deg = descending (▼)
// Use withTiming for instant direction flip; withSpring for playful toggle
rotation.value = withTiming(ascending ? 0 : 180, { duration: 180 })
```

### Play/Pause morphing (crossfade with shape change)

Two different shapes with scale-out/in. The scale-out hides the outgoing icon before the incoming one appears — no overlap visible.

```tsx
import Animated, {
  useSharedValue, useAnimatedStyle,
  withSequence, withTiming,
} from 'react-native-reanimated'
import { Pressable, View } from 'react-native'
import { Play, Pause } from 'phosphor-react-native'

function PlayPauseButton({ playing, onToggle }: { playing: boolean; onToggle: () => void }) {
  const scale   = useSharedValue(1)
  const opacity = useSharedValue(1)

  const handlePress = () => {
    // Scale down → swap icon → scale up
    scale.value = withSequence(
      withTiming(0.75, { duration: 100 }),
      withTiming(1,    { duration: 150 }),
    )
    opacity.value = withSequence(
      withTiming(0, { duration: 80 }),
      withTiming(1, { duration: 120 }),
    )
    onToggle()
  }

  const style = useAnimatedStyle(() => ({
    transform: [{ scale: scale.value }],
    opacity: opacity.value,
  }))

  return (
    <Pressable onPress={handlePress} hitSlop={12}>
      <Animated.View style={style}>
        {playing
          ? <Pause size={28} color="#e4e4e7" weight="fill" />
          : <Play  size={28} color="#e4e4e7" weight="fill" />
        }
      </Animated.View>
    </Pressable>
  )
}
```

### Web / CSS variant (Framer Motion `AnimatePresence`)

```tsx
import { AnimatePresence, motion } from 'framer-motion'
import { BookmarkSimple, Bookmark } from 'phosphor-react'

function WebBookmarkToggle({ saved, onToggle }: { saved: boolean; onToggle: () => void }) {
  return (
    <button onClick={onToggle} style={{ position: 'relative', width: 22, height: 22 }}>
      <AnimatePresence mode="wait">
        {saved ? (
          <motion.div
            key="filled"
            initial={{ scale: 0.5, opacity: 0 }}
            animate={{ scale: 1, opacity: 1 }}
            exit={{ scale: 0.5, opacity: 0 }}
            transition={{ duration: 0.15, ease: [0.34, 1.56, 0.64, 1] }}
            style={{ position: 'absolute', inset: 0 }}
          >
            <Bookmark size={22} color="#d4a97a" weight="fill" />
          </motion.div>
        ) : (
          <motion.div
            key="outline"
            initial={{ scale: 0.5, opacity: 0 }}
            animate={{ scale: 1, opacity: 1 }}
            exit={{ scale: 0.5, opacity: 0 }}
            transition={{ duration: 0.15, ease: 'easeOut' }}
            style={{ position: 'absolute', inset: 0 }}
          >
            <BookmarkSimple size={22} color="#a1a1aa" />
          </motion.div>
        )}
      </AnimatePresence>
    </button>
  )
}
```

### Rules

- **Never just swap React state without animation** — icon switches look like a glitch; even a 100ms crossfade reads as intentional.
- **Spring for toggle, timing for direction** — bookmark/heart toggles benefit from a spring pop; chevron rotation reads better with `withTiming` (it's a direction indicator, not a playful gesture).
- **Keep icon sizes identical** — outline and filled variants of the same icon are the same size; mismatched sizes cause visible jump on crossfade.
- **`hitSlop={8}` minimum** — icon buttons under 44pt need expanded touch target.
- **Phosphor icons** are Yan's icon library — `weight="fill"` for active/filled state, `weight="regular"` for default.

---

When building an animation, always:
1. State which library/approach and why (one sentence)
2. Show the complete, copy-pasteable code (no placeholders)
3. Note the easing choice and timing with a brief rationale
4. Flag any performance consideration if it applies
