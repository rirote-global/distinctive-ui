# Changelog

## 1.3.0 — 2026-12-01

- **New skill: `scroll-story`.** Builds a single-page "scroll story": one illustrated object travels
  down the page through start → choice → pack → use → order as people scroll, made to be
  screen-recorded while scrolling as a reel. One round of details (pre-filled from
  the user's files; never invents prices, contact or claims), one round to pick a style (flat cartoon,
  paper cut-out, night glow), then a self-contained HTML build checked with `shoot.mjs` at laptop and
  phone size, and a handover with recording steps.
- **Examples.** `examples/coffee-bean.html` (a full story for a made-up brand) and
  `examples/styles.html` (one moment in all three styles).
- **Engine notes.** `references/engine.md`: one timeline table, poses that each start where the last
  ended (no jumps), riding inside the pack, `#p=` / `?p=` preview freeze, and the phone gotcha that
  offstage objects must sit far below the viewBox and stay hidden until their part.
- **Routing.** `distinctive-ui` and `design-orchestrator` send scroll stories to `scroll-story`, checked
  before the scroll-craft rule. Scroll stories skip the 3-of-5 gate (the format is fixed on purpose).
- **Composition knobs.** Two test builds came out as the same page recoloured, so `engine.md` §10
  adds four knobs (layout, part change, world, camera), each with options and build notes. Every
  story picks its own in Round 2, copying the example's engine but not its look. The build log
  records the picks, and a light gate requires 2 of the 4 to differ from every earlier scroll story.
- **2 or 3 variants.** The choice splits into every product in the range (positions and label sizes
  for three are in `engine.md`). A product is never dropped without asking.
- **Regulated products.** Health, supplement, Ayurveda, cosmetic, baby and finance products use only
  the brand's own claim and dosage wording, the brand's name for the product type, and its
  disclaimer.
- **Measured brand colours.** `intake.md` has a `shoot.mjs` snippet that reads colours and fonts from
  the rendered live site when the fetched page text has none.

## 1.2.1 — 2026-11-07

- **Setup gate.** A missing helper could be detected and then never offered (a homepage request ran
  without ever offering scroll-craft). `check-helpers.mjs` now takes `--page landing|product` and prints
  `offerNow`, the exact offers owed, plus a `gate` line. The skill must put those offers in its first
  reply, alongside Round A; sending Round A without them counts as a workflow failure. Product UI never
  gets the scroll-craft offer.
- **Handover names the helpers.** The handover template gains a "Helpers" line that says whether
  scroll-craft led, was declined or was never offered, so a skipped offer surfaces at the end at the latest.

## 1.2.0 — 2026-11-06

- **Build log.** New `references/build-log.md`: a per-person log of shipped looks
  (`~/.claude/distinctive-ui/BUILDS.md` by default). Phase 3 directions must differ from every row on
  at least 3 of 5 dimensions; Phase 6 appends the shipped direction. Stops client projects drifting
  into one house style. An empty log is backfilled with the user's already-shipped looks before the
  first gate, so the check works from the first project.
- **Hard rules.** `references/directions.md` gains a Never / Instead table of ship-blockers, each with
  its fix, run alongside the anti-template checklist in Phase 4.
- **scroll-craft routing.** Scroll-driven landing pages and marketing sites are handed to
  `scroll-craft` (optional, third-party, github.com/nateherkai/scroll-craft) when it is installed,
  after this skill's intake. Product UI always stays here. `check-helpers.mjs`, `design-orchestrator`
  and `/distinctive-ui:setup` detect and offer it like the other helpers.

## 1.1.0 — 2026-10-22

- Helper skills are no longer hard dependencies. `ui-ux-pro-max` and `apple-design` are detected first
  (personal skills folder, project, installed plugins, session skill list) and offered for install only
  when missing, so nobody gets duplicate copies, and any helper can be removed without breaking the plugin.
- New `scripts/check-helpers.mjs` (read-only detection), used by the main skill and `/distinctive-ui:setup`.
- README and setup rewritten to match.

## 1.0.0 — 2026-10-22

- First release: `distinctive-ui` workflow (intake → brief → three directions → build → browser review → handover).
- Bundled `design-orchestrator` routing between ui-ux-pro-max and apple-design, with fallback rules when either is missing.
- `/distinctive-ui:setup` checks and installs helper skills and tools, asking first.
- `scripts/shoot.mjs`: dependency-free headless-Chrome screenshots and flow tests.
