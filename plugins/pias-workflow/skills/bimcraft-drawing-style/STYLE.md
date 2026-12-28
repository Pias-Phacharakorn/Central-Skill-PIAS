# The drawing style

Measured from a reference permit set on A3. Lengths are mm on paper unless they say otherwise.

## Sheet

- A3 landscape. Border 5 from the sides, 6.7 from top and bottom, line 0.08.
- Title strip 49.5 wide at the right, its rows divided by 0.10 rules inset 3.2. From the top: DESIGNER (logo), GENERAL NOTE, PROJECT TITLE, OWNER, SITE LOCATION, ARCHITECT DESIGN, STRUCTURE DESIGN, DRAWING TITLE, DATE, SCALE, DRAWING BY, SHEET NO.
- Row labels 1.4 bold capitals; values centred, about 2.0; sheet number 4.9 bold.
- Unknown owner, address, architect or engineer stays blank.
- Cover: border only, a 3D view, then title, owner and location centred.

| Series | Holds | Scale |
|---|---|---|
| AR0 | cover, drawing list, 3D views | |
| AR1 | site plan, plans, roof plan | 1:200 site, 1:100 |
| AR2 | elevations | 1:100 |
| AR3 | sections | 1:75 |
| AR4 | stairs | 1:50 |
| AR5 | bathrooms | 1:30, 3D 1:40 |
| any | details | 1:10, 1:5 |

Numbers read `AR1-01`. One plan a sheet.

## Lettering

Kanit throughout (OFL; install it before drawing). Names are capitals.

| Use | Size |
|---|---|
| View title | 3.9 bold |
| `SCALE 1 : 100` | 2.5 |
| Grid name | 2.3 bold |
| Room name | 2.1 bold |
| Dimensions | 1.8 grid, 1.6 detail |
| Tags | 1.5 to 1.7 |

## Lines

| Line | Width | Look |
|---|---|---|
| Cut slab or wall in section | 0.63 | black |
| Cut wall in plan | 0.20 | black |
| Ground line | 0.23 elevation, 0.33 section | black |
| Outline seen in section | 0.27 | black |
| Elevation outline, dimensions, leaders | 0.10 | black |
| Grid | 0.08 | grey, dash-dot |
| Section line | 0.18 | dark blue `#1f4e79`, long dashes |
| Tile joints | 0.08 | light grey `#c4c4c4`, at the tile's real size |
| Hidden, overhead | 0.10 | dashed |

Columns are filled grey 187. Walls are white with a fine 45° hatch. No shadows.

## Dimensions

- **Grid chains:** metres, 2 decimals, dot ends; bays, then the overall one outside it, at the top and the right.
- **Detail chains:** metres, 3 decimals, filled arrows, nearest the building.
- Text sits above its line and reads from the bottom or the right.

## Marks

- **Grid bubble:** circle 6.6 across.
- **Section:** circle 12 across, split; letter over sheet number, upright, an open triangle behind pointing the way it looks. A solid black flag at the far end.
- **Elevation key:** four circles round a black cross, side number over sheet number, beside the plan's title.
- **Level:** solid triangle on the line, name over it, height under it.
- **View title:** at the bottom right; bold name, thin rule, scale under it.

## Tags and codes

| Tag | Shape | Codes |
|---|---|---|
| Room | name over a 2 x 2 table: floor code, level; ceiling code, `CH=` height | |
| Door | circle | `WD1` wood, `AD1` aluminium |
| Window | hexagon | `AW1` aluminium |
| Floor | box | `F1` |
| Ceiling | ellipse | `C1` |
| Wall finish | triangle | `P1` |

- One code per type of the same size, design and material. A number the model already gives (`W6A`) carries over (`AW6A`).
- Levels read `+ 3.25 m`, heights `CH= 2.39m`.
- A room too small for its tag has it outside, on a leader ending in a dot inside the room. Line the outside tags up in rows.
