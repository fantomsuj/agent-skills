---
name: framer-motion-styling
description: Use when designing, building or critiquing animation on a landing page or site with Motion (Framer Motion), or when page motion feels generic, slow, floaty or mismatched.
---

# Framer Motion styling

Choose motion like type: a small set, used consistently, with a reason for each use. Direct first, code second.

Evidence labels: **[src]** read in the `motion` 15.0.3 source or run in Chromium. **[site]** measured on the live page, December 2026. Unlabelled advice is judgment. Site values are references to learn from, not a style to paste. Check the installed version before relying on [src] facts.

## 1. Direct it before coding

Write these five lines first and show them with the work:

1. **Idea:** what moves, and what that says about this product. If any other site could use the sentence, it is too vague.
2. **Lead:** the one element that gets the big moment. Everything else supports it or stays still.
3. **Feel:** pick one row from section 2.
4. **Sequence:** what appears first, second, third, and when the visitor can read and click.
5. **Still:** what deliberately does not move.

Look at existing motion before adding any. If the project already has timing tokens or a motion idea, extend them. Never add a spring to a stepped, hand-drawn site just because this skill mentions springs.

## 2. Pick one feel

| Feel | Use for | Travel | Scroll or load | Hover, press |
|---|---|---|---|---|
| Precise | tools, dev products | 8–20px, no bounce | 0.6–1s ease-out | 0.1–0.18s |
| Soft | editorial, portfolios | 12–32px, optional 4–6px blur | 0.7–1.2s ease-out | 0.2s |
| Playful | consumer, characters | springs, bounce 0.15–0.3 | staggered springs | spring, visualDuration 0.2–0.3 |
| Handmade | illustration, stop motion | any, in visible steps | 8–12 frames a second | 2 steps in about 0.17s |

A page gets one feel, two eases and up to three springs. Large surfaces move slower than small ones. Interface feedback stays under 300ms; only a one-time intro may run longer.

## 3. What good pages actually do

**Linear [site]: one directed intro, then quiet.**
- Headline words start 200ms in, 30ms apart, each 1s, rising 20% of their height with a fade.
- The product frame starts at 1s: 48px rise, 6px blur to sharp, 1.6s, `cubic-bezier(.23,1,.32,1)`. Its panels follow, then the composer at 1.9s, then supporting copy at 2.6s.
- The nav popup scales from 0.98 in 180ms. Color hovers take 100–160ms.
- Scrolling the page triggered no fade-up reveals at all. The intro is CSS, not Motion, although Motion is in the bundle.
- Learn: overlap long moves instead of queueing short ones, and spend the budget in one place. Do not copy the wait for supporting copy unless the headline and buttons are already usable.

**Family [site]: character through mass.**
- Springs vary `mass`: 0.2 (280/18) for tiny parts, 0.5 (220/20) for medium, 4 (800/80) for heavy ones.
- Illustrations loop with small rotations and skews. Carousel items swap scale 0.8 / 1 / 1.25 over 1s with `cubic-bezier(.19,1,.22,1)`. Testimonials drift for 120s per loop.
- Hover colors still take only 100–200ms.
- Learn: personality lives in the illustrations. The controls stay fast and plain.

**motion.dev [site]: demonstrate, don't decorate.**
- Example cards react to the pointer, so the motion is the content.
- List rows rise 16px in 500ms while fading over 600ms, 40ms apart. Nav labels roll vertically in 300ms.
- Learn: let position settle before opacity finishes, and animate the thing you are selling.

**bensouth.com [site]: nothing.** Zero animations, and it is right for a page that is a name and a short list. Always consider this option.

**Framer's default appear effect** (from a Framer export): 48px slide, fade, spring 200/30, delays 0 / 0.1 / 0.2. Fine once. Applied to every section it is the "template" look, so change the distance, the lead or the idea.

## 4. Springs and eases

Prefer `visualDuration` + `bounce`: they say how it feels. Setting `stiffness`, `damping` or `mass` overrides `duration` and `bounce` [src].

Measured 0 to 100 [src]:

| Spring | Reaches 90% | Overshoot | At rest |
|---|---|---|---|
| Default for x, y, rotate (500/25) | 101ms | 12% | 490ms |
| Bare `type: "spring"` (100/10) | 213ms | 16% | 1050ms |
| Framer appear (200/30) | 297ms | 0 | 691ms |
| `visualDuration: 0.2, bounce: 0` | 149ms | 0 | 360ms |
| `visualDuration: 0.35, bounce: 0` | 261ms | 0 | 588ms |
| `visualDuration: 0.4, bounce: 0.2` | 228ms | 1.5% | 658ms |
| `visualDuration: 0.5, bounce: 0.3` | 252ms | 4.6% | 783ms |

- Always set a transition. The untouched default overshoots 12%, which is why default Motion looks jittery.
- Springs suit things people touch or interrupt, since they carry velocity into the new target. Eases suit planned entrances. `duration` springs start from rest, so use `visualDuration` for interruptible ones [src].
- Opacity and color get a tween, not a bouncy spring.
- Avoid ease-in for entrances. Use in-out for things already on screen that travel.

```tsx
// motion-tokens.ts
export const ease = { out: [0.16, 1, 0.3, 1], inOut: [0.76, 0, 0.24, 1] } as const
export const spring = {
  snap: { type: "spring", visualDuration: 0.2, bounce: 0 },   // press, toggle, label swap
  move: { type: "spring", visualDuration: 0.35, bounce: 0 },  // shared highlight, layout
  play: { type: "spring", visualDuration: 0.4, bounce: 0.2 }, // the one playful moment
} as const
```

## 5. Recipes

Import from `motion/react`. Wrap the app once: `<MotionConfig reducedMotion="user" transition={spring.move}>`.

**Hero sequence with a masked headline**

```tsx
// hero.tsx
import { motion, stagger, type Variants } from "motion/react"
import { ease } from "./motion-tokens"

const group: Variants = {
  hidden: {},
  shown: { transition: { delayChildren: stagger(0.07, { startDelay: 0.1 }) } },
}
const rise: Variants = {
  hidden: { opacity: 0, y: 16, filter: "blur(6px)" },
  shown: { opacity: 1, y: 0, filter: "blur(0px)", transition: { duration: 0.7, ease: ease.out } },
}
const line: Variants = {
  hidden: { y: "110%" },
  shown: { y: "0%", transition: { duration: 0.9, ease: ease.out } },
}

export function Hero({ lines, sub }: { lines: string[]; sub: string }) {
  return (
    <motion.section variants={group} initial="hidden" animate="shown">
      <motion.h1 variants={{ hidden: {}, shown: { transition: { delayChildren: stagger(0.08) } } }}>
        {lines.map((text) => (
          // The padding stops the mask from cutting off g, y and p.
          <span key={text} style={{ display: "block", overflow: "clip", paddingBlock: "0.12em", marginBlock: "-0.12em" }}>
            <motion.span variants={line} style={{ display: "block" }}>{text}</motion.span>
          </span>
        ))}
      </motion.h1>
      <motion.p variants={rise}>{sub}</motion.p>
    </motion.section>
  )
}
```

Split by line or word, not letter, unless the letters are the idea. Use the mask or the blur on a given element, not both.

**Scroll reveal, for the few sections that earn it**

```tsx
// reveal.tsx
import { motion } from "motion/react"
import type { ReactNode } from "react"
import { ease } from "./motion-tokens"

export function Reveal({ children }: { children: ReactNode }) {
  return (
    <motion.div
      initial={{ opacity: 0, y: 24 }}
      whileInView={{ opacity: 1, y: 0 }}
      viewport={{ once: true, amount: 0.2 }}
      transition={{ duration: 0.6, ease: ease.out }}
    >
      {children}
    </motion.div>
  )
}
```

**Shared highlight** for tabs and navs. Content changes instantly; the pill travels.

```tsx
// tabs.tsx
import { motion } from "motion/react"
import { useId, useState } from "react"
import { spring } from "./motion-tokens"

export function Tabs({ items }: { items: string[] }) {
  const id = useId()
  const [active, setActive] = useState(items[0])
  return (
    <div style={{ display: "flex", gap: 8 }}>
      {items.map((item) => (
        <button key={item} aria-pressed={item === active} onClick={() => setActive(item)} style={{ position: "relative", padding: "8px 14px" }}>
          {item === active && (
            <motion.span layoutId={id} transition={spring.move} style={{ position: "absolute", inset: 0, borderRadius: 999, background: "#ddd" }} />
          )}
          <span style={{ position: "relative" }}>{item}</span>
        </button>
      ))}
    </div>
  )
}
```

**Label swap** (Save to Saved)

```tsx
// status-label.tsx
import { AnimatePresence, motion } from "motion/react"
import { spring } from "./motion-tokens"

export function StatusLabel({ label }: { label: string }) {
  return (
    <span aria-live="polite" style={{ display: "inline-grid", overflow: "clip" }}>
      <AnimatePresence mode="popLayout" initial={false}>
        <motion.span
          key={label}
          initial={{ opacity: 0, y: "60%" }}
          animate={{ opacity: 1, y: "0%" }}
          exit={{ opacity: 0, y: "-60%" }}
          transition={spring.snap}
        >
          {label}
        </motion.span>
      </AnimatePresence>
    </span>
  )
}
```

**Pinned scroll scene.** At most one per page, and only if scrolling explains something.

```tsx
// pinned-scene.tsx
import { motion, useReducedMotion, useScroll, useTransform } from "motion/react"
import { useRef, type ReactNode } from "react"

export function PinnedScene({ children }: { children: ReactNode }) {
  const ref = useRef<HTMLDivElement>(null)
  const reduce = useReducedMotion()
  const { scrollYProgress } = useScroll({ target: ref, offset: ["start start", "end end"] })
  const scale = useTransform(scrollYProgress, [0, 0.6], [0.8, 1]) // finish early, then hold
  const borderRadius = useTransform(scrollYProgress, [0, 0.6], [32, 0])
  if (reduce) return <div ref={ref}>{children}</div>
  return (
    <div ref={ref} style={{ height: "220vh" }}>
      <motion.div style={{ position: "sticky", top: 0, height: "100vh", scale, borderRadius }}>{children}</motion.div>
    </div>
  )
}
```

No ancestor may have `overflow: hidden`, or sticky fails. Use `clip`. Map scroll directly; adding a spring to scroll makes the page feel late. With server rendering, `useReducedMotion` can differ on first render, so gate this layout with CSS there.

**Pointer follow.** Decoration only, smoothed, and off for touch and reduced motion.

```tsx
// tilt.tsx
import { motion, useMotionValue, useReducedMotion, useSpring, useTransform } from "motion/react"
import type { ReactNode } from "react"

export function Tilt({ children, max = 6 }: { children: ReactNode; max?: number }) {
  const reduce = useReducedMotion()
  const px = useMotionValue(0)
  const py = useMotionValue(0)
  const soft = { stiffness: 200, damping: 30 }
  const rotateY = useSpring(useTransform(px, [-0.5, 0.5], [-max, max]), soft)
  const rotateX = useSpring(useTransform(py, [-0.5, 0.5], [max, -max]), soft)
  return (
    <div
      onPointerMove={(e) => {
        if (reduce || e.pointerType !== "mouse") return
        const r = e.currentTarget.getBoundingClientRect()
        px.set((e.clientX - r.left) / r.width - 0.5)
        py.set((e.clientY - r.top) / r.height - 0.5)
      }}
      onPointerLeave={() => { px.set(0); py.set(0) }}
    >
      <motion.div style={{ rotateX, rotateY, transformPerspective: 1200 }}>{children}</motion.div>
    </div>
  )
}
```

**Press:** `whileHover={{ scale: 1.02 }} whileTap={{ scale: 0.97 }} transition={spring.snap}`. Many buttons need only the tap.

**No React (Astro, plain HTML).** Content stays visible without JavaScript, because only script hides it.

```ts
// reveal-vanilla.ts
import { animate, inView } from "motion"

if (!matchMedia("(prefers-reduced-motion: reduce)").matches) {
  document.querySelectorAll<HTMLElement>("[data-reveal]").forEach((el) => {
    if (el.getBoundingClientRect().top < innerHeight) return // already on screen
    el.style.opacity = "0"
    inView(el, () => {
      animate(el, { opacity: [0, 1], y: [24, 0] }, { duration: 0.6, ease: [0.16, 1, 0.3, 1] })
    }, { amount: 0.2 })
  })
}
```

For a one-time CSS intro, skip the library. Print a spring as CSS with `spring({ keyframes: [0, 1], visualDuration: 0.35, bounce: 0 }).toString()`, which returns a duration and a `linear()` curve [src].

**Stepped, hand-drawn timing.** Use CSS `steps(6)`. Motion's own `ease: steps(6)` on a transform is resampled for the browser and smears: 0, 3, 9, 15, 20 instead of 0, 20, 40 [src]. If it must be Motion, add an `onUpdate` callback, which keeps it in JavaScript and the steps crisp.

## 6. Traps in the package

- **Reduced motion is off by default.** `MotionConfig` starts at `reducedMotion: "never"` [src]. Set `"user"`.
- **`"user"` is partial [src].** It makes x, y, scale, rotate, width, height and position instant. It does not touch `transform` strings, `filter`, `clipPath`, colors, scroll-linked values or `useSpring`. Handle those yourself.
- **Negative viewport margins can hide content forever [src].** With `margin: "0px 0px -15% 0px"`, an element at the very bottom of the page never triggered. Use `amount`. For elements taller than the screen, keep `amount` low or use `"some"`.
- **Old performance advice is out of date.** In v15, x, y, scale, rotate, opacity, filter and clipPath run through the browser's own animation engine. Background color, width, border radius and box shadow run on the main thread [src]. Large blurs are still costly to paint.
- **Server-rendered `initial` hides content until JavaScript runs.** Keep the main headline visible, or use a CSS intro, when first paint matters.
- **v15 changes [src]:** `layout` and `drag` load on demand, so tests need `await preloadFeatures()`. Exiting children become `inert`. SVG values such as `r` and `strokeWidth` are written as styles.
- **Keys drive exits.** `AnimatePresence` stays mounted, and its direct children need stable unique keys. `mode="wait"` takes one child.
- **`layout` stretches children** while size changes. Give text children `layout="position"`, and set `borderRadius` in `style`.
- **Size, gzipped and without React:** `animate` from `motion` 34 kB, from `motion/mini` 4 kB, `m` 7 kB before features [src]. A few fades do not justify the library.

## 7. Cut these on sight

- The same fade-up on every section, or stagger across more than about eight items
- Blur, scale, slide and fade on one element
- Bounce on text, prices, forms or anything serious
- Hover lift on cards that are not clickable
- Loops beside text people are reading
- Scroll hijacking, or an intro that blocks the page or replays on every visit
- Animation on keyboard actions or things done many times a day

## 8. Check before calling it done

1. Record the page and step through frame by frame, or slow it to 10% in DevTools. Stills cannot show timing.
2. The headline is readable and the main button clickable within about 1s.
3. Interrupt everything: hover in and out quickly, click tabs fast, scroll back up mid-reveal.
4. Turn on reduced motion. Nothing travels and nothing is missing.
5. Scroll to the very bottom and jump to an anchor. No blank sections.
6. Test a 390px phone: no hover-only content, no sideways scroll.
7. Remove one animation. If the page is better or the same, leave it out.

Report the five direction lines, what was tested and in which browser, and anything not tested.

## Studying a new reference

Measure, don't guess. In the browser, log `document.getAnimations()` every frame with each target, `effect.getTiming()` and `effect.getKeyframes()`, separately for load, hover and scroll. Motion values driven by JavaScript appear only as inline style changes, so watch those too. Note the lead element, the overlaps and what stays still. Take the principle, never the signature.
