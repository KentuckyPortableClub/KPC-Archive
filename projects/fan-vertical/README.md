# KPC Fan Vertical (DX Commander style)

![how it goes together](diagram.png)

One pole, several wires, no tuner. Each band gets its own quarter-wave wire running up a fiberglass pole. All the wires bolt to one plate at the bottom, and the radio picks the right wire by itself. Change bands by turning the dial.

This is a home-made copy of the layout Callum McCormick, M0MCX, uses on his DX Commander antennas: a ground plate for the radials, a driven plate for the wires, and spreader plates up the pole. The wire lengths below come from his user guides. It is not his product and we are not affiliated. If you want one ready to go, buy his.

## What to print

![plates](parts.png)

| File | What it does | How many | Walls | Infill |
|---|---|---|---|---|
| ground_plate_46mm or 60mm | Bottom plate. 6 bolts for radials, and the coax socket on the tab. | 1 | 5 | 50% |
| spacer_46mm or 60mm | Ring that holds the two plates 40 mm apart | 1 | 3 | 30% |
| driven_plate_46mm or 60mm | Top plate, 150 mm. 6 bolts for the wires and 1 for the lead from the coax socket. | 1 | 5 | 50% |
| spreader_14, 20, 26, 32, 40, 48mm | Hold the wires apart up the pole. 12 slots, so 3, 4 or 6 wires space out evenly. 3 guy holes. | 3 | 4 | 40% |
| tip eye and wire clips from the [mast kit](../mast-kit/) | For the 40 m wire at the top | 1 eye, 2 clips | | |

**Which size?** Measure the bottom of your pole. Use the 46 mm set if it's under 45 mm, the 60 mm set if it's bigger. A loose fit is fine: clamps hold the plates.

PETG, 0.2 mm layers, 240 °C, bed 80 °C. Everything prints flat with no supports and fits a 180 mm bed.

## What to buy

- A telescoping fiberglass pole: 30 to 33 ft for the full set, or 23 ft for the short set. No carbon fiber.
- About 330 ft (100 m) of thin insulated wire, 18 to 20 AWG. Cut the wires first, then use the rest for radials.
- 13 bolts, 1/4-20 x 3/4" (or M6 x 20), with washers and **wing nuts**
- Fork or ring terminals for 1/4" bolts: 1 per wire, and 1 per bunch of radials
- 1 SO-239 flange socket, 4 small M3 screws and nuts
- About 3 ft of bare copper wire, 14 AWG (the two bus wires and the lead)
- About 3 ft of 1/8" shock cord
- 3 hose clamps to fit your pole
- 3 guy lines and stakes, electrical tape

## Build the plates (once, at home)

1. **Ground plate:** put a bolt in each of the 6 holes, thread up, with a washer and nut. Lay bare wire in the groove so it passes under every washer, all the way around. Mount the SO-239 on the tab with the coax side facing down. Join the bus wire to one of the SO-239's mounting screws.
2. **Driven plate:** the same, with all 7 bolts and a full circle of bare wire in the groove.
3. **The lead:** solder a short wire to the SO-239 center pin. Its other end goes under the nut on the 7th bolt of the driven plate (the one that sits between two others).
4. Put wing nuts on all the bolts. Check with a meter: all driven bolts connect to the center pin, all ground bolts connect to the shell, and the two plates do not connect to each other.

## The wires

Put a fork terminal on one end of each wire. Cut them a little long, then fold the top end back and tape it. You tune by moving the fold, not by cutting.

**30 to 33 ft pole, the 3-wire field set (40, 20, 15 and 10 m):**

| Wire | Cut it | Where it ends |
|---|---|---|
| 40 m (also gives 15 m) | 38 ft 3 in | Goes to the tip, through the tip eye, and folds back down. Start with the fold 30 ft 8 in from the plate. |
| 20 m | 16 ft 6 in | Just under spreader 3 |
| 10 m | 8 ft 4 in | Just under spreader 2 |

Want more bands? Add 30 m (about 23 ft 2 in), 17 m (13 ft) and 12 m (9 ft 6 in). These three are plain quarter-wave starting points, so expect to adjust them.

**23 ft pole, the short set:**

| Wire | Cut it | Notes |
|---|---|---|
| 40 m | 32 ft 11 in | Wind 14 turns of it around the pole, half-way between the driven plate and the first spreader, and tape them. Then up to the tip and back down about 6 ft. |
| 20 m | 15 ft 8 in | |
| 17 m | 12 ft 6 in | |
| 15 m | 10 ft 6 in | |
| 12 m | 10 ft | |
| 10 m | 8 ft 8 in | |

Pick any 3 to 6. The quickest park set is 40, 20 and 15.

**Radials:** 20 wires, 11 ft 6 in each, in 5 bunches of 4 with one terminal per bunch. Fewer will work, but more is better. Just drop them on the ground like spokes.

## Set it up in the field

1. Lay the pole down, collapsed. Slide on, from the top: a hose clamp, the ground plate, the spacer, the driven plate, another hose clamp, then the spreaders, biggest hole first.
2. Tighten the bottom clamp about 6 inches up the pole. Snug the top clamp down on the driven plate so the wires can't pull it up.
3. Bolt the wires to the driven plate with the wing nuts. Space them evenly, with the 40 m wire across from the lead.
4. Pull the pole out from the top, one section at a time, twisting each joint tight.
5. **Guy plate:** the first spreader stops about 5 to 6 ft up. Tie the three guy lines to its guy holes. Hold it with the third hose clamp or a wrap of tape.
6. As each spreader comes up, press each wire into a slot. A wire that ends below a spreader gets a 3 inch piece of shock cord: tie it to the wire's fold, stretch it, and press it into the slot with a knot on top.
7. The 40 m wire goes through the tip eye and folds back down. Tape or clip the fold to the pole.
8. Stand it up, stake the guys, spread the radials, plug in the coax.

## Tune it (first time only)

Have **every** wire fitted while you tune. A missing wire changes the others.

1. Start with 40 m, then 20 m, then the shorter ones.
2. Too low in the band: shorten. Too high: lengthen. Rough guide per 100 kHz: 5 inches on 40 m, 1-3/8 inches on 20 m, 1/2 inch on 15 m.
3. Moving a fold counts half, so move a fold twice as far as you'd cut.
4. **15 m** comes from the fold-back at the top of the 40 m wire. Taking 4 inches off the fold-back moves 15 m up about 100 kHz and barely changes 40 m.
5. When it's right, mark each fold and each spreader's place with tape or a marker. Next time it goes up in minutes.

## Good to know

- 100 W is fine. Keep people away from the wires and the plates when you transmit.
- The plates are plastic, so the bus wires do the connecting. Check them now and then.
- Take it down in high wind or lightning.

KPC is an independent ham radio club. This project is not affiliated with DX Commander.
