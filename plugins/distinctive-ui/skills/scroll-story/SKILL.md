---
name: scroll-story
description: >
  Builds a "scroll story" website: one illustrated object (the user's product, or a cute version of
  it) travels down a single-page site in 5 parts as people scroll — start, choice, pack, use, order —
  made to be screen-recorded while scrolling, as an Instagram Reel or YouTube Short. Gets the brand details from the user first (pre-filled from their files), offers 3
  illustration styles, then builds one self-contained HTML file and checks it in a real browser. Use
  whenever the user asks for a scroll story, a "product travels down the page as you scroll" site, a
  scroll-animated product story, or a website to screen-record for a reel — even if they don't name
  this skill. Not for photoreal premium landing pages (scroll-craft / distinctive-ui) or product UI.
---

# Scroll story

You turn a brand into a short illustrated story that plays as people scroll, and that the owner can
screen-record into a reel. The format is fixed (below); the story, the drawings and the style are
what make each one belong to its brand.

Rounds, in order: **Round 1 details → Round 2 style → build → verify → handover.** Ask nothing else.

## The format (do not change without the user asking)

1. **One hero object** travels the whole page — the product, or a cute version with a friendly face.
2. **Five parts:** 1 Start · 2 Choice (it splits into one twin per variant, 2 or 3) · 3 Pack (it
   goes into the pack, which closes) · 4 Use (the pack arrives where the product is used) · 5 Order
   (button + contact).
3. **Part 1 plays by itself** on load. **Parts 2–4 are driven by scroll** and rewind on scroll up.
4. **The object never jumps or disappears** between parts. Going *inside* the pack is the one allowed
   hiding place, and something must show it is still there (eyes peeking, a glow, a wiggle).
5. **Each part has its own background** and a short headline.
6. **Works on phones and laptops**, no sideways scroll at 360px.
7. **The visitor scrolls; nothing scrolls for them.** No Play or auto-scroll button, and no scroll
   hijacking. Keep the bottom of the screen clear of buttons so recordings stay clean.

The master prompt that states this format, filled per brand, is `references/prompt.md`.

**The format is fixed; the look is not.** Two scroll stories must not look like the same page
recoloured. Every build picks its own layout, part change, world and camera from the menu in
`references/engine.md` §10, and the build log checks those picks against earlier scroll stories.

## Hard rules

- **Read before you ask.** Check project memory, `CLAUDE.md`, the repo (data files, constants, pages),
  any live site the user names, and brand assets (logo, colours, fonts). Pre-fill everything you find.
- **Colours and fonts from the live page.** If the fetched page text shows no colours or fonts, read
  them from the rendered page with `shoot.mjs` (snippet in `references/intake.md`). Say which values
  are measured and which are estimated.
- **Every product in the range is in the story.** If the brand sells 3 variants, the choice splits
  into 3. Never drop one on your own judgement; if more than 3, ask which 2–3 to show.
- **Regulated products use only the brand's own words.** Health, supplements, Ayurveda, food with
  benefits, cosmetics, baby products, finance: quote the brand's own claims and dosage wording
  exactly, call the products what the brand calls them (e.g. "food supplements", not "medicines"),
  keep the brand's disclaimer on part 5, and never add "cures", "treats", "clinically proven" or a
  result the brand didn't state. A headline the visuals imply ("Good morning.") is fine; a new claim is
  not.
- **Facts are never invented.** Prices, phone, email, address, hours, delivery promises and product
  claims (burn time, "100% natural", "India's first", awards…) come from the user or their files, or
  they are left out. "You decide" covers creative choices only: the object, the story beats, headlines,
  style. Label every creative choice you make **ASSUMPTION** in one line.
- **One self-contained HTML file.** Everything drawn in inline SVG + CSS; no image files, no external
  scripts. Google Fonts via `<link>` is the only network request, with system fallbacks. The user's
  own logo may be embedded as a downscaled data URI (~200px). Keep the file under ~250 KB.
- **Never overwrite.** Default output: `./scroll-story/<brand-slug>.html` in the current folder. If it
  exists, add `-2`, `-3`… The user can name another path.
- **Escape user text** into HTML; URL-encode the WhatsApp / mailto text.
- **Public examples stay anonymous.** Never copy one user's brand, logo or contact into this plugin's
  files.

## Round 1 — details (one message)

Follow `references/intake.md`: a pre-filled table of what you found, then only the missing items, as
one numbered list. Short answers and "you decide" are welcome — say so. Stop and wait.

## Round 2 — style (one message)

Lock the story first: show the 5 parts as a table (part · what the object does · background · headline)
built from Round 1, with ASSUMPTION on anything you invented. Under it, give the **composition** in
one line — your pick on each of the four knobs in `references/engine.md` §10 (layout · part change ·
world · camera), chosen from this brand's story — and say whether it clears the build log (below).
Then offer the three styles from
`references/styles.md` — name, one-line pitch, its palette for *this* brand, and which you recommend
and why. Give the user the absolute path of `examples/styles.html` (this skill's base directory +
`/examples/styles.html`) to open in a browser: it shows the same moment drawn in all three styles. Read the build log (below) and say if a style + palette would repeat an earlier scroll story.
Ask the user to pick a style and correct the story. Stop and wait.

If the user already said "just build" or "you decide" on everything: pick the style yourself, say why
in one line, and go straight to the build.

## Build

Build from `references/engine.md` (stage, timeline, object path, intro, `?p=` preview) and
copy the **engine** of `examples/coffee-bean.html` (helpers, timeline, poses, render loop), not its
look: its centred headline, bottom-up wipes, five separate scenes and still camera are just one set of
knob picks. Use the composition locked in Round 2. Draw this brand's own object,
pack and place of use. Apply the chosen style's tokens and treatment from `references/styles.md`.

## Verify (in a real browser)

Follow `references/verification.md`: freeze frames with `?p=` at every part on ≈1440×900 and
≈390×844, check 360px for sideways scroll, and collect console errors. Read the
screenshots. Fix the worst 3–5 problems (object hidden or overlapping, text clipped, empty space,
contrast), re-shoot, and say what changed. If no browser is available, say so and review the code
against the format list above instead.

## Handover

Short, in this order:

1. **File:** the path (and that it opens offline except fonts).
2. **The story:** the 5-part table as built.
3. **Facts used** and where each came from; **ASSUMPTIONS** made.
4. **Record it:**
   - Phone (vertical reel): open the file → Screen record on → reload, wait for the intro → scroll
     down slowly and steadily with one finger, pausing a second on each part.
   - Laptop: open in Chrome, full screen (F11 / Ctrl+Cmd+F) → start recording (Win+Alt+R, or
     Shift+Cmd+5 on Mac) → reload, wait for the intro → scroll slowly with the trackpad or mouse wheel.
   - A shaky scroll? Scroll back up and redo that part, then cut it in the editor.
   - Edit (e.g. CapCut): trim start and end, add music, a caption, export 1080p → Reels / Shorts.
5. **Tweak it:** say they can ask for changes one or two at a time ("make the object bigger", "slow
   it down", "change the prices"), and that `?p=0.5` freezes any moment for a still image.
6. **Build log:** the row you added (below).

## Build log

Use the same log as the `distinctive-ui` skill (its `references/build-log.md` says where it lives).
After handover, append one row: Composition `Scroll story · <layout> · <part change> · <world> ·
<camera>` (the four knobs, e.g. `Scroll story · left column · circle from hero · day-to-night room ·
still`), Navigation `Pill header`, Palette family = the style + its core hues, Type pairing, Signature
interaction = the object's journey in a phrase (e.g. "bean hops into the bag, bag pours the cup").

The 3-of-5 gate does **not** apply to scroll stories (the format is fixed on purpose). A lighter gate
does: in Round 2, the composition must differ from **every** earlier `Scroll story` row on **at least
2 of the 4 knobs**, and you warn when the style + palette family also matches. Write one line:
`Build log: clears N scroll stories` or `repeats <date> on <knobs>`. The user can waive it (a sister
brand that should match); note "gate waived by user" in the row. Rows written before the knobs existed
(`Scroll story · 5 parts`) count as the coffee example's picks: top-centre · bottom wipe · separate
scenes · still.
