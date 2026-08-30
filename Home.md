# Documentation

Scritto animates text in place. Give an element a new value and only the glyphs that changed move: each one rolls from the old glyph to the new one while the rest hold their position.

**Start here.** [Recipes](Recipes) is the fastest route to working code: one task per section, every example complete and runnable. [API](API) is the reference. [Glossary](Glossary) defines the vocabulary these pages use, so a page reached from a search can be read on its own.

**Everything here that carries a number was measured, not estimated.** Travel distances come off the DOM at 48px type, timings off the animations themselves, and pixel claims about the edge fade off screenshot diffs of frozen frames. Where a page states a rule, the measurement that produced it is on the same page.

## Using it

- [Recipes](Recipes): a counter, formatted money, a value in a sentence, running something after the roll, pinning direction, reduced motion
- [API](API): elements, options, events, framework packages
- [Flow](Flow): the words beside the value, and how they move with it
- [Glossary](Glossary): ghost, host, kept run, band, slack, room, and the rest

## How it works

- [How the roll works](How-the-Roll-Works): the algorithm end to end, what gets kept, how it moves, and why the box behaves the way it does
- [Timing](Timing): the spring, the stagger, and what a duration buys you
- [Edges](Edges): how leaving ink is dissolved at a moving edge, and the rules that keep a fade from turning into a cut

## Evidence

- [What SwiftUI does](What-SwiftUI-Does): the Apple study, and the two places Scritto differs on purpose
- [Measured cases](Measured-Cases): sixty-five value changes, each with what it kept and how far that travelled
- [Testing](Testing): four check harnesses, the studio, and the dev pages they drive
