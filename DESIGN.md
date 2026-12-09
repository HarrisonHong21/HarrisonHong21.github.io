---
name: Harrison Hong · Projects
description: A sports-broadcast graphics package for a career; a stat board first, then the segments that explain each number.
colors:
  field: "#1538B5"
  board: "#0E1630"
  board-line: "#26315A"
  ink: "#0E1630"
  ink-soft: "#3B4466"
  studio: "#F3F5FA"
  plate: "#FFFFFF"
  gold: "#F2B705"
  red: "#D7263D"
  on-field-soft: "#C9D4FF"
  hairline: "#DCE1EC"
  board-tint: "rgba(255,255,255,0.08)"
  ghost-bar: "rgba(255,255,255,0.34)"
typography:
  display:
    fontFamily: "Archivo, Helvetica Neue, Arial, sans-serif"
    fontSize: "clamp(38px, 4.6vw, 64px)"
    fontWeight: 900
    lineHeight: 0.95
    letterSpacing: "0.01em"
    fontVariation: "\"wdth\" 62"
  stat:
    fontFamily: "Archivo, Helvetica Neue, Arial, sans-serif"
    fontSize: "clamp(40px, 5.2vw, 72px)"
    fontWeight: 900
    lineHeight: 0.9
    letterSpacing: "normal"
    fontFeature: "\"tnum\" 1, \"lnum\" 1"
    fontVariation: "\"wdth\" 62"
  headline:
    fontFamily: "Archivo, Helvetica Neue, Arial, sans-serif"
    fontSize: "clamp(34px, 4.4vw, 56px)"
    fontWeight: 900
    lineHeight: 1.02
    letterSpacing: "0.01em"
    fontVariation: "\"wdth\" 62"
  title:
    fontFamily: "Archivo, Helvetica Neue, Arial, sans-serif"
    fontSize: "clamp(24px, 2.4vw, 30px)"
    fontWeight: 900
    lineHeight: 1.05
    letterSpacing: "0.02em"
    fontVariation: "\"wdth\" 62"
  lede:
    fontFamily: "Archivo, Helvetica Neue, Arial, sans-serif"
    fontSize: "clamp(19px, 1.7vw, 22px)"
    fontWeight: 400
    lineHeight: 1.5
  body:
    fontFamily: "Archivo, Helvetica Neue, Arial, sans-serif"
    fontSize: "17px"
    fontWeight: 400
    lineHeight: 1.55
    fontVariation: "\"wdth\" 100"
  caption:
    fontFamily: "Archivo, Helvetica Neue, Arial, sans-serif"
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.35
    fontVariation: "\"wdth\" 90"
  label:
    fontFamily: "Archivo, Helvetica Neue, Arial, sans-serif"
    fontSize: "13px"
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: "0.04em"
    fontVariation: "\"wdth\" 75"
rounded:
  none: "0px"
spacing:
  plate-gap: "4px"
  gutter: "clamp(16px, 4vw, 56px)"
  max-width: "1240px"
  section: "clamp(64px, 10vw, 120px)"
components:
  button-plate:
    backgroundColor: "{colors.field}"
    textColor: "{colors.plate}"
    rounded: "{rounded.none}"
    padding: "11px 18px 10px"
  button-plate-alt:
    backgroundColor: "{colors.plate}"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
    padding: "11px 18px 10px"
  button-plate-hover:
    backgroundColor: "{colors.gold}"
    textColor: "{colors.ink}"
  lower-third-link:
    backgroundColor: "{colors.board}"
    textColor: "{colors.plate}"
    rounded: "{rounded.none}"
    padding: "9px 14px"
  honest-label:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.plate}"
    typography: "{typography.label}"
    rounded: "{rounded.none}"
    padding: "3px 9px"
  segment-number:
    backgroundColor: "{colors.gold}"
    textColor: "{colors.ink}"
    typography: "{typography.headline}"
    rounded: "{rounded.none}"
  segment-title:
    backgroundColor: "{colors.board}"
    textColor: "{colors.plate}"
    typography: "{typography.headline}"
    rounded: "{rounded.none}"
    padding: "8px 22px 6px"
  name-plate:
    backgroundColor: "{colors.plate}"
    textColor: "{colors.ink}"
    typography: "{typography.display}"
    rounded: "{rounded.none}"
    padding: "7px 18px 5px"
  lower-third-tag:
    backgroundColor: "{colors.red}"
    textColor: "{colors.plate}"
    rounded: "{rounded.none}"
    padding: "8px 15px"
  stat-board:
    backgroundColor: "{colors.board}"
    textColor: "{colors.plate}"
    rounded: "{rounded.none}"
---

# Design System: Harrison Hong · Projects

## Overview

**Creative North Star: "The Post-Game Stat Board"**

The page is a sports-broadcast graphics package: a royal-blue field carrying a white name plate, red lower-third tag and link plates above a navy stat board, and a score bug in the corner that tracks which segment is on air. Every later section opens with a bumper (a gold number plate beside a navy title plate) and then puts up a broadcast graphic that shows how the number was made: a drive chart, a tale of the tape, a box score. The reading text sits between those graphics on a cool studio ground, at normal width and calm size, so the graphics can be loud and the prose stays easy.

The world is flat and hard-edged. Depth comes from stacking solid plates of different tone (blue field, navy board, white plate), never from shadows, blur or gradients. The skew is the signature: plates lean at -8 degrees while the type inside them stays upright, and the board's slanted ends are cut rather than drawn. Gold is data and attention; red is a review flag. Every bar on a board is a real share of a real comparison, and where no comparison exists the board uses a text plate instead of a bar.

Density is broadcast density: big condensed italic numbers, short labels, and one plain line of context under each. Motion is one authored moment (the stat lines wipe in on a diagonal, once) plus the score bug's segment tracking.

**Key Characteristics:**
- One family (Archivo) used at two widths: extra-condensed heavy italic for names and numbers, normal width for reading.
- Solid tonal plates, square corners, -8deg skew with counter-skewed upright content.
- Gold for bars, live markers, hover and focus; red only for flags.
- Tabular lining figures wherever digits stack.
- No shadows, no gradients, no glass, no radius.

## Colors

A three-ground broadcast palette (blue field, navy board, pale studio) with gold as the data voice and red held back for flags.

### Primary
- **Broadcast Royal Blue** (field): The opener's full-bleed ground, the primary plate button, the fact-list markers, the tale-of-the-tape top rule and the winning figure in a tale of the tape. It owns the first viewport; below it, it appears only in small plates and marks.
- **Stat-Board Navy** (board): The stat board, the drive chart panel, screenshot frames, segment title plates, the score bug's segment plate, lower-third link plates and the footer ground. It is the panel every graphic sits on.

### Secondary
- **Scoreboard Gold** (gold): Comparison bars, the gold rule under the board header, the score bug's monogram plate and live marker, segment number plates, superscript units on stat figures, rule headings in the drive chart, the underline on a winning figure, every hover and the focus outline, and text selection. Gold sits on navy or carries navy text; it is never used as text on white.

### Tertiary
- **Review-Flag Red** (red): The REVIEW flags and their bars in the drive chart, the lower-third tag behind the school line, and the one flagged figure in a box score (defects found, undervalued players). Nothing decorative is red.

### Neutral
- **Studio Pale** (studio): The page ground under every segment.
- **Plate White** (plate): The name plate, tale-of-the-tape cards, the alternate plate button, and all type on blue, navy and red.
- **Board Ink** (ink): Body text and headings on studio and white, the honest-label chip, the heavy closing rule under a box score. Same value as the board navy, used as type.
- **Slate Ink** (ink-soft): Role lines, captions, notes, the middle column of a tale of the tape.
- **Soft Field Blue** (on-field-soft): Secondary text on blue and navy (stat-line context, comparison labels, drive-chart step names, screenshot captions).
- **Board Line** (board-line): The 1px divider between stat lines on the board.
- **Studio Hairline** (hairline): 1px dividers on the studio ground: between segments, between box-score rows, between tale-of-the-tape rows.
- **Board Tint** (board-tint) and **Ghost Bar** (ghost-bar): Translucent white on navy. The tint is the empty bar track and the text plate on the board; the ghost bar is the comparison figure a gold bar is measured against.

### Named Rules
**The Gold Means Data Rule.** Gold marks a measured quantity, a live state or an interaction (bar, live marker, hover, focus). It is never a background wash or a decorative stripe, and never text on white.

**The Red Flag Rule.** Red appears only where something stops or is flagged: a review gate, the lower-third tag, a flagged figure. If a red element does not mark a flag or the lower third, it is wrong.

**The Every Bar Is a Number Rule.** A bar's length is the share of its own comparison, drawn from a real figure. A line with no honest comparison gets a text plate, not a bar.

## Typography

**Display Font:** Archivo (variable width 62 to 125), with Helvetica Neue, Arial, sans-serif
**Body Font:** Archivo at normal width (100), same fallbacks

**Character:** One family doing two jobs. At extra-condensed width (62), weight 800 to 900 and italic, it is the broadcast voice for names, segment titles and numbers; at normal width it is a plain, sturdy reading face. The contrast comes from width and slant, not from a second family.

### Hierarchy
- **Display** (900 italic, width 62, clamp(38px, 4.6vw, 64px), line-height 0.95): The name on the lower-third plate. One per page.
- **Stat** (900 italic, width 62, clamp(40px, 5.2vw, 72px), line-height 0.9, tabular): The big figure at the right of each stat line; units ride as a gold superscript at 0.42em.
- **Headline** (900 italic, width 62, clamp(34px, 4.4vw, 56px), line-height 1.02): Segment bumper titles and numbers; the footer sign-off uses the same voice at clamp(38px, 5vw, 64px); the board header at clamp(26px, 3.2vw, 40px).
- **Title** (900 italic, width 62, clamp(24px, 2.4vw, 30px), line-height 1.05, 0.02em tracking): Section headings inside a segment and the drive-chart heading. Smaller condensed italics follow the same recipe: stat-line names (800, clamp(22px, 2.3vw, 30px)), tape figures (900, clamp(30px, 3.4vw, 44px)), box-score figures (800, 26px), drive-chart step numbers (900, 26px), drive-chart rule heads (800, 20px).
- **Lede** (400, clamp(19px, 1.7vw, 22px), line-height 1.5, max 62ch): The opening paragraph of each segment.
- **Body** (400, 17px, 16px under 720px, line-height 1.55, max 68ch): All reading text.
- **Caption** (400, width 85 to 90, 13 to 15px): Figure captions, notes, role lines (600 at width 85), comparison labels.
- **Label** (700, width 75, 13px, 0.04em tracking, uppercase): The honest-label chip (PROJECTED, HYPOTHETICAL, EXPLORATORY, IN-SAMPLE). Plate buttons use the same width at 16px, 700 to 800.

### Named Rules
**The Two Widths Rule.** Names and numbers are extra-condensed heavy italic; sentences are normal width upright. Never set a paragraph condensed, and never set a stat figure at normal width.

**The Tabular Figures Rule.** Any digits that stack or align (stat figures, box scores, tale of the tape, drive-chart step numbers) carry tabular lining numerals.

## Layout

A single centered column, max 1240px, with fluid side gutters (clamp(16px, 4vw, 56px)). The opener is a full-bleed field at up to one viewport tall (capped at 900px) with the name, role and links strip above the stat board. Segments are stacked bands on the studio ground with generous vertical padding (clamp(64px, 10vw, 120px)) and a hairline between them; inside a segment, a two-column grid (equal halves, gap clamp(28px, 4vw, 64px)) pairs a list or table with a graphic. Each stat line on the board is a three-column grid: name and context, comparison bars, big figure.

Plates that belong together butt against each other with no gap (bumper number and title, name plate and tag) or a 4px gap (drive-chart steps, rule cells). Reading measure is capped at 62 to 70ch.

Breakpoints: at 1080px the hero link plates drop cleanly to their own row under the name and tag. At 980px the two-column grids, the three rule cells and the 13-step drive chart collapse to one column (the drive chart becomes a vertical list with the bar and step number in a 44px left rail). At 720px the comparison bars drop below the stat name, the skew eases to -5deg and the board's slant narrows to 16px.

## Elevation & Depth

Flat. There are no drop shadows, no blur and no gradients anywhere. Depth is tonal stacking: blue field, then navy board, then white plate, with translucent white tints on navy for tracks and secondary cells. The only `box-shadow` in the build is a 2px inset stroke on the alternate plate button, which acts as a border, not elevation.

### Named Rules
**The Flat Broadcast Rule.** A layer is a solid plate of a different tone. If something needs to read as on top, give it a darker or lighter plate, never a shadow.

## Shapes

Square corners everywhere (0 radius). The signature form is the parallelogram: plates (score bug, name plate, lower-third tag, plate buttons, bumper plates, honest-label chips, drive-chart bars, fact-list markers, review flags) are skewed -8deg with their content counter-skewed back to upright. The stat board's slanted ends are cut with a clip-path polygon whose slant scales with the viewport (clamp(26px, 4.4vw, 62px)), and its content is padded clear of both slanted edges. Rules are hard lines: a 4px gold rule under the board header, a 6px blue rule on top of a tale-of-the-tape card, a 3px ink rule closing a box score.

### Named Rules
**The Skewed Plate Rule.** Every plate leans -8deg (-5deg on phones) and every word inside it stands upright. Never skew running text, and never leave a plate unskewed beside skewed ones.

## Components

### Buttons (plate buttons)
Confident broadcast plates, skewed and square.
- **Shape:** Parallelogram, -8deg skew, square corners (0).
- **Primary:** Royal blue plate, white text, 800 weight at width 75, 16px, 0.02em tracking, padding 11px 18px 10px, with a small stroked chevron.
- **Alternate:** White plate, ink text, 2px inset ink stroke. On the navy footer the alternate is transparent with a 2px white inset stroke.
- **Hover / Focus:** The plate turns gold with ink text and the stroke drops; focus adds the global 3px gold outline at 3px offset.
- **Lower-third links:** Navy plates (padding 9px 14px, 700 at width 75) with an 18px inline SVG mark; same gold hover.

### Honest Label (chip)
- **Style:** Ink plate, white uppercase label type, padding 3px 9px, skewed, inline with the sentence it qualifies. It names what kind of result a figure is, once per figure.

### Cards / Containers
- **Corner Style:** Square (0).
- **Stat board:** Navy, slanted ends by clip-path, header with gold 4px underline, lines divided by board-line hairlines.
- **Drive chart panel:** Navy, padding clamp(20px, 3vw, 36px), rule cells in board-tint with 4px gaps.
- **Tale of the tape:** White plate, 6px royal-blue top rule, padding clamp(18px, 2.4vw, 28px), two figures facing each other across a slate middle label; the better figure is royal blue with a gold underline.
- **Screenshot frame:** Navy plate with 10px padding and a soft-blue caption inside.
- **Shadow Strategy:** None (see Elevation & Depth).

### Navigation (score bug)
- **Style:** Fixed top-left, two butted skewed plates: a gold monogram plate and a navy segment plate (min 9.5em) reading "LIVE · HIGHLIGHTS" or "n OF 4 · NAME" with the leading token in gold. Condensed italic 800. It updates as segments scroll into view and links back to the top.

### Segment Bumper (signature)
A gold number plate butted against a navy title plate, both skewed, both in headline type; a slate role line sits under it.

### Stat Line (signature)
Name in condensed italic with a one-line context in soft blue beneath, comparison bars (14px tracks, gold fill against a ghost bar, labels at 13px) in the middle, and the big stat figure on the right. The whole line is a link to its segment; hover turns the name gold.

### Drive Chart (signature)
A row of 13 skewed step bars (10px tall, translucent white) with condensed step numbers and short names; review steps turn the bar red and carry a red skewed REVIEW flag above.

### Box Score (table)
Full-width rows on hairlines, label left, condensed italic figure right, a 3px ink rule under the last row; a flagged row's figure turns red.

### Fact List
Unbulleted list whose marker is an 11px skewed royal-blue square.

### Motion
One load moment: the four stat lines wipe in on a diagonal clip-path (0.7s, cubic-bezier(.16, 1, .3, 1), staggered 0.12s from 0.15s) and the gold bars grow from the left (0.9s, delay 0.55s). It runs once, only under no-preference for reduced motion, and the lines are visible by default if the script never runs.

## Do's and Don'ts

### Do:
- **Do** build every new graphic as solid plates on the field, board or studio ground, with square corners and the -8deg skew (content counter-skewed upright).
- **Do** set names and numbers in Archivo at width 62, weight 800 to 900, italic; set reading text at normal width, 16 to 17px, line-height 1.55, max 68ch.
- **Do** use tabular lining figures wherever digits stack.
- **Do** make a bar's length the real share of its comparison, and use a text plate when there is no honest comparison.
- **Do** mark projected, hypothetical, exploratory and in-sample results with the ink honest-label chip, once per figure.
- **Do** use gold for hover and the 3px gold focus outline on every interactive plate.
- **Do** respect reduced motion and keep content visible when animation does not run.

### Don't:
- **Don't** add drop shadows, blur, glass or gradient fills; depth is tonal plates only (the 2px inset stroke on an alternate button is a border, not a shadow).
- **Don't** round corners.
- **Don't** use red for anything but review flags, the lower-third tag and a flagged figure.
- **Don't** set gold as text on white or studio.
- **Don't** draw a bar that is not a real number, or decorate a board with bars for effect.
- **Don't** add a second type family; width and slant carry the contrast.
- **Don't** add small uppercase kicker lines above headings; segments open with the bumper plates.
- **Don't** add motion beyond the one load wipe and the score bug's segment tracking.
