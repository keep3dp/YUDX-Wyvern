# YUDX Wyvern

Dual 5015 part cooling and a Cartographer V4 mount for the YUDX tool changer head on Voron 2.4 and Trident.

This is a remix. Only the modified and new parts are here. Print the rest of the head, and the dock, from the original YUDX files.

**Status: beta.** The ducts print fine as supplied, without rotating, with the right support settings. The Cartographer mount, zip tie slots and X striker fit are not yet confirmed on a printer.

## Files

STEP files are in [CAD](CAD/). STL files are in [STL](STL/).

| Part | What it does | Download |
|---|---|---|
| Wyvern ducts | Both blower ducts in one piece, with the rear deflector wall and Cartographer V4 mount | [YUDX Wyvern ducts.step](CAD/YUDX%20Wyvern%20ducts.step), [YUDX Wyvern ducts.stl](STL/YUDX%20Wyvern%20ducts.stl) |
| X Carriage Extruder Connector | Rear mount with holes for the blowers and zip tie slots beside the cable holes | [X Carriage Extruder Connector.step](CAD/X%20Carriage%20Extruder%20Connector.step), [X Carriage Extruder Connector.stl](STL/X%20Carriage%20Extruder%20Connector.stl) |
| X endstop striker | Lets the narrower travel still reach the X switch | [X endstop striker.step](CAD/X%20endstop%20striker.step), [X endstop striker.stl](STL/X%20endstop%20striker.stl) |
| Dock Spacer | Spaces the docks apart so the wider head fits | [dock-spacer-177.step](CAD/dock-spacer-177.step), [dock-spacer-177.stl](STL/dock-spacer-177.stl) |

## Printing

Use the Voron standard settings:

- ABS, ASA or better
- 4 walls
- 5 top and bottom layers
- 40% infill

**Supports for the Wyvern ducts:** Normal (Snug), painted on, as shown below. Do not support the inside of the ducts. At each outlet, paint only the outer edge.

![Support painting on the Wyvern ducts, seen in the slicer. Green is support.](docs/images/print-supports.png)

*Support painting on the Wyvern ducts, seen in the slicer. Green is support.*

## Hardware

This list covers only what fastens to or through the ducts, connector and striker. Counts come from the CAD, so check them against a real build.

| Item | Qty | Used for |
|---|---|---|
| 5015 blower, 24 V | 2 | Part cooling |
| Cartographer V4 Standard | 1 | Probe, on the ducts |
| M3x5x4 heat-set insert | 18 | 15 connector, 2 ducts, 1 striker |
| M3x20 screw | 2 | Rear ear of each blower |
| M3x10 countersunk | 4 | Connector to X carriage |
| M3x10 socket head | 3 | Hotend fan mount to connector |
| M3x8 button head | 6 | 4 extruder base plate, 2 ducts (left side) |
| M3x10 button head | 2 | Right duct flange and striker |
| M3x6 button head | 2 | Front cover to connector |
| M3x6 screw | 2 | Cartographer |
| M3x16 socket head and nut | 1 | Striker adjuster |
| Zip tie, 2.5 to 3 mm wide | 2 | Blower cables |

## Heat-set inserts

![Wyvern ducts: 2 inserts.](docs/images/inserts-ducts.png)

*Wyvern ducts: 2 inserts.*

![X Carriage Extruder Connector: 15 inserts.](docs/images/inserts-connector.png)

*X Carriage Extruder Connector: 15 inserts.*

![X endstop striker: 1 insert.](docs/images/inserts-striker.png)

*X endstop striker: 1 insert.*

## Assembly and setup

**Cartographer**

1. Mount it with M3x6 screws into the two duct inserts.
2. Measure the coil to nozzle gap. It must be 2.6 to 3.0 mm (the CAD sets 2.8 mm).
3. Start from a Y offset of about 27 mm (probe behind the nozzle) and X offset 0, then verify.
4. Keep added metal out of the zone above the coil.

**X endstop:** fit the striker to the right duct flange and set the screw so it clicks the switch before the hard stop. 

![The striker at the Voron 2.4 X switch (CAD view, drawn with an earlier duct shape).](docs/images/striker-in-place.png)

*The striker at the Voron 2.4 X switch (CAD view, drawn with an earlier duct shape).*

**Cables:** thread each zip tie from outside, with the back cover on.

![Zip tie slots beside each cable hole.](docs/images/zip-tie-slots.png)

*Zip tie slots beside each cable hole.*

## Clearances and limits

Everything in this section was checked in CAD only.

**You will lose X travel.** These are estimates scaled from a 250 mm printer model to a 350 mm machine.

| 350 mm printer | Stock head | This head |
|---|---|---|
| Voron 2.4 R2 | about 355 mm | about 308 mm |
| Trident | about 355 mm | about 305 mm |

**Y clearance:** about 12 mm to the front door and about 2 mm to the rear motor mounts. Home slowly and move by hand first.

**Docks:** the docks cannot sit side by side. A 17.7 mm gap between docks (57.5 mm centre to centre) leaves 1.55 mm beside each duct. At that spacing 6 docks need 287.5 mm of X travel and 7 need 345.0 mm, so plan on 6, not the 8 in the YUDX kit. Docking has not been tried on a printer. The Dock Spacer is listed under Files.

![Dock spacing in CAD: 17.7 mm between docks.](docs/images/dock-spacing.png)

*Dock spacing in CAD: 17.7 mm between docks.*

**Not checked:** docking motion on a real machine, wiring and cable chain routing, long-term heat resistance.

## Airflow (simulation, not measurement)

These are computer simulations of the Wyvern ducts with both 5015 fans. Nothing was measured on a printed head.

| Result | 0.3 mm over bed | 1.2 mm over bed |
|---|---|---|
| Average air speed 3 to 6 mm from the nozzle | 5.8 m/s | 9.0 m/s |
| Front | 6.9 m/s | 9.2 m/s |
| Back | 6.9 m/s | 8.2 m/s |
| Left | 4.8 m/s | 9.5 m/s |
| Right | 4.8 m/s | 9.4 m/s |

Each fan moves about 1.6 CFM through its duct (rated 6.31 CFM with nothing attached). Differences of about 1 m/s or less are within the uncertainty of the test. Close to the bed the sides get less air than the front and back, so check side-facing overhangs first.

![Simulated air speed and flow direction around the nozzle, 1.2 mm and 0.3 mm over the bed. Dashed circles are 3 and 6 mm out.](docs/images/wyvern-airflow.png)

*Simulated air speed and flow direction around the nozzle, 1.2 mm and 0.3 mm over the bed. Dashed circles are 3 and 6 mm out.*

**Method:** OpenFOAM v2412, steady flow, k-omega SST turbulence model, one mesh of about 413,000 cells, air at 40 °C, no heat from the hotend, idealised straight-line fan curve, hotend fan not included.

The full set of tests, including comparisons with the stock YUDX and 3010 toolheads, is in the [airflow study](docs/airflow-study.md).

## What's next

- Finish assembling the YUDX
- Test movement and actual print area loss on both X and Y
- Test bridging, overhangs and speed
- Test resonance

## Credits

- YUDX tool changer, the design this remixes: \[dumplinglab, [LINK](https://github.com/dumplinglab/YUDX-tool-changer), GPL 3.0\]
- YUDX Mantis EVVE, the duct and fan mount layout this builds on: \[Keep3DP, Unreleased, GPL 3.0\]
- YUDX extruder modded parts (3010 blower fans with Cartographer): \[@Christ_3732463, https://www.printables.com/model/1968922-yudx-extruder-modded-parts, CC-Public Domain\]


Original YUDX files are not included. Get them from their authors.

## License

Copyright (C) 2026 Keep3DP. Licensed under the [GNU General Public License v3.0](LICENSE). Remix by **Keep3DP**. Upstream designs credited above keep their own licenses.

Build and use this at your own risk. Check fit and clearances on your own printer before powered moves.
