# Text mask reveal

**Goal:** headline lines revealed by a moving mask, the effect used on editorial sites.
**Produces:** per-line clip reveal using overflow hidden wrappers and transform only.

## Prompt

Animate a multi-line headline so each line slides up from behind a mask as it enters view.
Requirements:
- Wrap each line in a container with overflow: hidden and padding-bottom: 0.1em to avoid descender clipping.
- Each line's inner span starts at translateY(100%) and animates to 0, 700ms, cubic-bezier(0.16, 1, 0.3, 1).
- Stagger lines by 90ms, triggered when the headline is 20% visible.
- Text must be real selectable text, not an image, and must be readable before the animation starts for screen readers.
- prefers-reduced-motion: reduce - no transform, lines are simply visible.
- Provide the [framework] markup and CSS.

## Constraints that make it shippable

- Descenders (g, p, y) get clipped constantly. The padding is not optional.
- Screen readers must see the text immediately. Do not hide it with visibility or opacity for the sake of the animation.
- Animate transform, never line-height or font-size.

## What usually goes wrong

Splitting text in JavaScript at runtime. If the line count changes at other breakpoints the reveal breaks; prefer explicit per-line markup.