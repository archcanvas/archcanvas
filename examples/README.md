# Examples

Ten sample plans, published whole: the **source** and the **compiled sheet**.

Each one answers a short brief, the kind you would type into ArchCanvas. They were written by hand in
[ArchLang](https://github.com/ChanMeng666/archlang), the language ArchCanvas writes its plans in, and
run through the same checks as every design ArchCanvas draws. Each `plan.arch` is the real program,
and each `plan.svg` is what the compiler drew from that exact file. If you recompile one, you get the
drawing back — that's what "deterministic" buys you.

## Recompile any of them

ArchLang is open source (MIT) and on npm; you don't need an ArchCanvas account:

```bash
# render one to SVG
npx @chanmeng666/archlang compile family-house/plan.arch -o family-house.svg

# or to DXF / PDF for CAD
npx @chanmeng666/archlang compile family-house/plan.arch -o family-house.dxf
npx @chanmeng666/archlang compile family-house/plan.arch -o family-house.pdf

# ask the compiler what it thinks of the plan, without rendering anything
npx @chanmeng666/archlang lint family-house/plan.arch
```

Then change a number and compile again. That is roughly what happens when you ask ArchCanvas to move
a wall.

## What's in each folder

| File | What it is |
|---|---|
| `plan.arch` | The ArchLang source. This is the design. |
| `plan.svg` | The compiled drawing sheet — title block, dimensions, the lot. |
| `plan.L0.svg`, `plan.L1.svg` | One sheet per storey, for multi-storey plans. |

## The plans

### [Three-bed Family House](family-house/)
A single-storey house that reads its site: the road is south and the garden north, which south of
the equator is also the sun, so the living room and all three bedrooms take the garden facade and the
kitchen, entry, laundry and bathrooms face the street. Bifold doors fold the living room open onto a
deck, and the main bedroom has its own robe and ensuite.
<br/><img src="./family-house/plan.svg" alt="Compiled floor plan of the three-bed family house" width="440" />

### [Two-storey Townhouse](two-storey-townhouse/)
An end-of-terrace house on two `level` blocks and two sheets. The party wall has no windows, so every
room people live or sleep in takes its light from the free flank; the hall and the stair run along
the party wall on both floors, and the stair is declared on both storeys with the same id, so the
storeys agree about where it is.
<br/><img src="./two-storey-townhouse/plan.L0.svg" alt="Compiled ground-floor plan of the two-storey townhouse" width="440" />

### [Courtyard Apartment](courtyard-apartment/)
A ground-floor flat wrapped round a private court. A glazed gallery along the court serves every
room, the living room and the bedroom face each other across it through glass sliders, and a low
garden wall closes the court's fourth side.
<br/><img src="./courtyard-apartment/plan.svg" alt="Compiled floor plan of the courtyard apartment" width="440" />

### [Bay Bungalow](bay-bungalow/)
An L-shaped bungalow with two curves in one outer wall: a bay on the living room's gable, dimensioned
with its own radius leader, and a round snug at the end of the hall. The windows on the curves are
placed by their run along the wall, and the front door sits sheltered in the crook of the L.
<br/><img src="./bay-bungalow/plan.svg" alt="Compiled floor plan of the L-shaped bay bungalow" width="440" />

### [Studio Loft](studio-loft/)
A corner loft: one big room, authored as a single polygon, wraps round the bathroom, the entrance
hall and a sleeping alcove that closes with a wide sliding screen. The kitchen runs along the north
wall, the table sits at the west window and the sofa faces the balcony glass.
<br/><img src="./studio-loft/plan.svg" alt="Compiled floor plan of the studio loft" width="440" />

### [Garden Office](garden-office/)
The small one, and the best place to start reading. A bright studio with two desks under the long
window, a meeting and tea nook in the back corner, a WC and a store along the boundary, and a
sliding glass wall onto the deck.
<br/><img src="./garden-office/plan.svg" alt="Compiled floor plan of the garden office" width="440" />

### [Compact Bedsit](compact-bedsit/)
A studio flat of about 35 m² where no door swings across the living space: the shower room has a
pocket door that slides into the wall, the wardrobe is a run of sliding doors, and the front door is
the one hinged leaf. Hall, kitchen and main room share one open floor.
<br/><img src="./compact-bedsit/plan.svg" alt="Compiled floor plan of the compact bedsit" width="440" />

### [Corner Cafe](corner-cafe/)
A forty-cover cafe on a corner plot. The plot line cuts the corner off, so the dining room is a
polygon and its area is the exact figure; the cut becomes the entrance, a pair of doors facing both
streets, with the serving counter in view from the threshold. The customer WC has its own lobby, and
deliveries come in from the lane.
<br/><img src="./corner-cafe/plan.svg" alt="Compiled floor plan of the corner cafe" width="440" />

### [Gallery Wing](gallery-wing/)
Three exhibition rooms in a row, linked by a concourse and opening into each other so a visit is a
loop. Both long facades bow outward on one shallow radius, so the wing reads as a single lens-shaped
volume; the front door sits on the crown of the south bow, on the axis of the middle gallery.
<br/><img src="./gallery-wing/plan.svg" alt="Compiled floor plan of the gallery wing" width="440" />

### [Accessible Clinic](accessible-clinic/)
A one-level clinic planned so a wheelchair user reaches every room without help: no door under
1000 mm wide, an 1800 mm corridor, a sliding entrance and a sliding door on the accessible WC, every
hinged door swinging into its own room, and a 1500 mm turning circle kept clear in every room a
patient uses.
<br/><img src="./accessible-clinic/plan.svg" alt="Compiled floor plan of the accessible clinic" width="440" />

---

## Licence

The `.arch` sources and the compiled `.svg` sheets are shared under **CC BY 4.0** — see
[LICENSE](../LICENSE). Use them, adapt them, learn from them; credit ArchCanvas.

## Adding one

Designed something with ArchCanvas, or written a plan in ArchLang, that would teach other people something? A PR adding
`examples/<slug>/plan.arch` and its compiled `plan.svg` is welcome — see
[CONTRIBUTING.md](../CONTRIBUTING.md).
