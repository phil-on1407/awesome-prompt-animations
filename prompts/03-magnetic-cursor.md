# Magnetic cursor

**Goal:** an element that leans toward the pointer, the effect every agency site has.
**Produces:** pointer-tracking transform bounded to a few pixels, with touch and reduced-motion handled.

## Prompt

Make a button that attracts slightly toward the cursor when the pointer is near it.
Requirements:
- On pointermove within 60px of the element, translate it toward the pointer by at most 8px, plus a 2 degree tilt.
- Interpolate with requestAnimationFrame; the element must return to rest within 250ms after the pointer leaves.
- Use matchMedia('(hover: hover) and (pointer: fine)') - do nothing at all on touch devices.
- prefers-reduced-motion: reduce - no movement.
- Do not move focusable content such that its clickable area shifts away from the cursor.
- Return a single [framework] component and the CSS.

## Constraints that make it shippable

- 8px is enough. Larger values make text hard to click.
- The element must not move between mousedown and click, or taps get lost.
- rAF, not event-driven transforms, or it stutters on trackpads.

## What usually goes wrong

Applying it to every card on the page. This is a single hero CTA effect; used everywhere it reads as noise.