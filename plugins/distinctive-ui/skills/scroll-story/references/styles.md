# The three styles

Offer all three in Round 2, each with this brand's palette filled in, and recommend one. The format,
engine and timeline are the same for all three; the style changes drawing, colour, light and easing.

`examples/styles.html` draws one moment (the hero beside its pack) in all three styles. Show it to
the user in Round 2, and copy its SVG treatment (filters, outlines, glow) when building the chosen
style: paper uses `feDropShadow` with `stdDeviation="0"` plus an `feTurbulence` grain layer; night
glow uses a halo behind the hero, a rim-light stroke and a light pool on the floor.

**Large glows are radial gradients, not blurred shapes.** A big ellipse with `feGaussianBlur` keeps a
solid middle and reads as a hard-edged disc. Fill large halos and light pools with a `radialGradient`
that fades to `stop-opacity="0"`; keep blur for small things (the flame halo, a light leak).

Whatever the style: every SVG shape has a clear outline or contrast edge, the object's face reads at
phone size (eyes ≥ 6% of the object's height), and headline text keeps ≥ 4.5:1 contrast on its part's
background (≥ 3:1 for display sizes above 40px).

## 1. Flat cartoon (the guide's default)

- **Pitch:** bright, friendly and fast; reads instantly on a phone with the sound off.
- **Best for:** food, snacks, drinks, kids, everyday products, anything sold with a smile.
- **Drawing:** flat fills, one 4–6px dark outline on every shape, no gradients on objects (a single
  flat highlight shape is fine), rounded corners, chunky proportions, big eyes and blush cheeks.
- **Backgrounds:** one vivid flat colour per part, or a two-tone pattern (concentric rings, sunburst
  `repeating-conic-gradient`, stripes). Alternate light and dark parts so the wipes read.
- **Type:** a heavy display face (rounded or stencil to match the brand) + a clean sans for body.
- **Motion:** springy — `backOut` pops, squash-and-stretch on every landing (±15–20%), quick hops.
- **Palette rule:** brand colour as the hero accent; each part's background is a brighter or deeper
  step of a brand hue, never five unrelated colours.

## 2. Paper cut-out

- **Pitch:** handmade and warm, like a stop-motion short; feels crafted rather than digital.
- **Best for:** crafts, candles, bakeries, gifts, stationery, organic and artisan brands.
- **Drawing:** shapes as cut paper — no outlines, slightly irregular edges, each layer with a soft
  offset shadow (`filter: drop-shadow(0 4px 0 rgba(0,0,0,.15))` or an SVG `feDropShadow`), a faint
  paper grain (SVG `feTurbulence` at low opacity), torn edges between parts. The face is cut-out
  circles.
- **Backgrounds:** muted paper colours (kraft, cream, dusty pastels) with 2–3 stacked paper layers
  that move at different speeds (gentle parallax).
- **Type:** a warm serif or hand-lettered display + a humanist sans.
- **Motion:** slightly stepped — quantise the object's rotation/position to ~12 fps feel
  (`Math.round(t*12)/12` on the local progress) for stop-motion charm; slower holds between beats.
- **Palette rule:** desaturate brand colours by ~20–30% so they sit on paper; keep one strong accent.

## 3. Night glow

- **Pitch:** dramatic and premium; the product literally lights up the dark.
- **Best for:** fire and heat (charcoal, grills, candles), drinks and bars, nightlife, electronics,
  fragrances, anything sold on atmosphere.
- **Drawing:** dark stage (near-black brand neutral), objects still flat-drawn but lit — radial glow
  behind the hero, emissive cracks/edges in the brand colour, rising particles (embers, bubbles,
  sparks). One or two light parts (a lit kitchen, a counter) give breathing room.
- **Backgrounds:** radial gradients from a deep brand hue to near-black; a warm or cool light pool
  where the object stands.
- **Type:** a condensed or stencil display in light ink, the brand colour as the accent line.
- **Motion:** calm and weighty — longer eases, a slow glow pulse (sin, ±10% opacity), particles
  drifting; save the one big pop for the moment the product "ignites" or is used.
- **Palette rule:** brand colour = light. Never put it on large areas; use it for glow, accents, CTA.

## Choosing and recommending

Recommend from the product's world, not from taste: what is the product's natural material and
light? Food on a sunny table → flat cartoon. Handmade → paper. Fire, night, glass, neon → night
glow. Say the reason in one line.

If the build log already has a scroll story in the same style **and** palette family, say so in Round
2 and suggest the other style or a different palette family. Do not block; the user decides.
