---
name: design-ux
description: UX principles for any user interface, and the DESIGN_UX.md that records every UX decision next to the stylesheets: each fact shown once, visuals carry meaning, clean alignment, scarce space, one central palette, light and dark themes, responsive layout. Use whenever designing or changing screens, views, charts, dashboards, icons or colours, and when the user gives UI feedback.
---

# UX design

Applies to any user interface, whatever the toolkit.
Web styling rules live in `kejser-web:css` and `kejser-web:sveltekit`; this skill doesn't repeat them.
The "In practice" examples come from the user's corrections to a desktop map view: galaxy regions coloured by a metric, with a table beside the map.

## DESIGN_UX.md

- Every UX and aesthetic design decision in a project is recorded in `DESIGN_UX.md`, stored next to the stylesheets.
  On the web that is the stylesheet folder in `kejser-web:css`.
- When the user makes or corrects a design decision, record it there in the same change.
- Creating a new web site creates the document, with the decisions made so far.
- It describes the design as it is now, like every design document (see `kejser-code:markdown`).

## How the user iterates

- The user looks at the running UI and corrects one detail per message.
- Show the running result after each change, and expect the next correction to be small.
- Before showing a design, check it against every principle below.

## Principles

### 1. Show each fact once

- Every element adds information not already on screen.
- In practice:
  - No title or summary above a table that speaks for itself: "Just the table."
  - No column restating a filter already chosen in a dropdown.
  - No hover name in a header when a side panel already shows it.

### 2. Let the visual carry the information

- Encode meaning in an icon, colour, shape or position before reaching for a text annotation.
- Add a label only when the visual cannot carry the meaning.
- In practice: the map shows the metric by cell colour, explained once by a legend, not by numbers in each cell.

### 3. Reveal detail at the next level, not all at once

- Each view shows only what fits legibly at its scale.
- Finer detail is one step away: zoom in, open, expand.
- Related views are levels of one view, not separate tabs.
- A focused view keeps some surrounding context in sight.
- In practice:
  - The Region and Sectors views are zoom levels of the Map tab, not tabs of their own.
  - Double-click zooms in one level and a zoom-out button goes up one.
  - Sector names appear in a 3x3 zoomed grid instead of tiny names stacked in every cell: "then we have enough space to hold all names".
  - The 3x3 grid shrinks so more surrounding area shows.

### 4. Every representation of an item offers the same actions

- An item shown in two places, such as a map cell and a table row, responds to the same interactions in both.
- In practice: double-clicking a sector in the table zooms to it, just as on the map.

### 5. One control, one state, everywhere

- A filter or selection applies to every view and list it could affect, not just the main one.
- In practice: the object-type dropdown filters the sector's target table as well as the map.

### 6. Anchor everything cleanly

- Align every element to an edge or centre of its container: left, centre or right horizontally; top, centre or bottom vertically.
- Nothing floats at an arbitrary offset.
- Alignment is pixel perfect: "If you are going to make wavy margins, you better have a really good reason."
- Every block in a column shares the same left and right edges.
  Don't give an individual element its own width cap unless there is a stated reason.
- In practice:
  - The colour legend sits bottom right.
  - The zoom-out button sits in the top corner of the map, just below the menus.
  - The view heading is centred over the map.
  - On a content site, paragraphs have no 65ch cap, so they reach the right edge that the header, headings and answer box line up on; the column alone sets the width.

### 7. Treat space as scarce

- Bound lengths so the layout is predictable, then use the space that frees.
- Content fills its whole area; no dead margins around a canvas.
- In practice:
  - Lists cap at the top 20 items, plus a sum row.
  - The legend sits in the space under the capped table.
  - The galaxy background fills the map area up to just under the zoom button, fitted to the zoom.

### 8. Text is readable at a glance on any background

- Use high-contrast text against its background.
- When the background varies in colour, give the text a black outline, as on a HUD.

### 9. Never hide the content

- Overlays, grids and highlights leave the content underneath visible.
- Mark a state with the smallest change that reads clearly.
- In practice:
  - Sector grids are semi-transparent so the galaxy shows through.
  - Selection changes the text colour only, with no dark highlight band behind it (the user rejected one).

### 10. One palette, defined in one place

- Each app has one fixed colour palette, and uses only its colours.
- List every colour with its RGB code in one central file, and have all code refer to the colours from there.
- Never write a colour literal anywhere else; add a missing colour to the palette first.
- On the web, that file is `tokens.css`, as `kejser-web:css` describes.

### 11. Every design has a light and a dark theme

- Design both themes from the start.
- Both come from the one palette in principle 10: each role colour has a light and a dark value.
- Users get the theme their operating system asks for.
- Add a button that switches between the two, visible only in debug mode, so every screen can be checked in both themes.
  Release builds never show it.
  - Web: render it only when `dev` from `$app/environment` is true.
  - Desktop: compile it only into debug builds (`#ifdef _DEBUG`, `cfg(debug_assertions)`).
- Check every change in both themes before showing it.

### 12. Responsive, with relative sizes

- Every design scales from a phone (320px wide) to a widescreen monitor.
- Font sizes are relative to the end user's base size, never fixed pixels, so the end user's own text-size setting scales the whole UI.
  Spacing around text follows the same base.
- Layout changes at a small, fixed set of width bands, and each band has a stated rule:

  | Band   | Width          | Rule                                                                                      |
  | ------ | -------------- | ----------------------------------------------------------------------------------------- |
  | Narrow | below 40em     | One column. Navigation collapses into a menu button. Wide tables scroll inside their box. |
  | Medium | 40em to 64em   | Navigation shows in full. Card grids fit as many columns as are legible.                  |
  | Wide   | 64em and above | Content grows to the page width token and no further; extra width becomes margin.         |

- Between bands, sizes change fluidly; nothing jumps except at a band edge.
- The widths are in `em`, so the bands move with the end user's text size.
- On the web, `kejser-web:css` gives the exact CSS for this.

### 13. Annotate reports as little as possible

- Each report, panel or chart gets at most one sentence saying what the data contains.
- Unclear data is a UX and rendering problem: fix the chart, layout, labels or interaction instead of explaining it.
- No paragraphs on how to read a chart, what "higher is better" means or how the data was measured, and no hover hints.

### 14. Only links in text look like hyperlinks

- Links inside running text and paragraphs look like hyperlinks.
- A heading that is a link looks like a heading: its own text colour, no underline.
- Anything that acts like a button, such as "Mark as read", is not underlined, whether it is built as a button or a link.

## Updating this skill

Don't edit this skill yourself.
Send the change to a running skill agent, as `kejser-code:skill-updates` describes.
