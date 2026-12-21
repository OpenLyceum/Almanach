---
title: RadialGradient
description: A paint type for circular color gradients between two circles, usable anywhere a Node accepts a fill or stroke.
category: api
library: scenery
tags: [scenery, RadialGradient, gradient, paint, fill, stroke]
status: verified
related:
  - /api/scenery/color
  - /api/scenery/linear-gradient
  - /api/scenery/node
prerequisites:
  - /api/scenery/color
sourceRefs:
  - https://www.npmjs.com/package/scenerystack
---

# RadialGradient

`RadialGradient` (from `scenerystack/scenery`) is a paint type — assignable to a Node's `fill` or `stroke` just like [`Color`](/api/scenery/color) or [`LinearGradient`](/api/scenery/linear-gradient) — that renders a gradient between two circles (a start circle at ratio 0 and an end circle at ratio 1), matching the CSS/SVG/Canvas notion of a radial gradient. It extends the same abstract `Gradient` base class `LinearGradient` does, so color stops work identically.

```ts
import { Circle, RadialGradient } from 'scenerystack/scenery';

// Start circle: center (0,0), radius 0 (a point). End circle: center (0,0), radius 20.
const gradient = new RadialGradient( 0, 0, 0, 0, 0, 20 )
  .addColorStop( 0, 'white' )
  .addColorStop( 1, 'steelblue' );

const sphere = new Circle( 20, { fill: gradient } );
```

<SceneryDemo demo="radial-gradient" />

## Constructor

`new RadialGradient( x0, y0, r0, x1, y1, r1 )` — the start circle's center and radius (ratio 0), then the end circle's center and radius (ratio 1), all in the Node's local coordinate frame. A common "spherical" look uses the same center for both circles with `r0` near `0` and `r1` matching the shape's radius, as above; offsetting the start circle's center instead produces a highlight-style radial gradient.

## Color stops

`addColorStop( ratio, color )` is inherited from the same `Gradient` base class [`LinearGradient`](/api/scenery/linear-gradient) uses — stops must be added in non-decreasing `ratio` order, and `color` accepts `null`, a CSS string, a [`Color`](/api/scenery/color), or a `Property` resolving to one of those.

::: tip Safari collapses offset centers to their midpoint
On Safari, scenery works around a browser gradient-rendering bug by moving both circles' centers to the midpoint of the two centers you passed. Concentric gradients (same center for both circles) are unaffected, but an offset "highlight-style" gradient renders as concentric on Safari — keep that in mind if the offset matters visually.
:::
