# KPC Simple Coil (80 and 160 m ready)

![parts](parts.png)

A loading coil you wind on one printed tube. It's 4 inches across and 172 mm tall with 35 turns, about 66 µH, so it covers 160 m on a wire and 80 m on a whip. Every part fits a 180 x 180 x 180 mm printer.

Two tap windows run down the sides. Over the windows the wire crosses open air, so a clip can grab any turn. Strips glued in the windows show the turn numbers and the band marks.

## What to print

| File | How many | Walls | Infill | Notes |
|---|---|---|---|---|
| coil_tube.stl | 1 | 4 | 20% | Stand it up. 172 mm tall. No supports. |
| end_cap_print2.stl | 2 | 5 | 40% | Screw-on cap. Flat side down, open side up. |
| tap_strip_numbers.stl | 1 | 2 | 100% | Flat. 0.12 mm layers for sharp numbers. |
| tap_strip_bands.stl | 1 | 2 | 100% | Flat. 0.12 mm layers. |

PETG, nozzle 240 °C (245 first layer), bed 80 °C, fan 30 to 50%.

## What to buy

- About 45 ft of 17 ga aluminum wire (electric fence wire) or 18 AWG copper
- 2 bolts, 3/8-24 x 1-1/2", with nuts
- 2 fender washers for 3/8" bolts (they spread the load on the caps)
- 1 coupling nut, 3/8-24 (for the whip)
- 2 ring terminals for 3/8" bolts
- A short jumper with a **mini** alligator clip (jaws 5 mm wide or less)

## Build it

1. Rub a paint marker over the strips and wipe the top. The numbers stay filled in.
2. Glue the numbers strip in the narrow window and the bands strip in the wide window (CA glue). Turn 1 is at the bottom.
3. **End caps:** push a bolt through each cap from the inside so the head sits in the hex pocket of the raised center. Put a fender washer and nut on the outside and snug it up. Screw a cap onto each end of the tube, hand tight. No glue, so you can take it apart later to rewind.
4. Turn the bottom cap so its little slot lines up near where the groove starts. Run the wire end down through the slot and clamp it with a ring terminal under a nut on the bottom bolt.
5. Wind all 35 turns tight in the groove. Line up the top cap's slot, run the wire through it and clamp it under a nut on the top bolt.
6. Spin the coupling nut onto the top bolt for the whip.

## Find your tap

Clip the jumper from the top bolt to the turn shown. The numbers count full turns up from the bottom, and each mark sits **just under its wire**. The band marks are on the other side of the tube, so they sit half a turn below the same number.

| Antenna | 160 m | 80 m | 60 m | 40 m | 30 m | 20 m |
|---|---|---|---|---|---|---|
| 17 ft whip | no | 25 | 14 | 9 | 5 | 1 |
| 25 ft whip | no | 19 | 10 | 6 | no | no |
| 60 ft wire | 31 | 6 | | | | |
| 75 ft wire | 24 | no | | | | |

These are worked-out starting points. Your radials, ground and mount move them a little. With an analyzer, try 2 turns either side of the mark and keep the lowest SWR.

## Before you wind it

Print the tube and one cap first and check that the cap screws on. The threads have 0.4 mm of play. If yours is tight, scale the cap 101% in the slicer.

## Use it

- The bottom bolt goes into your mount. Run radials or a counterpoise from the mount.
- For a whip, screw it into the coupling nut.
- For a 60 or 75 ft wire, clamp a ring terminal on the wire under a nut on the top bolt. Run the wire up and away as a sloper or vertical.
- The turns are 4 mm apart. If the clip touches the next turn too, that's OK: it just moves the tap by one turn.
