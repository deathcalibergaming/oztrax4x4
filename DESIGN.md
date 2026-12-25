---
name: OzTrax Recon
description: A warm, analogue instrument cluster for driving remote Australia offline.
colors:
  near-black: "#14181B"
  panel: "#1B211D"
  panel-head: "#171C19"
  panel-raised: "#232B26"
  card: "#161B18"
  field: "#111513"
  warm-sand: "#D8CBAA"
  burnt-orange: "#CC5A2E"
  burnt-orange-lit: "#DC8767"
  burnt-orange-ink: "#12100E"
  signal-green: "#8FB93E"
  signal-green-ink: "#12160B"
  caution-yellow: "#E8B923"
  caution-yellow-ink: "#171204"
  alert-red: "#CF533D"
  alert-red-lit: "#E07C63"
  alert-red-ink: "#170B08"
  navigation-blue: "#4FA8E8"
  navigation-blue-lit: "#7FC1F0"
  instrument-white: "#FFFFFF"
  hud-sand: "#F1E9D2"
  hud-sand-halo: "#F4EEDD"
  hud-dark-halo: "#0F1311"
  burnt-orange-deep: "#A9441F"
  hairline: "rgba(216,203,170,.22)"
  hairline-strong: "rgba(216,203,170,.48)"
  muted-sand: "rgba(216,203,170,.72)"
typography:
  display:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Roboto, Helvetica Neue, Arial, sans-serif"
    fontSize: "26px"
    letterSpacing: "0.02em"
  title:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Roboto, Helvetica Neue, Arial, sans-serif"
    fontSize: "13px"
    fontWeight: 700
    letterSpacing: "0.18em"
  body:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Roboto, Helvetica Neue, Arial, sans-serif"
    fontSize: "13px"
    lineHeight: 1.4
  note:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Roboto, Helvetica Neue, Arial, sans-serif"
    fontSize: "11.5px"
    lineHeight: 1.45
  label:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Roboto, Helvetica Neue, Arial, sans-serif"
    fontSize: "11.5px"
    fontWeight: 700
    letterSpacing: "0.12em"
  label-sm:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Roboto, Helvetica Neue, Arial, sans-serif"
    fontSize: "10px"
    fontWeight: 700
    letterSpacing: "0.12em"
  label-xs:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Roboto, Helvetica Neue, Arial, sans-serif"
    fontSize: "9px"
    fontWeight: 700
    letterSpacing: "0.09em"
  readout:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Roboto, Helvetica Neue, Arial, sans-serif"
    fontSize: "18px"
    fontWeight: 800
    lineHeight: 1.05
    fontVariantNumeric: "tabular-nums"
  readout-sm:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Roboto, Helvetica Neue, Arial, sans-serif"
    fontSize: "11.5px"
    fontVariantNumeric: "tabular-nums"
  meta:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Roboto, Helvetica Neue, Arial, sans-serif"
    fontSize: "9.5px"
    lineHeight: 1.5
    letterSpacing: "0.05em"
    fontVariantNumeric: "tabular-nums"
  micro:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Roboto, Helvetica Neue, Arial, sans-serif"
    fontSize: "8.5px"
    letterSpacing: "0.14em"
rounded:
  sm: "4px"
  md: "6px"
  lg: "7px"
  xl: "10px"
  pill: "20px"
  full: "50%"
spacing:
  xs: "6px"
  sm: "8px"
  md: "10px"
  lg: "12px"
  xl: "14px"
components:
  button-primary:
    backgroundColor: "{colors.burnt-orange}"
    textColor: "{colors.burnt-orange-ink}"
    typography: "{typography.label}"
    rounded: "{rounded.md}"
    padding: "11px 12px"
  button-go:
    backgroundColor: "{colors.signal-green}"
    textColor: "{colors.signal-green-ink}"
    typography: "{typography.label}"
    rounded: "{rounded.md}"
    padding: "11px 12px"
  button-warn:
    backgroundColor: "{colors.caution-yellow}"
    textColor: "{colors.caution-yellow-ink}"
    typography: "{typography.label}"
    rounded: "{rounded.md}"
    padding: "11px 12px"
  button-danger:
    backgroundColor: "{colors.alert-red}"
    textColor: "{colors.alert-red-ink}"
    typography: "{typography.label}"
    rounded: "{rounded.md}"
    padding: "11px 12px"
  button-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.warm-sand}"
    typography: "{typography.label}"
    rounded: "{rounded.md}"
    padding: "11px 12px"
  button-xs:
    backgroundColor: "{colors.panel-raised}"
    textColor: "{colors.warm-sand}"
    rounded: "{rounded.md}"
    padding: "6px 9px"
  card:
    backgroundColor: "{colors.card}"
    textColor: "{colors.warm-sand}"
    rounded: "{rounded.lg}"
    padding: "10px"
  input:
    backgroundColor: "{colors.field}"
    textColor: "{colors.warm-sand}"
    rounded: "{rounded.sm}"
    padding: "9px 10px"
    fontSize: "16px"
  chip-category:
    backgroundColor: "#0F1311"
    textColor: "{colors.muted-sand}"
    rounded: "9px"
    padding: "5px 10px 5px 5px"
    height: "36px"
  chip-category-on:
    backgroundColor: "rgba(255,255,255,.05)"
    rounded: "9px"
    padding: "5px 10px 5px 5px"
    height: "36px"
  chip-category-choice:
    backgroundColor: "{colors.field}"
    textColor: "{colors.muted-sand}"
    rounded: "5px"
    padding: "8px 6px"
  chip-category-choice-on:
    backgroundColor: "#1E2420"
    textColor: "{colors.warm-sand}"
    rounded: "5px"
    padding: "8px 6px"
  pin-waypoint:
    size: "26px"
  pin-poi:
    size: "22px"
  popup:
    backgroundColor: "{colors.panel}"
    textColor: "{colors.warm-sand}"
    rounded: "{rounded.md}"
    padding: "10px 12px"
---

# Design System: OzTrax Recon

## Overview

**Creative North Star: "The Instrument Cluster"**

OzTrax Recon is fitted to a vehicle, not added to a website. The two bars
that frame the map are an instrument face: labelled, unit-suffixed, and read
at a glance by someone whose eyes belong on the track. The readings in the
upper bar lie on the map itself, with nothing behind them, in ink that
follows the map: dark green by day, sand by night. The map between them is
the windscreen. Everything else — panels, popups, pins — is an object
resting on that view, never a page the map happens to be printed on.

The materials are warm and analogue rather than machined and cold. The ground
is a near-black with green in it, not a neutral grey; the text is a warm sand
rather than white; the accent is a burnt orange that belongs to oxide and
ochre. Panel faces carry a shallow bevel and a hairline along their edge, so
a surface reads as a face with an edge rather than a rectangle with a fill.
The result should feel like well-kept equipment — a logbook, a marked map, a
dash that has been in the sun — not like software with a dark theme switched
on.

Restraint is the operating principle. Controls are precise and quiet so the
map and the readings lead; colour is used to classify, not to decorate; and
the interface says plainly when it does not know something rather than
maintaining a confident surface. Confirmed anti-references: consumer nav apps
(rounded white cards, blue accents, floating pill search bars) and generic
dark-mode SaaS (purple gradients, glassmorphism, large radii, soft ambient
shadow everywhere).

**Key Characteristics:**

- Warm dark ground with sand text; never grey-on-grey
- One interface face throughout, with tabular figures wherever numbers stack;
  monospace is kept for the two gauges alone
- Tight radii (4–10px) and hairline borders, with exactly two components
  closing into a true pill (the status pill, the map chips) and nothing
  blobby beyond them
- Every overlay sits above the map with a real, dark shadow
- Colour classifies; size and weight carry hierarchy
- Uppercase, wide-tracked labels on every control

## Colors

A warm dark palette: a near-black ground with green in it, sand for text, and
a single oxide accent, plus a small set of status colours and a 24-entry
categorical scale for places.

### Primary

- **Burnt Orange** (`#CC5A2E`): the single accent. Primary buttons, the input
  focus ring, and the one persistent mode a driver actually chose — Heading
  Up is currently the only toggle that qualifies. It is the only colour that
  means "this is the action", not "this is some state right now" — a status
  the driver fell into rather than chose is Caution Yellow. See The One
  Accent Rule.
- **Burnt Orange Lit** (`#DC8767`): the same accent where it has to be read
  rather than filled — the second half of the wordmark, the map chip, an
  active action-bar label, the caret. Same hue, same saturation, raised until
  a word set in it clears 4.5:1. It is not a second accent; it is the accent
  at the height you can read it. See The Mark Versus Ink Rule.

### Secondary

- **Signal Green** (`#8FB93E`): affirmative and go. The recorded trail line,
  confirm buttons, free camps.
- **Caution Yellow** (`#E8B923`): attention without alarm, and the colour
  for a state the driver did not choose so much as fall into. Warnings,
  fuel, a paused recording, a simulated drive, a manually placed map centre
  — none of them is the one thing in a view Burnt Orange is reserved for,
  and all of them are the same kind of fact: what you are looking at right
  now is not the plain, live, chosen thing.
- **Alert Red** (`#CF533D`): destructive and urgent. Delete actions, hazards.
- **Alert Red Lit** (`#E07C63`): the same red as ink — a diagnostic that
  failed, the recording state line, an over-budget figure, an error toast.
- **Navigation Blue** (`#4FA8E8`) and **Navigation Blue Lit** (`#7FC1F0`):
  the destination and the route to it — the polyline, the destination pin,
  the turn glyph's tile, and the arrow at the head of the navigation bar.
  Chrome rather than a category of place, which is why it has a name of its
  own instead of borrowing a fuel grade's hex. Ink is drawn on a pale map and
  stays dark; lit sits on a dark panel and stays light. Neither survives the
  other's ground. **A mark, never a frame or a word:** the bars that carry a
  route are cut from the cluster's own face and hairline and lettered in
  Instrument White, because a blue-edged card with blue type over the road is
  the phone's own map. The tile is solid, with **Navigation Ink**
  (`#0A1219`) on it by The Ink On Fill Rule — 7.3:1.

### Neutral

- **Warm Sand** (`#D8CBAA`): all body text, icons and borders. The identity
  colour of the system — everything neutral is a transparency of it, which is
  what keeps the greys warm.
- **Muted Sand** (`rgba(216,203,170,.72)`): secondary text, units, inactive
  chips. It runs 5.4:1 to 6.5:1 against every surface in the app, and is
  still plainly quieter than sand at 10:1 — the tier is carried by the gap,
  not by being close to the ground.
- **Hairline** (`rgba(216,203,170,.22)`) and **Hairline Strong**
  (`rgba(216,203,170,.48)`): dividers and control borders. Structure is drawn
  with one-pixel lines, not with fills — so Hairline Strong has to clear
  3:1 on every surface it is drawn on, because with the surface ramp as flat
  as it is, that line is the only thing saying where a control stops.
- **Near Black** (`#14181B`): the app ground and the browser theme colour.
- **Panel** (`#1B211D`), **Panel Head** (`#171C19`), **Panel Raised**
  (`#232B26`), **Card** (`#161B18`), **Field** (`#111513`): the surface ramp.
  Depth is signalled by small steps of lightness across these, not by tint.
- **Instrument White** (`#FFFFFF`): reserved. See the rule below.

### The categorical scale

Twenty-four fixed colours identify place categories — fuel, mechanic, water,
camp, hospital, toilets and the rest — and each appears on that category's
pin, its dot in a list, and its filter chip, so a colour learned once is
recognised everywhere. The scale is defined in `POI_META` in
`docs/index.html`; it is a closed set, not a palette to draw from.

Every colour in it is chosen as a mark and clears 3:1 as one — against the
pale map behind a pin, and against the dark ground behind a chip's dot.
None is chosen as ink, and thirteen of the thirty across this scale and the
six waypoint categories cannot carry a word unaided. `inkOf()` lifts those
at render time so a popup title or an active chip label is legible while the
pin keeps its exact colour. Add a colour here for how it reads as a mark;
the ink takes care of itself.

### Named Rules

**The Full Sun Rule.** The two instrument bars use Instrument White
(`#FFFFFF`), not sand, and their labels and units use it too. Even Warm Sand
at full strength is a warm off-white, and a reading taken at 80 km/h through
sunglasses cannot afford the difference. Size and weight separate a label
from its number, so nothing is lost by taking colour out of that job. Any new
element read at speed inherits this rule.

The rule runs the whole ramp, not just the bars. Everything below them is
read at a stop rather than at speed, but it is read in the same light, so
every text colour in the system clears 4.5:1 against the surface it is set
on and every control border clears 3:1. Nothing is exempt for being small,
secondary, or a caption; small type is the type that needs it most.

**The Mark Versus Ink Rule.** A colour chosen to be a mark and a colour used
as ink are different jobs with different floors. A pin, a dot, a route line
or a status lamp is a mark, and clears 3:1. The moment the same hex is set
as a word — a popup title, a chip label, a button face — it is ink, and has
to clear 4.5:1 against its ground. Where a mark colour cannot, it is lifted
in lightness with its hue and saturation held, and only the text moves; the
mark keeps its exact colour. Burnt Orange Lit and Alert Red Lit are this
rule written down for the accents, and `inkOf()` in `docs/index.html` is the
same rule applied to the categorical scales at render time. Never solve it
by picking a different colour.

The rule runs in both directions, because a colour can be on either side of
the contrast. `Legible.ink()` raises a category colour until it can be read
*on* the panel. `Legible.ground()` raises it until near-black can be read
*on it* — which is what a cluster pin needs, since the count inside it is a
number and therefore text at 4.5:1, not a glyph at 3:1. Seven of the
twenty-four could not carry near-black at the text bar and are lifted; the
single pin keeps the category colour exactly, and only the pile moves.

A colour that has to carry text is also opaque. The cluster badge went to
full opacity for this: three percent of whatever terrain happened to be
behind it was enough to drag a lifted fill from 4.6 back to 4.4 over dark
ground, and a contrast that depends on the map is not a contrast.

**The One Accent Rule.** Burnt Orange means action and nothing else. A screen
should carry it on one control. If two things are orange, one of them is
wrong. Its lit twin is the same colour under this rule, not a second one — a
control cannot use both to look like two things. The test for which control
that is: did the driver deliberately choose this as the mode they are in, or
is it a status they are currently in the middle of? A choice earns the
accent; a status — paused, simulated, off the live position — takes Caution
Yellow instead. Two controls answering "yes" to the first question at once
is the violation this rule bans; a chosen mode and a fallen-into status
lighting different colours at the same time is not one, because nothing
about them claims to be the same fact.

**The Ink On Fill Rule.** A solid accent fill needs a word to sit on it
somewhere — Save, Go, Pause, Delete — and neither the fill colour nor its
lit twin can carry that word: the lit twin exists precisely so the accent
can be read as a small mark or a line of text on a dark ground, not so it
can read as ink on top of its own, brighter self. So the ink goes the other
way instead: near-black, tinted a few degrees toward the fill under it,
never plain black. Burnt Orange takes `#12100E`, Signal Green `#12160B`,
Caution Yellow `#171204`, Alert Red `#170B08` — four different blacks, each
one degree warmer or cooler than the last, so a button face and its label
never fight for which of them is actually the colour.

**The Closed Scale Rule.** Category colour comes from the 24-entry scale or
it does not exist. Never invent a colour to distinguish a new kind of place;
add it to the scale or reuse the category that already fits. A colour added
to the scale is chosen as a mark and only has to clear 3:1 there; The Mark
Versus Ink Rule makes it legible wherever it is set as a word, so it does
not need a hand-picked text variant and must not be given one.

## Typography

**UI Font:** system sans (`-apple-system, BlinkMacSystemFont, Segoe UI,
Roboto, Helvetica Neue, Arial, sans-serif`)
**Gauge Font:** system mono (`ui-monospace, SFMono-Regular, Menlo,
Consolas, Liberation Mono, monospace`) — two rules, and no others.

**Character:** No webfont is loaded, and that is deliberate — the app is one
file that must open with no network. The personality comes from treatment
rather than typeface: wide uppercase tracking on every label, tabular figures
wherever numbers stack, and a second face only where a column has to hold
still while the number inside it is being redrawn.

### Hierarchy

Nine sizes, fourteen names. Every `font-size` in `docs/index.html` is one
of these tokens, and every token says what it is for — see The Named Step
Rule.

- **Zoom** (`--t-zoom`, 20px): the map's `+` and `−` glyphs. Marks
  rather than words, which is why they carry no label; see The Instrument
  Label Rule.
- **Readout** (`--t-read`, mono, 600, 17px, line-height 1.05): an instrument
  value read while moving — speed, heading, altitude, distance, time, and the
  navigation panel's remaining/travel/arrive figures — in Instrument White.
- **Field** (`--t-field`, 16px): text being typed into. A step of its own, and
  the only one above Body; see the comment on the rule for why 16.
- **Brand** (`--t-brand`, 700, 14px, letter-spacing .16em, uppercase): the
  wordmark, and nothing else. The one step that gives way: on a bar too
  narrow for it at its size - a 320px phone at Large - it shrinks with the
  screen rather than run into the status pill, which carries the GPS fix.
- **Title** (`--t-title`, 700, 13px, letter-spacing .18em, uppercase): the
  name of the box you are looking at — the drawer, the POI panel, a dialog,
  a floating form. One treatment, and the widest tracking in the system.
- **Body** (`--t-body`, 13px, line-height 1.4): prose read at a stop, and the
  name of a thing — a card title, a search result, a popup's place name, the
  destination in the navigation panel. Also the app's inherited default, so
  text that names no step lands here.
- **Note** (`--t-note`, 11.5px, line-height 1.45): a secondary or explanatory
  line — a card's subtitle or note, the sentence under a settings control, a
  hint in a dialog, a filter chip's label.
- **Label** (`--t-label`, 700, 11.5px, letter-spacing .12em, uppercase): a
  control label reached at a stop, and section summaries. Same size as Note
  and told apart by weight and case, which is the system's usual division of
  labour.
- **Readout small** (`--t-read-sm`, 11.5px, tabular figures): a figure that is
  not in the instrument bar — a track card's distance and duration, the count
  inside a cluster pin. In the interface face: it is read at a stop and does
  not change while you look at it, so it needs digits of one width rather than
  a face of one width.
- **Label small / extra small** (`--t-label-sm` 10px, `--t-label-xs` 9px):
  the two button sizes, plus field captions and settings row labels at the
  first of them. Not new roles — the same Label at the two touch sizes
  `--tap-sm` allows.
- **Meta** (`--t-meta`, 9.5px, line-height 1.5, letter-spacing .05em, tabular
  figures): a value line — coordinates, counts, timestamps, prices, a status
  the app is reporting — and the quietest prose in the app, the attribution
  notice. Lightly tracked, which is what marks it as the app talking about
  itself rather than to you.
- **Micro** (`--t-micro`, 8.5px, letter-spacing .14em, uppercase): a label or
  a unit read while the vehicle is moving — the stat bar's labels and units,
  the action bar's button labels. One size, because they are one reading.
  `KM/H`, never `km/h`. Compressed to 7px (`--t-micro-tight`) where the bars
  stand on end.

### Named Rules

**The Named Step Rule.** A type token is named for the job, never for the
number. The ramp used to be twenty steps called `--f8` through `--f26`, and
naming a step after its value is what let the system come apart: `--f12` and
`--f125` look equally reasonable when you are adding a panel header, so four
panel headers ended up at four sizes half a pixel apart, prose appeared at
six sizes, and the two rows read at 80km/h disagreed about how big a label
is. A difference nobody can see is not hierarchy — it is drift, and a step
that says what it is for cannot be picked that way. Where two jobs genuinely
want the same size they take a name each and share a value, so one can move
later without dragging the other with it.

**The Monospace Rule.** The app has one face. Monospace is spent on the
navigation panel's figures and nowhere else. The stat bar was the other place
until its redesign, when tabular figures in the interface face took over the
one job the face was there for.

That is a narrower rule than it used to be, and the reasoning is what
narrowed it. Monospace was doing two jobs at once: holding a column still,
and marking something as a value. Only the first job needs a second typeface,
and only the gauges need the first job — a speed going 99 to 100 four times a
second must not shove the heading beside it. Everywhere else the number is
redrawn when you open a panel, not while you are reading it, so what it needs
is digits of one width, not a face of one width. `font-variant-numeric:
tabular-nums` gives exactly that in the interface face, and the second job —
saying "this is a value" — was always being done better by size, tracking and
colour anyway.

So: **wherever numbers stack, line up, or update, use tabular figures.** Card
meta, key/value rows, prices, counts, coordinates, timestamps, the battery
pill, the download tally. Reach for `--mono` only if you are building a third
gauge.

The rule is about the face, so it holds for inherited faces too. `button`
inherits its family, which is right for a size and wrong for a family: nine
settings toggles once sat inside a monospaced row label and came out
monospaced, beside two buttons on the next row that did not. `.btn` states
`--ui` rather than inheriting it, so a control label cannot pick up a face
from whatever it happens to sit in, and no button is a gauge.

**The Shouting Labels Rule.** Every control label is uppercase with tracking
of at least .09em. Tracking widens as type shrinks, so an 8.5px gauge label
tracks further than a 13px heading.

What a control is *called* is a label. What a control is *about* is content,
and content keeps its own case: a POI filter chip says "Free camp", not
"FREE CAMP", because that is the name of a kind of place and it is the same
name on the pin and in the popup.

**The Instrument Label Rule.** There are two button-label scenes, chosen by
where the control is used rather than by any property of the button itself —
the same split `--tap` and `--tap-sm` already make for touch targets. Micro
is for a control read while the vehicle is moving: the stat bar, the action
bar, at one size across both, in both orientations. Label is for a control
reached at a stop: the drawer, dialogs, panels. The same button never needs
to ask which one it is, because it never leaves its scene.

**The Leading Rule.** Sand on near-black wants a little more air between
lines than dark ink on white does, so prose leads at 1.4 on `body` and 1.45
on the note-sized roles, and the smallest prose in the app — the attribution
— gets 1.5. The instrument bars and the action rail pin their own 1.15: a
gauge is not a paragraph, the cell is 56px, and leading the three lines in it
like prose pushes the unit through the floor of the bar.

## Layout

A fixed, full-screen app shell that never scrolls as a page. `body` is
`overflow:hidden`; only panel bodies scroll, with overscroll contained.

The stack is a 50px top bar (`--topH`) over the map stage, which runs to the
bottom edge. The instruments lie over the top of the map as a heads-up
display; Navigate is a disc in the bottom-right corner and the other actions
are a bar it raises above the console (see Heads-Up Display, The Console,
and Navigate, And The Action Row). Landscape keeps the same arrangement;
there are no rails.
Safe-area insets are added to the top bar and every bottom-anchored element,
never ignored.

**Anything with a text field is centred on the visual viewport, never measured**
**against the layout one.** Android’s keyboard covers the page instead of
shortening it, so the layout viewport keeps the full height of the screen while
only the visual viewport shrinks. `--vv-top`, `--vv-bottom` and `--vv-h` publish
what is actually left, synced on resize *and* scroll because the shrink and the
browser’s pan are two events and the pan arrives second.

The New Waypoint card used to be pinned beside the tap and clamped between the
stats bar and the action bar with its own measurement of the bottom of the
screen — which put Cancel and Save under the keys, the same fault the
navigation search had. It is centred from those properties now: nothing is
measured and nothing is re-clamped, so there is no event to miss. The card also
stopped following the thumb, which is better anyway — one place to look rather
than wherever the tap landed.

**The band the browser reports is not the band you can see.** The keyboard’s
autofill row — Passwords, Payment methods, Addresses — is drawn over the page
rather than inside it, so `visualViewport` reports a band 48dp taller than the
one actually left, and a box centred and capped in that band has its footer
behind the chips. Nothing here can measure that strip and nothing here can
refuse it: the row is offered against any focused field, not only ones autofill
has recognised, so `autocomplete="off"` does not remove it. It is held back
instead. `--kb-res` is 48px whenever a keyboard-sized inset exists and 0
otherwise, and every box that centres in the band subtracts it twice — once
from the height, once from the centring — so the box is centred in what is left
and capped to it. The floating form and the modals both take it, because both
meet the same keyboard. If a password manager ever draws a taller bar, that one
number is the whole fix.

**When a box runs short of height, one named thing gives ground before anything
scrolls.** The New Waypoint card is head, four fields and a footer, and only one
of them has an arbitrary height: the note, whose two rows are a guess rather
than a measurement of what is in it. So the body is a column, everything else
holds its size, and the note collapses to a single row — only when that is spent
does the body scroll, with the footer pinned throughout. The floor is one row
written as the box that holds one, `calc(1.35em + 20px)`: the padding, the
borders and a line of whatever size the driver has set the text to. A pixel
floor read as one row at the smallest of the three text sizes and cropped the
line at the largest.

**Shrink the item, never the box around it.** The note lives in a `.fld`
wrapper, and shrinking that wrapper took `min-height:0` — which let the
wrapper’s box close 12px past the textarea inside it. The field ended above its
own control, so the row below started early and sat on the note’s bottom edge
with no air at all where every other pair in the card has eleven. `min-height:
auto` cures the overlap and loses the shrink, because Chrome takes the
automatic minimum from the two rows the textarea declares rather than from the
floor set on it. So the wrapper goes: `display:contents` leaves the label and
the textarea as items of the body itself, which is where the shrink belonged.

**What a squeezed box scrolls should never be the thing it is there to say.**
The position readout sits outside the scrolling body, between the fields and
the pinned footer. Inside it, it was the first thing over the edge — the one
line saying where the pin actually is, pushed out of sight by a keyboard. Its
eleven pixels of air are its own top padding rather than the note’s bottom
margin, too: a margin on the far side of a clipping edge goes under the clip
with the field it belongs to, and the row lands flush against a cut-off box.

Two places were found to be spending air twice, and that is where the tightest
band gets its room. The card kept 12px of clearance at each end of the band
while the bottom one sat on top of the 48 already held back; it keeps 8 now.
The readout kept 12px below it while the footer brought its own 12 above the
buttons; it keeps 4, so 17px still separates the card from its controls.

**This card runs a tighter rhythm than the forms that get a whole screen**: 5px
between sections and from the head to the first label, against the 11px `.fld`
carries elsewhere. It is the only form that has to hold four sections inside
whatever a keyboard leaves, and the alternative to a tighter rhythm is a card
that scrolls in ordinary use.

**Five is the same gap a label keeps from its own field, and that is fine here
— which was not the call made first.** The argument against it, written into
this file at 8px and recorded here because it was wrong in an instructive way,
was that a label reads as belonging to the field below it only while that
distance is clearly the shorter of the two, so equal gaps would leave every
caption facing both ways at once. Built and looked at, it does not: the labels
are the only dim, uppercase, 10px things in the card and every field is a
bordered box, so the grouping is carried by contrast and by the boxes
themselves rather than by distance. Spacing is one cue among several, and it
stops being the deciding one as soon as the thing being grouped has an edge of
its own. Where nothing has an edge — a stack of bare rows — the original
argument still stands.

Measured against the phone’s own band — 453px of 772 with the keyboard up, less
the 48 held back — every gap holds at 5px, at all three text sizes, and Save’s
bottom edge sits 21px clear of where the chips begin. Nothing scrolls at the
first two text sizes; the third scrolls 8px, and the readout and the buttons do
not move while it does. At 520px of band — nearer what the installed app has,
with no browser toolbar taking a bite — all three fit outright. Below 453 it
scrolls further and the buttons still do not move: verified down to 260px,
which is a screen no phone has.

**A label sits above what you fill in, and beside what you only read.** Every
field in that card carries its label overhead; the position readout is not a
field, so its label sits on the same line as the coordinates — the arrangement
the card meta rows already use. It is also a line of height back, which is the
kind of saving worth having: one earned by making the thing read correctly
rather than by tightening a rhythm the rest of the app keeps.

Panels overlay the map rather than displacing it: a left drawer, a POI panel,
and a console along the bottom edge that splits its height when two bars are
up at once. Spacing
is tight throughout — gaps of 6–14px, card padding 10px — because the density
of the instrument face is the point.

Only two width-or-height breakpoints exist, and both are about landscape
height rather than phone width: `(orientation: landscape) and (max-height:
520px)`, with a tighter variant at `max-width: 720px` that gives buttons
their own row when name, readings and controls cannot share one line.

The third query is not about the screen at all. `(pointer: fine)` asks what
is doing the pressing, and it is the only place the layout changes for
anything other than the shape of the glass.

### Named Rules

**The One Screen Rule.** The application never scrolls. Anything that does
not fit belongs in a panel that scrolls inside itself.

**The One Field Gives Rule.** Where a box can run short of height, name the
one element that yields and let it take the whole squeeze. Everything else
holds its size, the footer stays pinned, and scrolling is what happens once
that element is spent rather than instead of it. Pick the element whose height
is a guess rather than a measurement of what is in it, and write its floor as
the box that holds one line, not as a pixel count — a pixel count reads as one
row at the smallest text size and crops the line at the largest.

**The Rail Follows Itself Rule.** The bars' heights and widths are single
custom properties, and everything that must clear them measures from those
properties. Never hard-code a bar's size into another element's offset.

**The Unmeasured Inset Rule.** The band `visualViewport` reports is not the
band you can see. The keyboard’s autofill row is painted over the page and no
API admits to it, so every box that centres in that band subtracts `--kb-res`
twice — once from its height, once from its centring — and nothing sizes or
places itself against `--vv-h` alone. It is one number in one place: raise it
if a password manager ever draws a taller bar.

**The Nothing Behind The Glass Rule.** A panel moved off screen with a
transform is still in the tab order and still in the accessibility tree. The
drawer and the POI panel go to `visibility:hidden` at the end of their slide
out and back to visible at the start of the slide in, so what a keyboard can
reach is what an eye can see. Overlays that hide with `display:none` already
do this; anything that hides by moving has to be told.

**The Frozen Layer Rule.** Browser page zoom does nothing in this app, and
has to do nothing. The shell is `position: fixed` across the viewport with
two full-screen `will-change: transform` layers under the map, so a page
pinch magnifies a frozen layer rather than reflowing anything — and forces
both promoted layers to re-rasterise mid-gesture, which flashes and drops to
the stage's near-black on real hardware. Making type bigger here is the
app's own job, and Settings carries it: Text Size, at 1 or 1.15.

The map is the exception, and only since it became a WebGL map. Leaflet
pinch was off for the same reason as page zoom: it scaled the map pane with
a CSS transform for the length of the gesture, and that pane sits inside
those two promoted wrappers, so a pinch re-rasterised two full-screen layers
while a finger was moving. MapLibre redraws the map instead of scaling a
layer, so **pinch zooms the map** and nothing else moves. The + and −
buttons stay, 44px and one-handed, because they are what a driver can reach
without putting two fingers on the glass.

Turning is still the app's to do — heading up, or N Up — so the two-finger
twist is off, and so is tilt: a map left at an angle nobody chose is worse
than no gesture at all.

Every `font-size` in the file derives from `--uiScale` — sixteen tokens over
ten values, each named for the job it does rather than the number it starts
at; see The Named Step Rule. The two bar heights and the landscape rail scale
with the type, or a larger label would be clipped by a height that did not
move.

Three things deliberately sit outside it. The tap sizes, because 44px is a
thumb and not a letter. The map, which has its own zoom. And the speed sign,
whose numerals are cut to sit inside a 47px ring on a 56px plate — a road
sign is a road sign at one size.

**The Two Hands Rule.** Every control is sized from `--tap` (44px) or
`--tap-sm` (36px), never from a number, and the choice between them is the
scene rather than the screen: `--tap` for what is pressed while the vehicle
is moving — the map controls, the action rail, the navigation panel, a
popup's buttons — and `--tap-sm` for what is pressed at a stop, which is the
drawer, the settings and the cards. A control that will not read right at
44px keeps its shape and grows an invisible target instead; the switch is
48×28 with a 64×44 hit area.

Coarse is the base, because the vehicle is the base. `(pointer: fine)` hands
the density back for the desk, where the trip gets planned and where a
pointer lands exactly where it is put. Never key this off viewport width: a
phone held in landscape is still a thumb, and a touchscreen laptop is still
a mouse.

**The Elbow Room Rule.** Where a destructive control shares a row with the
ones you meant to press, it takes its own end of that row and the gap that
comes with it. Size is not separation — Delete at 36px next to Go To at 36px
is the same mis-tap with a bigger surface. On a fine pointer it goes back in
line; the distance is for the thumb, not for the caution.

## Elevation & Depth

Layered, and the layering is literal: the map is the ground plane and every
panel, popup, chip and pin is a physical object resting on it. Shadow says
"this is on top of the world". Nothing that lives on the map is flat.

Depth within a panel is different — there it is done with the surface ramp
and a bevel, not shadow. Instrument faces carry a shallow linear gradient
with a 3px lip at one edge and a matching `border-image` hairline, so a face
reads as a face with a machined edge. Dividers stop where the face stops
rather than running across the bevel.

### Shadow Vocabulary

- **Pin** (`0 2px 5px rgba(0,0,0,.55)`): map markers.
- **Floating control** (`0 2px 10px rgba(0,0,0,.55)`): the speed sign and map
  chips.
- **Popup** (`0 8px 24px rgba(0,0,0,.6)`): map popups.
- **Panel** (`0 8px 22px rgba(0,0,0,.6)` to `0 12px 34px rgba(0,0,0,.62)`):
  the console along the bottom edge, cast once from the silhouette its bars
  make rather than off each of them.
- **Drawer** (`8px 0 28px rgba(0,0,0,.5)`): the side drawer, cast sideways.
- **Modal** (`0 16px 42px rgba(0,0,0,.7)`): the deepest, for dialogs.

### Named Rules

**The Above The Map Rule.** Anything drawn over the map casts a shadow from
this vocabulary. Anything inside a panel does not — it uses the surface ramp
and the bevel instead.

## Shapes

Small, hard-edged geometry. Radii run 3–10px with 6px for controls, 7px for
cards and 4px for fields. Borders are one-pixel sand transparencies, so form
is drawn with a line rather than a fill.

Two components stand outside that range on purpose: the header's GPS/battery
status pill and the map's floating chips (`rounded.pill`, 20px) are both
short enough top to bottom that the radius runs the full height and closes
into a true capsule, not a rectangle with a large corner. A stadium is a
different shape family from a rounded rectangle — every other surface in the
system stays legibly rectangular at its radius, which is what The Tight
Corner Rule actually governs.

Two pin silhouettes carry most of the identity and are deliberately different
from each other:

- **Waypoint pin** — a 26px square with `border-radius: 50% 50% 2px 50%`
  rotated 45°, giving a teardrop with one sharp point at the bottom. The
  point marks the spot.
- **POI pin** — a 22px circle with a 1.5px **dashed** border at 92% opacity.

### Named Rules

**The Mine Versus Mapped Rule.** A solid, pointed pin is something the driver
put there. A dashed circle is something the map knows about. The silhouette
carries that distinction before any colour or icon does; never blur it.

**The Tight Corner Rule.** No radius exceeds 10px on a surface that stays a
rectangle at that radius. Large radii read as a consumer app and are out of
character with the instrument face. The status pill and the map chips are
not an exception to this — a capsule whose radius has closed into a stadium
is a different shape, not a rectangle wearing a bigger number, and this rule
has no opinion on it. It has an opinion on the next control that is tempted
to round a card or a panel past 10px and call itself a pill to get there.

## Components

### Buttons

Precise and restrained: flat colour, a hairline border, uppercase tracked
labels, and a brighten-on-press instead of a hover state, because there is no
cursor in a moving vehicle.

- **Shape:** gently squared (6px radius)
- **Primary:** Burnt Orange fill, near-black text (`#12100E`), padding
  11px 12px
- **Go / Warn / Danger:** the same shape in Signal Green, Caution Yellow or
  Alert Red, each with a matched near-black text colour
- **Ghost:** transparent fill, hairline-strong border, sand text
- **Ghost Delete on a grid:** saved track and waypoint cards lay their
  buttons on a grid, where Delete cannot be pushed to its own end of the
  row, so it wears Alert Red at 70% on the border and a white-lifted tint
  (72% red) on the label: 6.3:1 on the card, where the raw red is 4.1:1
- **Selected:** the chosen half of a segmented pair — Metric against
  Imperial, Normal against Large, On against Off — is filled exactly as
  Primary is, and its unchosen twin stays Ghost. A tint was tried here and
  read as a difference you had to look for rather than one you could see.
  Note that these buttons are Ghost in the markup, so a selected rule has
  to outrank `.ghost`'s transparent fill or the ink lands on nothing; the
  shipped rule does it with an id, and adding `.primary` to the markup
  instead is the way this was broken once already
- **Press:** `filter: brightness(1.25)` — the lamp behind the switch
- **Sizes:** `sm` (8px 10px, Label small) and `xs` (6px 9px, Label extra
  small). Both carry a 36px floor on touch and shed it for a mouse; `xs`
  does not stretch. Every button in the app is one or the other — the base
  `.btn` at 44px and Label is the shape they are cut from, not a size
  anything ships at, and a new button picks a scene rather than inheriting
  the base
- **Face:** stated, not inherited. `button { font-family: inherit }` is right
  for a size and wrong for a family; see The Monospace Rule
- **Disabled:** 40% opacity and pointer-events off

### Chips

Two chips share a shape family and mean different things, because filtering
what is already on the map and choosing one category for a new waypoint are
different tasks.

**The filter chip** (`chip-category` / `chip-category-on`) turns POI
categories on and off on the map — several can be on at once. A dot in the
category's colour, a label that takes the slack, and a count pushed to a
shared right edge.

- **Style:** `#0F1311` fill, hairline-strong border, 8px radius, a fixed
  40px height so a chip carrying a "nearest 14 km" line sits level with one
  that does not
- **State:** the colour lives in the dot, as it does on the pin. On is Warm
  Sand text, a border tinted 55% of the category's lifted ink (see The Mark
  Versus Ink Rule) and 8% of it mixed into the fill. Off is muted-sand text
  on the neutral border, with the dot at 45% opacity — the same hue, faded,
  so an off category is still recognisable. Twenty-seven chips that each
  wore their colour on border, label and count read as a rainbow wall; one
  place for it reads as a key.
- **Count:** muted sand, tabular, semibold; a zero drops to 45% and regular
  weight, so an empty category is quieter than a busy one
- **Grid:** two columns where two 136px chips fit, one where they do not - a
  320px phone - so no label is ever cut short; 136px is what the widest
  labels (EV charging, Supermarket, Outdoor gear) need, scaled with the text

**The choice chip** (`chip-category-choice` / `chip-category-choice-on`)
picks the one category a new waypoint belongs to — exactly one is on. Field
(`#111513`) fill, hairline border, 5px radius. Selected trades the border and
text for Warm Sand and lifts the fill one step, to `#1E2420` — a neutral
"this one" rather than the category's own colour, because a waypoint's icon
already carries that colour and the chip does not need to repeat it.

### Cards

- **Corner Style:** 7px
- **Background:** Card (`#161B18`)
- **Border:** hairline
- **Shadow:** none — cards live inside panels (see Elevation)
- **Padding:** 10px, with an 8px gap between the mark and the text column
- **Overflow:** titles and subtitles clip with an ellipsis on one line so a
  long name cannot widen the list

### Notes and Statuses

Two small text blocks sit under controls and look similar until you read
them, so they are separate classes.

**A note** (`.note`) is a sentence explaining a control, written once and
never changing: "Keeps the screen on. If the screen goes dark, recording
stops." Note size, untracked, leading 1.45, muted sand. The more readable of
the two on purpose — this is the text a stranger needs.

**A note is short: one or two plain sentences, about twenty words.** It is
read on a phone, in a menu, by somebody who wants to get back to the map.
Every note in the menu was cut to that on 2026-10-01, at the owner's
request - they had grown to thirty and seventy words, each addition true and
each making the next one less likely to be read. What does not fit is
either said by the control itself (a Lower / Pause choice needs no sentence
about lowering and pausing), belongs in a status line, or is documentation
and belongs in the README. The words are the driver's, not the platform's:
"needs signal", not "needs a connection"; "the road signs", not
"OpenStreetMap"; "Could not keep the screen on", not a Wake Lock refusal -
the browser's own wording stays in Technical Details, where a fault is
looked for.

**A status** (`.poi-status`) is the app reporting what it currently knows,
and its text changes: "No home set", "696 South Australian sites, updated
2026-09-04", a Wake Lock refusal. Meta size, lightly tracked, leading 1.5,
muted sand, tabular figures so an updating count does not shuffle the line.

The two were once told apart by their face, and are now told apart by size
and tracking — a status is the quieter, because it is the app talking about
itself rather than to you. The test has not changed: if the line would read
the same tomorrow it is a note; if the app is telling you a value, it is a
status. A note that has gone wrong takes Alert Red Lit and stays a note.

**Every note has the same shape: what the control does, then the one thing
you would otherwise get wrong.** It is what the good ones were already doing
and what the rest had drifted away from. One restated the value its own two
buttons already carried — *Kilometres, km/h and metres.* — and so described
nothing. One opened with "Then" and only parsed if you had just read the
buttons above it. One pointed at a download flow that had been taken out two
releases earlier. A note is a stranger's only briefing on a control: not a
place to restate the label, and not documentation.

**The second half of the shape is where the honesty lives**, and it is the
half that earns the note its room. Terrain Shading ends "with no signal the
map draws flat", because the elevation it shades from is fetched from the
network and is not in the worker's shell — an app whose first principle is
that nothing may quietly depend on a connection has to name the features that
do. Over-Speed Alert ends "Limits can be wrong - trust the road signs". Short
does not mean flattering: the half that gets cut is the explanation, never
the warning. A note that only flatters the control is the confident surface
this system forbids everywhere else.

**A path is set out as a path.** Where a note has to send somebody into the
phone's own settings, the steps are joined with arrows — *Settings → General
management or Accessibility → Text-to-speech* — rather than with commas.
Written as prose the Android text-to-speech route ran to six commas in a row
and had to be parsed before it could be followed. The arrow is punctuation
here, not an icon; it is the one mark in the interface that is not drawn.

**A note is one or two short sentences, and stops.** Length was once left to
follow from the shape, on the argument that a note carrying a settings path
had earned its room — and the eight in Settings then ran from fifteen words
to a hundred and five, which is a paragraph under a toggle. That was the
wrong call. These are read at a camp with the light going and a meal on, by
somebody who wants to know what a switch does and get back to it.

They run from ten words to thirty-two now, a hundred and fifty-three between
all eight, and every one of them sets in two lines at the Large text size on
a 360px phone. Thirty-odd is the ceiling and not a target; most sit near
fifteen, and the whole of Settings from Units to Home now arrives in one
screen instead of trailing past the fold.

**What a cut takes is the explaining, never the warning.** The Navigation
Voice note no longer says the voice is stored on the phone, because "works
with no signal" is the part that changes what a driver does and the rest was
the app describing itself; the Over-Speed Alert note no longer gives the band
it falls quiet in. Neither was untrue — both were talking past the question.
What survives every cut is the honesty half — *with no signal the map draws
flat*, *trust the sign beside the road, not this* — because carrying that in
the fewest words is the whole reason the line is there.

### Verdicts

**A verdict** (`.gps-state`) answers the one question a section exists to
answer, before any of its numbers: is this working, and if it is not, what do
I do about it. One block at the top of the section, built like a heading
rather than a row — the heading colour, a 3px rule down the left in the
state's own colour, the answer in the interface face at label size and
uppercase, and under it one sentence at note size.

Three states, in the diagnostic colours the rows below already use: **Signal
Green** working, **Caution Gold** working poorly, **Alert Red Lit** not
working. Every unhappy verdict carries an instruction. A diagnosis a driver
at a track junction cannot act on is not worth the line, and the state this
app most often has to report — the browser has blocked location — is a
setting two taps away that nobody finds by being told "denied".

The pattern earns its place by what it replaced. GPS & Location was nineteen
key-and-value rows in 9.5px grey, in the order the checks run rather than the
order they matter: "Page scheme https:", "Secure context yes", "API present
yes", and only then "Permission denied" — with no instruction anywhere, and
"Arrow follows nothing yet" and "Compass raw 142 deg, screen 90 deg" below.
It is a developer's console, and it was the first thing a stranger saw when
their map would not follow them.

Now: the verdict, then five or six rows worth reading at a stop — where you
are, how close that is, how high, how old, the compass, whether the screen
will stay on — then **Technical Details**, shut, holding every row that was
there before. None deleted. Each was added to catch a real fault on a real
phone: the secure-context rows caught the app being opened from the Android
downloads list, and the two compass numbers are what tell a screen-rotation
error from a sign error when the arrow points the wrong way. A fault is
exactly when somebody goes looking for them.

The rule generalises. **Where a section holds both an answer and its
workings, the answer goes on top in plain words and the workings fold away.**
A value a stranger cannot act on is a diagnostic, however true it is.

**The Unverified Reading Rule.** A readout that cannot be trusted is not
shown. The battery cell is the case that named it. The Battery Status API
defines "no battery information available" as a full battery on the charger —
level 1, charging, chargingTime 0, dischargingTime Infinity — and a browser
that refuses on privacy grounds hands back exactly that quartet rather than
an error. Brave blocks the API and asserts those four values in its own
browser test, and a Play Store app is a window on the live site opened by
whichever browser the phone calls its default. So a phone on four percent
was reading **100%, plugged in**: the most reassuring lie the bar could tell,
in the one readout whose whole job is saying whether the phone lasts to the
next town.

Those four values are also what a real phone at 100% on the charger reports,
so a single reading cannot tell them apart — only watching can, because a
real battery moves and a blocked one never does. The cell stays off the bar
until something about it changes, which on a real phone is the first percent
it drops or the moment the cable comes out, and the reason sits in Technical
Details. **An instrument that might be wrong is worse than one that is
missing**: a missing one sends you to look, a wrong one stops you looking.

### Inputs

- **Style:** Field (`#111513`) fill, hairline-strong border, 4px radius,
  16px type — the better size to type into on a phone, and it keeps the
  field independent of what the viewport meta happens to allow
- **Focus:** border becomes Burnt Orange; no glow, no ring. Every field type
  has one, selects included — the native outline is removed here, so a
  control that does not replace it has no focus state at all
- **Select:** the native arrow is replaced with two muted-sand gradients
- **Caret:** Burnt Orange Lit, so the insertion point belongs to the palette
  rather than to the browser

### Heads-Up Display

The signature component, and the one place in the app that draws straight on
the map with nothing behind it. The five readings lie over the top of the map
in an ink that follows the map, every glyph, tick and outline drawn twice — a
wide stroke of halo under the ink, the way the map draws its own names:

- **No backing.** It sat on a fade of the panel colour, 85% behind the tape
  and 58% behind the figures, in Instrument White. It was asked to lose the
  fade and to carry more of the app's own colour, look newer and read better.
- **Day and night ink.** By day the ink is Panel green (`#1B211D`) on a
  white halo: the day map is pale, and a dark figure on it holds in sun
  where a white one with a shadow washes out. The halo was sand
  (`#F4EEDD`) until the dark figures were reported hard to read — a sand
  edge disappears on a cream map — and sand now fills only the heading box.
  At night, on the dark map, the ink is sand (`#F1E9D2`) on a near-black
  halo (`#0F1311`). Labels are Burnt Orange, deepened by day (`#A9441F`,
  5.9:1 on the white halo) and lit at night.
  The switch is the night map's (`Night.apply` sets `.map-night`), so the
  display turns with the map and never on its own clock.
- **The halo** is the figure's own shape laid round it in the halo colour —
  twenty-four zero-blur text-shadows, sixteen at the radius (1.75px round a
  readout, 2.75px round the speed, thinned from 2.5 and 4 as a little too
  thick) and eight at half — so the outline is the
  letter grown outward: it follows every curve and rounds every corner. A
  text stroke did the job for a build and mitred the corners of a 4 or a 7
  into spikes. Under it all is a dark drop shadow (0 2px 3px, 70%; 0 3px 5px
  on the speed) applied as a filter to each readout, so it is cast by the
  outline and the figure together, not the letter alone. The way here: a
  soft glow of the halo's own colour, hard to read by day; a drop shadow at
  50%; a white outline and the shadow at 70%; then outline and shadow as
  they are now. The tape and the gauge carry the same shadow, also as
  filters. The tape's ticks and rule are drawn as two passes, halo
  then ink, across the whole strip — drawn tick by tick, each tick's halo
  would notch the rule — rather than with a filter, which would redo itself
  on every degree of heading.
- **Heading tape:** straight, across the top, at 4.2px a degree (21px between
  five-degree ticks) on every size, slid along under a burnt-orange caret.
  Cardinals in the ink, N in the label orange, tens of degrees as small
  numerals. Dimmed to 35% with no fix.
- **Heading box:** the heading in figures — `E 093°` — in a solid box on
  the tape under the caret, joined to the caret's tip by a burnt-orange
  lubber line: a rectangle with 5px corners, filled with sand by day and
  near-black at night, outlined in the ink with the halo round it, and a
  drop shadow. It was an outline the map showed through, then a tag with a point
  rising to the caret; it was asked for solid, then for a plain rectangle
  and a line. Drawn to the window's box by `layoutHud`; the tape parts
  around it (ticks and letters stop 6px short and fade in over 10px). One
  width for every heading, the widest, so the box and the gap stay still as
  N becomes NNE.
- **Speed:** large figures — 64px, less where that will not fit; 52px on a
  phone on its side — in the interface face at weight 900 with tabular
  digits, its unit on the digits' baseline beside them. The baseline is
  measured in the phone's own face by `alignSpeedUnit`, not fitted to one.
  The label is not drawn; the unit and the size say what it is.

  The figures sit in a box **three digits wide whatever the speed is**,
  measured at each size and right-aligned, so 99 becoming 100 moves nothing
  but the figure — not the unit, the roundel or the gauge. Over the posted
  limit, while the over-speed alert is sounding, they turn Alert Red
  (`#CF533D` by day, `#E07C63` at night) — see the over-speed alert under
  Speed Sign.
- **Speed limit:** the regulatory roundel — black numerals in a red ring on
  white, without the roadside plate — collared in the halo colour, 40px, on
  the middle of the bar under the heading box, centred on the speed's
  digits. It stood beside the speed for one build and was asked back to the
  middle. Where the widest readouts crowd the middle, their figures give a
  little first — up to 15%, no more than it takes — so the roundel keeps
  it: Large text on a 360px phone stood it 3px left of the middle until it
  was asked to be central, and the readouts now give 4% there instead.
  Where the middle would take the speed under 48px, it stands beside the
  speed, 12px off its unit and as near the middle as the readouts allow;
  a phone on its side and the three-row bar always have it there. Hidden,
  it keeps its place.
- **Gauge:** eleven dashes under the speed — ten from nothing to the posted
  limit and one past it — with a 6px gap where the limit falls, and that gap
  stands under the middle of the roundel wherever the roundel is. Its foot
  stands on the time readout's baseline, so the bottom of the band reads as
  one line; it was 8px under the speed and read as sitting high beside the
  time, and 8px is still the least it keeps from the speed. Each dash
  is as wide as puts it there (14px on a 360px phone). The two dashes either
  side of the gap are the markers: the last tenth to the limit outlined in
  Burnt Orange, the tenth past it in Alert Red, so the pair sits centred
  under the sign whatever the speed. Twelve dashes, two past the limit, put
  the coloured end off to one side of the sign; twenty to the limit and two
  past centred as well but read as a row of dots at 6px each. The dashes
  fill in the ink as the speed climbs, Burnt Orange for the last tenth and
  past the limit, and Alert Red only while the over-speed alert is sounding
  — the same state that colours the figure and sounds the chime, so none of
  the three can disagree. Unlit, a dash is the ink's border at 45% inside a
  full-strength halo ring — the same white outline as a lit dash. It was the
  whole dash at half opacity, ring and all, and on the phone the unlit
  dashes looked as if they had no outline.
  Hidden, keeping its place, whenever the roundel is.
- **Readouts:** altitude, distance and time, stacked at the right: the label
  in orange at 10px, the value in the ink at 18px weight 800, the unit after
  it. 23px apart.
- **One layout, phone and tablet:** an upright phone, a tablet either way
  up and a desktop window all get the same display, at the same sizes: the
  tape across the top with the heading box on it, and straight under it one
  band — the speed at the left with the gauge under it, the roundel on the
  middle under the heading, the readouts stacked at the right. The speed is
  sized to fit: the largest, from 64px down, that leaves the roundel on the
  middle 12px clear of a three-figure speed and of the widest readouts (56
  on a 360px phone; at Large text, 46 drawn at 53, with the readouts' figures
  at 96%).
- **A phone on its side:** the one exception, with no height to give the
  tape a row. Speed, roundel and gauge at the left, readouts stacked at the
  right, the tape in the clear stretch between them, running the same
  distance either side of the caret, measured past a three-figure speed and
  its roundel and faded in over 32px.
- **Three rows, the fallback:** an upright phone too narrow for the band with
  its speed at 48px or more — 320px wide — stacks the tape, then the speed
  with its roundel beside it and the gauge under them, then the readouts in a
  row with each label over its figure, with a 74px speed.
- **Rhythm:** the tape's line at 10px, its letters ending at about 41, the
  heading box centred at 27 with the lubber line running up from it to the
  caret's tip. On an upright phone the band starts at 46, and the roundel at
  least 12px under the box — the band steps down to make that room on a
  narrow phone. The figures end 115px into the map on a 360px phone; nothing
  is drawn below them, and the 14px under them is room for the turn bar and
  the chips.

Nothing in it takes a tap, so the map under it still pans.

### Navigate, And The Action Row

Navigate is a big disc in the bottom-right corner, in Primary (Burnt Orange,
near-black ink, collared in the panel colour), and it is the only control
down there until it is tapped:

- **Open:** the first tap raises the action row - Record, POI, Waypoint and
  Favourites, a quarter of the width each - over 0.28s on the panel curve,
  and Navigate gives the press back with a quick squeeze. It leaves the same
  way and a little quicker, 0.22s on the curve the app dismisses things
  with. Under reduced motion it appears and fades instead.
- **Which edge it comes from** follows where it opens. Dropped into the
  console's slot it rises from under the bottom of the screen, because down
  there nothing stands between it and the edge and a bar rising into the
  corner it belongs in beats one crossing the map to get there. Opened above
  a bar it cannot come that way - the bars are in its path and it would have
  to climb through them - so it slides in from the right. Deciding the place
  moves it between those two waiting positions, which is a transform change
  like any other: nothing moves while that is settled, or the open would
  carry on from wherever the move had got to.
- **Where it opens:** directly above whatever is on screen. With a bar in
  the console it sits a gap above it, full width, clear of Navigate's
  collar; with the console empty it drops into the console's own slot -
  where the bottom bar would be, in the console's shape, curving around
  Navigate on a plate of its own - so a menu opened with nothing running
  comes up under the thumb rather than floating a bar's height above
  nothing. The drop costs that end 43px to the curve, so it is taken only
  where the words still fit the shorter line it leaves: measured when the
  row opens, not keyed to the screen. Which place it gets is settled then
  and left alone while it is up, so a bar arriving as an action is chosen
  cannot move the row out from under the finger that chose it.
- **Navigate:** a second tap navigates, and puts the row away. The screen it
  opens has Navigate Home beside Search - the one destination the phone
  already knows, one press from the map instead of four letters and a pick
  from the suggestions. With no home stored it reads Set Home and turns the
  screen into the one that sets it, so it is never a button that does
  nothing.
- **Recent destinations:** with nothing typed, that screen lists the last
  five places navigated to from a search, newest first, in the type-ahead's
  own row - the name, where it is and how far. Pressing one starts the
  route, so a place gone back to is one press and not its address typed
  again; the cross beside it takes it off the list. It keeps the place and
  not the words that found it, so it asks no geocoder and works with no
  signal. Only a search that was navigated from counts: Go To is a look, a
  waypoint or a favourite is already kept, and home has its own button. Two
  answers within 30 m are one place. A search that has been navigated from
  is cleared, so the screen opens on this list and not on the last search;
  typing puts the list away, and it is not offered while choosing a home.
  With the keyboard up an upright phone shows four of the five and the
  list scrolls to the last.
- **Actions:** a tap on one of the four runs it, then puts the row away.
- **Dismiss:** a tap anywhere else only puts it away; it is swallowed, so
  dismissing the row cannot also drop a pin or open a place. Escape does it
  too.
- **Sizes:** Navigate 64px on an upright phone, 80 on a tablet, 68 on a
  phone on its side. The row is a strip's height - what each bar of a pair
  gets, 39.5px on an upright phone, 47.5 on a tablet, 41.5 on its side - so
  the three of them read as one stack on the same rhythm rather than a tall
  bar parked over two short ones. Inside it each action is about 85x34, an
  icon two pixels off the gauge size over its label, with 2px clear top and
  bottom.
- **Down in the console's slot it fills it.** Whatever stands in that slot
  takes the whole of it, which is the rule a lone recording or navigation bar
  already follows, and it is the rule because the console is the disc's own
  height: 79px on an upright phone, 95 on a tablet, 83 on its side, top and
  foot level with the disc. Half of it left the row sitting in the bottom of
  the slot with the disc standing twice as tall beside it, which read as a
  bar that had nothing to do with the button it was drawn around. Sized for
  that height, the mark is about a third of it — 28px on an upright phone, 33
  on a tablet, 29 on its side, the proportion the arc's own buttons kept —
  with the word a full gap under it.
- **Inside a button:** the mark is a shade under half the strip's height —
  17px on an upright phone, 21 on a tablet, 18 on its side — a pixel above
  its word, which leaves about 5px of air above and below the pair. Off the
  strip rather than off the gauge size the closed disc uses: a phone on its
  side has the taller strip of the two and the smaller gauge, so a flat
  subtraction from the gauge gave the taller bar the smaller mark. The
  console's controls stand in a full 6px of air, and these do not, because
  they carry a word as well as a mark: matching it meant a 13.6px glyph under
  an 8.4px label, and a mark only half again the size of its own caption
  stops reading as a mark.
- **States:** Record keeps red while recording and amber while paused.

These four used to unfold onto a curved plate around Navigate, each the same
thumb-reach from it. The arc was the better picture and the worse bar: it
opened over the bottom-right corner, so the console had to fade out and step
aside for it, and a driver choosing what to do next lost sight of the route
they were on and the track they were recording. A bar above the console
takes nothing off the screen to show itself; each action keeps about the
area the 60px disc had, half as wide again and a little over half as tall;
and the zoom column stays where it stands on any screen tall enough, because
the row's top is lower than the arc's was.

The zoom buttons are always on the right-hand side, and down the middle of
the map. A column on the right edge, centred on the map itself and then held
off both ends — never up under the heads-up display, never down into the
console. Centred on the map rather than in the clear stretch above it,
because those are not the same place: that stretch ends at the top of the
action row, so centring in it left the buttons a long way above the middle
of what the driver is looking at, and close enough to the top of the map to
crowd the turn bar. A screen with no room to centre lands where it always
landed, because the clamp is the old placement's own limit.

How many rows it takes is still measured against the clear stretch: five
where the stretch above the raised action row holds them with 10px to spare,
else the longer stretch clear of the closed disc, stepping aside while the
row is up; and where even a column of five will not fit - a phone on its
side - folded into as many rows as the height holds, evened out, in columns
from the right edge inward: +, - and recentre down the edge, the orientation
and simulation buttons beside them. Never a row along the bottom: on a small
nav screen that put them under the other thumb and pushed the console's bars
along. It is measured, not keyed to orientation: a tablet or a desktop
window on its side keeps the single column. It is measured against the
tallest the screen has been at its width, so Android's system bars sliding
up on a swipe move the console with the bottom edge but leave the zoom
buttons where they are; a width change or a drop of more than 120px is a
real resize and starts again.

### The Console

Navigating and recording share one bar along the bottom edge of the screen.
It draws the full width, and its height is the Navigate button's — which is
the collar's diameter and not the disc's, 79px on an upright phone against a
disc of 64, because the ring is what the eye takes for the edge of the
button. **Exactly that and nothing more**: 79px on an upright phone, 95 on a
tablet, 83 on a phone on its side, with its top edge level with the top of
the disc and its foot level with the disc's foot. The gap between the two
bars lives inside that height rather than on top of it — added, it stood the
console a gap taller than the button and put its foot half a gap below the
collar's, which read as a bar overshooting the thing it was drawn from.

The right end curves around the disc on a circle **one gap clear of the
collar** — the same 6px of air the two bars keep between themselves, so the
spacing around the disc reads as the spacing inside the console. It was a
flat 12px, which was the standoff the two cards this replaced already kept
and had nothing to do with either the collar or the gap. The circle passes
through the console's own corners, which is what sets how far the box stops
short of the right edge and how deep the bite runs: 71px and 23 on an
upright phone.

Recording takes the top and navigating the bottom, because the bottom is the
thumb's half and a route is the thing being driven. They are two bars rather
than one split in two, so 6px of air runs between them - the tightest gap in
the system's own range, and enough to read as air. A pair is half the
console each less half that gap: 36.5px on an upright phone, 44.5 on a
tablet, 38.5 on a phone on its side. The split falls on the disc's own
centre line, so the two of them wrap the same amount of it. Either bar on
its own has the whole console and the whole curve with it. When the second
arrives the first gives up its share over 0.24s rather than jumping out of
the way, and the arriving bar unrolls out of the edge it keeps as it fades
up; a bar that leaves folds back into that edge. The console stays where it
is while the action row is up: the row opens above it rather than over it,
which is the whole reason it is a bar and not an arc.

The face, the one-pixel edge and the curve are a drawn path, not a box with
a border and a radius: a border follows a box and a mask would take the edge
off with the fill. Every corner of that end is rounded, and neither of them
is a corner a radius rounds - they are where a straight edge runs into the
disc's circle, about 40 degrees at the outer end and a right angle at the
inner one. Both are filleted: a 6px arc tangent to the edge and to the
circle, which gives the end a nose that cradles the button. The sharper the
corner the further back along the edge its fillet starts, so the two are the
same radius and different lengths; that is the geometry rather than a
mistake.

Each bar draws its own shape, to the box it has at that moment, rather than
holding one shape and being cut to its share - a cut edge cannot be rounded,
and both of these need to be. The cost is that a change redraws two paths of
eight segments on each of its frames, which is not the frame loop and
nothing like it: it runs when a bar arrives or leaves and stops when the
transitions do. It is drawn from where each bar is laid out rather than from
where it is painted, so nothing that moves a bar without moving its box can
bend the curve around nothing. The shadow is cast once, from the silhouette
the bars actually make.

What each bar carries is fitted to the room it has - measured with the
widest figures it will ever hold, a four-figure distance and PAUSED, so the
form never changes under a driver as a number grows - in four steps, each
tried in turn and the first that holds kept:

- **Full:** a bar on its own, at the console's full height. Navigation
  carries the destination, three readings - each a figure over the line
  that says what it is: KM LEFT, MIN, ETA PM - and Cancel down the right; recording carries the dot, the track and its
  state at the left with Pause and Stop & Save at the right, at `--tap`,
  because a bar on its own has the height for them and a recording is paused
  while moving. A pair is half that height, which is one line, so each bar
  puts everything on that line and spends the width instead: the
  destination, then the readings in a row with their labels off, then
  Cancel; the dot and the track, then the state, then Pause and Stop.
- **Dense:** Cancel, Pause, Resume and Stop become drawn glyphs - about a
  hundred pixels of width, and the cheapest thing in the bar to give up. The
  words stay on the buttons for a screen reader; only the drawing changes,
  and Resume shows as a play glyph on a button that turns green. An upright
  phone reaches this with the recording bar on its own, and with the
  navigation bar whenever the destination would be cut short beside the
  word: the name takes Cancel's room before it loses a letter.
- **Tight:** the travel time goes, being the reading the arrival already
  implies, and in a pair the names and figures come down a step. An upright
  phone's pair is here. A bar on its own keeps its size: it has run out of
  width for three figures, not for two.
- **Bare:** the arrival goes as well and the distance stands alone. A 320px
  phone's pair reaches it.

**The trip is read at the size the speed is.** A bar on its own prints its
three figures in Read, 17px, the size the stat bar prints its own, because
they are the same thing: an instrument read while moving. They were 11.5px
over a 7px label, and the report from the road was that the trip details
were hard to read. What had held them down was the unit. "8888.88 km" is
ten characters and a third of a 375px bar holds six at this size, so the
figure had been sized to fit its own unit. Now the figure is digits and
nothing else, and the unit sits on the line under it with the word that
says which reading it is - KM LEFT, MIN, ETA PM - at Micro, 8.5px, where
the stat bar keeps its own. The travel time gives its label up to its unit,
which says the same thing; over an hour it reads 1:05 over H:M, as the stat
bar's elapsed time does. The distance carries no more than is read at a
glance and never more than four characters: metres under a kilometre, then
to ten metres, to a hundred and to the kilometre as it grows. The
destination comes up from 11.5px to Body, 13px, and the note that takes its
line off route from 8.5 to 11.5.

Measured with the widest figures the bar holds, alone and in a pair, at
both text sizes, from 320px to a tablet: nothing runs out of its box.
Against the bar it replaces, at 320, 360, 375 and 384px, none shows fewer
readings than it did. A 320px phone's bar on its own
shows three where it showed two, and so do a 360 and a 375 at the larger
text size. In a pair the strip is one line and has no line to put a unit
on, so the unit stands beside its figure, small, and the figure comes up
from 11px to 13, which the shorter figures paid for. It stops there and not
at 17 so that the strip takes no more of the line than it did, and keeps
what room it had for the arrival and the name. Where a pair has the width -
a phone on its side, a tablet - its figures are 17 as well.

The destination keeps room for a word at every step, and a word is a count
of letters rather than a count of pixels: 48px is about six of them at the
full size, and the floor is measured off whatever size the step has set, so
it comes down with the type and up with the Text Size step. The track's name
is not held to it - you know what you are recording - but the recording
buttons are held to half the bar, because spelled out they come to 218px of
a 375px phone's 257 and left the track called FLIN... on a bar the width of
the screen.

A pair's controls stand a gap clear of the strip's edges — the same 6px that
runs between the two bars and between the console and the disc, so every
piece of air along the bottom edge is one number — and 8 to 12 from what
they sit beside. What is left is the control: 24.5px on an upright phone,
32.5 on a tablet, 26.5 on its side. That is well under the 44 The Two Hands
Rule asks for and a strip is half a console, so it is the one place that
rule cannot be met; they are given the width instead, which is the trade it
names — 36px on a phone where the words have gone, 58 to 89 on a tablet
where they have not. They were 29.5px and nearly filling their bar, which
read as a box packed to the edges rather than an instrument with room in
it. A bar on its own has the room for --tap, and takes it.

A strip drops the navigation arrow and leads with the destination. It is
19px of a 253px line, and what it buys is the name: PORT AUGUSTA fits, where
the strip used to run out after PORT AUG. The strip is known by what it
carries - a destination, its figures and Cancel - where the recording bar's
is a dot that blinks.

Both bars are cut from the same plate as everything else framing the map:
the face is `--face`, the bevel the top bar wears, drawn as an SVG gradient
because the plate is a path; the edge is Hairline Strong, the sand line
every plate on the map is drawn with. They were framed in Navigation Blue
and Alert Red, which made the console two coloured badges - the blue one the
phone's own map, the red one louder than the route it sat under. What each
bar is doing is said inside it, so the frame is a frame. The navigation
bar's figures and their labels are Instrument White, as the stat bar's are;
the destination is sand, as the track's name is.

### Fuel Calculator

A section of the menu, used at a stop: Vehicle, Trip, Range, Fill-Up Log
under sublabels, in that order because each feeds the next. It brings no
component of its own. The fields are the track dialog's, two to a row. The
two answers - fuel and cost for the trip, and whether the tank reaches it -
are the GPS section's verdict block: the figure or the verdict as the
heading, the working as the sentence under it. **Reaches it** is Signal
Green, **Only just reaches it** (under a tenth of the trip, or twenty
kilometres, to spare) Caution Yellow, **Short by** Alert Red Lit, and the
words carry it without the colour. The fill log is the diagnostics rows.

Sealed or off-road is a segmented choice, because it is a state of the trip;
Quarter, Half, 3/4 and Full are plain buttons, because they are a way of
typing a number and not a state. Add Fill is the section's one Primary.

Litres, cents a litre and L/100 km whatever the units are; distances follow
the units. The section says where its servo list comes from and what that
list is missing, in the note at its foot, rather than printing "no fuel on
this route" as if it knew.

### Menu Badge

The menu button wears the start screen's compass badge in its finished
state, 30px, with its strokes thickened for the size. The bar's left padding
equals the gap before the wordmark, so the edge-to-badge and
badge-to-wordmark gaps match: 17px each on a phone, 12px with a mouse.

### Speed Sign

The Australian regulatory roundel, in the heads-up display beside the speed:
a white disc with an `#C8102E` ring 11% of its diameter and near-black
numerals, 40px on a phone or a tablet, 38 on a phone on its side, with a
2px panel-colour collar. It is not themed and does not follow
the palette — it is a road sign, and it is recognisable because it keeps the
sign's colours. The roadside plate is gone: floating over the map it read as
a sticker. Three digits drop the type size to keep the ring clear, and it is
never shown empty.

**It shows what a driver would know from the roadside.** A limit holds until
the next sign, so the roundel does too:

- **Posted:** the road under the vehicle, going the way the vehicle is
  going, carries a limit. A limit signed one direction at a time is not in
  the road packs - one way in about two thousand - and driving onto one from
  the same road, the last limit carries on as below.
- **Carried on:** a stretch with no limit of its own that continues the road
  already signed - the same route number, or the same name - keeps the last
  limit.
- **Over a gap:** off every mapped road for a moment - a wandering fix, a
  bend drawn across its corner - the last limit stays for 150m or 12 seconds
  while still heading the same way.
- **A street with nothing posted:** 50, the built-up default. Over half the
  back streets in the packs carry no limit, because nobody signs one and so
  nobody maps one, and a roundel that went dark at every side street read
  as broken. Of the streets that do carry a limit, 99% carry this one. Only
  for a residential street, after everything above, and not in the Northern
  Territory, where the default is 60. It is wrong on the few streets signed
  above it that nobody has mapped a limit for, and those are corrected in
  the road data rather than here: a limit a driver has read off the sign
  goes in `tools/road-fixes.json`, and the road packs carry it as the
  road's own.
- **Gone:** a turn onto any other road with no limit posted, or nothing
  known at all.

The roads come from the road packs the router already holds - every drivable
road in the country, with the limit OpenStreetMap had for it at the monthly
cut - so the sign needs no signal and nothing is fetched for it. Where the
road under the wheels has neither a name nor a limit - a slip lane, a piece
of a roundabout - the nearest road that does post one answers, rather than
the sign blanking at every junction.

**The over-speed alert.** A roundel in the corner of the display is no use to
somebody whose eyes are on the road, so the same limit is heard as well as
seen — and the speed figures turn **Alert Red Lit** at the same moment,
wearing the same `.over` a count past its limit already wears. Colour for a
noisy cabin or a phone on silent, sound for eyes that are not on the display.
One test drives both, so they can never disagree about whether you are over,
and switching the alert off takes the colour with it rather than leaving the
display saying something the driver has turned off.

The chime is two rising notes a fourth apart, F sharp then B, triangle rather
than square so it carries over an engine without sounding like an alarm
clock. Synthesised from an oscillator, because this app is one HTML document
and an audio file in it is either base64 in the page or a second request to
cache offline forever.

Off until it is switched on, in Settings. An app that starts making noises in
a moving vehicle without being asked is worse than one that stays quiet.

Three rules keep it a driving aid rather than a gimmick, and they are the
same three that keep the roundel honest:

- **It only speaks when the sign is showing.** It is handed the limit by the
  same call that draws the roundel, so the sound and the sign can never be
  about different roads — and a hidden sign is what clears it.
- **It uses the speed the satellites report**, a Doppler figure rather than a
  distance over a time, so a jumping fix cannot set it off. A phone that
  reports no speed at all can never trigger it, and the line under the switch
  says so rather than leaving somebody trusting a chime that is not coming.
- **Three km/h to start, and the limit itself to stop.** It takes three over
  to sound, so a cruise sitting on the limit cannot chatter at it — and once
  it is sounding it keeps sounding, every five seconds, until the speed is
  back **at or under the posted limit**. The three is a threshold to start
  at, not a band to fall quiet in. It was both, and the difference was the
  whole of a bug: easing from four over to one over stopped the reminder
  without re-arming it, so picking the speed back up said nothing, and
  between that and a thirty second gap a driver sitting a few over heard the
  chime once in a drive. Dropping to the limit re-arms it, so the next time
  over sounds at once rather than waiting out a repeat.

The sentence under the switch says where the limits come from, because the
app is not the authority here and should not sound like one: *those limits
come from OpenStreetMap — they are missing on many roads and can be out of
date, so the sign beside the road is the one that counts.*

### Route Line

Navigation Blue, 5.5px, on a near-black casing twice its width, round at
every end and join.

**A curve, not a ruler between points.** The road packs hold a bend as the
fewest straight pieces that stay within a few metres of it, and the line
used to be drawn piece by piece: an elbow every thirty-odd degrees round
anything that curved, which at the zoom a turn is driven at read as a route
that did not know the road. It is drawn through the same points as a curve
now. A bend in a road is run through; a corner between two roads is rounded
on the inside, by about the arc a car takes; turning round stays a point.
The curve never stands more than a metre off the straight piece it
replaced, because a road mapped straight is drawn straight underneath it,
and a line bowing out of the road it is on is worse than an elbow.

**On the road, not beside it.** A smooth line a lane's width to one side is
still wrong, and at the zoom a turn is driven at that is what five metres
of slack in the road packs came to. They hold a road to two now, and the
line sits within a metre and a half of the surveyed centre for all but a
hundredth of its length.

**The vehicle rides the curve.** While it is on the route the arrow is
drawn on the line and pointed along it, and the line it is drawn on is the
one on the screen. Through a bend it turns a few degrees at a time with the
road, where it used to hold one heading down each straight piece and jump
at the joint. The line turns the arrow no more than 25° from the way the
GPS says the vehicle is moving: carry straight on past a turn and the arrow
goes straight on too, rather than leaning round a corner nobody took.

**What has been driven stays drawn.** A recalculation joins the new route
to the line already driven, so the route on the map is one line from where
the trip began however many times it has been worked out again. The wrong
turn is part of it: it is a road that was driven.

**Other ways there are grey.** Up to two, under the route, 4.5px on a
lighter casing, so the one colour on the map that means "this way" stays
the route's. Each carries what it costs on a chip in the map's own plate,
on the stretch of it that is not the route's - `+4 MIN`, `−1 MIN`,
`SIMILAR` - and the chip is a button at the small tap size, because it is
what is pressed to take that way. So is the line. They are looked for a
moment after the route is drawn, never before it, and one that turns round
in the road or differs from the route by a block is not shown.

**The chip sits where the grey line can be seen.** It is put on the part of
that way's own stretch the screen is showing, clear of the bar across the
top, the console and the buttons down the right, and it stays put until
that spot leaves the screen. It was first pinned to the middle of the
stretch, which is right on a map of the whole trip and nowhere on the map a
trip is driven on: at driving zoom the middle of a way round is kilometres
off the glass, and the report from the road was a grey line with no label.
Measured 94 m short of a fork at zoom 18, the chip that had been 6,000px
off the screen was on the grey road leaving the junction.

### Route Choice

**The direct route, and then the quick one.** The route is the one that
takes least time, with every metre of it counted against it a little: a
longer way has to save twenty seconds a kilometre to be chosen. The times
are estimates, and two routes a few seconds apart are the same route as
far as anybody can tell; between those the shorter is the one a driver
calls direct. Turning round through a gap in a median is priced as the
manoeuvre it is, not as two corners.

**Avoid is a preference.** Avoid Toll Roads and Avoid Dirt Roads sit with
the navigation settings, off until asked for. On, the route keeps off
those roads wherever there is another way and still reaches a place there
is not; changing either with a route running works the route out again.

### Turn Instructions

The next manoeuvre, across the top of the map, while a route is running.

It gets the top of the map rather than a corner of it, because it is the one
thing on this screen that is read at speed and acted on immediately — every
other thing here is a reading, and this is an instruction. It is cut from
the cluster's plate - `--face`, Hairline Strong - and lettered in Instrument
White, because it is read at speed. Navigation Blue is on it once, as the
glyph's solid tile: the colour of the line on the map it describes, so the
instruction and the route still read as one thing.

**Centred on the map**, with equal margins and capped at 560px — a tablet
gets a bar the width of a bar rather than one arrow marooned at the end of a
metre of panel. The zoom buttons sit down the middle of the map, well below
it, so usually there is nothing to avoid. A phone on its side is short enough
that the middle of the map reaches up into the bar's rows, and there the bar
is **narrowed rather than pushed aside**: it keeps the same gap to the column
on its right as it keeps to the screen edge on its left, and stays centred.
Pushed aside was the first attempt, and a three-pixel graze put the bar a
hundred pixels off centre. Narrowing has its own limit — under 320px there is
not enough left to say anything, and on a 568px screen centring cost the
width twice and left a road called *Ma…* — so below that the bar gives up
being centred and takes the room on the left instead. A road name is what the
bar is for.

The column is measured, not assumed: it is one button wide upright and folds
to two on a phone on its side, which is exactly where the bar is widest, and
a right inset written as one button's width put the bar across the top of
N Up. Nothing in the bar is tappable, so a pinch that lands on it still
reaches the map.

Two lines and a glyph: **the distance in the readout face** — the third
gauge in the app, and it counts down while you drive at it — then the turn
named beside it in Instrument White at the micro label step, and under them
the road it puts you on, at Body in white at 600: the word being matched
against a street sign. The glyph is the half read first and from furthest
away, so it gets a 34px solid tile of its own, in Navigation Blue with
Navigation Ink, rather than sitting loose against the type. A
second turn within 250m shows as a dim **THEN** and a small arrow at the far
end: that is the one that catches people out, where you take the first and
are already past the second. On a phone on its side the road comes up beside
the turn instead of under it and the bar is one row; the map keeps the
difference.

The row holds its height whether or not there is a distance to show and
whether or not the road has a name — which out here is most tracks — so the
bar never changes size at a junction and never takes the map chips under it
along for the ride.

Distances are rounded the way a distance is read at speed and not the way the
app reports one: to ten metres under 200, to fifty under a kilometre, to a
tenth of a kilometre over it, and **Now** inside 40m. The fifty metres
between 375 and 425 is not information at eighty, and a last digit that is
always moving is movement in the corner of the eye rather than anything to
act on.

**Where the turns come from.** The route, and nothing else. The offline packs
have carried a road name on every edge since they were first cut, and the
search walks a chain of those edges to draw the line, so the corners are read
back out of a route that was already worked out — no download, no pack
rebuilt, and it works with the phone in flight mode. Out beyond the packs,
OSRM is asked for its steps and its overview drops to simplified in the same
breath, because the steps carry the whole line between them and asking for
both would send the same geometry twice on the worst connection the app ever
sees. OSRM's own turn types are not read: it knows more about a junction than
the geometry does, but the packs answer nearly every trip, and two routers
wording the same corner two different ways is worse than both being plain.

**What counts as a turn.** Not much, deliberately. The graph splits a road at
every side street it passes, so a ten kilometre suburban drive has two
hundred junctions in it and seven turns. Three rules do the cutting:

- **The angle is read on the segments either side of the junction.** Only
  leg boundaries are tested and a leg boundary is a junction, so there are
  no curve corners to mistake for one — the builder thins the geometry to a
  five metre tolerance, and 274 edges around Salisbury East came back as two
  points each. Twenty metres of window was the first attempt, and it read
  straight through the short ones: the four corners of the roundabout on
  Northbri Avenue turn −57, +54, +48 and −44 degrees and were being measured
  as +4, +11, +12 and −2, so no roundabout on that road was ever mentioned.
- **A bend has to be sharper than a turn before it is called one.** Fifty
  degrees where the name over the road carries on, twenty-five where it
  changes. The same forty degrees means two different things: on a road
  whose name continues it is the road going that way, and saying "turn left"
  would be describing a bend as a decision.
- **Nothing is said about the last twenty-five metres**, and no turning
  round is announced within 120m of the end. A destination is rarely on a
  corner, so the line has to reach its side of the road — which read
  literally is a u-turn at the front door. Arriving is the instruction
  there, and **Arrive** is what the bar says.

**Corners that run into one another are one corner to drive.** A corner opens
a group and the group swallows the junctions after it, and the whole group is
described at once — the bearing twenty metres before its first junction
against the bearing twenty metres after its last — announced at the entry,
where the decision is made, rather than at the exit where it has been made
already. The group reaches backwards as well as forwards, because a
roundabout is often entered at a junction too gentle to be a corner in its
own right, and an announcement that starts part way into one takes the net
angle with it.

Two ways in, and the difference between them is what keeps this from eating a
town: twenty metres apart is one junction drawn as two, and a leg that is
**one-way, unnamed and under 90m** is a ring arc or a slip lane. All three,
and the one-way bit is the one that matters — it is the only thing in the
packs that separates the arcs of a roundabout from the driveway of a shopping
centre. On Northbri Avenue the roundabout's arcs are one-way chords of five
to fifteen metres and the centre's driveway is a two-way service way of
forty-eight; unnamed-and-short could not tell them apart, so the entrance and
the turn into the car park past it were grouped, their two right turns summed
to 242 degrees, and the group came out as a **left**. That was a real drive,
and a right turn into the shops announced as a left one.

Distance alone was the first attempt and it was wrong the other way — a right
into Augusta Street and a left into Nile Street a hundred metres later were
swallowed into one group whose net angle came to nothing, and both
instructions vanished. A named leg is a road you are driving along however
short it is, and it ends the group.

**Roundabouts.** The packs carry no roundabout tag, so there is no exit to
count — but a roundabout is a ring of short one-way legs, and what one does
to a driver is change the direction they leave in. **One you turn at** falls
out of the grouping with no special case: the net angle across the ring is
exactly the change of direction, in from the south and out to the east is a
right turn, and it is announced at the entry where the decision is made.
Measured over rings from 10m to 40m of radius and 6 to 12 sides it comes out
square either way. Sign is deliberately no part of the grouping, and that is
the whole of what makes it work: an Australian roundabout is entered with a
veer to the left and then circulated to the right, so the first corner of one
is the opposite way to the rest of it.

**One you go straight through** leaves you facing the way you came, so the net
angle says nothing and by every rule above there is nothing to announce. That
is true of a junction and false of a roundabout — a driver coming up on one
wants to know the app knows it is there, and on a road with three of them
silence reads as the app having missed them. It says **Straight ahead**, as
an ordinary manoeuvre and not a hint beside one, because the bar has one slot
and a slot that sometimes means one thing and sometimes another is worse at
speed than a slot that always means the same.

Recognising it is the one place here that does real geometry. Angles cannot:
how far a roundabout swings you on the way through depends on how much of it
you use and how coarsely it is drawn, and three on the same road measure 159,
118 and 75 degrees — which overlaps a dogleg round a median from both sides,
Anzac Highway having one at Rowells Road at 128. Every threshold that kept
the dogleg out threw a roundabout away with it. So the test is the shape
rather than a threshold: fit a circle to the group's corners, and call it a
ring if they sit on one to within a fifth of its radius and that radius is
between 6m and 45m. A straight road fits a circle of infinite radius and a
gentle bend one of hundreds of metres, so size alone throws out everything
that is not round. Across eleven routes it fires three times, at two real
roundabouts, and not on the dogleg.

What is still silent is a roundabout the route only clips — one arc drawn
between where it goes in and where it comes out, with no corner sharp enough
to anchor a group and too few points to tell a circle from a bend. Three or
four nearly straight points genuinely do not say which it is.

**What it does not do**, and says so by staying quiet rather than guessing:
lanes and exit numbers. Speaking was on that list until Spoken Turns, below.
A straight-line trip with no roads mapped
has no corners in it and is told the truth — **Head south-west**, to the
eighth of the compass so it is not stepping between NE and ENE while you
watch it, spelled out in words because this is the one line on the screen
that is a sentence rather than a reading.

**Off the route** the tile goes solid Caution Yellow with that fill's ink,
the words go yellow and say **Off route — working out a new way**, because a
blue tile reads as an instruction and there is nothing to follow until a new
line lands. The frame stays a frame.

**The end of a route is said on the bar**, not in a toast. It holds its
last word for four seconds and folds away; a new route inside that time takes
the bar straight back. **Arrived** is Signal Green - the destination's pin on
a solid green tile with green's ink, the word in green, the name under it -
and is spoken as before. **Navigation cancelled** is the driver's own doing,
so it is neither Caution Yellow nor the accent: the route's blue drains out of
the tile and leaves a raised face with a sand edge and a sand cross, over the
name of what was cancelled. Both reach a screen reader through a live region
of their own, because the bar itself changes its distance on every fix and
is deliberately not one. They used to be toasts - a chip from nowhere under
the bar that had given every instruction up to then, gone before a driver
glancing back up from the road had found it. Off means sixty metres from the drawn line for
two fixes running — about two seconds — and then a new route every five
seconds until one takes. The route itself is about twenty milliseconds and
asks the network for nothing: a recalculation searches the graph already in
memory before it considers fetching, because the roads either end of a wrong
turn are the roads that were just being driven. It falls through and fetches
as it always did if what is in hand cannot reach the destination. Two hundred metres was the old figure and it was
most of a suburb: a parallel street is sixty to a hundred metres away, so
taking the next street over never once counted as leaving the route, and the
app followed a line nobody was driving all the way to the destination. That
two hundred was slack the corners needed before the distance was measured to
the drawn line rather than to them; measured properly, the builder's own five
metre tolerance is the whole of the error, and the rest is the phone's. Three
fixes rather than one, because a single fix bouncing off a shed is not a
wrong turn.

### Spoken Turns

The bar above is the one line on the screen that is a sentence rather than a
reading, and this says it out loud. **Nothing new is worked out here.** The
kind of corner, the distance to it, the road it puts you on and the one that
follows are all computed to draw the bar, and the voice is handed the same
values in the same breath, after the bar is drawn. A voice that could
disagree with the screen would be worse than no voice.

Off until it is switched on, in Settings, directly under the over-speed
alert and for the same reason: an app that starts talking in a moving
vehicle without being asked is worse than one that stays quiet.

**A voice that is on the phone, or none at all.** Android will happily
synthesise over the network, and a navigation voice that works in Adelaide
and goes quiet at Hawker is worse than one that was never offered — the
country this app is for is the country with no bars on the phone. So
`localService` is a gate and not a preference: a voice that does not report
itself as on-device is not used. Keeping the road names off the wire is the
same decision seen from the other side, and it is why the privacy page has
nothing new to disclose. English, because the names here are Tanunda and
Yankalilla and Coober Pedy and a voice built for another language reads them
as if they were spelled in it.

**Australian, and looked for in more than one place.** Engines do not agree
on which field carries the country. This desktop puts it in both — lang
`en-AU`, name *Microsoft James - English (Australia)* — Android has been seen
with an underscore in the lang, and Google's own voice is *Google Australian
English* with a lang of plain `en`. Reading the lang alone finds none of that
last one, and the first shipped build did exactly that: a phone with an
Australian voice sitting on it read the Flinders Ranges in a British accent,
because the ranking fell through to whatever the engine listed first. The
language, the name and the URI are now run together and matched as one
string.

The order past Australian is **New Zealand, Ireland, Britain, America, then
any English at all** — nearest accent first. It is a fallback and not a menu:
**where the phone has any Australian voice at all, the Australian ones are
the only ones offered.** Android lists English (India), English (Ireland),
English (United Kingdom) and English (United States) beside the one that is
wanted, and a control carrying five accents to arrive at the one right one is
five times the control it needs to be. The whole English list is offered only
where there is no Australian voice on the phone, because then every choice is
a wrong accent and the driver should still get to make it.

**The picker is the row under the state line**, and it appears only where
there is something to choose between: one voice is not a choice, and a
control offering it is a control in the way. So the ordinary Android phone,
which reports a single English (Australia), does not see a picker at all —
the row is for the phone that lists two, and for the desktop, where voices
are enumerated properly and *James* and *Catherine* are both there.
**Choosing one says a line in it** — an accent is judged by hearing it, and
making the driver find the test button afterwards is making them do the work
twice. The name is enough on its own for most engines; where a name carries
no country the lang is appended, because *Daniel* and *Karen* side by side
say nothing about which is which.

The picker is stored by name, and the name is checked against the phone's
list every time it is read. A voice can go — an engine swapped, a language
pack removed, or the list narrowing to Australian under a name that was not —
and a setting naming one that is no longer offered has to fall back to the
ranking rather than fall silent.

**Which Australian voice, and whether it is a man or a woman, is not the
app's to decide.** Chrome on Android does not report voices to a web page at
all; it reports one entry per language and region, so *English (Australia)*
arrives as a single choice and the voice behind it is whichever one the
system is set to. Google's engine has carried male and female variants for
every language since 2016 — numbered *Voice I* upwards, up to seven of them —
and they are chosen in Android rather than here. So the note under the switch
carries the path: **Settings → General management → Text-to-speech → the gear
beside Google Text-to-speech → Install voice data → English (Australia)**,
and Settings → Accessibility → Text-to-speech output on the phones that have
no General management. It says to choose a downloaded one, because this app
will not speak through a voice that needs a connection. If Chrome ever does
enumerate the variants, the picker lists them with no change: it is already
showing whatever the phone reports.

It is sized at **Body and not Field**. Every field in this app is 16px
because 16px is the better size to type into on a phone; nothing is typed
into this one. It is picked from, and what it holds is the name of a thing,
which is what Body is for. At Field it stood 41px tall over a 30px Test Voice
and read as the loudest control in Settings, which something touched once
should not be. The caret gained its own room in the same pass — it is drawn
ten pixels in from the right edge and five wide, and the shared rule reserved
ten, so a long voice name ran its last word into the arrow. The time picker
never showed it, because *12*, *45* and *AM* leave the whole box spare.

**Two calls a corner, timed rather than measured out.** Twenty-five seconds
to read the turn, slow and move across; four to make it. Seconds and not
metres, because five hundred metres is sixteen seconds on the Stuart Highway
and the better part of a minute on a track, and a corner announced a minute
early has been forgotten by the time it arrives. Both are floored — 400m and
40m — so a phone reporting no speed at all still says something sensible,
and capped at 1200m and 150m so a highway is not told about a corner a
kilometre and a half early.

Measured on the shipped voice at 110km/h: the heads-up *In 750 metres, turn
left onto Flinders Ranges Way* takes 5.6 seconds, which is 170m of road. It
starts at 764m and finishes 594m short of the corner. The call at the corner
— *Turn left*, with no distance and no road name, because by then you can see
where you are and the only words that help are the ones saying which way to
go — takes 1.7 seconds, starts at 122m and finishes 69m out.

**Said once, and never queued.** The distance in *in seven hundred metres* is
true when it is spoken and wrong four seconds later, so a line that cannot be
said now is dropped rather than stacked behind the one in front of it. Only a
more urgent line interrupts, and it replaces what is talking instead of
waiting its turn. The call at the corner and the off-route line are urgent;
the heads-up is not.

**A corner already named does not get named twice.** A second turn within
250m rides on the end of the first line — *turn right onto the Outback
Highway, then turn right* — and then has no heads-up of its own, only the
call at the corner. Nor is a heads-up given once the corner call is already
due, inside the near mark. Both rules came off one drive: three corners in
three hundred metres north of Hawker produced six sentences in fourteen
seconds of speech over six seconds of driving. The same three corners are now
four lines, and the whole 11.8km route with seven turns in it is fourteen
lines across 609 fixes.

**A jog is two turns, and both are said.** Right at the end of one street
and left into the next twenty metres along is *turn right onto Clayson Road,
then turn left onto Northbri Avenue* - not one junction, whose right and left
sum to nothing and leave a driver at a T with nothing said. And where the
second turn comes up sooner than its own call could be made, the call at the
first carries it: *Turn right, then turn left*. The second is still called
at its corner, unless that line is the one being said.

The same goes for a side road that turns straight after its mouth: *turn
right onto Crescent Drive, then turn left*, where the right and the bend
eighteen metres into Crescent Drive had cancelled and the route left the
main road in silence.

**A road is named once in a line.** *Then turn left onto Crescent Drive*
would be telling a driver to turn onto the road they were told, four words
earlier, they were turning onto. Where the corner after is on the road this
one goes onto, it is *then turn left*, and *Turn left* at the corner itself.

**How fast it talks is the driver's.** Speed - Slow, Medium, Fast - sits
with the voice's other rows and says a line when it is changed, the way
Loudness does. Medium is a tenth under the rate the voice was built at and
is where it starts; the built rate, which it used to be, is Fast. A road
name is heard once, over an engine, by someone looking at the road.

**Where it went is said, where there was a choice.** With a car connected
over Bluetooth the voice is sent to the car, and the status under the
switch says what happened to the last line: *sent to MY CAR over
Bluetooth*, or *Bluetooth is connected, but the last line did not go to
it*. A car that stays silent is two different faults that sound the same,
and this is the half the phone can see. With nothing connected the line is
not there. It is a status and not a setting: there is nothing to choose.
Before anything has been said it is where the next line will go, and for a
car paired for calls and nothing else it says that instead, with the
switch in Android that cures it - the one silent car the phone can
explain.

**A roundabout is one instruction: which exit.** *At the roundabout, take
the third exit onto Onkaparinga Valley Road*, given where the ring is
entered and held on the bar until it is left; at the roundabout itself,
*Take the third exit*. The bar says *Take the 3rd exit* over the road name,
beside a ring with an arrow out of it - left, right, ahead or back, which
is the way the exit goes and is the only part read at a glance. It used to
be whatever corners the ring happened to be drawn with: at Woodside, *turn
left onto B34, then turn left* for a right turn. Where the exits cannot be
counted - a route from the online router - it is *Left at the roundabout*.

**Turning around is not announced onto anywhere.** At a hundred and sixty
degrees the road you come out on is the road you went in on, and *turn around
onto Webb Road* is a sentence describing nothing.

**Off the route** interrupts whatever is being said, because whatever is being
said is about a road that is no longer under the wheels — *Off route,
recalculating*, once per time it happens rather than once a fix. **Arriving**
is *You have arrived at your destination*, said after the route is torn down
so it is the last word either way, with *In 300 metres, arrive at your
destination* ahead of it. The place is not named. It was, which read well
for Parachilna and badly for what a destination usually is - a street
address, read out number and all at the kerb, to the driver who chose it
and anyone else in the car. The bar still shows the name. A **straight-line trip** has no corners to count
down to, so its bearing is spoken when the eighth of the compass changes and
not otherwise, and never twice inside a minute — the minute is for the wander
that is real, a track that turns you through an octant and back.

**The line under the switch says which silence this is**, the way the
over-speed alert's does, because whether a phone will say anything at all is
the phone's business and not something a switch can promise: no engine, no
voice listed, none of them offline, or none of the offline ones English. On
this machine it reads *On — Microsoft James - English (Australia), on this
phone*. **Test Voice** speaks a whole instruction rather than a word, because
what is being tested is whether the road names come out right, and the road
names are the hard part.

**Still not done**, and still by staying quiet: lanes, exit numbers, and
ducking whatever is playing over the car stereo. The last is not a decision
the page gets to make — a web page hands the phone an utterance and the phone
decides what happens to the music. A native wrap could take that decision;
this cannot.

### Popups

Panel fill, hairline-strong border, 6px radius, popup shadow. An uppercase
title in the category's colour lifted to ink, an optional second line for a
place that has one, then a Meta line of category, source and distance.

**Held to 280px, and most cards never reach it.** It was 300 — Leaflet's own
default, inherited rather than chosen — which on a 375px phone is four fifths
of the screen width for something opened to read a line off. Narrowing a card
usually costs height, because the title wraps, so the question is where that
turns: measured over the fourteen cards a screenful of Hawker makes, at 280
one gains a line and thirteen are exactly the height they were, and at 270
three gain one. Below that sits a floor of what the three actions need side
by side — 184px of buttons on a short name, 214 on a long one — and a card
is sized to its own content anyway, so most of them come out around 200.
The rhythm inside came in with the width: 8px of padding rather than 10, and
a pixel or two off each gap. A card with a long name and a fuel price went
from 300×241 to 280×221, a fifth less of the map covered.

**The arrow down to the pin is the panel fill**, not the border colour — the
corner of the card pulled down to the pin rather than a wedge of something
else under it — and it is that at all eight of the anchors the map can
choose. Naming only the two straight ones left the six with a corner or a
side in them showing the library's white, which on a 375px phone is any pin
within about 158px of either edge, the side being chosen against half the
card's width.

**A popup is built when it opens, not when the map is drawn.** The same rule
the favourites list keeps — see Favourites — and for the same reason: the star
and the fuel prices on a pin's card are read at the moment a thumb opens it,
so a price that arrived since the last redraw is on the card. It is also what
makes a dense town cheap to draw. A screenful of Adelaide is five hundred and
sixty-eight pins, and building all five hundred and sixty-eight cards for the
one that gets tapped was 17ms of every redraw.

**A card stands upright.** A Leaflet popup lived in the map's pane, and
heading up turned that pane — so a card opened while driving came up tilted
with the map, and always above its pin, which for a pin just under the stats
bar meant behind the heading tape, the speed and the readings. A MapLibre
popup is positioned over the canvas rather than inside it, so it never
tilts, and it is given `padding` — the heads-up display along the top,
whatever is standing along the bottom — so a card that would run into any of
that opens on the other side of its pin instead. The card rides with its pin
while the map moves and a tap anywhere off it closes it and does nothing
else.

**The map moves so the card can be read.** Choosing a side is the right
choice measured against the wrong rectangle: it is made against the map's own
box, but the top of the map is under the heads-up display and the bottom of
it is under the console, so a pin near either edge still opened a card that
was inside the map and behind the furniture. Measured on a 375×812 phone, a
pin at the top opened a card with 49px of its head behind the display and one
at the bottom put 25px of its foot behind the console — with the pin itself
under there as well. So opening a card pans the map by the least that brings
the pin and the whole card into the clear stretch between the display and
whatever is along the bottom: the console, the action row while it is up,
Navigate itself. The least, and only when it has to — a card that already
fits moves nothing, because a map that jumps whenever it is touched is worse
than a card sitting near an edge. Nothing moves while the map is following
the vehicle either: the camera belongs to the vehicle there, and anything
moved would be taken back on the next fix.

**A card is never taller than the room it has.** Past that it is held to the
clear stretch and scrolls inside itself. A phone on its side is where this
bites — 334px of stage, 73 of heads-up display and 92 of console leave 153
for a card that wants 233 — and the part that would hang off the bottom is
the Navigate and Go To buttons.

### Dialogs

Panel fill in a 10px box on a near-black scrim, capped at 360px wide and at
the viewport height less 32px, with the modal shadow. A head carrying the
title, a scrolling body, a foot of buttons.

- **Semantics:** `role="dialog"`, `aria-modal="true"`, and
  `aria-labelledby` pointing at the title — a dialog that claims the screen
  has to say so and has to have a name
- **Keyboard:** Tab is held inside the box and wraps at both ends; Escape
  closes; focus goes to the first field on open and back where it came from
  on close
- **Closed:** `display:none`, so nothing inside is reachable or announced

### Switches

A 48×28 track with a 22px knob, and a 64×44 hit area it does not draw. Built
as a `<button role="switch">` carrying `aria-checked` — the state is the
control's, not a class's, so a screen reader and the stylesheet read the same
truth.

### Text Size

A two-step segmented control in Settings — Normal and Large — built like the
Units and Screen Lock rows beside it, and the app's answer to page zoom
rather than an extra on top of it. At Large the 8.5px gauge labels read at
9.8px and the instrument values at 19.6px, and the panels reflow around them
instead of being magnified.

There was a third step at 1.3, and it is gone. The bars scale with the type,
so it took about 32px off the map on a phone — tested in the vehicle and
judged not worth the trade. Large takes 16, which is. A saved 1.3 migrates
up to Large rather than down to Normal: whoever chose it wanted bigger.

Any new rule inherits this for free by using a size token; there is nothing
to remember. A literal `font-size` in px is now the exception and should
carry a comment saying why it does not scale.

### Favourites

A star at the end of a card top and at the end of a map popup’s title, and a
sheet on the action bar listing what has been starred. It is the third sheet in
the slot Nearby POIs and Waypoints already share — same panel, same scrim, same
back button — because it is the same kind of thing: a list of places, one card
each. What differs is the ordering. Those two answer *what is around me*, so
they sort by distance; this one is the driver’s own choosing, so it is newest
kept first, the way saved waypoints and tracks are.

**A favourite is a reference, not a copy.** It stores the kind and the id and
nothing else that moves, and the card is drawn from the live record every time
the list renders. That is the whole feature: keep a servo and its prices are
whatever SAFPIS last said, not whatever they were the day you kept it. Verified
by moving the price in the source data and re-rendering — 271.6 became 309.9 on
the kept card, and the stored favourite contains no price at all.

**A snapshot rides along, and it is not a contradiction.** POIs are loaded for
the area you are in, so a servo kept in Hawker is simply not in memory when you
are in Adelaide, and a favourites list that empties as you drive away from
things is not a favourites list. The snapshot carries a name, a category and a
position — enough to draw the card and navigate to it — and the card says
plainly that the details are the ones from when it was kept. Hide goes with it,
because there is nothing on the map to hide. When the area loads again the live
record wins and the prices come back.

A deleted waypoint is the other case, and it is different: there is no record
coming back, so the favourite is dropped rather than left as a name that does
nothing.

**The star is filled, never merely recoloured** — kept against not-kept is solid
against outline, which reads before colour does.

**And it is filled in Burnt Orange, which is a stated exception to The One
Accent Rule.** It was Warm Sand for a day, on the argument that rust means
action and every card the star sits on already spends it on Navigate. The
argument was sound and the result was not: a filled sand star against sand text
is the same weight as everything around it, and this control exists to be found
on a card you are scanning. Standing out is its whole job, and on a screen read
in full sun that beats the tidiness of the rule.

So a card may carry two Burnt Orange marks: its primary button, and the star if
the place is kept. Nothing else gets that licence — the rule holds everywhere
but here, and this is written down so the next pass reads it as a decision
rather than a slip to tidy away.

The bar button does not light up when the list is not empty either. `.act.on`
paints a control in Burnt Orange, and this system spends that on the one
persistent mode the driver chose. Having kept something is a fact about a list,
not a mode you are in.

**It can be kept as it is made.** The same star sits in the New Waypoint form’s
head — and it is the only thing there, since the close button it used to sit
beside is gone: Cancel is in the footer already saying the same thing, and one
way out of a box is enough. It holds an intention rather than a state — there is no record to
point at until Save creates one, and the favourite is added straight after
`saveWaypoints`, because until then there is nothing for its id to resolve to.
It resets with the form, so a keep does not carry to the next pin dropped, and
the toast says which of the two things happened rather than leaving the star to
be checked afterwards. One star, four places, one path: `STAR_D` is stamped
into the three that are markup, so the shape cannot drift between them.

### Orientation

The N Up toggle sits with the map controls, between Recentre and the
simulated drive — not on the action bar. The bar is for what you are looking
for: somewhere to go, what is around you, what you saved. Which way the map
faces is a property of the map, and it belongs in the column that already
holds zoom and recentre.

**Heading up is the default, and N Up is a toggle.** Off, the map turns with
the vehicle; on, it locks north up and the button lights Burnt Orange — the
needle’s filled half and the word both. It used to be a switch between two
labels, HDG and N Up, which lit the button in the mode everybody drives in and
made the driver read a word that changed under the finger to know which one
they were in. Now the everyday state is the dark one, and the button is lit
only for the choice somebody made. The name holds still for screen readers and
voice control (“N Up - lock the map north up”) and `aria-pressed` carries on
and off. Phones that had saved north up by never touching it are moved to
heading up once (`headUpDefaultApplied`, the same one-off the relief default
used); turning N Up on again sticks.

The word under the needle is **micro**, the app’s size for a word under a
glyph: at 10px N UP crowded its button, the 34px one a fine pointer gets, and
micro leaves it 5px clear each side there and 10px at 44. It is below the
detector’s 11px floor and stays there.

**The vehicle sits in the lower third while heading up.** Following in heading
up, the vehicle is held two thirds of the way down the open map — from the
foot of the heads-up display to the bottom of the map — rather than in its
middle (`CFG.HEADUP_AT`). The stat bar covers the top of the map, so the middle
showed more road behind than ahead: 266px ahead and 381px behind on a 375×812
phone, 94 and 167 on its side. Held low it is about 431 and 216, and 172 and
85. North up and whenever the map is not following, the vehicle stays in the
middle: north up, "ahead" can be any direction, and a map dragged away is being
looked around rather than driven into. Changing mode glides the vehicle between
the two over about half a second rather than jumping it. The map turns about
the vehicle wherever it is held, so it never swings round the screen as the
heading changes.

**Map Tilt leans the map 45°, and it rides with heading up.** It is a
setting, off until it is asked for — a look rather than a correction, and the
one map setting that changes how the map is drawn rather than what is drawn
on it. On, the map leans while it is turning with the vehicle; N Up flattens
it, because square to the compass "ahead" is any direction at all, which is
the same reason the vehicle does not drop to the lower third there either. A
map dragged away keeps its lean, the way it already keeps its bearing —
a lean that fell away the moment you dragged to look up the road would undo
the view you dragged it into. Changing either one glides over about half a
second on the same curve as the vehicle's drop, so a mode change that moves
both lands them together.

**The lean buys distance, not drama.** The vehicle holds the same spot on the
glass — padding is counted in screen pixels and MapLibre puts the centre on
the padded pixel whatever the pitch — so `HEADUP_AT` is untouched. What
changes is the ground: at driving zoom on a 375×812 phone the top of the open
map reaches 1,522 m ahead flat and 3,206 m leaning. Two hundred metres beside
the vehicle draws 33.8px; the same 200 m two kilometres ahead draws 20px.

**45° is the ceiling, not a taste.** The camera sees its pitch plus half its
field of view, so at MapLibre's default 36.9° the top of the screen looks 63°
off vertical — short of the 90° where the horizon comes into shot. The style
carries no sky layer, so a horizon on screen would be the map's background
colour standing in for sky. Past about 60° the style owes the map a sky
before the angle is worth having.

The gestures stay off. Turning and leaning are both the app's to do — heading
up or N Up, and this setting — rather than a two-finger twist that leaves the
map at an angle nobody chose, so `maxPitch` is raised while `touchPitch` and
`pitchWithRotate` stay false: the app may ask, and nothing else can.

**The vehicle lies on the road; everything else stands in it.** A heading
arrow painted flat on the tarmac is the point of it — it lies along the road
the vehicle is on. A waypoint or a destination is a marker stuck in the
ground rather than a mark drawn on it, so those stand upright and face the
driver however far the map leans. POI pins stand up too, and cost nothing to
do so: they are a GL symbol layer rather than page elements.

**The vehicle mark folds when the map leans. It stays an arrow.** A chevron
painted flat is the right mark on a flat map and the wrong one on a leaning
one — it is the single thing on screen meant to be an object rather than a
marking, and at 45° everything around it has stood up while it went on lying
down. A little wagon was drawn for that job first and was wrong twice over:
the mark's whole work is to say which way you are pointing, which an arrow
does better than a picture of a car, and it could never have been true to
scale anyway — a 4x4 is 4.9 m long, which projects to 2.4px at the zoom people
drive at and 6.8px at the deepest zoom once the lean has foreshortened it,
against a mark drawn at 44.

So the mark keeps VEH_FLAT's own path, corner for corner, lying on the road
and foreshortened by the lean like anything else painted on it. What leaning
adds is a spine down the middle — on the road at the point, standing 9px at
the tail — so the two halves catch the light differently either side of the
crease, 0.82 against 0.55 of full. Nothing new appears for the driver to
learn; the arrow stops being paper. The footprint is drawn a quarter larger
than the flat path, because foreshortening costs it 29% of its length and
without that quarter the mark reads smaller than the one the driver had a
moment ago: 23px long and 23.8px wide against the flat chevron's 26×19.

**A quarter in both directions, not along the arrow alone** — and that is the
part worth keeping. The first attempt stretched only the forward axis by
1/cos(pitch), so that the lean would undo the stretch and the mark would come
out exactly the flat chevron's size and shape. It does, pointing straight up
the screen. Turned ninety degrees that same stretch lands across the screen
where nothing foreshortens it, and the arrow draws half again too long — a
sliver. Heading up the yaw is always about zero, so the fault would almost
never have shown; it would have waited for a driver who dragged the map to
look up the road. A uniform scale cannot distort at any yaw.

The picture is redrawn only when the vehicle turns relative to the map, in 4°
steps, which heading up means almost never: following, the camera's bearing
*is* the vehicle's heading, so the two cancel and one picture stands for mile
after mile. It earns its keep when the map has been dragged away and the
bearing is frozen — then the vehicle really is turning against the map.

Two things come with it. The style's `building-3d` extrusion layer has drawn
since the vector rebuild and shown nothing, because an extrusion seen from
straight overhead is a flat polygon; leaning is what makes a town read as
buildings. And POI pins crowd in the far field, because clustering measures
ground distance at the flat scale: a 34px cell is worth 52 m, which draws 35px
apart beside the vehicle and 16.6px at the top of the open map, under the
28px badge. Clustering against the camera instead would fix it and would have
to run on every camera move rather than on zoom, which is a larger change than
the one it would fix — the near field, where the driver is reading, is right.

**The open map is the stage less the console's band**, not the whole stage.
The console lies over the map rather than shortening it, so everything that
means "the middle of the map" has to mean the middle of what is left — 87.5px
of an upright phone is under the console and the disc, and counting it put the
vehicle 44px low, half of it behind the bar. It was counted for a long time:
the inset was measured off `#actionbar`, and that has been a zero-height strip
with the disc hung above it since the disc went in the corner, so the
measurement always came back zero. The band is reserved whether a bar is up or
not — the box is always there and Navigate always stands in it, and an inset
that came and went with a recording would walk the vehicle up and down the
screen while somebody was driving.

### Following

**The app opens on the vehicle.** Following — the map held on the vehicle —
is on at every launch, and the first fix puts the map there. It is not a
setting and it is not saved. It used to be: dragging the map pauses
following, and the pause was written into the settings, so one drag with no
press of Recentre after it meant the next launch opened with following off —
the map parked where the vehicle had last been, the marker moving and the map
not, until the driver pressed Recentre. A paused follow is the driver looking at
something else, and that look ended when the app closed.

**Coming back to the app after two minutes is opening it** (`FOLLOW_AWAY_MS`).
Android keeps the app alive behind the others, so pressing its icon is often a
return to the running page rather than a launch, and a rule that only reached
launches would miss those. Back sooner than that, the map is as it was
left: a message answered or location switched on in the phone's settings is a
glance away, and the place being looked at should still be there. The figure
is a judgement, not a measurement.

**A route asked for puts the map on the vehicle.** Go To and then Navigate
from the place's card is how a route usually gets chosen, and it left the bar
counting down to a turn that was off the screen. A recalculation does not: a
driver who has dragged the map ahead to read the road is left reading it.

A drag still pauses following, for that sitting, and before the first fix as
well as after it — the fix does not take the map back from a driver who has
already pointed it somewhere.

### Auto Zoom

The map closes in where there is something to see and opens out again where
there is not: for a turn on the route - an intersection, a ramp, a
roundabout, the destination - and whenever the speed comes down to 30 km/h,
until it is back over 40. What it opens out to is the driver's own zoom, and
that is the only zoom saved. A zoom by hand while it is closed in is taken
for now and not fought, and the map still returns to the driver's zoom when
the road opens up.

**It closes in as the vehicle closes on the turn.** The zoom is read off the
distance to the turn: 18 from 100 m out, where the junction is most of the
screen, and one level further out for every doubling of that - 17 at 200 m,
16 at 400, 15 at 800. Halve the distance and double the scale, and the
corner stays where it is on the glass, three fifths of the way up the road
ahead, while the map grows round it. So the closing in is one movement the
length of the approach, slow a long way out and quickest as the corner
arrives, and always to at least a level in from the driver's own zoom. It
never begins further out than 800 m: zoomed right out to see the country,
the driver keeps that view until the turn is coming, and the levels are
fitted into the last 800 m.

**It was two steps, and the steps were the complaint.** Zoom 17 at 250 m,
18 at 100 m, back to 17 once the turn was behind and to the driver's own
after that, each over in under a second - reported from the road as zooming
in to one level and back out to another. The second step had been added
because the first could not be seen: in a town every turn arrived on a map
that had closed in at the turn before and never let go. Read off the
distance, there is nothing to hold or let go of. Past a turn the zoom is
whatever the next turn's distance asks for, so two corners a hundred metres
apart are one long look and two that are three hundred apart are a breath
out and back in, a level and a half deep.

**Smooth, and not only gradual.** The distance arrives once a second, and a
zoom driven by that alone would surge once a second the way the vehicle
used to; between fixes it is run on at the speed being driven. Where the
zoom is and where it is wanted are brought together by a spring with no
bounce in it - about 1.2 s closing in and 2 s opening out, so a corner is
finished before the map starts to leave it - which starts gently and stops
gently. The easing it replaced closed a fixed share of the gap every frame,
and that is at its fastest on the first frame.

Measured frame by frame with `NavSim.zoom` over 20 trips and 102 turns, a
driver's zoom of 15, against the two steps on the same fixes: the fastest
the zoom moves, 19.2 levels a second to 1.8; the hardest it starts or
stops, 383 levels a second each second to 6.3; the closing in for a turn,
1.3 s to 27 s. Every one of the 102 turns was all the way in four seconds
before the corner, which is when the voice calls it, as before. The fastest
it now moves is at the start of a route with a turn already inside 100 m;
leaving a corner it is 1.1.

It costs camera writes. The follow camera writes twenty times a second, and
on every frame while the zoom is moving faster than 0.08 of a level a
second, which over those trips made 20 writes a second into 26. Not yet
measured on a phone.

A zoom by hand lasts until the next stage: the approach beginning, the turn
coming inside 100 m, the turn going behind. Pressed out 380 m from a
corner, the map stayed out until 100 m, closed in for the corner and went
back to the driver's own zoom after it; the driver's zoom was not
overwritten.

This is the one thing that moves on its own while the vehicle is moving,
and it is allowed to because it is the map showing the road, not the
interface performing. It never happens at a standstill after launch - only
a vehicle that has been at speed closes in when it slows - and it is one
switch in Settings to turn off.

**The arrow keeps the way it was going.** Stopped, a phone reports no
course, and its compass reports which way the cradle faces; the arrow, and
heading up the whole map, used to swing to that at every junction. Once the
vehicle has travelled, the arrow holds its last direction until the next
fix at speed, or - crawling - until the position has moved twelve metres,
which is a direction. The compass has the arrow only before the first
movement.

### Night Map

**Only the map changes.** Everything around it has been a warm dark
instrument cluster since it was drawn, so there is no theme to switch: the
map is the one bright thing on the screen, and Liberty is a daylight sheet —
cream ground, white roads, black labels. In a dark cabin that is a torch
pointed at the driver.

**Paint, not a second stylesheet.** `docs/style/night.json` is
`{ layerId: { paintKey: value } }` and is applied with `setPaintProperty`. A
`setStyle` would tear down the relief, the route line and the POI pins the
app adds on top and make every one of them be added again; paint changes only
what a layer resolves to, so the swap is instant, not one tile is re-fetched,
and **6 KB covers 105 layers** against 43 KB for the style. What was there by
day is captured the first time it is taken away, so Day is the value that was
actually on the layer rather than a second palette that could drift from it —
including the several layers given a halo they never had, where the value
captured is `undefined` and has to be stored as one.

**Recoloured by role, never by luminance.** This is the whole lesson of the
attempt that was reverted the day it shipped. Esri drew a road as a white
fill inside a dark casing, so inverting the tile turned the road itself black
and left the casing as a hairline — road and ground sat in the same few
luminance values and no filter could separate them. A vector layer says what
it is, so a road can be made lighter than its ground while the ground goes
dark, which is the one thing a filter could never do.

The palette is the app's own rather than a generic dark map: the ground is
the near-black with green in it the panels are cut from, labels are Warm
Sand, and roads run up through the oxide family the accent belongs to, so a
motorway is still the warm line it is by day. Measured against the ground:

| | | | |
|---|---|---|---|
| Warm Sand label | 11.1 | motorway | 6.4 |
| dim label | 5.8 | trunk | 5.1 |
| water | 1.4 | secondary | 5.0 |
| building | 1.1 | minor | 3.3 |

Labels clear 4.5:1 and every road clears 3:1 — the Full Sun Rule read in the
dark. **Water is the one that had to be argued**: at 1.35 it is barely a step
in value, because the ground is already near-black and there is nowhere
darker for water to go, so it carries on hue instead and is kept deliberately
2.4:1 *below* the minor road. A creek has to be legible without competing
with the road being driven.

Sand over the motorway's ochre is 1.8:1, and that is what the halo is for.
Every text layer is given one, including Liberty's several without a colour,
and the width goes to 1.4: a night map asks more of a halo than a day map,
because a label's ground is no longer nearly white.

**Two things are deliberately left alone.** A highway shield is a sign, and a
sign is light with dark ink whatever the hour — its face is a sprite baked
into `ofm.png` that no paint here can reach, and Liberty gives its text no
colour at all so it draws black on that box. Recoloured it became sand text
with a near-black halo on a white box, which is the worst this pass could
do. The one-way arrows are sprites for the same reason.

**The relief needed its own entry and it is the piece that nearly went out
wrong.** It multiplies over the map, so its highlight is near-white: over a
nearly-white ground that is shading, and over a near-black one the same
highlight lifts the whole surface into a grey mottle that reads as dirt on
the screen. The first night render showed exactly that. Shadow to black,
highlight down to a dim warm, exaggeration from 0.35 to 0.22 — the same
relief, describing the ground instead of covering it.

**Auto, Day or Night, and auto is the default**, because the driver has one
hand and their eyes on the track and a setting nobody remembers to flip at
dusk is a setting that leaves them dazzled.

**The threshold is civil twilight, not sunset.** The reverted build switched
at −0.833°, where the sun's upper limb touches the horizon — the definition
an almanac prints a sunset against, and the wrong moment to darken a map,
because there is plenty of light left at sunset. Measured with the app's own
equations, sunset to civil twilight runs **21 minutes at Darwin to 35 at
Hobart**, so switching at sunset would black the map out for half an hour of
usable daylight every evening. −6° is the headlights-on moment, and the one
people already have a word for.

**Computed from position, never from the clock.** Ceduna and Broken Hill keep
the same time and their sunsets are **31 minutes apart** — a rule written in
hours is half an hour wrong at one end of one day's drive. The sun is asked
for an altitude rather than for a sunset, which sidesteps which day a time
belongs to; that question is real, since South Australian sunrise falls on
yesterday's UTC date for most of the year, and the way not to answer it is
not to ask. No fix means day: a map that starts dark on a phone that has not
found itself yet is a fault, not a feature.

**An override expires by itself.** Day or Night holds until the sun next
crosses and then auto has it back, which is why the setting records what auto
was saying at the moment it was overridden. Without that, one tap at a
lookout turns the feature off for good and nothing ever says so.

### The Mark

A heading arrow inside a bearing ring, in Burnt Orange on the app's own
ground. It is not a drawing of the product; it is a part of it, lifted. The
arrow path is the one the map already draws at your position, and the ring
around it is the dial that arrow would sit in. What the icon shows is what
the windscreen shows.

Drawn on a 128 grid so one geometry serves the splash, both PNG icons and
the inline manifest fallback, and none of them can drift from the others.
The ring is 92 across of that 128 — 72% — which keeps it inside the 80%
circle a maskable Android icon may be cropped to. Sixteen ticks at 22.5°,
the four cardinals longer and at full Warm Sand, the twelve between them
shorter and at Muted Sand, all ending just inside the ring so the dial reads
as graduated rather than hatched.

It replaced a ridge line with a green summit dot. That mark was legible and
well made and belonged to a different product: it was a walking mark on
something you drive.

**The Borrowed Glyph Rule.** The mark is the app's own arrow, and if the
arrow on the map changes the mark changes with it. Any future identity work
starts from something already on screen rather than beside it.

### Splash

The one authored moment, and the only place this system springs. Six
seconds on a near-black ground: the bearing ring draws itself, the arrow
rises and springs onto its heading, the wordmark and tagline arrive under
it, and a Burnt Orange Lit arc closes around the ring until the circle is
complete and the screen leaves.

**The mark holds one size.** A scale-in that opened at the native splash's
scale and settled into place was tried and removed. The page starts
animating when the WebView renders it, and Android reveals that WebView
when it is ready to — so the settle could be half over, fully over, or
barely begun at the moment anybody first saw the screen, and what people
actually saw was a logo sitting there too big. An animation whose first
frame the viewer is not guaranteed to see cannot be the thing that
explains a size change.

**The artwork fades up; the ground does not.** Android's splash carries
the app icon at about 300dp, twice the size of the mark here, and cutting
between them put a large logo on screen and then swapped it for a small
one. Fading in makes it a dissolve — the big mark leaves with the screen
it belongs to and this one arrives on its own, so the two are never both
on screen to be compared. The ground stays opaque from the first frame,
because it is what hides the map, and it is the same near-black the
native splash used, which is what makes the seam invisible. This is the
one entrance in the system that is designed for a frame the viewer might
join at any point: a fade reads correctly from anywhere inside it.

**The arc is the progress.** There is no spinner beside the mark, and no bar
under it, because the ring is both — a dial filling is a thing that is
filling. That is the whole idea, and everything else on the screen is
arranged to let it read.

**The ground carries embers.** Twenty-six oxide motes drift up through the dark
and lean slightly as they go — what a fire throws off at a camp at the end of a
day’s driving, which is nearer to what this product is for than the contour
wash and lit instrument panel that were here first. Peaks run 0.21 to 0.60,
crossings take fourteen to twenty-five seconds, and over the splash’s six a mote
covers a quarter to two fifths of the screen. It is texture, not information;
the dial is still the only thing on screen reporting anything.

**Every mote starts part way through its own flight.** A crossing outlasts the
splash by a factor of three, so starting them at the bottom would open on an
empty screen and never fill it. Each carries a negative delay, which puts the
field in the air on the first frame — and satisfies The Unwitnessed First Frame
Rule for free, because a field already in motion reads correctly whenever you
join it. It is also what makes reduced motion one line: a paused animation
renders at its negative offset, so the motes simply stop where they were.

Transform and opacity only — no filter, no blur, no canvas — because this runs
while the app is still parsing a map library, and a background that costs
main-thread time to look calm is not calm. Measured while the splash animates:
median frame 5.6ms, worst 7.1ms, nothing over 32ms across 361 frames, with all
twenty-six animating.

They leave in the first beat, with the artwork, never with the ground — the
ghosting The Two Beats Rule exists to stop.

**The motes are a halo, and that is a decision, not an oversight.** Each is a
radial that is solid to 22% and gone by 70%, so the lit part is roughly a third
of the box and the rest is falloff. The detector counts that as `radial-halo`,
and counts the motes as `pulsing-dot` besides; both are correct readings of the
rules, and both are accepted here. A chromatic halo is banned as *decoration
behind an interface* — these are the subject, on the one screen this system is
allowed to perform on, and a hard-edged dot reads as a bullet rather than an
ember.

**The project detector baseline is 69 findings.** Four of them are decisions
rather than defects, recorded here so a later run does not read them as drift:
`radial-halo` and `pulsing-dot` from the motes above; `undersized-ui-text` from
the orientation label, for the reason given under Orientation; and a third
`cramped-padding` on `dr-head`, which is the Favourites sheet wearing the same
head as the two sheets beside it — the finding is the panel head’s own, and
having three of them agree is the point rather than the problem.

**The composition sits where its visible content is centred.** The wordmark
and the tagline hold their space from the first frame, because they fade in
rather than appear — so the mark spent the first 1.4 seconds sitting half a
text block above the middle of the screen with nothing under it, which reads
as a mark placed wrong rather than a composition still assembling. The set now
starts low by exactly that half block and rises out of it as the wordmark
arrives. The offset is stated in CSS from the same clamps the elements use, so
it holds at every width: 37.75 / 38.28 / 50.70px at vmin 320 / 375 / 986,
checked against the page.

It is allowed to move at all because every frame of it is a correct picture:
the mark alone is centred, the mark with the wordmark coming up under it is in
between, all three are centred. That is the test The Unwitnessed First Frame
Rule sets, and a rise passes it where a scale-in did not. It also improves the
handover, because Android’s splash has its icon dead centre and now so does the
first frame of this one.

**The dial has one origin, and the arrival gets a beat.** A circle in SVG
starts at three o’clock, so left alone the face drew itself from the east and
the progress then filled from the top: two strokes on one circle beginning in
two different places, which reads as two marks that happen to share a radius.
Both start at north now, so the arc retraces the path the face drew, and north
is where a bearing ring starts anyway. The graduations land in two beats for
the same reason — the four cardinals are what a bearing is read against and
the twelve between them are resolution, so putting all sixteen on screen in
one flash spends the difference for nothing. And the arc finishes at 5.25
rather than 5.40, because the moment the circle closes is what the screen has
been building towards; closing it in the same frame the screen begins to leave
is an instrument being switched off rather than one completing.

| | |
|---:|---|
| 0.00 | motes and artwork begin fading up on an already-opaque ground |
| 0.25 | ring draws, from north |
| 0.60 | artwork fully in |
| 0.70 / 0.84 | the four cardinals, then the twelve between them |
| 0.80 | arrow rises, springs onto heading, settles by 1.55 |
| 1.15 | arc begins closing, from the point the ring drew from |
| 1.40 / 1.80 | wordmark, then tagline |
| 1.40 → 2.20 | the set rises out of the space the wordmark arrives in |
| 5.25 | the circle closes, and is held closed |
| 5.40 | artwork leaves |
| 5.68 | ground begins fading |
| 6.00 | gone |

Sized in `vmin` and fixed px rather than in `--uiScale`, which is the one
place in this system that is right: the splash paints before any script has
run, and the Text Size setting arrives with the script. Reading it here
would size the mark and then resize it a moment later.

A tap dismisses it in 250ms. The CSS owns the timed dismissal so it still
clears if the script never runs, and a timer covers a tab backgrounded
mid-splash and throttled — coming back to a phone holding a dead splash over
the map is worse than any timing being a fraction out. It carries
`aria-hidden`, so a screen reader goes to the app rather than waiting out an
animation.

### Motion

Motion inside the app does exactly three jobs and performs none of them: a
panel slides so you know where it came from, a control changes colour so you
know it took the press, and the recording dot pulses so you know the track is
still running. An instrument cluster does not put on a show for the person
driving it.

There is one focal moment, and it is at the door. The splash performs — a
ring drawing itself, a needle springing onto a heading — because it is over
before the map is being read, and because a product a stranger has just paid
for is allowed to say what it is once. That exception is bounded by when it
happens, not by how restrained it is: the splash may be authored, and
nothing that runs while the vehicle is moving may be.

- **Panels and drawers:** 0.24s on `cubic-bezier(.3,.7,.3,1)`
- **Controls:** 0.12s on background and border; the press itself is
  `filter: brightness(1.25)` with no transition, because feedback that
  arrives late reads as latency
- **The splash, and only the splash:** a damped spring at mass 1, stiffness
  170, damping 16, sampled to keyframes and played `linear` so the curve in
  the numbers is the curve on screen. It overshoots 8.7% and settles at
  0.51s. Nothing else in the app springs.
- **Reduced motion:** spatial movement goes, feedback stays. Panels appear
  rather than travel, the sign stops sliding, the switch knob stops moving
  but still changes colour. This is not a blanket `0.01ms` kill — a driver
  tapping controls that give nothing back is a worse interface, not a
  gentler one.

**The One Performance Rule.** The interface may perform exactly once, at the
door, and never again. The splash is authored: a ring draws, a needle
springs onto its heading, an arc closes over six seconds. Everything after
it acknowledges, explains or reports, and nothing after it entertains. The
test is not how loud the motion is but when it runs — if a driver could be
moving while it plays, it is not allowed to be a performance.

**The Moving Vehicle Rule.** The vehicle is the one thing on the map that
moves while it is being read, and it moves the way the vehicle does: the
same distance every frame at a steady speed, slowing when the vehicle
slows, turning with the road. A fix arrives once a second and is not an
event on the screen. The marker used to be eased towards each fix as it
landed, which is a lunge and a wait sixty times a minute, and heading up
the whole map lunged with it; it is run on from the fix now, at the speed
and along the line the fix gave, and a fix that disagrees is taken up over
two seconds rather than jumped to. This is not a performance and is not
covered by the rule above. It is the reading itself, and a reading that
jerks is a worse reading.

**The Idle Frame Rule.** The loop that moves the vehicle runs on every frame
the screen offers, which on a modern phone is 90 or 120 a second rather than
60, and it writes only what would read differently. A vehicle standing still
produces the same transform, the same marker position and the same six
readouts on every one of those frames, and putting back a value that is
already there is not free: it is a style invalidation the compositor has to
answer, and on the root element it is one that every rule reading it has to
answer too. Measured parked, the loop was doing the full write on all 900
frames of five seconds and the readouts were replacing 348 text nodes in the
same five seconds without one figure changing; driving, 31 figures changed
out of 450 written. Everything is still computed every frame, because the map
can move underneath the vehicle and the transform has to answer that — it is
only the writing that is guarded. The case this is for is a phone in a cradle
with the screen on all day.

**The Unwitnessed First Frame Rule.** An animation whose first frame the
viewer is not guaranteed to see cannot be the thing that explains a change.
Anything running while the app is still being revealed — the splash under a
native one, a panel behind a system sheet — may be joined half way through,
so it has to read correctly from any frame, or not move at all. A scale-in
that was meant to catch the native splash's size and settle was seen only
as a logo sitting there too big; the frame rate was never the problem, it
was which frame arrived first.

**The Two Beats Rule.** A full-screen overlay leaves in two beats, not one.
Fading the whole thing at once puts the artwork and what is behind it on
screen together at half strength each, which is a dissolve: the splash's
wordmark ghosted across a town and the top bar showed through from behind.
The content goes first and quickly, then the ground fades on its own, so the
last stretch is one plain surface dissolving into another with nothing on it
to ghost. This survives reduced motion, because the ghosting is a legibility
fault rather than a piece of character.

**The Fresh Name Rule.** An animation restated at a new duration keeps the
elapsed time of the one already running, so shortening it can throw an
element straight to its last keyframe. Give the interrupting variant its own
`@keyframes` name. Found twice on the same splash — first on the ground,
then again on the artwork — where a tap meant to fade over 250ms cut in a
single frame instead.

A fresh name is necessary and not sufficient. Where the interrupting rule
replaces a whole animation list, an implicit first keyframe reads the
underlying value and finds what the element *declares*, not what the replaced
list was holding. Found a third time, on the splash’s background: declared
`opacity:0`, held at 1 by its entrance, and animated 0 to 0 by a skip that did
not state its own `from` — measured at 0.00 sixty milliseconds into a fade the
artwork beside it was running at 0.97. State the `from`.

**The Handover Frame Rule.** Where two animations share an element and a
property, the later one owns that property while it runs — so its first
keyframe has to be where the earlier one landed. The needle’s spring was
sampled to twenty-six keyframes to settle exactly on its heading, and the
drift that followed opened at 1.6 degrees off it: measured, the needle read
rotate(0) at 1.55s and 1.6 degrees to the left at 1.60s. A settle is only as
good as the frame after it. The same rule ends the drift on the heading rather
than wherever the loop happened to be, and runs it once instead of infinitely,
because a loop on something about to be removed goes on running underneath it.

**The Ring Instead Of A Pulse Rule.** Where an animation is the only thing
distinguishing two states, reduced motion has to replace it, not remove it.
The recording dot pulses when live and sits still when paused; stop the
pulse and the two differ by colour alone, which this system forbids
everywhere else. Under reduced motion the live dot wears a ring instead.
Same information, no movement.

## Do's and Don'ts

### Do:

- **Do** use Instrument White (`#FFFFFF`) for anything read at speed on a
  panel — values, their labels and their units — and keep every other text
  colour above 4.5:1 and every control border above 3:1, because the rest of
  the interface is read in the same light. The heads-up display, which has
  no panel, takes the map's ink instead: dark green by day, sand by night,
  always on its halo.
- **Do** give every map overlay a shadow from the vocabulary, and give panel
  internals none.
- **Do** keep radii between 3px and 10px, and draw structure with one-pixel
  sand transparencies rather than filled dividers.
- **Do** set control labels in uppercase with at least .09em tracking, and
  widen the tracking as the type shrinks.
- **Do** size a control from `--tap` or `--tap-sm` rather than a number, and
  pick between them by asking whether it gets pressed while the vehicle is
  moving.
- **Do** give a destructive control its own end of a row. Size does not fix
  adjacency; a bigger Delete beside a bigger Go To is the same mistake at a
  larger scale.
- **Do** give numbers tabular figures wherever they stack, line up or update,
  and say the unit in uppercase beside them (`KM/H`). Monospace is for the
  navigation figures and nothing else.
- **Do** size type from a scale token, never a literal px. A literal is the
  exception and has to say why it is one.
- **Do** pick that token by the job — `--t-title` for a heading, `--t-note`
  for a sentence under a control — and add a name rather than a value if the
  job is genuinely new. A step named for its number invites the next one
  half a pixel away.
- **Do** lift a mark colour rather than substitute one when it has to carry
  a word, and leave the mark itself alone.
- **Do** theme the surfaces the browser would otherwise paint for itself —
  the selection, the caret, the scrollbar, the focus ring. A system-blue
  selection belongs to no palette here.
- **Do** give a message that appears and disappears a live region, so what
  the interface says out loud matches what it shows. The toast is
  `role="status"`, or `role="alert"` when it is carrying an error.
- **Do** state absence plainly in the interface — an unmapped road, a stale
  price, a straight-line fallback. A confident surface over missing data is a
  defect here, not a polish win.

### Don't:

- **Don't** animate anything that could be on screen while the vehicle is
  moving. The splash is the one performance this system gets, and it gets it
  because it is over before the map is being read.
- **Don't** put a spinner, a bar or a percentage next to a mark that is
  already filling. If something on screen is drawing itself to completion,
  that is the progress indicator; a second one says the first was decoration.
- **Don't** cross-fade a full-screen overlay in one beat. Take the content
  off first, then the ground, or both surfaces sit on screen at half
  strength and the result is a dissolve rather than a transition.
- **Don't** reach for rounded white cards, blue accents, floating pill search
  bars or friendly illustration. That is the phone's built-in map, and it is
  a confirmed anti-reference.
- **Don't** introduce purple gradients, glassmorphism, large radii or soft
  ambient shadow. That is dark-mode SaaS, and it is the other confirmed
  anti-reference.
- **Don't** dim text with element `opacity` stacked on an already
  transparent colour. The two multiply, and the result is not visible in
  either value.
- **Don't** put a row of controls in a flex line without `flex-wrap` and
  `min-width: 0`. A flex item will not shrink below its longest word, so a
  row that fits at one text size hangs off the edge at a larger one.
- **Don't** let a control take its face from whatever it sits inside. `button`
  inherits its family, so a label dropped into a row that set one comes out
  wearing it; state the face on the control.
- **Don't** reach for `--mono` to say "this is a value". Size, tracking and
  colour already say it; the face is for holding a gauge column still, which
  is a job only the navigation figures have now.
- **Don't** use colour as the only difference between a label and its value;
  size and weight already do that job, and colour is needed for classifying.
- **Don't** add a category colour outside the 24-entry scale.
- **Don't** put Burnt Orange on more than one control in a view.
- **Don't** make the application scroll; put overflow inside a panel.
- **Don't** load a webfont, a script, a stylesheet or anything else from the
  network into the shell. The map library is embedded in the file for this
  reason; the file has to open, render and be legible with no connection and
  no server, from a copy on a stick.
- **Don't** give a POI pin a solid outline or a waypoint pin a dashed one —
  the silhouettes mean different things.
