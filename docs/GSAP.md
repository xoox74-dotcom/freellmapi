# GSAP reference

A quick reference for [GSAP](https://gsap.com/docs/v3/) (GreenSock Animation Platform), version 3, written for the React 19 + Vite setup in `client/`. GSAP is not a dependency of the project yet. Install it before using anything below.

## Install

```bash
cd client
npm install gsap @gsap/react
```

The `gsap` package includes every plugin (ScrollTrigger, Flip, SplitText, Draggable, MorphSVG and the rest). All of them are free to use, including commercially, so no private registry or token is needed.

```js
import { gsap } from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";
import { useGSAP } from "@gsap/react";

gsap.registerPlugin(ScrollTrigger, useGSAP); // once, at module level
```

## Tweens

A tween animates properties of one or more targets. Targets can be elements, refs, selector strings or plain objects.

| Method | Animates |
| --- | --- |
| `gsap.to(targets, vars)` | from the current values **to** `vars` |
| `gsap.from(targets, vars)` | **from** `vars` to the current values |
| `gsap.fromTo(targets, fromVars, toVars)` | between two explicit states |
| `gsap.set(targets, vars)` | sets values right away (a zero-length tween) |

```js
gsap.to(".card", { x: 100, opacity: 0.5, duration: 1, ease: "power2.out" });
gsap.from(".title", { y: -40, autoAlpha: 0, duration: 0.6 });
gsap.fromTo(".bar", { scaleX: 0 }, { scaleX: 1, transformOrigin: "left center" });
gsap.set(".modal", { autoAlpha: 0 });
```

### Common vars

| Var | Purpose |
| --- | --- |
| `duration` | seconds (default `0.5`) |
| `delay` | seconds before the start |
| `ease` | easing curve, e.g. `"power2.inOut"`, `"back.out(1.7)"`, `"elastic"`, `"none"` |
| `repeat` | number of repeats; `-1` repeats forever |
| `yoyo` | with `repeat`, plays back and forth |
| `stagger` | offset between targets: `0.1` or `{ each: 0.1, from: "center" }` |
| `paused` | creates the tween without playing it |
| `overwrite` | `"auto"` stops conflicting tweens on the same properties |
| `immediateRender` | renders the start state at once (default `true` for `from`/`fromTo`) |
| `onStart`, `onUpdate`, `onComplete`, `onRepeat` | callbacks |

### Transform and CSS shorthands

Use these in place of raw `transform` strings. They are faster and can be combined freely:
`x`, `y` (px), `xPercent`, `yPercent`, `rotation`, `rotationX`, `rotationY`, `scale`, `scaleX`, `scaleY`, `skewX`, `skewY`, `transformOrigin`.

`autoAlpha` animates `opacity` and sets `visibility: hidden` at `0`, so faded-out elements stop receiving clicks. Any other CSS property can be animated in camelCase (`backgroundColor`, `borderRadius`), and so can CSS variables (`"--accent": "#f00"`).

### Relative and function values

```js
gsap.to(".box", { x: "+=50", rotation: "-=90" });           // relative to the current value
gsap.to(".dot", { y: (i, el) => i * 20 });                    // per-target value
gsap.to(".dot", { x: "random(-100, 100, 5)" });               // random, snapped to 5
```

## Controlling playback

Every tween and timeline returns an instance with these methods:

```js
const tween = gsap.to(".box", { x: 200, paused: true });

tween.play();
tween.pause();
tween.reverse();
tween.restart();
tween.seek(0.5);          // jump to 0.5 s
tween.progress(0.25);     // jump to 25 %
tween.timeScale(2);       // play at double speed
tween.kill();             // stop and release it
```

Other helpers: `gsap.killTweensOf(targets)`, `gsap.getProperty(el, "x")`, `gsap.isTweening(el)`.

## Timelines

A timeline puts tweens in sequence, and it can be controlled as a single unit.

```js
const tl = gsap.timeline({
  defaults: { duration: 0.5, ease: "power2.out" },
  repeat: 0,
  paused: false,
});

tl.from(".logo", { y: -30, autoAlpha: 0 })
  .from(".nav a", { y: -10, autoAlpha: 0, stagger: 0.05 })
  .to(".hero", { scale: 1.05 }, "<")         // starts with the previous tween
  .addLabel("cta")
  .from(".cta", { autoAlpha: 0 }, "cta+=0.2");
```

### Position parameter

The third argument says where the tween goes in the timeline.

| Value | Placement |
| --- | --- |
| *(omitted)* | at the end of the timeline |
| `1` | at 1 s, an absolute time |
| `"+=0.5"` / `"-=0.5"` | 0.5 s after the end / overlapping the end by 0.5 s |
| `"<"` / `">"` | at the start / end of the previous tween |
| `"<0.2"` | 0.2 s after the start of the previous tween |
| `"label"` / `"label+=1"` | at a label, optionally offset |

## Easing

The ease families are `power1`–`power4`, `sine`, `expo`, `circ`, `back`, `elastic`, `bounce`, `steps(n)` and `none` (linear). Each takes `.in`, `.out` or `.inOut`. The default is `"power1.out"`. Use `gsap.defaults({ ease: "power2.out", duration: 0.6 })` to change the defaults for the whole app.

## React: `useGSAP`

Use the `useGSAP` hook instead of `useEffect`. Everything it creates is reverted when the component unmounts, which avoids duplicate animations under React 19 Strict Mode.

```jsx
import { useRef } from "react";
import { gsap } from "gsap";
import { useGSAP } from "@gsap/react";

export function Panel() {
  const container = useRef(null);

  useGSAP(
    () => {
      // Selector strings are scoped to `container`
      gsap.from(".item", { y: 20, autoAlpha: 0, stagger: 0.08 });
    },
    { scope: container }
  );

  return (
    <div ref={container}>
      <div className="item">One</div>
      <div className="item">Two</div>
    </div>
  );
}
```

### Dependencies and re-running

```jsx
useGSAP(() => {
  gsap.to(".bar", { width: `${percent}%` });
}, { scope: container, dependencies: [percent], revertOnUpdate: false });
```

With `revertOnUpdate: true`, every animation is reverted before the hook runs again.

### Event handlers

Animations created later, for example in a click handler, are not cleaned up automatically. Wrap them with `contextSafe`:

```jsx
const { contextSafe } = useGSAP({ scope: container });

const onClick = contextSafe(() => {
  gsap.to(".item", { rotation: "+=360" });
});
```

### Responsive animations

`gsap.matchMedia()` runs setup code only while a media query matches and reverts it when the query stops matching. Use it to respect reduced-motion settings as well:

```js
const mm = gsap.matchMedia();

mm.add(
  {
    isDesktop: "(min-width: 800px)",
    reduceMotion: "(prefers-reduced-motion: reduce)",
  },
  (ctx) => {
    const { isDesktop, reduceMotion } = ctx.conditions;
    gsap.from(".hero", {
      x: isDesktop ? -200 : 0,
      autoAlpha: 0,
      duration: reduceMotion ? 0 : 1,
    });
  }
);
```

Outside React, `gsap.context(() => { ... }, scopeEl)` gives the same scoping and cleanup: call `ctx.revert()` when you are done.

## ScrollTrigger

ScrollTrigger links an animation to the scroll position.

```js
gsap.to(".panel", {
  x: 400,
  scrollTrigger: {
    trigger: ".panel",
    start: "top 80%",     // trigger's top meets 80 % down the viewport
    end: "bottom 20%",
    scrub: true,          // ties progress to the scrollbar; a number adds smoothing in seconds
    pin: false,
    markers: false,       // set true while debugging
    toggleActions: "play none none reverse", // onEnter onLeave onEnterBack onLeaveBack
  },
});
```

Pinning a section with a timeline:

```js
const tl = gsap.timeline({
  scrollTrigger: { trigger: ".story", start: "top top", end: "+=2000", scrub: 1, pin: true },
});
tl.to(".slide-1", { autoAlpha: 0 }).from(".slide-2", { autoAlpha: 0 });
```

Notes:

- Call `ScrollTrigger.refresh()` after content changes height, for example when data or images finish loading.
- Create triggers in the order they appear on the page, or set `refreshPriority`.
- Inside a scrolling container, set `scroller: ".my-scroller"`.
- `ScrollTrigger.batch(".card", { onEnter: els => gsap.from(els, { autoAlpha: 0, stagger: 0.1 }) })` animates many elements efficiently.

## Other useful plugins

| Plugin | Use |
| --- | --- |
| `Flip` | animates layout changes: `const s = Flip.getState(els)`, change the DOM, then `Flip.from(s, { duration: 0.5 })` |
| `SplitText` | splits text into chars, words or lines for staggered reveals |
| `Draggable` (+ `InertiaPlugin`) | drag, spin and throw interactions |
| `ScrollToPlugin` | `gsap.to(window, { scrollTo: "#section" })` |
| `MotionPathPlugin` | moves an element along an SVG path |
| `DrawSVGPlugin` | animates SVG strokes being drawn |
| `Observer` | normalized wheel, touch and pointer events |

Register each plugin with `gsap.registerPlugin(...)` before using it.

## Utilities

```js
gsap.utils.toArray(".item");            // selector/NodeList -> array
gsap.utils.clamp(0, 100, value);
gsap.utils.mapRange(0, 1, 0, 360, p);
gsap.utils.interpolate("#000", "#fff", 0.5);
gsap.utils.random(0, 10, 1);
gsap.utils.wrap(0, 5, index);
gsap.utils.snap(10, value);
gsap.quickTo(el, "x", { duration: 0.3 }); // fast setter for pointer-follow effects
gsap.ticker.add(fn);                      // runs fn on every animation frame
```

## Performance and accessibility

- Animate transforms (`x`, `y`, `scale`, `rotation`) and `opacity`. Avoid `top`, `left`, `width` and `height` where you can.
- Use `autoAlpha` instead of `opacity` for elements that should stop receiving clicks when hidden.
- For pointer-driven updates, prefer `gsap.quickTo` / `gsap.quickSetter` over creating a new tween on every event.
- Respect `prefers-reduced-motion` with `gsap.matchMedia()` (see above).
- Kill or revert animations on unmount. `useGSAP` does this for you.
- Leave `markers: true` out of production code.

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| Animation runs twice in development | the tween was created in `useEffect` under Strict Mode; use `useGSAP` |
| Selector matches nothing | missing `scope`, or the element is not mounted yet |
| Elements flash before a `from()` tween | set the start state in CSS (`visibility: hidden`) and animate `autoAlpha` |
| ScrollTrigger start/end positions are off | layout changed after setup; call `ScrollTrigger.refresh()` |
| A plugin is "not defined" or does nothing | the plugin was not registered with `gsap.registerPlugin` |

## Links

- Documentation: <https://gsap.com/docs/v3/>
- React guide: <https://gsap.com/resources/React/>
- ScrollTrigger: <https://gsap.com/docs/v3/Plugins/ScrollTrigger/>
- Easing visualizer: <https://gsap.com/docs/v3/Eases>
