# YUDX Wyvern airflow study

These are computer simulations. Nothing here was measured on a printed head.

## Summary

- The released Wyvern ducts (deflector wall) give 9.0 m/s near the nozzle at 1.2 mm over the bed and 5.8 m/s at 0.3 mm.
- The 3010 toolhead gives 3.6 m/s and 4.7 m/s at the same two heights, with 0.9 CFM per fan against 1.6.
- Close to the bed the Wyvern's sides get less air than its front and back.
- At 0.3 mm the first design had a slightly higher average (6.4 against 5.8 m/s, within the uncertainty), but the Wyvern's weakest slice is stronger (3.7 against 2.4 m/s).
- Against the stock YUDX toolhead (one 5020 blower), the Wyvern gives 9.0 against 5.9 m/s at 1.2 mm. At 0.3 mm they are close, 5.8 against 5.4 m/s, which is within the uncertainty. The Wyvern's blowers move 3.3 CFM in total against 1.2.

![Air speed near the nozzle and total blower flow for each design.](images/airflow-summary.png)

## How the tests were run

- OpenFOAM v2412, `simpleFoam`, steady flow, k-omega SST turbulence model.
- Air at 40 °C. No heat from the hotend or bed. The bed is a flat wall 0.2 mm below the nozzle tip.
- Each blower is a straight-line fan curve. 5015: 6.31 CFM free flow, 23.7 mmH2O static pressure. 3010: 2.13 CFM, 15.18 mmH2O.
- The hotend cooling fan is not running.
- Stock 5020: 3.78 CFM free flow, 11 mmH2O static pressure (assumed).
- **Ring:** area-weighted mean air speed 3 to 6 mm from the nozzle axis. Front, back, left and right are quarters of that ring. **Weakest** is the slowest 15° slice.

## Results, 1.2 mm over the bed (m/s)

| Design | Ring | Front | Back | Left | Right | Weakest 15° |
|---|---|---|---|---|---|---|
| Mantis, as designed | 6.3 | 8.3 | 4.0 | 5.9 | 7.1 | 2.9 |
| Shortened openings | 8.3 | 8.7 | 7.5 | 8.5 | 8.5 | 6.8 |
| Angled vanes 12 mm | 8.7 | 8.7 | 8.4 | 8.8 | 9.0 | 7.6 |
| Angled vanes 10 mm | 8.7 | 8.7 | 8.5 | 8.6 | 8.9 | 7.5 |
| Deflector wall (Wyvern) | 9.0 | 9.2 | 8.2 | 9.4 | 9.4 | 7.7 |
| Wyvern with inside ribs | 5.5 | 5.6 | 4.7 | 6.1 | 5.7 | 3.5 |
| 3010 toolhead | 3.6 | 3.7 | 3.2 | 3.7 | 4.0 | 2.7 |
| Stock YUDX (5020) | 5.9 | 7.2 | 3.3 | 6.7 | 6.5 | 1.5 |

## Results, 0.3 mm over the bed (m/s)

| Design | Ring | Front | Back | Left | Right | Weakest 15° |
|---|---|---|---|---|---|---|
| Mantis, as designed | 6.4 | 7.5 | 3.9 | 7.4 | 6.7 | 2.4 |
| Shortened openings | 5.6 | 6.7 | 6.1 | 4.5 | 4.9 | 3.6 |
| Angled vanes 12 mm | 5.2 | 6.8 | 7.1 | 3.0 | 4.0 | 2.0 |
| Angled vanes 10 mm | 5.2 | 6.5 | 7.0 | 3.7 | 3.7 | 2.6 |
| Deflector wall (Wyvern) | 5.8 | 6.9 | 6.8 | 4.8 | 4.8 | 3.7 |
| Wyvern with inside ribs | 5.4 | 5.4 | 4.9 | 4.2 | 7.2 | 3.1 |
| 3010 toolhead | 4.7 | 3.9 | 3.8 | 6.0 | 5.1 | 2.1 |
| Stock YUDX (5020) | 5.4 | 5.8 | 4.5 | 6.0 | 5.3 | 3.9 |

## Flow per fan (CFM)

| Design | Left fan | Right fan | Mesh cells |
|---|---|---|---|
| Mantis, as designed | 2.08 | 2.07 | 413,425 |
| Shortened openings | 1.39 | 1.39 | 412,260 |
| Angled vanes 12 mm | 1.46 | 1.46 | 412,914 |
| Angled vanes 10 mm | 1.40 | 1.40 | 412,738 |
| Deflector wall (Wyvern) | 1.62 | 1.63 | 413,102 |
| Wyvern with inside ribs | 1.39 | 1.39 | 413,442 |
| 3010 toolhead | 0.94 | 0.93 | 372,956 |

The stock head has one blower. Its flow was 1.20 CFM.

## Design history

### Shortened openings and angled vanes

The duct design as first tested ("Mantis") moved the most air, but little of it reached the back of the nozzle. Shortening the back of each opening evened out the ring. Angled vanes changed little at 1.2 mm (within the uncertainty) and left the sides weak close to the bed.

![Mantis, shortened openings and two vane lengths.](images/airflow-openings-and-vanes.png)

### Deflector wall

A wall behind the nozzle turns air back toward it. Against the vane designs it moved a little more air and had a stronger weakest slice at 0.3 mm. This is the released Wyvern design.

![Before and after the deflector wall. The first column is the design as first tested.](images/airflow-deflector.png)

### Ribs inside the ducts

Ribs were tried to print the ducts without supports inside. Flow fell from 1.63 to 1.39 CFM per fan and ring speed at 1.2 mm from 9.0 to 5.5 m/s, so the ribs were not released. The ribs are about one mesh cell thick, so treat the size of the loss with caution.

![Smooth and ribbed ducts.](images/airflow-ribs.png)

## Wyvern against the 3010 toolhead

![Wyvern and 3010 toolhead: air speed near the nozzle and a side view.](images/airflow-3010.png)

This compares two whole toolheads with different fans, so the gap is not due to duct shape alone. Things that affect the 3010 result:

- The nozzle position was worked out from the heatsink fan screw holes (8 mm below the ducts). A different height would change the result.
- The two duct openings in the model differ in area (144 and 116 mm²).
- The silicone sock overlaps a duct wall by about 1 mm, and the heatsink overlaps on one side by about the same.
- One thin front plate would not mesh and was replaced with a simple stand-in.

## Wyvern against the stock YUDX toolhead

![Wyvern and stock YUDX toolhead: air speed near the nozzle and a side view.](images/airflow-stock.png)

The stock head blows from one 5020 blower behind the carriage through two ducts. Its weak side is behind the nozzle: 3.3 m/s at 1.2 mm against 8.2 for the Wyvern.

The exact stock blower has no published pressure figure that we found. Free flow was taken as 3.78 CFM (middle of a comparable part's 3.62 to 3.94), and three static pressures were run:

| Assumed 5020 pressure | Flow, CFM | 0.3 mm over bed | 1.2 mm over bed | Back, 1.2 mm |
|---|---|---|---|---|
| 7 mmH2O | 0.99 | 4.4 | 4.9 | 2.8 |
| 11 mmH2O (used above) | 1.20 | 5.4 | 5.9 | 3.3 |
| 14 mmH2O | 1.32 | 6.0 | 6.5 | 3.7 |
| Wyvern, for reference | 3.25 | 5.8 | 9.0 | 8.2 |

Also assumed: the blower seals to its duct, and it is modelled at its outlet face. The original bed switch is in place. The nozzle position comes from the toolhead file.

## Earlier bracket layouts

Before the current duct design, two other 5015 layouts were simulated and then replaced. These runs used slightly different measures, so do not compare them with the tables above.

| 3 to 6 mm from the nozzle, 0.3 mm over bed | Flow per fan, CFM | Speed, m/s |
|---|---|---|
| First bracket layout | 1.00 / 1.01 | 6.5 |
| First layout, filled rear chamber | 1.04 / 1.05 | 6.7 |
| First layout, bigger outlets | 1.20 / 1.21 | 4.2 |
| Second duct layout (fed above the outlet, about 30 mm of channel left out) | 2.18 / 2.19 | 7.6 |

## Limits

- One mesh for each design and no mesh refinement study. Differences of about 1 m/s or less are not reliable.
- Real blower curves are not straight lines.
- No heat, no moving toolhead, no printed part and no comparison with a measured head.
- The results do not show how well overhangs will print.
