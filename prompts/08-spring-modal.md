# Spring modal

**Goal:** a dialog that appears with physical weight instead of a linear fade.
**Produces:** spring-based scale and translate, correct focus handling, reduced-motion path.

## Prompt

Build an accessible modal that enters with a spring animation.
Requirements:
- Start at scale(0.96) and translateY(8px), settle to scale(1) translateY(0) with a spring: stiffness 320, damping 30, mass 0.9. Use Motion or a spring solver, not a CSS duration.
- Backdrop fades 0 to 0.5 opacity over 180ms.
- Focus moves to the dialog on open and returns to the trigger on close. Escape closes. Focus is trapped.
- prefers-reduced-motion: reduce - no spring, instant appearance.
- Unmount must not animate the content away abruptly; fade out over 120ms.
- Return a [framework] component with the animation and the a11y behaviour.

## Constraints that make it shippable

- Springs on modals feel right; springs on page transitions feel broken. Context matters.
- The a11y behaviour is the harder half. Ask for it explicitly or you get a div.
- Transform and opacity only; animating width or height in a dialog causes reflow mid-animation.

## What usually goes wrong

Spring parameters copied from a hero animation, which are far too bouncy for a dialog.