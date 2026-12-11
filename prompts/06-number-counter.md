# Number counter

**Goal:** statistics that count up once when they enter view.
**Produces:** requestAnimationFrame counter with easing, screen-reader-safe final value.

## Prompt

Build a stat component that counts from 0 to a target number the first time it is visible.
Requirements:
- Duration 1200ms, ease-out cubic. Use requestAnimationFrame, not setInterval.
- Render the final value in the DOM from the start for assistive tech, and mark the animated span aria-hidden, or use aria-live="off".
- Support a suffix and a decimal place count, formatted with Intl.NumberFormat.
- Trigger once with IntersectionObserver at 0.5; disconnect after firing.
- prefers-reduced-motion: reduce - set the final value immediately.
- Return a [framework] component accepting value, suffix and decimals.

## Constraints that make it shippable

- Counters that re-run every time you scroll back are a known annoyance.
- Numbers that change while being read by a screen reader are worse than no animation.
- Reserve width with font-variant-numeric: tabular-nums to avoid reflow during the count.

## What usually goes wrong

Animating the text content directly, which causes the element to resize each frame and jitters the layout.