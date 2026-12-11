# SVG line draw

**Goal:** a path that draws itself as the user scrolls through the section.
**Produces:** stroke-dasharray driven by scroll progress, with a static fallback.

## Prompt

Animate an SVG path so it appears to be drawn as the user scrolls through its section.
Requirements:
- Compute scroll progress for the section (0 to 1) with IntersectionObserver plus a passive scroll handler, throttled with requestAnimationFrame.
- Set stroke-dasharray to the path length and drive stroke-dashoffset from progress.
- Path length must be measured at runtime with getTotalLength(), not hard-coded.
- prefers-reduced-motion: reduce - render the path fully drawn, no listener attached.
- The SVG must scale responsively with viewBox and preserveAspectRatio, and must not cause layout shift.
- Return the component and note where to place the path data.

## Constraints that make it shippable

- Hard-coded dash lengths are the number one cause of "it draws twice" bugs.
- Detach the scroll listener when the section is out of view.
- The drawn path is decoration: it must not be the only carrier of meaning.

## What usually goes wrong

Animating on mount instead of on scroll, which makes it a one-off flourish nobody sees.