# The engine

How a scroll story is built. `examples/coffee-bean.html` is the working reference: copy its
structure and helpers, replace every drawing, tune the timeline. One HTML file, no libraries.

## 1. Page structure

```
header.top (fixed)        brand pill · nav pill (jumps to parts) · CTA pill
main.story  height 800vh  the scroll distance (taller = slower story)
  div.stage  sticky, 100svh, overflow hidden
    div.bg ×5             one full-stage background per part; 2–5 start clipped (inset 100% 0 0 0)
    div.layout            flex column: padding-top for the header
      div.copies          all 5 headline blocks stacked in ONE grid cell (grid-area 1/1)
      div.art > svg       the whole world in one SVG
```

- All copies share one grid cell, so the copy area is as tall as the tallest one and **the art never
  jumps** when headlines change. Keep part 5 (the CTA) short; it sets the height for every part.
- The SVG uses `viewBox="0 130 1000 870"`, `preserveAspectRatio="xMidYMid meet"` and
  `overflow: visible`. The viewBox is the safe area every screen sees. Laptops show extra world to the
  left and right, phones above and below. Draw backgrounds (ground, walls) far past the viewBox
  (e.g. `x -2000…3000`) so no screen sees an edge.
- **Offstage means really offstage.** Phones show several hundred units below the viewBox. Park
  objects that enter later at `y ≥ 2600`, **and** set their opacity to 0 until their part starts.

## 2. Progress and the timeline

`p` is page progress from 0 (top) to 1 (end of the story):
`p = scrollY / (story.offsetHeight − innerHeight)`.

Every beat is a window `[start, end]` in one object, `T`, at the top of the script, so the whole
story can be re-timed in one place. The coffee example's spacing works well:

| p | What happens |
|---|---|
| 0 – .10 | Part 1 holds (the intro already played by itself) |
| .10 – .17 | Wipe to part 2; the hero moves to the centre |
| .17 – .36 | Part 2: split, labels pop, hold |
| .36 – .46 | Twin merges back, the hero rises; wipe to part 3, the pack rises |
| .48 – .70 | Part 3: hop into the pack, it closes, lands, a sticker or tag pops, hold |
| .70 – .92 | Wipe to part 4; the pack travels, is used; the hero comes out; hold |
| .92 – 1 | Wipe to part 5; the final pose beside the CTA |

Helpers (all in the example): `seg(p, w)` gives 0→1 across a window, `es` is the eased version,
`vis(p, w)` fades in, holds and fades out, and `backOut` gives springy pops.

## 3. One continuous path (the core rule)

Each moving thing has a **pose** `{x, y, s, r, sq}` (position, scale, rotation, squash). Its pose
function starts from one pose and applies every beat **in order**, each blending from wherever the
last one left it:

```js
let H = introPose(it);                          // Part 1, time-based
H = mix(H, P(500, 470, 1.4), es(p, T.centre));  // then each beat
H = mix(H, P(300, 480, 1.25), es(p, T.split));
...
```

Because every beat starts from the live result of the one before, the object **cannot jump**, even if
a beat is retimed, and scrolling up rewinds for free.

- **Riding inside the pack:** compute the pack's pose first, then put the hero at a point on the pack
  with `local(packPose, lx, ly)`, so it follows every move and tilt of the pack.
- **Inside vs in front:** split the pack into `packBack` (the inside of the open mouth) and
  `packFront` (the body), and put the hero *between* them in the SVG. The hero then really drops in.
- **Show it is still there** while hidden: eyes peeking over the rim, a glow, a wiggle.
- **Splits:** the twin starts at the hero's position at scale 0.6 (behind a burst of dots) and later
  merges back into the hero's live position. One object becomes two and then one again, with no
  pop-in.
- **Squash and stretch:** add `sq` as a short sine bump on landings, and keep it small (0.1–0.2).

## 4. Part 1 plays by itself

`it` is intro time, from 0 to 1 over `INTRO_MS` (≈2.8 s) after load, independent of scroll.
`introPose(it)` brings the hero to life (popping out, landing, waving), and part 1's headline fades in
near its end. Scroll beats start from `introPose(it)`, so scrolling during the intro is still smooth.

## 5. Backgrounds and headlines

- Background wipes: `clip-path: inset(X% 0 0 0)` from 100% to 0% over each wipe window (the
  example's bottom-up wipe; other part changes are in §10). Alternate light and dark parts so each
  wipe reads.
- Headlines: `opacity` plus an 18px rise from `vis()`. Add `.on` (pointer events) only above 0.5, so
  hidden buttons can't be clicked.

## 6. The render loop

One `requestAnimationFrame` loop reads `p` and the time, and sets attributes. It only changes
transforms, opacity and small attributes, never layout. Time-based extras (blinks, waves, steam,
particles) use `tm = now/1000`. Browsers pause it in hidden tabs.

**Reduced motion** (`prefers-reduced-motion`): skip the intro (`it = 1`), and freeze blinks, flicker,
particles and squash. Scroll-driven poses still work, because the user drives them.

## 7. Scrolling

The visitor scrolls; the page never scrolls for them. No Play or auto-scroll button, no wheel or touch
hijacking, no snapping. Pace comes from the story height: `main.story` at 800vh feels right for a
slow thumb-scroll; make it taller to slow every beat at once, rather than retiming `T`. Don't set
`scroll-behavior: smooth` on `html`; it makes trackpad scrolling feel laggy (the nav buttons pass
`behavior: 'smooth'` themselves).

## 8. Preview freeze

`?p=0.5` or `#p=0.5` freezes the story at that progress, with the intro already played. Listen to
`hashchange` so `shoot.mjs` can step through frames without reloading. This is how verification and
still images work. Leave it in the shipped file; it does nothing without the parameter.

## 9. Checklist before verifying

- [ ] `T` holds every window, with no magic numbers in the render code apart from poses.
- [ ] Each part has one clear action for the hero, and the hero is visible in every frame except
      inside the pack.
- [ ] Nothing is visible before its part (phones!).
- [ ] The CTA uses a real `href` (`wa.me` / `tel:` / `mailto:` with encoded text), and user text is
      escaped.
- [ ] Fonts load with `display=swap` and fall back to system fonts; Devanagari and other scripts use
      system fonts with no letter-spacing.
- [ ] The file is under ~250 KB.
- [ ] The composition matches the four knobs locked in Round 2 (§10), not the coffee example's.

## 10. Composition: four knobs

The engine above is shared. The **look of the page** is not: copy the helpers, not the coffee
example's layout. Pick one option on each knob, from the brand's story rather than from habit, and
record the picks in the build log (`SKILL.md` → Build log). The coffee example's picks are marked
*(example)*; using all four of them again is the "same page recoloured" failure.

| Knob | Options |
|---|---|
| **Layout** (where the headline sits) | top-centre above the art *(example)* · left column on laptops (≥900px), top on phones · bottom caption card over the art · side that alternates each part |
| **Part change** (how one background replaces the next) | bottom-up wipe *(example)* · circle opening from the hero · side slide (left or right) · torn or wavy edge (paper style) · colour crossfade with a light flash |
| **World** (what the backgrounds are) | five separate scenes *(example)* · one place changing through the day or the seasons · one long landscape the camera travels across · one tabletop, re-dressed each part |
| **Camera** (what the world does) | still *(example)* · pan that follows the hero · slow zoom in on each beat and out on each wipe · tilt down (the world rises, as if the hero is descending) |

Pick from the story: a product used across a day suits "one place through the day"; a journey from
farm to table suits "long landscape + pan"; a precise or premium product suits "circle from hero" and
a still camera so the object stays the focus.

**How to build each** (all in the same render loop, all scroll-driven, all rewind):

- **Left column:** at `min-width: 900px` set `.layout` to `flex-direction: row`, give `.copies`
  `width: 36%; align-self: center; text-align: left`, and the art takes the rest. Phones keep the
  column. Check that wide-screen backgrounds still cover the left side (draw them from `x -2000`).
- **Bottom caption card:** move `.copies` after `.art` and give each copy a solid card; make sure it
  never covers the hero's rest poses on phones.
- **Circle from hero:** start the backgrounds clipped with `circle(0% at 50% 70%)`. Each frame, read the
  hero's screen centre (`getBoundingClientRect()` on the hero group, relative to the stage) and set
  `circle(${e*150}% at ${cx}% ${cy}%)`, then `none` at `e >= 1`. This reads layout once per frame,
  which is fine for one element.
- **Side slide:** `inset(0 ${100*(1-e)}% 0 0)` (from the left) or `inset(0 0 0 ${100*(1-e)}%)`.
- **Torn edge:** `clip-path: polygon(...)` with a jagged top edge whose y moves with `e`; generate the
  points once and shift them each frame.
- **One place through the day:** one background group plus a tint layer whose colour and opacity
  follow the timeline (dawn → day → night); light sources (lamp, sun, screen) switch on with it.
- **Long landscape + pan / zoom / tilt:** wrap every world drawing in `<g id="cam">` and set its
  `transform` from `p` (translate for pan or tilt, scale around the hero for zoom). The hero stays
  outside `cam` if it should hold still on screen while the world moves. Draw the landscape the whole
  travel distance plus a screen width, so no edge ever shows.

**Three variants in part 2:** place the twins at x ≈ 230 / 500 / 770 so all three fit the viewBox on a
phone, shrink them (s ≈ 0.9–1.0), and size the label cards to the longest tagline (about 248 wide for
a 3–4 word line). In part 3 use one pack per variant side by side, or one pack with three
compartments. Give each twin its own blink offset so they don't blink in sync.
