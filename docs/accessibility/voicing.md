---
title: Voicing
description: Speech-synthesis descriptions triggered by interaction, layered on the PDOM.
category: accessibility
tags: [scenery, voicing, speech]
status: verified
related:
  - /accessibility/pdom
  - /accessibility/describing-dynamic-state
  - /accessibility/focus-highlights
prerequisites:
  - /accessibility/pdom
sourceRefs:
  - https://www.npmjs.com/package/scenerystack
---

# Voicing

Voicing is scenery's feature for speaking descriptions aloud via HTML5 `SpeechSynthesis`, layered on top of the [Parallel DOM](/accessibility/pdom) rather than replacing it — a screen reader user gets the PDOM as usual, while a sighted user who enables Voicing (a PhET-specific preference, distinct from running a full screen reader) hears the same kind of information spoken directly by the simulation.

## The four response categories

Voicing organizes what's spoken into four kinds of response, all optional:

| Response | Describes |
| --- | --- |
| `voicingNameResponse` | What the object is (analogous to `accessibleName`) |
| `voicingObjectResponse` | The object's current state |
| `voicingContextResponse` | What changed elsewhere as a result of interacting with it |
| `voicingHintResponse` | Supporting guidance on how to interact with it |

## Adding Voicing to a Node

`Voicing` is a trait (mixin) applied to a `Node` subclass — most simulation code instead reaches for the ready-made `VoicingText` (from `scenerystack/scenery`) for static labeled content, or mixes `Voicing` directly into an interactive component:

```ts
import { VoicingText } from 'scenerystack/scenery';

// Speaks its own text on request (e.g. via a "read" gesture in Voicing mode)
const instructions = new VoicingText( 'Drag the ball to launch it.' );
```

For an interactive Node, compose `Voicing` with `Node` and set the response strings as options:

```ts
import { Node, Voicing, type NodeOptions, type VoicingOptions } from 'scenerystack/scenery';

class LaunchButtonNode extends Voicing( Node ) {
  public constructor() {
    const options: VoicingOptions & NodeOptions = {
      tagName: 'button',
      accessibleName: 'Launch',
      voicingNameResponse: 'Launch',
      voicingHintResponse: 'Launches the ball at the current angle and speed.'
    };
    super( options );
  }
}
```

Every Node that composes `Voicing` speaks its name, object, and hint responses automatically when it receives focus (everything except the context response) — you don't need to call anything for the focus case.

## Speaking on demand

For responses tied to something other than focus (a value change, a button press), call one of the `voicingSpeak*` methods directly. Update the response content first, then speak it — this is the same pattern used throughout `sun` components:

```ts
class CountDisplay extends Voicing( Node ) {
  public updateCount( count: number ): void {
    this.voicingObjectResponse = `${count} items selected`;
    this.voicingSpeakResponse( { objectResponse: this.voicingObjectResponse } );
  }
}
```

| Method | Speaks |
| --- | --- |
| `voicingSpeakFullResponse( options? )` | All four response categories assigned to the Node |
| `voicingSpeakResponse( options? )` | Only whatever is passed in `options` — none of the Node's assigned responses by default |
| `voicingSpeakNameResponse( options? )` | The name response (plus anything else passed in `options`) |
| `voicingSpeakObjectResponse( options? )` | The object response |
| `voicingSpeakContextResponse( options? )` | The context response |
| `voicingSpeakHintResponse( options? )` | The hint response |

Each speak call still respects the user's response-category preferences (via `responseCollector`) — if the user has disabled hints, `voicingHintResponse` content is silently skipped even when included. Those preferences are the **Sim Voicing Options** checkboxes (Object Details, Surrounding Context Changes, Helpful Hints) that Joist adds to Preferences → Audio when `audioOptions.supportsVoicing` is `true`; a sim does not build its own.

Don't push text onto `voicingUtteranceQueue` yourself. That queue sits below `responseCollector`, so a direct `addToBack` speaks even when the user has turned that category off, and even while the node is invisible.

## What speaks without extra code

| Source | PDOM | Voicing |
| --- | --- | --- |
| sun `Checkbox`, `ToggleSwitch`, `AccordionBox`, push buttons with `accessibleContextResponse*` | yes | yes, on user input |
| `accessibleName` on sun controls | yes | copied to `voicingNameResponse` (`Voicing.BASIC_ACCESSIBLE_NAME_BEHAVIOR`) |
| `ScreenSummaryContent` regions | screen summary | Voicing toolbar Overview / Details / Hint |
| `addAccessibleResponse` / `addAccessibleContextResponse` / `addAccessibleHelpResponse` | yes | **no** |
| slider `pdomCreateContextResponseAlert` | yes | **no** (the slider speaks `voicingObjectResponse` when a drag ends) |
| a plain `Node` with `focusable: true` | yes | **no** (compose `Voicing`) |

So a sim-level event (a collision, a preset, a mode change) needs both calls, made from one helper on a node that composes `Voicing`:

```ts
alertNode.addAccessibleContextResponse( presetAppliedStringProperty );
alertNode.voicingSpeakContextResponse( { contextResponse: presetAppliedStringProperty } );
```

And a sun control that already declares `accessibleContextResponse*` needs neither: adding a `lazyLink` that speaks the same text makes it speak twice, and also on Reset All.

For a custom focusable node, pass `accessibleNameBehavior: Voicing.BASIC_ACCESSIBLE_NAME_BEHAVIOR` so the `accessibleName` doubles as the voicing name, instead of setting both to the same string.

Voicing is English-only in the Preferences dialog: with a runtime locale picker, the Voicing switch is disabled outside English.

OpenLyceum's fleet rules for opted-in sims are in [Baton's ACCESSIBILITY.md](https://github.com/OpenLyceum/Baton/blob/main/ACCESSIBILITY.md#voicing-opt-in).

## Voicing vs. the PDOM

Voicing content and PDOM content (`accessibleName`, `descriptionContent`, `accessibleHelpText`; see [The Parallel DOM](/accessibility/pdom)) are deliberately separate systems that often carry *similar but not identical* wording — the PDOM is read by conventional screen readers with their own navigation model, while Voicing content is spoken directly by the sim in response to specific gestures/focus. Most components set both, and it's fine (often correct) for the phrasing to differ slightly given the different context each is heard in.

::: tip Voicing requires an explicit user opt-in
Voicing speech only plays once the user has enabled it via preferences (it is not the same as a screen reader, and is off by default) — during development, remember that a `Voicing`-enabled Node's responses are silent until Voicing is turned on, even though the response strings are already assigned.
:::
