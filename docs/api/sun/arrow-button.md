---
title: ArrowButton
description: A small rectangular push button whose content is an arrow, with built-in press-and-hold repeat firing.
category: api
library: sun
tags: [sun, ArrowButton, button]
status: complete
related:
  - /api/sun/rectangular-push-button
  - /api/sun/rectangular-button
  - /api/sun/number-spinner
prerequisites:
  - /api/axon/boolean-property
sourceRefs:
  - https://www.npmjs.com/package/scenerystack
---

# ArrowButton

`ArrowButton` (from `scenerystack/sun`) is a thin subclass of [`RectangularPushButton`](/api/sun/rectangular-push-button) whose `content` is generated for you: a triangular arrow pointing `'up'`, `'down'`, `'left'`, or `'right'`. It's the button [`NumberSpinner`](/api/sun/number-spinner) uses internally for its increment/decrement controls, and it's a reasonable choice any time you need a standalone "step" control with an arrow glyph rather than building your own `Path` and wiring it into `RectangularPushButton` yourself.

```ts
import { ArrowButton } from 'scenerystack/sun';
import { NumberProperty } from 'scenerystack/axon';
import { Range } from 'scenerystack/dot';

const range = new Range( 0, 20 );
const valueProperty = new NumberProperty( 10, { range: range } );

const decrementButton = new ArrowButton( 'left', () => {
  valueProperty.value = Math.max( range.min, valueProperty.value - 1 );
} );
const incrementButton = new ArrowButton( 'right', () => {
  valueProperty.value = Math.min( range.max, valueProperty.value + 1 );
} );
```

The constructor takes the direction and the fire callback directly (not through a `listener` option — `ArrowButton` sets `options.listener` internally, so `content` and `listener` are omitted from `ArrowButtonOptions`). Unlike a plain `RectangularPushButton`, `ArrowButton` enables `fireOnHold` by default, so press-and-hold repeats the action automatically.

<SceneryDemo demo="arrow-button" />

## Options

`ArrowButtonOptions` combines its own arrow-drawing options with `RectangularPushButtonOptions` (minus `content`/`listener`, which `ArrowButton` supplies):

| Option | Default | Effect |
| --- | --- | --- |
| `arrowHeight` | `20` | Arrow size from tip to base |
| `arrowWidth` | `20 * √3 / 2` (≈ 17.3) | Width of the arrow's base — computed from the default height, so it does *not* follow a custom `arrowHeight` |
| `arrowFill` / `arrowStroke` / `arrowLineWidth` | `'black'` / `null` / `1` | Styling of the arrow `Path` |
| `numberOfArrows` | `1` | Draws several overlapping arrows (a ">>" fast-forward look) instead of one |
| `arrowSpacing` | `-10` (minus half the default height) | Offset between stacked arrows when `numberOfArrows > 1` |
| `fireOnHold` | `true` | Press-and-hold repeat firing is on by default (opposite of `RectangularPushButton`) |
| `fireOnHoldDelay` / `fireOnHoldInterval` | `400` / `100` | Timing (ms) for the repeat firing |
| `cornerRadius` | `4` | Same as the `RectangularButton` default |
| `baseColor` | `'white'` | White button background rather than the default rectangular-button color |
| `touchAreaXDilation` / `touchAreaYDilation` | `7` / `7` | Expand the touch hit area beyond the small visual button |

::: tip Pass the direction and callback positionally, not as options
`ArrowButton`'s constructor is `new ArrowButton( direction, callback, options? )` — `direction` and the fire callback aren't part of the options object the way `listener` is for `RectangularPushButton`.
:::
