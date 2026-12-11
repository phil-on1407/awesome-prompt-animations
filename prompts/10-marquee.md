# Marquee with intent

**Goal:** an infinite horizontal strip that behaves like a product, not a gimmick.
**Produces:** CSS-only infinite scroll with pause and reduced-motion handling.

## Prompt

Build an infinite horizontal marquee of logos.
Requirements:
- Duplicate the content once and translate by exactly -50% over 30s, linear, infinite. The seam must be invisible.
- Pause on hover and on focus within, using animation-play-state.
- prefers-reduced-motion: reduce - replace with a static wrapped flex row, no animation.
- The track must not be selectable, but links inside it must remain keyboard reachable.
- No JavaScript.
- Return the markup and CSS, with the duplication done in the template.

## Constraints that make it shippable

- Linear easing only. Any other curve makes the loop visibly stutter at the seam.
- Duplicate in markup, not by cloning nodes, so it works without JS.
- One marquee per page. Two competing movements is the fastest way to make a page feel cheap.

## What usually goes wrong

Translating by 100% instead of 50% after duplication, which leaves a gap that only appears after the first loop.