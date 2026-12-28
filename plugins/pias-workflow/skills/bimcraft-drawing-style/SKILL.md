---
name: bimcraft-drawing-style
description: House style for BIMCraft architectural sheets (A3 permit sets). Use when making, restyling or checking a sheet, plan, elevation, section or detail in a BIMCraft project, or when changing the drawing template.
---

The style lives in two places: the **template** (a `.bimt` holding every pen, text type, tag, mark, view template and title block) and [`STYLE.md`](STYLE.md) (the rule behind each value). Draw with the template's types; read `STYLE.md` when a value is missing, disputed or being changed.

The template is private and not in this repo. Ask where it is if the project's notes don't say. Its types share a name prefix, written `<P>` here; `tag_type {}` lists them.

## Making a sheet

Work on a copy of the project. Everything goes through `bimcraft-cli run FILE --script cmds.txt --save COPY`, one `command {json}` per line; the run stops at the first bad line and names it. `commands --search` finds a command and prints its parameters.

1. **Style the project.** A new project starts from the template. An existing one gets the template's build script run on it. Done when `sheet_type {}` or `type` lists the `<P>` sheet types.
2. **Read the model.** List the grids, levels, rooms, floors, ceilings, doors and windows the view shows. Every code, level and ceiling height on the sheet comes from the model. Done when each room has a floor code, level, ceiling code and height, or a `-` you can explain.
3. **Code the types.** Put `Code` on each door, window, floor, ceiling and wall type, following the lists in `STYLE.md`. Where the model doesn't settle a material, propose a code and list it for the user to check.
4. **Set up the view.** Apply the view template, crop, then make every grid end on one line so the bubbles align.
5. **Annotate** from the building outwards: detail dimensions, room tags with leaders, bay dimensions, overall dimension, grid bubbles, section heads.
6. **Place it** on its sheet with the title at the bottom right and, on plans, the elevation key beside it.
7. **Look.** Export the sheet to PDF, view it whole and then zoomed in on each quarter. Done when no text touches other text, a line or the edge of its own shape, and every tag reads upright.

## Gotchas

- **Floor tiles draw only at `fine` detail,** from the top layer's surface pattern. Imported floors often list the screed first: put the tile layer on top.
- **A crop hides what stands outside it,** section heads included. Leave the head's full height inside: 14 mm of paper past the bubbles.
- **Grid bubbles stand at the grid's own end,** or at the crop where the grid runs past it.
- **Section lines take their colour from the view template's `section` category;** the section type has no colour.
- **Heads can't read their sheet's number.** Make one section type per section and give its head the `Sheet` parameter.
- **A head turns with its line.** Use the head made for the line's direction: one for cuts drawn left to right, one for cuts drawn down the page.
- **A view goes on one sheet.** Delete its old viewport before placing it again.
- **Rooms need closing walls or separation lines.** An open corridor gets the room tag placed as an annotation, with its values typed.
- **Cropping a section's sides shortens its line on the plans.** Keep the crop as wide as the line; cut the height only.
- **An elevation shows footings.** Cover them with a masking region up to the ground line, and draw the `<P> 10` ground line along its top edge.
- **A masking region hides level heads too.** Where site slabs run under the lowest heads, mask that strip, turn the heads off there and place `<P> Level Mark` annotations in line with the others.
- **`modify` and `hide_elements` take ids or GUIDs, never names.** Section marks to hide on other plans exist only after the first run, so hide them in a second one.
- **An imported model can hold elements twice in one place.** Tag one, hide the other in 3D views, and report it: schedules count both.
- **Stair `UP` and `DN` use BIMCraft's own lettering;** no setting changes it.
- **An older BIMCraft can't open a file saved by a newer one.** Check the version the user runs before handing a file over.
