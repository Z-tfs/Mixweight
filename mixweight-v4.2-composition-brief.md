# Mixweight V4.2 Composition: brief

Mixweight mixes styles well, but every result is one even block of text: Size is one number for the whole text, Size range only adds random noise, and a selected letter can't be made bigger. This release adds **hierarchy**: big and small on purpose, lines that lock into a block, a letter that leads.

Success: someone types three short lines and, in under two minutes, gets a headline with a clear lead that they would put in a real layout, and it opens in Illustrator, InDesign and Photoshop looking the same and fully editable.

Four steps. Finish one, self-test, commit, push, report with the preview links first, then **stop** until the owner says go.

| Step | What the user gets | `.jsx` templates |
|---|---|---|
| 1. Letter size | Make selected letters bigger or smaller | No change |
| 2. Leading per line | Lines sit at a distance that suits their own size | **All three change; needs the owner's Adobe test** |
| 3. Fit lines | Every line grows or shrinks to the same width | No change (uses step 2) |
| 4. Lead letter | One big letter per line, picked by the seed | No change (uses steps 2 and 3) |

## Rules for this brief

- CLAUDE.md "Hard rules" and "How to work" apply. New branch from `main`, one PR into `main`, never push to `main`. All four steps share the PR.
- Letters change size only by point size. Never stretch, squash or scale a glyph on one axis.
- **Read only what you need.** Each step lists what to grep for. Never read `index.html` top to bottom, never read `demo-fonts.js`.
- With every new control at its default, the canvas is pixel-identical to `main` and `var D` is byte-identical for AI, ID and PS. Sessions and specimens from v3.2, V4 and V4.1 load and look exactly as before.
- New settings go into `DEFAULTS`, `SAVE_KEYS`, `LEFT_KEYS` (so Clear resets them), `fixDeco()` and `LIMITS`.
- New `rnd` channels start at **18**: `main` uses 0–6 and 8–12, and the motion templates on `beta` use 13–17.
- Looks never set anything in this brief: they change colors and decoration only.
- Update the Help dialog and README.md in the same commit as each step.

## Owner's decisions

Defaults the brief assumes. The owner confirms or changes them before the step starts.

1. **Letter size is a percentage of the text's Size**, not points, so the hierarchy survives when Size changes. *(step 1)*
2. **A hand-set size switches off Size range for that letter**, so letters set to the same size really match. *(step 1)*
3. **Big letters may overlap neighbouring lines** while Leading is Even. Per line makes room for them. *(step 2)*
4. **Fit lines fills the Width setting**; with Width Off, every line matches the longest one. *(step 3)*
5. **Fit lines and Lead letter are off by default.** Whether a first visit should open on a composed headline is decided separately, once all four steps are in.

## 1. Letter size

Where to look: `compute()` (the line `const size = r1(`), the comment above `overrides: new Map()`, `ovEmpty()` / `cleanOv()`, `OV_ENUMS` and the override loop in `loadSpecimen()`, `fixDeco()`, the right panel's Letter group (grep `sel-case`) and Rotate group (grep `rot-n`, for the slider-plus-number pattern), `frame()`, `measure()`, `exportMargin()`.

What to build:
- A **Size** control in the right panel's Letter group, directly under Weight: slider plus number field in %, 25–500, with an **Auto** button that removes the edit. Mixed values in a selection show as they do for Angle.
- Override key `sz` (percent). In `compute()`, a letter with `sz` gets Size × match size × `sz`, with no Size range. Without `sz`, nothing changes.
- `sz` is a letter edit like the others: Reset and Clear edits remove it, Reroll keeps it, it follows its letter through typing, a slider drag is one undo step, and it is saved, checked and clamped in sessions and specimens.
- The hover tag and selection info already show the real pt size; check they do for these letters.
- **The frame must hold the big letters.** Today it is the text block plus a margin, so a 400% letter would be cut off in the PNG. Grow the frame on any side where a letter's ink (shift and rotation included) would come closer than the margin **because of an `sz` edit**; without `sz` the frame stays exactly as now. Background, pattern, marks and the PNG crop all read `frame()`, so change it there only.

Known limit until step 2: Photoshop's new document is sized from `measure()`, so a very big letter on the first line can hang over the document's edge. It is still live text.

Check: enlarge one letter, a word, and letters in two families; mix with rotation, outline, letter boxes (Glyph and Line), a band in both heights, Match size, Even gaps and each Letter align; Width Canvas wraps with the new widths; PNG at 1× and 4× cuts nothing off; undo / redo, reload, Specimen round trip; export AI, ID and PS and check the size in `var D`.

## 2. Leading per line

Today all lines share one leading. That breaks as soon as lines have different sizes.

Two commits: **2a** canvas and PNG, **2b** the templates. Stop after 2a for the owner's go. The PR must not be merged between them, because an export made after 2a alone would not match the canvas.

Where to look: `paintLines()` (`lead`), `layout()` (`S.lb`), `measure()`, `frame()`, `guideLines()`, the typing caret (grep `S.size * 0.78`), the `leading` slider, `buildData()`, and in the templates every `D.lead` (AI: `pt()`; ID: frame height and leading; PS: the text style ranges, `place()`, the pattern pieces, the separate letter layers and the guidelines).

### 2a. Canvas and PNG
- A two-way option under the Leading slider: **Even** (default, today's behaviour) / **Per line**.
- Per line: the distance from the previous baseline down to a line's baseline is Leading % × that line's **largest letter size**. Letter size edits count; Size range does not, so Reroll never moves the lines. An empty line uses the text's Size.
- The first line needs the same room above it that its size asks for. `S.lb` holds the real baselines, and boxes, bands, marks and guides must take them from there.

### 2b. Export (flag to the owner before starting)
- `buildData()` writes one new field, only when Per line is on: `ly`, each line's baseline in pt down from the first baseline (`ly[0]` = 0). If Photoshop needs it, a second field gives the first baseline's distance from the top of the document. `th` and `h` follow the real block height.
- In all three templates, one small helper returns `D.ly ? D.ly[k] : k * D.lead` and replaces every `k * D.lead`.
- Each line's text gets its own leading, `ly[k] - ly[k - 1]`. **The return character that ends the line must get it too**: Adobe apps use the largest leading found in a line, so a return left at `D.lead` would push a small line down. The AI and ID loops skip returns today, and PS writes its own range for them.
- Photoshop: the document is tall enough and the click point low enough that nothing starts outside it. This also fixes step 1's known limit when Per line is on.

Check: lines at very different sizes, an empty line in between, Left / Center / Right, wrapped lines, boxes, bands, guidelines, pattern, marks; typing on the canvas puts the caret on the right line; PNG matches the canvas. With Even, `var D` is byte-identical to `main`.

**Owner's Adobe test** (the same text in all three apps: three lines, the middle one small, one letter at 300%, a band, letter boxes, one rotated and one outline letter, guidelines included):
1. The gaps between lines match the canvas, above and below the **small** line most of all.
2. Boxes, the band and guidelines sit on their letters on every line, not only the first.
3. In Photoshop, the rotated and outline letters sit in their gaps, and nothing is cut off at the top.
4. The text is still live: click in and change a word.
5. Export once more with Leading Even: it looks as it always did.

## 3. Fit lines

Where to look: `render()` (wrapping happens after the first `layout()`), `wrapLines()`, `wrapWidth()`, `alignLine()`, `evenGaps()`, the Width controls (grep `id="wrap"`), `drawWrap()`, `buildSpecimen()` (how `wrapW` is stored).

What to build:
- **Fit lines: Off / On** in the Type group, right after Width. On: every line is scaled as a whole until it is as wide as the Width setting (Canvas or Fixed), or as the longest line when Width is Off.
- Turning it on also sets Leading to Per line, in the same undo step. The user can set Leading back.
- **Order, once per render, never iterated:** choose styles and sizes → measure → wrap → scale each line → measure again, with one small correction if the width is still off. Lines wrap at their unscaled sizes, so scaling never changes the breaks.
- Scale letter size and baseline jitter by the line's factor. Tracking is relative already. Letter size edits keep their proportion inside the line. Run `alignLine()` again after scaling. Keep two decimals for fitted sizes so rounding doesn't add up across a long line.
- A line's width runs from its first letter's start to its last letter's advance, as in `wrapLines()`. Small differences at the edges from the fonts' own side spacing are accepted.
- Limit: a line grows to at most 8× its unscaled size, so a line with one letter doesn't fill the canvas. Such a line stays short and follows Line align. Blank lines are left alone.
- Size then sets where long text wraps and how tall blank lines are; the fitted lines set their own size. Say so in Help. The line sizes show in the hover tag.
- Guidelines and the typing caret use the line's fitted size.

Check: three lines of very different length; one-word and one-letter lines; a long paragraph with Width Canvas; a window resize refits; dragging the width handle refits live and stays smooth; every fitted line is within 0.5 pt of the target; all three alignments; Even gaps and Match size on; typing on the canvas; Specimen round trip in a different window size is exact; `.jsx` sizes and `ly` match the canvas. Ask the owner to export one fitted block to each app and compare the right edge.

## 4. Lead letter

One letter per line that is much bigger than the rest, picked by the seed.

Where to look: step 3's fitting pass, `compute()`, `rnd()`, the Random outline group (grep `outlineAmt`, for the amount-plus-reroll pattern) and its seed.

What to build:
- **Lead letter: Off / On** in the Type tab, after Fit lines, with a **Size** slider (150–400%, default 250%) and a **Reroll lead** button with its own seed.
- Works only with Fit lines on; otherwise it is greyed with a short hint ("Turn on Fit lines first."). Fitting absorbs the extra width, so the big letter never pushes a line past the edge.
- One letter or digit per line, never punctuation or a space, chosen after wrapping with `rnd` channel 18 off its own seed. Lines with fewer than three letters or digits get none.
- A line that has a letter with a hand-set size gets no automatic lead letter: the user's choice wins.
- Selecting the lead letter and setting its Size turns it into a normal letter edit.

Check: reroll, undo / redo, reload and Specimen give the same letters for the same seed; a hand-set size wins; wrapped lines each get their own; boxes and bands follow; PNG and `.jsx` match the canvas. Show the owner a sheet of 8 rerolls on two texts and two font pairs: they must look clearly different at thumbnail size.

## Not in this brief

- Directions (a sheet of clearly different versions to choose from, with locks). It is the next brief and builds on these four steps.
- Free placement of letters, text on a path, columns, area text frames.
- A new first-visit state, Figma export, more looks, palettes or decoration.
- Motion. Steps 6c onward in `mixweight-beta-brief.md` stay on hold.

## After the merge

Merge `main` into `beta` as that brief describes. Expect conflicts in `compute()`, `paintLines()` and the right panel, and check that motion frames keep the still's line sizes and leading.

## Progress (update after each step)

- [x] 1 Letter size
- [x] 2a Leading per line: canvas and PNG
- [x] 2b Leading per line: export templates (built; the owner's Adobe test is still to do)
- [ ] 3 Fit lines
- [ ] 4 Lead letter
