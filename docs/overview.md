<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/brand/wordmark-ondark.svg" />
  <img src="../assets/brand/wordmark-onlight.svg" alt="ArchCanvas" width="460" />
</picture>

### Describe your build. Get a floor plan you can act on.

Plain English in, a properly dimensioned floor plan out — plus a written list of everything we couldn't get right.

[▶ Try it](https://archcanvas.uk) · [💬 Discussions](https://github.com/archcanvas/archcanvas/discussions) · [🗺 Roadmap](../ROADMAP.md) · [🖼 Examples](../examples/) · [🧱 ArchLang](https://github.com/ChanMeng666/archlang)


</div>

---

> [!NOTE]
> **ArchCanvas is a commercial product, and its application source is not open.** This repository is its
> public home: the examples, the docs, the roadmap, the issue tracker and the community.
> The drawing engine underneath — **[ArchLang](https://github.com/ChanMeng666/archlang)**, the DSL and
> compiler every plan here was produced by — **is** open source (MIT), and every example in
> [`examples/`](../examples/) compiles with it on your own machine.

---

## What it is

Most people planning a build hit the same wall: you can't get a real floor plan without either
paying an architect four figures up front, or fighting drag-and-drop software for a weekend — long
before you even know what you want.

ArchCanvas gives you the fast, cheap first draft. Describe the home in plain language — *"three
bedrooms, open kitchen-living, north-facing, roughly 110 m²"* — and it designs **one strong floor
plan**: properly dimensioned, with walls that actually close, that you can export and hand to a
builder or a draftsperson. Then you refine it in conversation on an infinite canvas — move a wall,
resize a room, change the layout — for free, within the limits under [Pricing](#pricing).

**Why one plan, not fifty?** Because a single consistent plan you shape until it's right beats a pile
of rough options you have to choose between blind.

<div align="center">

|  |  |  |
|:-:|:-:|:-:|
| <img src="../assets/screenshots/hero.webp" alt="The ArchCanvas home page: Describe your home, get a real, dimensioned floor plan, over an empty brief box with a Design my plan button, the line Your first design is free and starts now — no account needed, three example chips (Flat, Bungalow, Café), and a floor plan drawn faintly behind" width="280" /> | <img src="../assets/screenshots/what-you-get.webp" alt="A sample brief, and a plan for it: a quoted L-shaped bungalow brief, then its dimensioned floor plan beside the 3D preview of the same plan" width="280" /> | <img src="../assets/screenshots/pricing.webp" alt="Pricing: pay per result — Free $0 for one credit, Starter $10 for five credits, Pro $25 for fifteen credits" width="280" /> |

<img src="../assets/screenshots/mobile-hero.webp" alt="The ArchCanvas home page on a phone: the headline, the brief box with Design my plan, the line Your first design is free and starts now — no account needed, and the three example chips" width="200" />

<img src="../assets/screenshots/demo.gif" alt="On the ArchCanvas home page, choosing each example (Flat, Bungalow, Café) fills the brief box with that project's brief and redraws the floor plan behind it; then the page scrolls to a sample brief with its floor plan and 3D preview" width="860" />

</div>

---

## Watch the film

Thirty seconds, from a sentence to a plan you can export. Every frame is a coded replica of the
studio, not a screen recording. The two-minute cut is [on YouTube](https://youtu.be/rUZAiXgt9JY).

<table><tr>
<td width="76%" valign="top"><video src="https://github.com/user-attachments/assets/8986f197-f06c-49a7-ac4f-ddcab7f51abd" controls width="100%"></video><br><sub>30 s · 16:9</sub></td>
<td width="24%" valign="top"><video src="https://github.com/user-attachments/assets/502cfc72-473a-4de9-9c98-a69bb531e3f5" controls width="100%"></video><br><sub>30 s · 9:16</sub></td>
</tr></table>

---

## See it

This is not a mockup. Every plan drawing on this page is what the compiler drew from real source.
Here is one of the ten sample plans, [`examples/garden-office`](../examples/garden-office/): written by
hand in ArchLang and run through the same checks as every design ArchCanvas draws, beside the sheet it
compiled to.

```arch
# A garden office at the far end of a long garden: one bright studio that
# looks back down the garden to the house, a meeting and tea nook tucked into
# the back corner, and a loo and a store along the boundary.
plan "Garden Office" {
  units mm
  grid 50
  scale 1:50
  north up
  dims auto all

  # The house and its street are to the south, so the studio's glass faces
  # the garden and the sun. A deep eave (the dashed line) keeps the high summer
  # sun off the desks and lets the low winter sun in.
  site { street south }

  let W = 8400
  let D = 5800
  let BACK = 1800   # the service strip on the north boundary
  let NOOK = 4600   # where the meeting nook starts

  wall id=shell exterior thickness 200 { (0,0) (W,0) (W,D) (0,D) close }
  wall id=w_back partition thickness 100 { (0,BACK) (NOOK,BACK) (NOOK,0) }
  wall id=w_wc   partition thickness 100 { (1800,0) (1800,BACK) }

  roof overhang 600

  room id=r_studio polygon (0,BACK) (NOOK,BACK) (NOOK,0) (W,0) (W,D) (0,D)
    label "Studio" at (3000,3300) uses office
  room id=r_wc    at (0,0)    size 1800x1800 label "WC"    uses wc
  room id=r_store at (1800,0) size 2800x1800 label "Store" uses storage

  # A sliding glass wall opens the studio onto the deck; nothing swings.
  outdoor deck at (4200,D + 100) size 4200x2000 label "Deck"

  door glazed_sliding id=d_garden on shell at W + D + 2400 width 2800 slide left
  door id=d_wc    on w_back at 1250 width 800 swing into r_studio
  door id=d_store on w_back at 3950 width 900 swing into r_store

  window id=win_desk at (2200,D)  width 3000 wall shell
  window id=win_w    at (0,3800)  width 1200 wall shell
  window id=win_e    at (W,3800)  width 1200 wall shell
  window id=win_nook at (6800,0)  width 1600 wall shell
  window id=win_wc   at (0,900)   width 500  wall shell

  # Two desks under the long south window, a bookcase on the side wall.
  furniture desk at (700,5000)  size 1600x700 rotate 180
  furniture desk at (2500,5000) size 1600x700 rotate 180
  furniture bookshelf against wall shell segment 3 offset 3200 size 1200x350 in r_studio

  # The nook: a tea counter and sink, a table for four under a north window,
  # and a sofa by the east window for a less formal chat.
  furniture counter      against wall w_back segment 1 offset 500  size 800x600 in r_studio
  furniture kitchen_sink against wall w_back segment 1 offset 1300 size 800x600 in r_studio
  furniture table id=f_meet at (6200,700) size 1200x800
  furniture chair at (6275,150)  size 450x450
  furniture chair at (6875,150)  size 450x450
  furniture chair at (6275,1600) size 450x450 rotate 180
  furniture chair at (6875,1600) size 450x450 rotate 180
  furniture sofa at (7400,2700) size 900x2000 rotate 90
  furniture coffee_table at (6500,3200) size 600x1000

  furniture wc    against wall shell segment 0 offset 600 in r_wc
  furniture basin against wall w_wc offset 1000 in r_wc

  furniture shelf in r_store anchor top-right flush size 2200x400
  furniture shelf in r_store anchor top-left flush size 400x1200

  title { project "Garden Office" }
}
```

<div align="center">

| The compiled sheet |
|:-:|
| <img src="../examples/garden-office/plan.svg" alt="The compiled Garden Office floor plan: a dimensioned studio with a meeting and tea nook, a WC and a store, and a deck beyond the sliding glass wall" width="420" /> |

</div>

You are looking at the same building twice: the source is text you can read and correct, and the
sheet is what the compiler drew from it. In the product, the 3D preview is built from that same plan
rather than imagined separately. `git diff` on the source tells you what changed between two versions
of a design — because it *is* the design.

---

## Gallery

Ten sample plans. Every one ships its source and its compiled sheet in
[`examples/`](../examples/) — clone the repo and recompile them yourself.

| | | |
|:-:|:-:|:-:|
| <img src="../examples/family-house/plan.svg" alt="Compiled floor plan of the three-bed family house" width="250" /><br/>**[Three-bed Family House](../examples/family-house/)** | <img src="../examples/two-storey-townhouse/plan.svg" alt="Compiled floor plan of the two-storey townhouse" width="250" /><br/>**[Two-storey Townhouse](../examples/two-storey-townhouse/)** | <img src="../examples/courtyard-apartment/plan.svg" alt="Compiled floor plan of the courtyard apartment" width="250" /><br/>**[Courtyard Apartment](../examples/courtyard-apartment/)** |
| <img src="../examples/bay-bungalow/plan.svg" alt="Compiled floor plan of the bay bungalow" width="250" /><br/>**[Bay Bungalow](../examples/bay-bungalow/)** | <img src="../examples/studio-loft/plan.svg" alt="Compiled floor plan of the studio loft" width="250" /><br/>**[Studio Loft](../examples/studio-loft/)** | <img src="../examples/garden-office/plan.svg" alt="Compiled floor plan of the garden office" width="250" /><br/>**[Garden Office](../examples/garden-office/)** |
| <img src="../examples/compact-bedsit/plan.svg" alt="Compiled floor plan of the compact bedsit" width="250" /><br/>**[Compact Bedsit](../examples/compact-bedsit/)** | <img src="../examples/corner-cafe/plan.svg" alt="Compiled floor plan of the corner cafe" width="250" /><br/>**[Corner Cafe](../examples/corner-cafe/)** | <img src="../examples/gallery-wing/plan.svg" alt="Compiled floor plan of the gallery wing" width="250" /><br/>**[Gallery Wing](../examples/gallery-wing/)** |
| <img src="../examples/accessible-clinic/plan.svg" alt="Compiled floor plan of the accessible clinic" width="250" /><br/>**[Accessible Clinic](../examples/accessible-clinic/)** | | |

---

## How it works

1. **Describe the build.** A sentence is enough to start, and your first design starts without an
   account — you create a free one to keep it. If the brief is thin, you get a couple of clarifying
   questions rather than a guess.
2. **One plan is designed, then checked.** The plan is produced as compilable source, not as a
   picture — so before you ever see it, a compiler can walk every route, measure every door and
   confirm every room is reachable. Whatever it could not resolve is **written on the drawing**
   instead of quietly shipped.
3. **Refine it by talking to it.** Move a wall, split a room, add an upstairs. Edits are free and
   land on the canvas in place; a timeline keeps every earlier version.
4. **Take it away.** Export SVG, PNG, **DXF**, **PDF**, or the editable source itself — one file per
   storey — and the 3D preview as GLB, for plans it can show. Share a read-only link with whoever needs to see it.

Multi-storey works the same way: ask for an upstairs and the checks stay building-wide — the walk
climbs the stairs, and a house whose only front door is upstairs is a defect, not a drawing.

---

## Pricing

You pay per result you keep.

| | Price | What you get |
|---|---|---|
| **Free** | $0 | One complete floor plan, 10 rounds of refinement and its 3D preview. No card. |
| **Starter** | $10 | 5 generation sets — refinement up to 40 a day. |
| **Pro** | $25 | 15 generation sets — refinement up to 40 a day. |

> No subscription. You design a house a handful of times in your life, not every month — so you pay
> per result you keep, with credits that never expire. You're never billed for a month you didn't use.

---

## What it is not — honestly

ArchCanvas produces a strong **concept** plan: dimensioned, internally consistent, exportable. It is
**not** a stamped permit set or construction documents, and we don't pretend it is. What it does is
get you a solid, buildable-shaped starting point in minutes for a few dollars — so that when you *do*
pay a draftsperson or an architect for permit-ready drawings, you're not paying them to figure out
what you want from scratch; you're paying them to finish something real.

One more honest note: a first design usually takes 2 to 3 minutes, because the geometry is compiled and
checked before you see it. That's a deliberate trade — one strong plan you then refine for free,
instead of several rough options in a minute that you have to choose between blind. The free tier
costs nothing to decide whether the trade is worth it.

More in the [FAQ](faq.md).

---

## Community

This repository is where ArchCanvas is discussed in the open.

- 💬 **[Discussions](https://github.com/archcanvas/archcanvas/discussions)** — questions, ideas, and
  **Show & tell**: post a plan ArchCanvas designed for you.
- 🐛 **[Issues](https://github.com/archcanvas/archcanvas/issues)** — something broken, something
  missing, or **a plan that came out wrong**. The last one is the most useful report you can file:
  the brief plus the drawing tells us exactly where the design quality falls down.
- 🗺 **[Roadmap](../ROADMAP.md)** — what's being worked on, in the open.
- 📜 **[Changelog](../CHANGELOG.md)** — what shipped, in plain language.
- 🔒 **[Security](../SECURITY.md)** — please report vulnerabilities privately, not as an issue.

See [CONTRIBUTING.md](../CONTRIBUTING.md) for what this repository does and does not accept, and
[SUPPORT.md](../SUPPORT.md) for account and billing questions.

---

## Built on ArchLang

Every plan you see here is an **[ArchLang](https://github.com/ChanMeng666/archlang)** program.
ArchLang is an open-source (MIT) DSL and deterministic compiler for floor plans: write `.arch`
source, and it compiles to SVG/DXF/PDF with linting and geometric validation. It is on npm, has a
playground and a language server, and it stands alone — plenty of people use it without ever
touching ArchCanvas.

Recompile any example in this repository yourself:

```bash
npx @chanmeng666/archlang compile examples/garden-office/plan.arch -o plan.svg
```

The relationship is deliberate: ArchLang is the substrate, and it is open. ArchCanvas is the product
built on top of it, and it is not.

---

## License

ArchCanvas is proprietary software. The documentation and the `.arch` examples in this repository
are shared under **CC BY 4.0**; the brand assets are not. See [LICENSE](../LICENSE) for the full terms.

---

<!-- CHAN MENG PERSONAL BRAND -->
<div align="center">
  <a href="https://github.com/ChanMeng666" target="_blank">
    <img src="../assets/brand/chan-meng-logo.svg" alt="Chan Meng" width="160" />
  </a>

  <p><strong>Chan Meng</strong><br/>Need a custom app like this one? I build them — let's talk.</p>

</div>
<!-- /CHAN MENG PERSONAL BRAND -->
