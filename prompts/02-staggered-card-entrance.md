# Staggered card entrance

**Goal:** a grid of cards that enters with a believable cascade, not a uniform fade.
**Produces:** CSS-only stagger using nth-child or animation-delay with a capped total duration.

## Prompt

Build a responsive grid of cards that animates in when the section enters the viewport.
Requirements:
- Each card: translateY(12px) to 0, opacity 0 to 1, duration 400ms, easing cubic-bezier(0.22, 1, 0.36, 1).
- Stagger: 60ms between cards, but cap the total cascade at 600ms regardless of card count.
- Trigger once, using IntersectionObserver at threshold 0.15. Never re-trigger on scroll back.
- prefers-reduced-motion: reduce - show all cards immediately, no transform.
- No layout shift: cards occupy their final space before animation starts.
- Output the CSS and the observer in [framework], plus a comment explaining how to change the stagger step.

## Constraints that make it shippable

- The 600ms cap is the whole trick. Twenty cards at 60ms each is a 1.2s wait, and it feels broken.
- Cards below the fold should not animate on load; they animate when seen.
- Never animate from display:none.

## What usually goes wrong

Uncapped delays, or staggering by index over an unknown list length. Cap by time, not by count.