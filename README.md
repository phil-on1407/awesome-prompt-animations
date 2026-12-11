# Awesome Prompt Animations

> Prompts, libraries and references for building websites with motion that people actually remember.

Most "awesome animation" lists are inventories of libraries. This one starts one step earlier: **what you ask for**, then **what you build it with**. A prompt that produces a generic fade-in is worth nothing; a prompt that specifies easing, stagger, reduced-motion behaviour and performance budget is worth keeping.

**Two rules for everything here:** motion must respect `prefers-reduced-motion`, and it must not cost you Core Web Vitals. An effect that shifts layout or blocks the main thread is a bug, not a design.

**Live demo of all twelve effects:** https://phil-on1407.github.io/awesome-prompt-animations/

- [Prompt recipes](#prompt-recipes) — copy-paste prompts, in [`prompts/`](prompts/)
- [Prompt libraries](#prompt-libraries-ai-assisted-ui-work)
- [Libraries by category](#css-animation-libraries)
- [Tools & generators](#tools--generators-not-repositories)
- [Learning](#learning--references)
- [Contributing](#contributing)

## Prompt recipes

The part you cannot get from a library README. Each file is a single prompt you can paste into any capable model, plus the constraints that make the output shippable.

| Prompt | What it produces |
|---|---|
| [Scroll-linked hero](prompts/01-scroll-linked-hero.md) | Hero that responds to scroll position without hijacking the scroll |
| [Staggered card entrance](prompts/02-staggered-card-entrance.md) | Grid reveal with a believable delay curve |
| [Magnetic cursor](prompts/03-magnetic-cursor.md) | Pointer attraction that does not break on touch |
| [Text mask reveal](prompts/04-text-mask-reveal.md) | Line-by-line clip reveal on headings |
| [SVG line draw](prompts/05-svg-line-draw.md) | Path drawing tied to scroll progress |
| [Number counter](prompts/06-number-counter.md) | Stats that count up once, on view |
| [Page transition](prompts/07-page-transition.md) | View Transitions API with a graceful fallback |
| [Spring modal](prompts/08-spring-modal.md) | Dialog that feels physical, not linear |
| [Shader gradient](prompts/09-shader-gradient.md) | Animated gradient background with a static fallback |
| [Marquee with intent](prompts/10-marquee.md) | Infinite scroll strip that pauses on hover and on reduced motion |
| [Tilt card](prompts/11-tilt-card.md) | 3D tilt bounded so text stays readable |
| [Skeleton shimmer](prompts/12-skeleton-shimmer.md) | Loading state that communicates progress honestly |

Each prompt ends with the same non-negotiables: reduced-motion path, no layout shift, 60fps target, and no animation on the critical path of first paint.

## Prompt libraries (AI-assisted UI work)

- **[awesome-chatgpt-prompts](https://github.com/f/prompts.chat)** — The big general-purpose prompt collection. Not animation-specific — useful as a baseline, not a solution. · ★ 179.8k
- **[Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide)** — Papers and techniques for writing prompts that actually constrain the model. · ★ 80.7k
- **[awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules)** — Rules files that steer an AI editor toward consistent code style — the closest thing to a 'house style' for generated UI. · ★ 41.2k

## CSS animation libraries

- **[animate.css](https://github.com/animate-css/animate.css)** — The classic. Drop-in classes, still the fastest way to get a preset entrance. · ★ 83.1k
- **[Hover](https://github.com/IanLunn/Hover)** — Hover effect collection — links, buttons, images. Old but still copied everywhere. · ★ 29.4k
- **[tailwindcss-motion](https://github.com/romboHQ/tailwindcss-motion)** — Tailwind plugin with a natural-language-ish syntax for motion. · ★ 3.3k
- **[tailwindcss-animate](https://github.com/jamiebuilds/tailwindcss-animate)** — Smaller Tailwind plugin built on animate.css semantics. · ★ 3k

## Scroll & parallax

- **[aos](https://github.com/michalsnik/aos)** — Animate on scroll with data attributes. Lowest effort for a marketing page. · ★ 28k
- **[locomotive-scroll](https://github.com/locomotivemtl/locomotive-scroll)** — Scroll hijacking done the polished way — the 'agency site' feel. · ★ 8.9k
- **[lenis](https://github.com/darkroomengineering/lenis)** — Smooth scroll as a primitive, not a framework. Pairs with any animation library. · ★ 17.7k
- **[parallax](https://github.com/wagerfield/parallax)** — Device-orientation parallax engine. Niche, but nothing else does it as simply. · ★ 16.6k
- **[ScrollTrigger](https://github.com/terwanerik/ScrollTrigger)** — Lets elements react to scroll position without a framework. · ★ 4k
- **[scrollreveal](https://github.com/jlmakes/scrollreveal)** — Reveal elements as they enter the viewport. · ★ 22.5k

## Text & typography effects

- **[typed.js](https://github.com/mattboldt/typed.js)** — Typewriter effect. Dated in some contexts, still the reference implementation. · ★ 16.3k
- **[SplitType](https://github.com/lukePeavey/SplitType)** — Splits text into lines, words and characters so you can animate each one. · ★ 739
- **[vivus](https://github.com/maxwellito/vivus)** — Draws SVG line art as if it were being sketched. · ★ 15.5k

## SVG

- **[svg.js](https://github.com/svgdotjs/svg.js)** — Manipulate and animate SVG without a framework. · ★ 12k

## WebGL, 3D & shaders

- **[three.js](https://github.com/mrdoob/three.js)** — The default for 3D on the web. Enormous ecosystem. · ★ 120.9k
- **[react-three-fiber](https://github.com/pmndrs/react-three-fiber)** — Three.js as React components. The way most modern React 3D sites are built. · ★ 34.3k
- **[Babylon.js](https://github.com/BabylonJS/Babylon.js)** — Batteries-included 3D engine — heavier, more built in than Three. · ★ 26.6k
- **[pixijs](https://github.com/pixijs/pixijs)** — 2D WebGL renderer, fast and battle-tested for interactive scenes. · ★ 49.1k

## Particles & playful effects

- **[tsparticles](https://github.com/tsparticles/tsparticles)** — Configurable particle systems as a component. · ★ 9.2k
- **[canvas-confetti](https://github.com/catdad/canvas-confetti)** — Confetti that does not tank the frame rate. · ★ 12.9k
- **[cursor-effects](https://github.com/tholman/cursor-effects)** — Cursor trails and old-school effects, modern implementations. · ★ 4.1k
- **[vanilla-tilt.js](https://github.com/micku7zu/vanilla-tilt.js)** — 3D tilt on hover, no dependencies. · ★ 4k

## JavaScript animation engines

- **[anime](https://github.com/juliangarnier/anime)** — Timeline-based engine, tiny, works with CSS, SVG and JS objects. · ★ 75.7k
- **[GSAP](https://github.com/greensock/GSAP)** — Industry standard for complex timelines and scroll-linked sequences. Note the licence terms for commercial plugins. · ★ 32.1k
- **[motion](https://github.com/motiondivision/motion)** — The library formerly known as Framer Motion. Now framework-agnostic. · ★ 36.3k
- **[popmotion](https://github.com/Popmotion/popmotion)** — Low-level physics and tweening primitives. · ★ 20.2k
- **[theatre](https://github.com/theatre-js/theatre)** — Visual motion editor that exports to your app — closest thing to an animation timeline for the web. · ★ 13.3k
- **[auto-animate](https://github.com/formkit/auto-animate)** — One line to animate list insert/remove. Zero config. · ★ 14k

## React / component kits

- **[react-bits](https://github.com/DavidHDev/react-bits)** — Large library of animated components — backgrounds, text effects, cards. · ★ 54k
- **[magicui](https://github.com/magicuidesign/magicui)** — Animated components meant to be copied into your codebase, not installed. · ★ 24.2k
- **[motion-primitives](https://github.com/ibelick/motion-primitives)** — Motion primitives built on Motion, designed to be edited in place. · ★ 7.2k
- **[react-spring](https://github.com/pmndrs/react-spring)** — Spring physics for React. The feel that CSS cannot imitate. · ★ 29.4k

## Vector & Lottie pipelines

- **[lottie-web](https://github.com/airbnb/lottie-web)** — Plays After Effects animations exported as JSON. The standard for designed motion. · ★ 32.9k
- **[dotlottie-web](https://github.com/LottieFiles/dotlottie-web)** — Newer Lottie/dotLottie player in Rust + WASM. Smaller and faster than lottie-web. · ★ 978
- **[rive-wasm](https://github.com/rive-app/rive-wasm)** — Rive runtime — interactive, state-machine-driven animation instead of pre-rendered video. · ★ 1.1k

## Video & programmatic motion

- **[remotion](https://github.com/remotion-dev/remotion)** — Write video in React. Useful when the 'animation' is actually a rendered clip. · ★ 79k

## Tools & generators (not repositories)

[easings.net](https://easings.net) — the reference for easing curves, with the CSS to copy.
[cubic-bezier.com](https://cubic-bezier.com) — visual bezier editor.
[animista.net](https://animista.net) — generate CSS keyframes and copy the class.
[keyframes.app](https://keyframes.app) — timeline UI for box-shadow, colors, transforms.
[lottiefiles.com](https://www.lottiefiles.com) — marketplace of ready Lottie files.
[rive.app](https://rive.app) — author interactive animation with state machines.
[svgator.com](https://www.svgator.com) — SVG animation editor with a timeline.

## Learning & references

[MDN: Using CSS animations](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_animations/Using_CSS_animations) — start here, not on a library.
[MDN: prefers-reduced-motion](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion) — required reading before you ship any motion.
[web.dev: Learn CSS — animations](https://web.dev/learn/css/animations) — solid, free, no fluff.
[caniuse](https://caniuse.com) — check `view-transition`, `scroll-timeline` and `@starting-style` before promising them.

## Contributing

One pull request, one entry. Requirements:

1. The project is maintained — a commit in the last 12 months, or a clear reason why not.
2. The link works and points to the canonical source.
3. The description says what it is for, not how great it is. No "revolutionary", no "seamless".
4. New categories need at least three entries to justify existing.

Prompts are equally welcome: open a PR to `prompts/` with the prompt, the constraints, and a one-line note on what failed when you tried it without the constraints.

## Licence

List content: CC0. Prompt text: CC0. The linked projects keep their own licences.

---

*Star counts are approximate and were captured in December 2026. They are here as a rough signal of adoption, not as a ranking.*
