# Verification

Use `shoot.mjs` from the `distinctive-ui` skill in this plugin: `../distinctive-ui/scripts/shoot.mjs`,
relative to this skill's base directory. Its usage and gotchas are in
`../distinctive-ui/references/verification.md`. It needs Node 22+ and Chrome, and no npm install.

Don't use plain `chrome --headless --screenshot` for this. It ignores scroll position, and its window
can't go narrower than about 500px, so phone shots come out cropped. `shoot.mjs` emulates real phone
widths (`w < 600`) and changes `location.hash` without reloading, which drives the `#p=` freeze.

## 1. Frames

Put the output folder in a scratch or temp directory, never inside the user's project.

```bash
node <base>/../distinctive-ui/scripts/shoot.mjs "file:///abs/path/brand.html" <out> '<steps>'
```

The steps below work for the default timeline. Shift the `p` values if you retimed `T` (a 3-variant
split or a day-to-night part 4 usually adds beats), and add a frame in the middle of each part change
if it isn't the bottom-up wipe, to see the circle or slide mid-way:

```json
[
 {"w":1440,"h":900,"reload":true,"hash":"#p=0.02","wait":3500,"js":"1","shot":"d-1-start"},
 {"hash":"#p=0.30","wait":500,"js":"1","shot":"d-2-choice"},
 {"hash":"#p=0.50","wait":500,"js":"1","shot":"d-3a-drop"},
 {"hash":"#p=0.66","wait":500,"js":"1","shot":"d-3b-packed"},
 {"hash":"#p=0.82","wait":500,"js":"1","shot":"d-4a-use"},
 {"hash":"#p=0.90","wait":500,"js":"1","shot":"d-4b-used"},
 {"hash":"#p=0.99","wait":500,"js":"1","shot":"d-5-order"},
 {"w":390,"h":844,"reload":true,"hash":"#p=0.02","wait":3500,"js":"1","shot":"m-1-start"},
 {"hash":"#p=0.30","wait":500,"js":"1","shot":"m-2-choice"},
 {"hash":"#p=0.45","wait":500,"js":"1","shot":"m-3-enter"},
 {"hash":"#p=0.66","wait":500,"js":"1","shot":"m-3b-packed"},
 {"hash":"#p=0.90","wait":500,"js":"1","shot":"m-4b-used"},
 {"hash":"#p=0.99","wait":500,"js":"1","shot":"m-5-order"},
 {"w":360,"h":780,"js":"document.documentElement.scrollWidth+'/'+innerWidth"},
 {"w":1440,"h":900,"reload":true,"hash":"","wait":3200,
  "js":"(()=>{scrollTo(0,(document.getElementById('story').offsetHeight-innerHeight)*.3);return new Promise(r=>setTimeout(()=>r(getComputedStyle(document.querySelector('.copy.s2')).opacity),400))})()","shot":"d-real-scroll"}
]
```

(`"js":"1"` is a no-op that makes the `wait` happen before the shot.)

## 2. What must pass

| Check | Pass |
|---|---|
| `errors` in the JSON | empty |
| 360px width | `scrollWidth` equals `innerWidth` |
| Real scroll | after scrolling to 30%, part 2's headline opacity is 1 and `d-real-scroll` matches `d-2-choice` |
| Every frame | the hero is visible (or visibly inside the pack) |
| Phone frames | nothing from a later part peeks in at the top or bottom |
| Headlines | not clipped, no word on its own line, readable contrast |
| Part 5 | the CTA and contact are fully on screen on the phone |
| Part 2 (3 variants) | all three twins and their label cards fit the phone frame; no tagline runs past its card |
| Composition | the frames show the Round 2 knobs (layout, part change, world, camera), not the coffee example's |
| Regulated products | every claim on the page is the brand's own wording; the disclaimer is on part 5 |

## 3. Read the frames and fix

Read every PNG yourself. The problems that come up most often:

1. **An object from a later part is visible early on phones**: park it lower (`y ≥ 2600`) and hide it
   before its part.
2. **Edges of the world are visible on wide screens** (a ground ellipse ends, a wall stops): extend the
   shape far past the viewBox.
3. **The hero overlaps the pack or a prop** at rest: move the rest poses apart.
4. **A beat reads as the wrong thing** (a split cherry looks like a flower): exaggerate the motion or
   the shape.
5. **Large empty space** between the headline and the art: move the viewBox top (`0 130 …`) down, or
   raise the scene.

Fix the worst 3–5, re-shoot only those frames, and write one before/after line for each in the
handover.

## 4. Not tested (say so in the handover)

Real phones and touch scrolling, Safari, an actual screen recording, low-end devices, and screen
readers (the art is `aria-hidden`; the headlines carry the story).
