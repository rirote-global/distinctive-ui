# Distinctive UI — a creative director for Claude Code

Most AI-generated interfaces look the same: four number cards, a line chart beside a donut,
indigo buttons, "Dashboard" as the heading. **Distinctive UI** is a Claude Code plugin that runs a
real design process instead, so the result could only belong to *your* product.

```
intake → brief → three art directions → build → real-browser review → honest handover
```

- **Asks the right questions, and reads first.** It checks your repo, existing prototype and project
  notes, fills in what it can, and asks only what's missing.
- **Three genuinely different directions**, each with layout, type, colour from your domain, and one
  *signature interaction*, plus a trade-off table and a recommendation.
- **Builds it with real-feeling data**: local names, currency and number format, empty states,
  domain-specific errors, keyboard and touch support, down to 360 px.
- **Checks its own work in a real browser.** A bundled headless-Chrome script takes desktop and
  mobile screenshots, runs your flows end to end, and catches console errors. It then fixes the five
  worst visual problems it found.
- **Remembers what you've shipped.** A build log records each approved look, and new directions must
  differ from every earlier one, so your clients don't all end up with the same house style.
- **Tells you the truth at handover**: what was tested, what wasn't, which assumptions are open,
  and what your backend must provide.
- **Also makes scroll stories** for reels: your product travels down a page as people scroll, from
  start to pack to use to order, ready to screen-record while you scroll. See [Scroll stories](#scroll-stories).

It routes design decisions through two well-known skills, which it **detects first** and only offers to
install if you don't already have them:

| Skill | Role | Author |
|---|---|---|
| [ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | design-system data: styles, palettes, font pairings, UX rules, stack guides. Leads on web | nextlevelbuilder (MIT) |
| [apple-design](https://github.com/dickwu/apple-design-skill) | Apple HIG reviewer and craft lens. Leads on iOS/macOS, reviews on web | dickwu |
| [scroll-craft](https://github.com/nateherkai/scroll-craft) | optional: leads scroll-driven landing pages and marketing sites, after this plugin's intake | Nate Herk (MIT) |
| design-orchestrator | decides which skill leads, and settles conflicts. Bundled here | this repo |

The two third-party skills are never copied into this repo. If you want them, they're installed from
their own repositories. Note: the `ui-ux-pro-max` plugin also adds its companion skills: `brand`,
`design`, `design-system`, `ui-styling`, `banner-design` and `slides`.

## Install

In Claude Code:

```
/plugin marketplace add rirote-global/distinctive-ui
/plugin install distinctive-ui@distinctive-ui
```

Or from a terminal:

```bash
claude plugin marketplace add rirote-global/distinctive-ui
claude plugin install distinctive-ui@distinctive-ui
```

Then run the setup check once:

```
/distinctive-ui:setup
```

It looks for `ui-ux-pro-max` and `apple-design` in your personal skills folder, your project, and your
installed plugins. **Anything you already have is left alone.** It offers to install only what's
missing, one at a time, and asks first. (If you skip setup, the skill runs the same check the first
time you ask for a design and asks then.)

### Requirements

| Needed for | Requirement |
|---|---|
| The plugin | Claude Code with plugin support (run `claude update` if `/plugin` is missing) |
| Browser review (Phase 5) | Node.js 22+ and Google Chrome or Chromium (or set `CHROME=/path/to/chrome`) |
| ui-ux-pro-max search scripts | Python 3 |

Missing pieces don't block you. If you decline a helper skill, the workflow uses built-in fallback rules.
Without a browser, it reviews the code and asks you for screenshots.

## Use

Just describe what you want. The skill triggers on design requests, even if you don't name it. Or call
it directly: `/distinctive-ui:distinctive-ui`.

### Example prompts

**Start a new design**

- "Redesign our clinic booking dashboard. It looks like every other template."
- "Design the first screen of a field-technician app for checking in at a site."
- "We're building an invoicing tool for small shops. I want it to feel like nothing else on the market."
- "Make our admin panel less generic. The people using it are warehouse supervisors on tablets."

**Redesign something that already exists**

- "Redesign the checkout page in this repo. Keep the existing React components, but give it a real identity."
- "Here's my prototype in `prototype/index.html`. Run the full design process on it and build a new version next to it."
- "Our dashboard works but looks like a template. Find what's generic about it and propose three alternatives."

**Skip straight to the part you need**

- "Skip the questions, I'll give you the brief: [paste]. Go to the three art directions."
- "Give me three art directions for our order-tracking screen: layout, type, colours and one signature interaction each."
- "We already picked direction B. Build the mobile screen for the delivery rider first."
- "Review what you built in a real browser at desktop and phone size and list the five worst visual problems."

**Control the pace**

- "You decide" — it picks an answer, marks it as an ASSUMPTION and tells you why.
- "Go with your suggestion" — accepts its recommendation and moves on.
- "Just build it, don't stop between phases" — runs the remaining build steps back to back and reports at the end.
- "Wait, change the brief: the installers also need to work offline" — it updates the brief and carries on from there.

**Longer, realistic prompt**

> I run a small chain of laundromats. Staff use a tablet at the counter all day: they take in a bag,
> tag it, quote a price by weight, and tell customers when it's ready. Customers get a WhatsApp
> message. Design the staff screen — it should feel like our shop's paper ticket book, not a
> dashboard. Prices are in ₹, names are mixed English and Hindi. Build it as a single HTML prototype
> I can click through.

### What happens next

1. It checks your project for context, then asks a short set of numbered questions (Round A) and
   stops for your answers. Then a second round (Round B), pre-filled with what it already knows.
2. It writes a brief of 10 lines or fewer and stops. Reply "confirmed" or send corrections.
3. It proposes three genuinely different art directions with a trade-off table and a recommendation.
   Reply with a letter, or a mix like "A with C's header".
4. It builds, in sessions of about one working step each, then checks the result in a real browser and
   fixes the five worst problems.
5. It finishes with an honest handover: what was tested, what wasn't, and what a backend must provide.

It stops after each phase for your answer. Say **"you decide"** and it chooses, labelling the choice
as an ASSUMPTION. Say **"just build it"** and it runs the remaining build steps without stopping.

## Scroll stories

A second skill, `scroll-story`, builds a single-page site where one illustrated object (your
product, or a cute version of it) travels down the page in five parts as people scroll:

```
1 Start → 2 Choice (splits into your 2–3 variants) → 3 Pack (goes in, pack closes) → 4 Use → 5 Order
```

Part 1 plays by itself, and parts 2–4 follow your scroll and rewind when you scroll up. Start a screen
recording and scroll slowly to turn it into an Instagram Reel or YouTube Short.

- **Details first, pre-filled.** It reads your repo for brand, colours, logo, prices and contact, then
  asks only for what's missing. "You decide" works for the story, never for prices or contact details.
- **Not the same page every time.** The five parts are fixed, but each story picks its own layout,
  part change (wipe, circle from the object, slide…), world and camera, and the build log stops two
  of your stories from looking alike.
- **Careful with claims.** Health, supplement, cosmetic and finance products only use the brand's
  own wording and keep its disclaimer.
- **Three styles to pick from:** flat cartoon, paper cut-out or night glow. Open
  `skills/scroll-story/examples/styles.html` to see the same moment drawn all three ways.
- **One self-contained HTML file** (inline SVG, no image files), checked in a real browser at laptop
  and phone size. Add `#p=0.5` to the URL to freeze any moment for a still image.
- **Recording steps at handover**: phone screen record or laptop full screen, scroll slowly, then trim and add music.

Try: *"Make a scroll story for my coffee brand"* · *"I want a website where our candle travels down
the page as you scroll, for a reel"* · or `/distinctive-ui:scroll-story`.

A working example lives in `skills/scroll-story/examples/coffee-bean.html` (a made-up brand).

### Not for

Quick code reviews of existing UI (use `apple-design` or `ui-ux-pro-max` directly), logos, banners,
slides, or video.

## What's inside

```
.claude-plugin/marketplace.json          catalogue: distinctive-ui + the two optional helper skills
plugins/distinctive-ui/
├── .claude-plugin/plugin.json           manifest
└── skills/
    ├── distinctive-ui/                  the workflow
    │   ├── SKILL.md
    │   ├── references/                  intake, directions + hard rules, build log, verification, fallback rules, worked example
    │   └── scripts/                     check-helpers.mjs (detect helpers), shoot.mjs (headless-Chrome review)
    ├── scroll-story/                    scroll story sites for reels
    │   ├── SKILL.md
    │   ├── references/                  intake, master prompt, styles, engine, verification
    │   └── examples/                    coffee-bean.html (full example), styles.html (the three styles)
    ├── design-orchestrator/SKILL.md     routes between ui-ux-pro-max and apple-design
    └── setup/SKILL.md                   /distinctive-ui:setup
```

## Already have the helper skills?

You don't need to do anything. The check finds copies in `~/.claude/skills/`, in your project's
`.claude/skills/`, or installed as plugins, and won't install a second one. If you also have your own
`design-orchestrator`, yours is preferred.

Not using the plugin system at all? Copy the skills by hand:

```bash
git clone https://github.com/rirote-global/distinctive-ui.git
cp -r distinctive-ui/plugins/distinctive-ui/skills/distinctive-ui ~/.claude/skills/
cp -r distinctive-ui/plugins/distinctive-ui/skills/design-orchestrator ~/.claude/skills/
cp -r distinctive-ui/plugins/distinctive-ui/skills/scroll-story ~/.claude/skills/
```

## Update and uninstall

```
/plugin marketplace update distinctive-ui
/plugin uninstall distinctive-ui@distinctive-ui
```

## Contributing

Issues and pull requests are welcome. Before opening a PR, run:

```bash
claude plugin validate .
claude plugin validate ./plugins/distinctive-ui
```

To try a local checkout without installing it: `claude --plugin-dir ./plugins/distinctive-ui`.

## Credits and licence

The workflow, `design-orchestrator`, `setup` and `shoot.mjs` are MIT-licensed (see `LICENSE`).
`ui-ux-pro-max` and `apple-design` belong to their authors and keep their own terms. Apple's Human
Interface Guidelines text belongs to Apple Inc. This project isn't affiliated with Anthropic or Apple.
