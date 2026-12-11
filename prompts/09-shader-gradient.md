# Shader gradient

**Goal:** a slow-moving gradient background that does not melt the battery.
**Produces:** low-resolution canvas shader scaled up by CSS, with a static fallback.

## Prompt

Create an animated gradient background using a fragment shader on a full-width canvas.
Requirements:
- Render at 0.5 device pixel ratio and scale up with CSS; the blur hides the low resolution.
- Animate one uniform over time at a period of 12 to 20 seconds; no per-pixel noise that changes every frame.
- Pause the render loop when the canvas is out of view (IntersectionObserver) and when document.hidden is true.
- Cap to 30fps.
- prefers-reduced-motion: reduce, or WebGL unavailable - render a static CSS gradient with the same palette.
- Always render the CSS gradient underneath the canvas so there is never a black flash.
- Return a self-contained component.

## Constraints that make it shippable

- Half resolution plus a blur is the difference between 3ms and 14ms per frame.
- Never leave a shader running off-screen; that is the single biggest battery complaint.
- The fallback must look like a deliberate design, not a grey box.

## What usually goes wrong

Running at full resolution on a 6.7 inch screen with 3x DPR, which is a 4x cost for a difference nobody can see.