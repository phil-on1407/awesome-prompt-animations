# Tilt card

**Goal:** pointer-driven 3D tilt that stays legible.
**Produces:** rotateX/rotateY bounded to a few degrees, with perspective set on the parent.

## Prompt

Add a subtle 3D tilt to a card that follows the pointer.
Requirements:
- Perspective 800px on the wrapper, rotateX and rotateY on the inner element, capped at 6 degrees.
- Map pointer position to rotation with linear interpolation; reset to 0 on pointerleave over 300ms.
- Disable on touch and on matchMedia('(hover: hover) and (pointer: fine)') === false.
- prefers-reduced-motion: reduce - no transform at all.
- Add a controlled glare: a radial-gradient overlay whose position follows the pointer at 8% opacity maximum.
- Text inside must stay at full contrast; do not animate the text layer.
- Return a [framework] component.

## Constraints that make it shippable

- 6 degrees is the readability ceiling. At 12 degrees the text starts to look blurry.
- The glare is where the effect sells itself; the rotation alone looks cheap.
- Separate the transform layer from the text layer so text is never resampled.

## What usually goes wrong

Applying perspective on the same element that rotates, which produces a distorted, non-uniform result.