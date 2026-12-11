# Page transition

**Goal:** navigation that cross-fades instead of flashing white.
**Produces:** View Transitions API with a no-op fallback and no flash of unstyled content.

## Prompt

Add a page transition to a [framework] app using the View Transitions API.
Requirements:
- Use document.startViewTransition where available, guarded by 'startViewTransition' in document.
- Where unsupported: navigate immediately, no polyfill, no synthetic overlay.
- 200ms out, 250ms in, ease-out. Short enough to feel instant.
- Assign view-transition-name only to the page container, not to individual cards.
- prefers-reduced-motion: reduce - skip the transition entirely and navigate.
- Ensure the new page's data is fetched before the transition starts, or the transition will animate an empty state.

## Constraints that make it shippable

- Transition duration above 300ms makes a fast site feel slow. This effect is about removing the flash, not adding drama.
- Do not name more than a handful of elements; each name costs a snapshot.
- Test with the CPU throttled 4x. Snapshotting is not free on low-end devices.

## What usually goes wrong

Starting the transition before data resolves, producing a cross-fade between a skeleton and the content.