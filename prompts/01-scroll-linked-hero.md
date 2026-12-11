# Scroll-linked hero

**Goal:** a hero section that visibly responds to scroll without hijacking the scrollbar.
**Produces:** CSS scroll-driven animation where supported, with an IntersectionObserver fallback.

## Prompt

Build a hero section whose headline and background move at different speeds as the user scrolls.
Requirements:
- Use CSS scroll-driven animations (animation-timeline: view()) and feature-detect with @supports.
- Fallback for browsers without support: keep the hero static. No JavaScript scroll listener, no parallax library.
- Movement range: headline translates at most 40px, background at most 80px, over the full scroll of the hero.
- Add a subtle opacity fade from 1 to 0.85, never to 0.
- Respect prefers-reduced-motion: reduce - in that case render the hero completely static.
- Total CLS must be 0: reserve the space, never animate height, top or margin.
- Give me the component in [framework], self-contained, with the CSS in a single style block.

## Constraints that make it shippable

- Only transform and opacity. Anything else runs on the main thread or triggers layout.
- Cap the movement. A hero that travels 400px reads as broken, not premium.
- The static fallback is not a failure state; most users on older browsers will never know.

## What usually goes wrong

Models reach for a scroll listener and a lerp. That works, but it runs on every scroll event and drops frames on mid-range Android. Ask for the CSS timeline first.