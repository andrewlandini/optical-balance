---
name: optical-balance
description: Balance visual elements by eye, not by math alone. Geometrically centered or equally sized elements often look wrong because the eye judges perceived visual mass, not bounding boxes. Use this skill whenever creating or positioning anything visual — logos, icons, thumbnails, favicons, SVGs, UI components, buttons, slides, diagrams, illustrations — and especially when centering a shape inside a container, sizing different shapes to look equal, placing directional shapes (triangles, arrows, play buttons, chevrons), or vertically centering text or icons. Apply it even when the request just says "center this" or "make a logo/icon" and never mentions anything optical.
---

# Optical Balance

The eye is the final judge of alignment, size, and balance — not the coordinate math. Geometric centering is where you start, never where you stop. Whenever math and perception disagree, adjust until the result reads as balanced, then keep whatever numbers produced that reading.

## Why geometry lies

- Bounding boxes ignore where a shape's mass actually sits. A triangle's bounding-box center is not its centroid, so a "centered" triangle looks off.
- The perceived center of a container sits slightly above its true vertical center, so mathematically centered content tends to look low.
- Equal dimensions do not produce equal perceived size. A circle looks smaller than a square of the same width, and a triangle looks smaller than both, because less of the bounding box is filled with ink.
- Pointed and curved forms appear to fall short of edges that flat forms touch, so shared alignment lines look ragged even when the coordinates match exactly.

## Workflow

1. **Place geometrically first.** Compute the true center or alignment. This is the baseline to adjust from, not the final answer.
2. **Find the visual mass.** Where is the ink concentrated? Which side is heavy? For filled polygons, the centroid is a good proxy — a triangle's centroid sits 1/3 of the way from its base toward its apex, well off the bounding-box center.
3. **Nudge toward balance.** Move the element so its visual mass, not its bounding box, sits at the container's perceived center. Adjust in small steps, roughly 0.5–1% of the container dimension at a time.
4. **Verify by eye** using the tests below.
5. **Record the nudge.** In SVG/CSS/code, leave a comment such as `<!-- optical: raised 3% — upward triangle is bottom-heavy -->` so a future cleanup pass doesn't "fix" the offset back to geometric.

## Adjustment heuristics (starting values — always verify by eye)

- **Directional shape inside a container:** shift away from the heavy side, toward the point, so the centroid lands on the container's center. An upward-pointing triangle in a circle: raise it roughly 2–4% of the circle's diameter. A right-pointing play triangle: shift it right roughly 3–5% of the width. Arrows and chevrons follow the same logic — align the centroid, not the box.
- **Mixed shapes at equal perceived size:** draw circles slightly larger than squares of the "same" size, and triangles larger still. Icon systems formalize this with keyline grids (Material's, for example, uses an 18-unit square but a 20-unit circle inside a 24-unit frame).
- **Overshoot:** let curved and pointed forms cross shared alignment lines slightly — about 1–2% past baselines, cap lines, or container edges — so they appear to stop at the line. Typefaces do this: O and A overshoot the baseline that H sits flush on.
- **Vertically centered text:** mathematically centered text usually reads low because descender space and line-height padding hang below it. Center on cap height instead (for all-caps button labels, center between cap height and baseline), or nudge the text up 2–6% of the container height.
- **Balance weight, not area:** darker, denser, more saturated, or more detailed elements carry more visual weight. A small dark element can balance a large pale one, and whitespace counts as an element too. When a layout feels lopsided despite symmetric measurements, redistribute weight rather than area.
- **Optical margins in layout:** hang punctuation, quotation marks, and bullets slightly outside the text margin; let soft-edged images bleed a touch past hard-edged neighbors so all the edges read as flush.

## Verification tests

- **Squint or blur the output:** blur strips away detail and reveals mass imbalance.
- **Flip the canvas horizontally (and vertically):** imbalance you've gone blind to jumps out in the mirror.
- **Step back:** check the result at thumbnail size and at the final display size — balance must hold at the size it will actually be seen.
- **A/B the nudge:** render the geometric version next to the adjusted one and keep the one that reads centered, not the one with rounder numbers.

## Guardrails

- Keep nudges small. If more than about 5–8% of the container dimension is needed before something reads as balanced, the problem is compositional — wrong shape, wrong proportions, wrong container — so fix that instead of forcing a bigger offset.
- Never present a purely geometric placement of an asymmetric or directional shape as "centered" without checking it optically first.
