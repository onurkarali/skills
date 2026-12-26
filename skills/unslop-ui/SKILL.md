---
name: unslop-ui
description: Edits a screen down until it stops looking machine-made. Removes text the user can act without, decoration that carries no meaning, and badges on default states; groups related things, leaves one primary button per view, and fixes rows, lists, tabs and hover states that are hard to use. Use after generating or changing any UI, when the user says unslop, deslop or "this looks AI-generated", or before a screen is reported as done.
---

# Unslop the UI

A first draft of a screen is cheap. The craft is in the edit: take away the noise until what matters has room. This skill is that edit, as a pass you run over a screen that already exists.

People spot a machine-made screen in half a second. The tells are always the same: glowing borders, pulsing dots, all-caps eyebrow headers, sparkle icons, and a sublabel under every button that already said what it does. Each one adds something. None of them helps anyone act.

## How to run the pass

1. **Look at the screen itself.** Render it and take a screenshot if you can. Reading the code is not enough: crowding, nested borders and a jumping layout show on screen and hide in markup.
2. **Name the one thing the view is for.** One sentence: what does the person come here to do or learn? Everything below is judged against it. If you cannot name it, ask.
3. **Go through the five sections in order.** Text first, because deleting text removes the elements that would otherwise need styling and spacing.
4. **Prefer deleting to restyling.** A toned-down glow is still a glow.
5. **Report what you changed** in the format at the end.

Change only how the screen looks and reads. Do not remove a feature, a data field or an action to make the screen calmer; if you think one should go, say so and leave it.

## 1. Write less

- If the user can act without a piece of text, delete it. This covers intro paragraphs, sublabels under self-explanatory buttons, helper text that repeats the label, and descriptions under headings.
- Move secondary explanation into a tooltip.
- Use plain, literal words. Say what the thing is.
- One word per concept, everywhere. If it is "project" in the menu, it is not "workspace" in the dialog.
- No cute headers ("Let's get you set up", "Your command center").
- No all-caps eyebrow label above a heading.
- No zero-padded numbers ("01", "02") as decoration.
- No word separators (`word · word`) to string labels together.
- A button names its action and its object: "Create project", "Send invite". Never "Submit", "Confirm" or "OK" alone.
- No internal terms in the UI: database field names, enum values, status codes, component names, the team's nickname for a feature.

## 2. Design less

- Remove decoration: glowing borders, gradients, pulsing dots, sparkle icons, drop shadows that mark nothing.
- No tile for a number nobody decides anything from. A row of four KPI cards is the commonest filler; keep the one figure that matters, as text, or none.
- Few borders, and never one inside another. A card inside a card inside a panel is three borders for one group. Separate with space first.
- No colored stripe down the left edge of a card or row.
- Color and badges mark meaning or an exception. A default state gets neither. If every row has a green "Active" badge, nobody reads them: show a badge only on the rows that differ.
- An icon earns its place when it is recognized faster than the word. Otherwise remove it.

## 3. Space

- Proximity: related things sit close together, and the gap between groups is clearly larger than the gap inside a group. Check that this is true at a glance, with no borders helping.
- A control sits right next to the thing it controls. A filter belongs on the list it filters, not in a toolbar at the top of the page.
- One key element per view. It gets the most room and the most contrast.
- One primary button per view, and it is filled. Every other action is secondary or a plain link. Two filled buttons side by side means the screen has not decided.

## 4. Easy to use

- The whole row is clickable, not only the title or a small icon at the end.
- A clickable row looks clickable before the pointer reaches it: a chevron, a link style, a visible affordance. Hover confirms; it must not be the first sign.
- Cap a long list and end it with "Show more".
- Tabs, filters, sort order and the selected item live in the URL, so a link reproduces the view and the back button works.
- Never open a modal from a modal. Replace the content of the first, or use a page.
- Nothing moves on hover. No size change, no border that adds a pixel, no action buttons that push text aside. Reserve the space and change only color or opacity.

## 5. Consistent

- Sibling views reuse the same components. Before writing a new table, card, empty state or header, find the one the neighbouring screen uses.
- Monospace is for machine-readable text only: code, ids, hashes, paths, commands. Not for labels, headings or numbers in a sentence.
- Same spacing scale, radius and type sizes as the rest of the product. A value that appears once is a mistake until shown otherwise.

## When the product disagrees

A written design system or brand guide wins where it made a deliberate choice. If the product's identity uses mono labels or a ruled panel style on purpose, keep it and list it under "Left alone". Remove a pattern only when it is a default nobody chose.

## Quick search for the tells

Run these over the changed files as a first sweep. A hit is a question, not a verdict.

```bash
rg -n "Sparkle|animate-pulse|animate-ping|bg-gradient|from-.*to-|shadow-\[0_0|blur-|ring-.*\/|border-l-[24]" <files>
rg -n "uppercase.*tracking|letter-spacing|font-mono|monospace|·|•|>0[1-9]<" <files>
rg -n ">\s*(Submit|Confirm|OK|Continue|Get started|Learn more)\s*<" <files>
```

## Report

End with this, and nothing is called done outside it.

- **The view is for:** the one sentence from step 2.
- **Removed:** each thing deleted, one line each.
- **Changed:** each thing reworded, regrouped or fixed, with the rule it came from.
- **Left alone:** tells you found and kept, with the reason (brand choice, out of scope, needs the user's decision).
- **Checked on screen:** yes with the screenshot, or "not rendered" and why.

## Credit

The rules come from "How to unslop your UI", a write-up of what Gokhan Egri and Grant Evans found by looking at frequent mistakes in AI-generated UI. Grant Evans publishes his own skill for it: `npx skills add gwevans/skills --skill deslop-ui`. This one adds the order of the pass, the search and the report.
