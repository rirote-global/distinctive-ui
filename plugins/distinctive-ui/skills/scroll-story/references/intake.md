# Round 1 — details

## Before asking

Look for answers first and pre-fill them:

- Project memory and `CLAUDE.md` (brand, audience, tone, confirmed facts).
- The repo: data files and constants (prices, sizes, phone, email, hours), page copy, `package.json`
  name, the logo in `public/` or `assets/`, colours in CSS variables / Tailwind config, fonts.
- A live site the user names (read it; never invent from the domain name). Read the **whole product
  range** (the shop or collection page, not just the home page), so no variant is missed.
- Colours and fonts: fetched page text usually has none. Read them from the rendered page instead:

  ```bash
  node <base>/../distinctive-ui/scripts/shoot.mjs "https://brand.example" <scratch> \
    '[{"w":1440,"h":900,"wait":2500,"js":"JSON.stringify([\"body\",\"header\",\"h1\",\"h2\",\"a\",\"button\",\"footer\"].map(s=>{const e=document.querySelector(s);if(!e)return null;const c=getComputedStyle(e);return [s,c.color,c.backgroundColor,c.fontFamily]}).filter(Boolean))","shot":"brand-home"}]'
  ```

  Values read this way are *measured*; a colour picked off the screenshot by eye is *estimated*.
  Say which is which in the table.
- What kind of product it is. Health, supplements, Ayurveda, food with benefits, cosmetics, baby
  products or finance are **regulated**: copy the brand's own claim and dosage wording and its
  disclaimer word for word into the table, so the build uses nothing else.

Say in one line where the facts came from. Anything that could be stale (old "launching soon" copy,
old prices) is marked *check*.

## The message

First a table of what you found:

```markdown
| Detail | Found | Source |
|---|---|---|
| Brand | Bean & Co. | package.json |
| Product | Fresh-roasted coffee beans | home page copy |
| Colours | brown #4B2E1E, cream #F5E6D3, orange #E8742C | styles/tokens.css |
| … | … | … |
```

Then **one numbered list of only the missing items**, from this set. Tell the user short answers and
"you decide" are fine for the creative items (marked ✦), but not for facts.

1. **Brand name** (and any second-language spelling to show next to it).
2. **Product** in one line: what it is and who buys it.
3. **Colours:** 2–3 brand colours (names or hex). If none: "you decide" is fine ✦.
4. **Logo:** file path, or "none" (we then use a wordmark).
5. **Hero object** ✦: the thing that travels — the product itself or a cute version with a face.
6. **1 · Start** ✦: how the object comes into being (from the plant, the oven, the workshop…).
7. **2 · Choice:** the variants it splits into — every product in the range, 2 or 3 (names, and
   prices if they should show; facts: exact, or leave out). List the ones you found and ask if any
   are missing. More than 3? Ask which 2–3 to show; never pick yourself. Only one product? Say so;
   we split into two sizes or packs instead.
8. **3 · Pack** ✦: the pack it goes into, and how it closes (bag seals, box shuts, jar lid twists).
   Services without a pack: a box, ticket, booking card or envelope.
9. **4 · Use** ✦: where the pack arrives and how it is used (kitchen, café, desk, gym, wedding stage…).
10. **5 · Order:** button text (e.g. "Order on WhatsApp"), and the contact: WhatsApp number, phone,
    email or link (facts). Optional extras that are true: hours, delivery area, "no minimum order".
11. **Language and tone:** English only, or a mix (e.g. Hinglish headlines, Hindi product names)?
12. **Main recording:** phone (vertical reel), laptop (landscape) or both? (It is built for both; this
    decides which framing gets the most care.)

If they leave the whole story empty (5, 6, 8, 9), you write one and show it in Round 2.

## Rules for answers

- Prices, contact, hours, delivery and claims: use exactly what they give. If something is missing,
  leave it off the page and list it under "not shown" in the handover. Never fill it in.
- If an answer contradicts what you found in their files, ask which is current.
- Variant names keep the user's wording; add a short descriptor only if they gave one.
- Regulated products: the product type, claims, dosage and disclaimer stay in the brand's words. If
  the user says something stronger than their own site ("it cures…"), point out the difference and
  use the site's wording unless they confirm otherwise.
