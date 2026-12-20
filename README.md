# Guide Pillar Die Set Assembly

3D mechanical assembly of a four-pillar guide-post die set with top locating bush and internal punch retainer in **SolidWorks 2021**.

![Guide Pillar Die Set Assembly](die-set.jpg)

## Assembly Components
- Upper and lower die plates (`Part1`, `Part2`)
- Four cylindrical guide pillars (`Part7`, `Part3`)
- Top locating bush / shank collar (`Part4`)
- Internal circular die / punch retainer ring and hex fasteners (`Part5`)

## Part Modelling Details
- **Die Plates:** Square extruded plates with precision corner guide-pillar bores and mounting holes
- **Locating Bush:** Concentric stepped collar (`Revolve` / `Boss-Extrude`) with fastener holes
- **Retainer Ring:** Slotted circular ring (`Cut-Extrude` / `Circular Pattern`)

## Assembly Details
- Multi-part press-tool assembly (14 component instances)
- `Concentric` and `Coincident` mates aligning guide pillars, upper/lower plates, and top locating bush
- `LocalCirPattern1` circular pattern for internal retainer elements and `LocalLPattern1`–`LocalLPattern4` linear patterns for pillars and hex bolts
- Units: MMGS

## Surface & Detailing
- Concentric stepped bore profiles and slotted retainer ring geometry
- Chamfered plate edges and fastener heads
