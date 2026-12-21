---
title: Slider
description: The orientation-agnostic base class behind HSlider and VSlider.
category: api
library: sun
tags: [sun, Slider, HSlider, VSlider, Orientation]
status: complete
related:
  - /api/sun/hslider
  - /api/sun/v-slider
  - /api/scenery/sizable-mixins
  - /api/scenery/drag-listener
  - /api/dot/range
prerequisites:
  - /api/sun/hslider
  - /api/axon/number-property
sourceRefs:
  - https://www.npmjs.com/package/scenerystack
---

# Slider

`Slider` (from `scenerystack/sun`) is the class that actually implements dragging a thumb along a track, clamped to a `Range` and written into a numeric `Property` — [`HSlider`](/api/sun/hslider) and `VSlider` are both thin subclasses that only fix `orientation`. Reach for `HSlider`/`VSlider` for ordinary fixed-orientation sliders; use `Slider` directly when the orientation is only known from a variable at construction time (e.g. a factory that builds a horizontal or vertical control depending on a layout setting), or when writing code generic over `Orientation` that shouldn't have to pick between two classes. The orientation is fixed once constructed; it cannot be changed afterward.

```ts
import { Slider } from 'scenerystack/sun';
import { NumberProperty } from 'scenerystack/axon';
import { Dimension2, Range } from 'scenerystack/dot';
import { Orientation } from 'scenerystack/phet-core';
import { Text } from 'scenerystack/scenery';

const range = new Range( 0, 100 );
const valueProperty = new NumberProperty( 40, { range: range } );

const slider = new Slider( valueProperty, range, {
  orientation: Orientation.VERTICAL,
  trackSize: new Dimension2( 5, 160 ),
  majorTickLength: 18
} );
slider.addMajorTick( 0, new Text( '0', { fontSize: 14 } ) );
slider.addMajorTick( 50, new Text( '50', { fontSize: 14 } ) );
slider.addMajorTick( 100, new Text( '100', { fontSize: 14 } ) );
```

`Slider`'s constructor signature (`valueProperty, range, options?` — though unlike `HSlider`/`VSlider`, `Slider` also accepts a `TReadOnlyProperty<Range>` for `range`, which is then used as the default `enabledRangeProperty`), tick marks (`addMajorTick`/`addMinorTick`), and most options are identical to what [`HSlider`](/api/sun/hslider) documents — that page's options table (`trackSize`, `thumbSize`, `enabledRangeProperty`, `constrainValue`, `trackNode`/`thumbNode`, …) all come from `Slider` itself. The one option `HSliderOptions` removes that `Slider` still has is `orientation`.

<SceneryDemo demo="slider" />

## What `HSlider`/`VSlider` fix

| Class | Fixes |
| --- | --- |
| `HSlider` | `orientation: Orientation.HORIZONTAL` |
| `VSlider` | `orientation: Orientation.VERTICAL` |
| `Slider` | Neither — `orientation` defaults to `Orientation.HORIZONTAL` but can be set explicitly at construction |

When `orientation` is `Orientation.VERTICAL`, you describe `trackSize`/`thumbSize` and the thumb's touch/mouse-area dilations in vertical terms (e.g. `trackSize: new Dimension2( 5, 160 )` above), and `Slider` swaps them internally — it builds the parts horizontally and then rotates them — so client code doesn't need its own orientation-swapping logic.

## Public API worth knowing beyond HSlider's table

| Member | Meaning |
| --- | --- |
| `enabledRangeProperty` | A `TReadOnlyProperty<Range>` narrower than or equal to the full track range — this is what actually constrains the value, same as documented on `HSlider` |
| `thumbDragListener` | The internal [`DragListener`](/api/scenery/drag-listener) driving the thumb — public so client code can inspect its `isPressedProperty`/`isHoveringProperty` |
| `trackDragListener` | The internal `DragListener` for clicking/dragging directly on the track |
| `addMajorTick( value, label? )` / `addMinorTick( value, label? )` | Same tick API as `HSlider` |
| `setMajorTicksVisible` / `setMinorTicksVisible` | Toggle tick visibility |

`Slider` also mixes in [`Sizable`](/api/scenery/sizable-mixins) — internally it makes itself non-sizable on whichever axis isn't its orientation (a horizontal slider sets `heightSizable = false`) and sizable on the other, so it can participate in a [`FlowBox`](/api/scenery/flow-box)'s `stretch`/`grow` layout along its own axis.

::: tip Most code should still reach for HSlider or VSlider
`Slider` is documented separately mainly so the shared implementation is clear, and so generic/orientation-swapping code has somewhere to import from. For an ordinary fixed-orientation slider, `HSlider`/`VSlider` communicate intent more clearly and remove one option you'd otherwise have to remember to set.
:::
