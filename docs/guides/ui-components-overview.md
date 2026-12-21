---
title: UI Components Overview
description: Tour of the sun and scenery-phet component libraries and when to reach for each.
category: guides
tags: [sun, scenery-phet, ui-components]
status: verified
related:
  - /guides/scenery-layout
  - /patterns/reset-all-pattern
  - /api/sun/checkbox
  - /api/sun/hslider
  - /api/sun/panel
  - /api/sun/accordion-box
  - /api/sun/combo-box
  - /api/sun/rectangular-push-button
  - /api/sun/radio-button-group
  - /api/scenery-phet/reset-all-button
  - /api/scenery-phet/number-control
  - /api/scenery-phet/thermometer-node
  - /api/scenery-phet/arrow-node
  - /api/scenery-phet/gauge-node
  - /api/scenery-phet/heater-cooler-node
  - /api/sun/slider
  - /api/sun/carousel
  - /api/scenery-phet/number-display
  - /api/scenery-phet/time-control-node
  - /api/scenery-phet/star-node
  - /api/scenery-phet/value-gauge-node
  - /api/scenery-phet/wavelength-and-spectrum-sliders
  - /api/scenery/circle
  - /api/scenery/path
  - /api/scenery/linear-gradient
  - /api/scenery/flow-box
  - /api/bamboo/linear-equation-plot
  - /api/bamboo/canvas-line-plot
prerequisites:
  - /guides/scenery-basics
sourceRefs:
  - https://www.npmjs.com/package/scenerystack
navOrder: 5
---

# UI Components Overview

SceneryStack splits reusable, pre-built `Node`s across two libraries with different scopes: `sun` provides generic, domain-agnostic controls (the things any application needs — buttons, sliders, checkboxes), while `scenery-phet` provides PhET-simulation-specific visualizations and controls built on top of `sun` and `scenery`. Knowing which library a component lives in tells you how broadly reusable it's meant to be.

## `sun`: generic UI controls

Everything in `sun` is bound to an axon `Property` and otherwise has no domain knowledge — a `Checkbox` doesn't know or care whether it's toggling gravity or sound.

```ts
import { Checkbox, HSlider, RectangularPushButton, ComboBox, AccordionBox, Panel } from 'scenerystack/sun';
```

| Component | Use it for |
| --- | --- |
| [`Checkbox`](/api/sun/checkbox) | A single boolean toggle with a label Node |
| [`HSlider`](/api/sun/hslider) / `VSlider` | Continuous numeric input bound to a `NumberProperty` and `Range` |
| [`RectangularPushButton`](/api/sun/rectangular-push-button) / `TextPushButton` | A momentary action button |
| [`RectangularRadioButtonGroup` / `AquaRadioButtonGroup`](/api/sun/radio-button-group) (there is no plain `RadioButtonGroup` class) | Mutually-exclusive selection from a small fixed set of options |
| [`ComboBox`](/api/sun/combo-box) | Mutually-exclusive selection from a longer list, in a dropdown |
| [`Panel`](/api/sun/panel) | Bordered/background container that auto-sizes to its content |
| [`AccordionBox`](/api/sun/accordion-box) | Collapsible titled container, e.g. an optional "advanced controls" section |
| `ABSwitch` / `ToggleSwitch` | A labeled two-state switch, an alternative to `Checkbox` for some layouts |

## Live demos

These controls have interactive embeds on their API pages. Try them here, then follow the links for full option tables.

### `sun`

<SceneryDemo demo="checkbox" />

[Checkbox API](/api/sun/checkbox)

<SceneryDemo demo="hslider" />

[HSlider API](/api/sun/hslider)

<SceneryDemo demo="rectangular-push-button" />

[RectangularPushButton API](/api/sun/rectangular-push-button)

<SceneryDemo demo="combo-box" />

[ComboBox API](/api/sun/combo-box)

<SceneryDemo demo="slider" />

[Slider API](/api/sun/slider)

<SceneryDemo demo="carousel" />

[Carousel API](/api/sun/carousel)

<SceneryDemo demo="aqua-radio-button-group" />

[AquaRadioButtonGroup API](/api/sun/aqua-radio-button-group)

<SceneryDemo demo="arrow-button" />

[ArrowButton API](/api/sun/arrow-button)

<SceneryDemo demo="ab-switch" />

[ABSwitch API](/api/sun/ab-switch)

### `scenery-phet`

<SceneryDemo demo="number-control" />

[NumberControl API](/api/scenery-phet/number-control)

<SceneryDemo demo="reset-all-button" />

[ResetAllButton API](/api/scenery-phet/reset-all-button)

<SceneryDemo demo="gauge-node" />

[GaugeNode API](/api/scenery-phet/gauge-node)

<SceneryDemo demo="heater-cooler-node" />

[HeaterCoolerNode API](/api/scenery-phet/heater-cooler-node)

<SceneryDemo demo="number-display" />

[NumberDisplay API](/api/scenery-phet/number-display)

<SceneryDemo demo="time-control-node" />

[TimeControlNode API](/api/scenery-phet/time-control-node)

<SceneryDemo demo="stopwatch-node" />

[StopwatchNode API](/api/scenery-phet/stopwatch-node)

<SceneryDemo demo="fine-coarse-spinner" />

[FineCoarseSpinner API](/api/scenery-phet/fine-coarse-spinner)

<SceneryDemo demo="light-bulb-node" />

[LightBulbNode API](/api/scenery-phet/light-bulb-node)

<SceneryDemo demo="star-node" />

[StarNode API](/api/scenery-phet/star-node)

<SceneryDemo demo="value-gauge-node" />

[ValueGaugeNode API](/api/scenery-phet/value-gauge-node)

<SceneryDemo demo="wavelength-slider" />

[WavelengthNumberControl API](/api/scenery-phet/wavelength-and-spectrum-sliders)

<SceneryDemo demo="laser-pointer-node" />

[LaserPointerNode API](/api/scenery-phet/laser-pointer-node)

### `scenery` primitives

The building blocks under everything above are ordinary `scenery` `Node`s — shapes, text, gradients, and layout boxes.

<SceneryDemo demo="circle" />

[Circle API](/api/scenery/circle)

<SceneryDemo demo="path" />

[Path API](/api/scenery/path)

<SceneryDemo demo="linear-gradient" />

[LinearGradient API](/api/scenery/linear-gradient)

<SceneryDemo demo="flow-box" />

[FlowBox API](/api/scenery/flow-box)

### `bamboo`: charts and plots

`bamboo` maps model coordinates to view coordinates through a `ChartTransform`, then layers plots, axes, and gridlines on top.

<SceneryDemo demo="linear-equation-plot" />

[LinearEquationPlot API](/api/bamboo/linear-equation-plot)

<SceneryDemo demo="canvas-line-plot" />

[CanvasLinePlot API](/api/bamboo/canvas-line-plot)

Compose these with [`FlowBox`/`GridBox`](/guides/scenery-layout) rather than positioning each one by hand:

```ts
import { VBox } from 'scenerystack/scenery';
import { Checkbox, HSlider } from 'scenerystack/sun';
import { Text } from 'scenerystack/scenery';

const controlPanel = new VBox( {
  spacing: 8,
  align: 'left',
  children: [
    new Checkbox( gravityEnabledProperty, new Text( 'Gravity' ) ),
    new HSlider( massProperty, massProperty.range! )
  ]
} );
```

## `scenery-phet`: simulation-specific visualizations

`scenery-phet` builds on `sun` and `scenery` to provide components that show up across many PhET simulations but aren't generic enough for `sun` — visual metaphors for physical quantities, and the handful of controls every sim needs regardless of subject matter.

```ts
import { ResetAllButton, NumberControl, ThermometerNode, ArrowNode, PhetFont } from 'scenerystack/scenery-phet';
```

| Component | Use it for |
| --- | --- |
| [`ResetAllButton`](/api/scenery-phet/reset-all-button) | The standard "reset the whole screen" button — see the [Reset-All Pattern](/patterns/reset-all-pattern) |
| [`NumberControl`](/api/scenery-phet/number-control) | A labeled slider plus numeric readout plus increment/decrement, bundled together |
| [`ThermometerNode`](/api/scenery-phet/thermometer-node) | A fluid-level thermometer bound to a temperature `Property` |
| [`ArrowNode`](/api/scenery-phet/arrow-node) | A vector/force-style arrow, sized and rotated from model data |
| `FaceNode` | A smiley/frowny face, common in game-style feedback |
| `HeaterCoolerNode` | The heater/cooler control used across thermodynamics sims |
| [`PhetFont`](/api/scenery-phet/phet-font) | The standard PhET typeface — use it instead of ad hoc `font` strings for visual consistency |

## Choosing between them

::: tip If it doesn't mention a physical quantity, it probably belongs in `sun`
A rule of thumb: if you can describe a component without referencing anything domain-specific ("a checkbox," "a slider," "a bordered panel"), it's `sun`. If describing it requires a physical concept ("a thermometer," "a force arrow," "a heater/cooler"), it's `scenery-phet`. When you need something novel to your sim's domain that isn't in either library, build it as a plain `Node`/`Path` composition in your own `view/` folder rather than trying to force-fit an existing component — see [Project Structure Conventions](/getting-started/project-structure-conventions).
:::

## Where to go next

- [Scenery Layout](/guides/scenery-layout) — arranging these components with `FlowBox`/`GridBox`/`AlignBox`
- [The Reset-All Pattern](/patterns/reset-all-pattern) — the standard use of `ResetAllButton`
- [Building Your First Screen](/guides/building-your-first-screen) — assembling these into a full `ScreenView`
