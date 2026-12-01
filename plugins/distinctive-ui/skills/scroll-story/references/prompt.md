# The master prompt

This is the brief the build follows. Fill every `[…]` from Round 1 and Round 2, then build to it.
It is also what a user would paste into claude.ai or ChatGPT to get the same page without this plugin,
so if they ask for "the prompt", give them the filled version.

```
Make a scroll-animated website as one HTML file for my brand [brand name], which sells [product].
Colours: [colours]. Style: [style name] — [style treatment from styles.md].

One object travels from the top of the page to the bottom as people scroll. The object is
[hero object]. The story has 5 parts:
1. Start: [what happens]
2. Choice: [it splits into variant 1 (price), variant 2 (price) and variant 3 (price) — every product we sell in this range]
3. Pack: [it goes into our pack, which closes]
4. Use: [the pack arrives where the product is used, and how it is used]
5. Order: a button saying "[button text]" and our contact [WhatsApp / phone / email].
   Also show: [true extras only — hours, delivery area, minimum order].
(If I left the story empty, create a fun story for my product.)

Rules:
• Part 1 plays by itself when the page opens. Parts 2–4 play as I scroll and rewind when I scroll up.
• The object never jumps or disappears — it moves smoothly from one part to the next.
• [Style drawing rule]. Give the object a friendly face.
• Each part has its own background colour and a short headline.
• It must work on phones and laptops, with no sideways scrolling.
• Draw everything with inline SVG and CSS — no outside images, so the single file works offline.
• Do not invent numbers or claims; use only the facts above.
• Layout: [layout]. Part change: [part change]. World: [world]. Camera: [camera].
• [Regulated products only: use only our own wording for what the product does, call it a
  "[our product type]", and show our disclaimer: "[disclaimer]".]
```

## Blank version (for the user to keep)

```
Make a scroll-animated website as one HTML file for my brand [brand name], which sells [product].
Colours: [your colours].

One object travels from the top of the page to the bottom as people scroll. The object is
[hero object]. The story has 5 parts:
1. Start: [what happens]
2. Choice: [it splits into one copy per product: variant 1, variant 2, variant 3]
3. Pack: [it goes into our pack, which closes]
4. Use: [the pack arrives where the product is used]
5. Order: a button saying "[button text]" and our contact [phone / email]
(If I left the story empty, create a fun story for my product.)

Rules:
• Part 1 plays by itself when the page opens. Parts 2–4 play as I scroll and rewind when I scroll up.
• The object never jumps or disappears — it moves smoothly from one part to the next.
• Use bright, flat, cartoon-style drawings. Give the object a friendly face.
• Each part has its own background colour and a short headline.
• It must work on phones and laptops.
```

## Worked example (the plugin's public example)

| Part | Coffee brand |
|---|---|
| Object | A coffee bean with a smiling face |
| 1 · Start | A coffee cherry on a branch pops open and the bean jumps out |
| 2 · Choice | The bean splits into two: Light roast and Dark roast |
| 3 · Pack | The bean drops into the coffee bag and the bag seals |
| 4 · Use | The bag pours coffee into a cup and steam rises |
| 5 · Order | "Order your coffee" button |
