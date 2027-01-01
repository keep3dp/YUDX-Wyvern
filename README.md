# YUDX Wyvern

Dual 5015 part cooling and a Cartographer V4 mount for the YUDX tool changer head on Voron 2.4 and Trident.

This is a remix. Only the modified and new parts are here. Print the rest of the head, and the dock, from the original YUDX files.

**Status: beta.** Earlier versions of the ducts have been test printed. The final ducts in the 45 degree print orientation given below have not been test-sliced or printed. The Cartographer mount, zip tie slots and X striker fit are not yet confirmed on a printer.

## Files

| Part | What it does | Download |
|---|---|---|
| Wyvern ducts | Both blower ducts in one piece, with the rear deflector wall and Cartographer V4 mount | [YUDX Wyvern ducts.step](docs/files/YUDX%20Wyvern%20ducts.step), [YUDX Wyvern ducts.stl](docs/files/YUDX%20Wyvern%20ducts.stl), [YUDX Wyvern ducts print orientation.stl](docs/files/YUDX%20Wyvern%20ducts%20print%20orientation.stl) |
| X Carriage Extruder Connector | Rear mount with holes for the blowers and zip tie slots beside the cable holes | [X Carriage Extruder Connector.step](docs/files/X%20Carriage%20Extruder%20Connector.step), [X Carriage Extruder Connector.stl](docs/files/X%20Carriage%20Extruder%20Connector.stl) |
| X endstop striker | Lets the narrower travel still reach the X switch | [X endstop striker.step](docs/files/X%20endstop%20striker.step), [X endstop striker.stl](docs/files/X%20endstop%20striker.stl) |

## Hardware

This list covers only what fastens to or through the three parts above. Counts come from the CAD, so check them against a real build.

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

## Printing

\[YOUR SETTINGS: layer height, walls, infill.\] The designer prints in PLA and PETG. Parts near the hotend may soften in a warm chamber, so ABS or ASA is the safer choice for them.

**Ducts:** use `YUDX Wyvern ducts print orientation.stl`, already tipped 45 degrees. Suggested: a brim (bed contact is only about 11 mm²), supports from the build plate only, and a support threshold of 35 to 40 degrees from horizontal. This has not been test-sliced, so check the preview for supports inside the air passages.

![Duct print orientation: tipped 45 degrees.](docs/images/wyvern-print-orientation.png)

*Duct print orientation: tipped 45 degrees.*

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

**X endstop:** fit the striker to the right duct flange and set the screw so it clicks the switch before the hard stop. Then measure and set `position_endstop` and `position_max` in Klipper.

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

**Docks:** the docks cannot sit side by side. A 17.1 mm gap between docks (56.9 mm centre to centre) leaves 0.95 mm beside each duct. At that spacing 6 docks need 284.5 mm of X travel and 7 need 341.4 mm, so plan on 6, not the 8 in the YUDX kit. Docking has not been tried on a printer.

![Dock spacing in CAD: 17.1 mm between docks.](docs/images/dock-spacing.png)

*Dock spacing in CAD: 17.1 mm between docks.*

**Not checked:** docking motion on a real machine, wiring and cable chain routing, long-term heat resistance.

## Airflow (simulation, not measurement)

These are computer simulations of the Wyvern ducts with both 5015 fans. Nothing was measured on a printed head.

| Result | 0.3 mm over bed | 1.2 mm over bed |
|---|---|---|
| Average air speed 3 to 6 mm from the nozzle | 5.8 m/s | 9.0 m/s |
| Front | 6.9 m/s | 9.2 m/s |
| Back | 6.8 m/s | 8.2 m/s |
| Left | 4.8 m/s | 9.4 m/s |
| Right | 4.8 m/s | 9.3 m/s |

Each fan moves about 1.6 CFM through its duct (rated 6.31 CFM with nothing attached). Differences of about 1 m/s or less are within the uncertainty of the test. Close to the bed the sides get less air than the front and back, so check side-facing overhangs first.

![Simulated air speed and flow direction around the nozzle, 1.2 mm and 0.3 mm over the bed. Dashed circles are 3 and 6 mm out.](docs/images/wyvern-airflow.png)

*Simulated air speed and flow direction around the nozzle, 1.2 mm and 0.3 mm over the bed. Dashed circles are 3 and 6 mm out.*

**Method:** OpenFOAM v2412, steady flow, k-omega SST turbulence model, one mesh of about 413,000 cells, air at 40 °C, no heat from the hotend, idealised straight-line fan curve, hotend fan not included.

## Credits

- YUDX tool changer, the design this remixes: \[AUTHOR, LINK, LICENSE\]
- YUDX Mantis EVVE, the duct and fan mount layout this builds on: \[AUTHOR, LINK, LICENSE\]
- Voron 2.4 and Trident by the Voron Design team: \[LINK, LICENSE\]
- Cartographer V4 by Cartographer 3D: \[LINK\]
- Other parts reused or adapted: \[NAME, LINK, LICENSE, or delete this line\]

Original YUDX, Mantis, Cartographer and blower files are not included. Get them from their authors.

## License

Copyright (C) 2026 Keep3DP. Licensed under the [GNU General Public License v3.0](LICENSE). Remix by **Keep3DP**. Upstream designs credited above keep their own licenses.

Build and use this at your own risk. Check fit and clearances on your own printer before powered moves.
