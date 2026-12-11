# Skeleton shimmer

**Goal:** a loading placeholder that communicates activity without pretending to be content.
**Produces:** CSS gradient sweep that respects reduced motion and stops when data arrives.

## Prompt

Build a skeleton loading state for a card list.
Requirements:
- Background: linear-gradient sweep from 90deg, moving over 1.6s, infinite. Use background-position, not transform, on the gradient element itself.
- Skeleton dimensions must match the loaded content exactly to prevent layout shift on swap.
- prefers-reduced-motion: reduce - static neutral blocks, no sweep. A pulsing opacity is acceptable but optional.
- Stop the animation when the real content mounts; do not leave hidden skeletons animating.
- Announce loading with aria-busy and a single visually hidden status, not per-card.
- Return the CSS and the [framework] conditional rendering.

## Constraints that make it shippable

- Matching dimensions is the whole point. A skeleton that is 40px shorter than the content is worse than a spinner.
- One announcement for the list, not twelve.
- Hidden animated elements still consume compositor time.

## What usually goes wrong

Animating transform on a full-width gradient, which repaints the whole card instead of compositing one layer.