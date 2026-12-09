# KPC Fan Vertical (DX Commander style)

![how it goes together](diagram.png)

One pole, several wires, no tuner. Each band gets its own quarter-wave wire running up a fiberglass pole. All the wires bolt to one plate at the bottom, and the radio picks the right wire by itself. Change bands by turning the dial.

This is a home-made copy of the layout Callum McCormick, M0MCX, uses on his DX Commander antennas: a ground plate for the radials, a driven plate for the wires, and spreader plates up the pole. The wire lengths below come from his user guides, which are free on his website and worth reading in full. It is not his product and we are not affiliated. If you want one ready to go, buy his.

## What to print

![plates](parts.png)

| File | What it does | How many | Walls | Infill |
|---|---|---|---|---|
| ground_plate_46mm or 60mm | Bottom plate. 6 bolts for radials, and the coax socket on the tab. | 1 | 5 | 50% |
| spacer_46mm or 60mm | Ring that holds the two plates 40 mm apart | 1 | 3 | 30% |
| driven_plate_46mm or 60mm | Top plate, 150 mm. 6 bolts for the wires and 1 for the lead from the coax socket. | 1 | 5 | 50% |
| spreader_14, 20, 26, 32, 40, 48mm | Hold the wires apart up the pole. 12 slots, so 3, 4 or 6 wires space out evenly. 3 guy holes. | 3 | 4 | 40% |
| coil_former_40m.stl | 40 m coil for the 23 ft pole. Slides over the pole. Stand it up to print. | 1 | 3 | 30% |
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
- About 6 ft of 1/8" to 5/32" shock cord
- Heat-shrink tube and electrical tape
- 2 hose clamps to fit the bottom of your pole
- 3 guy lines and stakes

## Build the plates (once, at home)

1. **Ground plate:** put a bolt in each of the 6 holes, thread up, with a washer and nut. Lay bare wire in the groove so it passes under every washer, all the way around. Mount the SO-239 on the tab with the coax side facing down. Join the bus wire to one of the SO-239's mounting screws.
2. **Driven plate:** the same, with all 7 bolts and a full circle of bare wire in the groove.
3. **The lead:** solder a short wire to the SO-239 center pin, with a fork terminal on the other end. It goes under a wing nut on the driven plate: the 7th bolt, or share a wire's bolt.
4. Put wing nuts on all the bolts. Check with a meter: all driven bolts connect to the center pin, all ground bolts connect to the shell, and the two plates do not connect to each other.

## The wires

The lengths below are from the DX Commander user guides (Classic and POTA / Venture). They are **cut** lengths: cut exactly this long, then fold the top end back by the amount shown and tape it. The fold makes the loop for the shock cord. Put a fork terminal on the bottom end.

### Tall pole, 30 to 33 ft (Classic lengths)

| Band | Cut | Fold back | Notes |
|---|---|---|---|
| 40 m (also gives 15 m) | 36 ft 7 in | none | Goes to the top and comes back down, up to 6 ft. Make a tension loop 15 ft 9 in up. |
| 30 m | 22 ft 4 in | 2-3/8 in | |
| 20 m | 16 ft 5-5/8 in | 8 in | |
| 17 m | 12 ft 9 in | 2-3/8 in | |
| 12 m | 9 ft 3-3/4 in | 2-3/8 in | |
| 10 m | 8 ft 2-3/8 in | 2-3/8 in | |

**Fast 3-wire set for the park (40, 20, 15 and 10 m):** 40 m wire 38 ft 2-5/8 in, 20 m wire 16 ft 5-5/8 in, 10 m wire 8 ft 3-5/8 in.

### Short pole, 23 ft (POTA / Venture lengths)

| Band | Cut | Fold back | Notes |
|---|---|---|---|
| 40 m | 28 ft | 18 in | Has a small coil. See below. |
| 20 m | 15 ft 9-1/2 in | 2-1/4 in | |
| 15 m | 10 ft 10-1/4 in | 12-1/2 in | Always fit this one. It helps the others tune. |

**The 40 m coil:** print coil_former_40m.stl. Leave 22 inches of wire between the fork terminal and the coil. Wind **10 turns** on the former if you work above 7.2 MHz, **11 turns** if below. Tape over the turns and put a zip tie at each end so they can't unwind. The former slides over the pole and sits half-way between the driven plate and the first spreader. Run the rest of the wire up to 7 inches from the tip, then back down 18 inches.

**No 40 m? Six plain wires on the short pole:** 30 m 22 ft 11 in, 20 m 16 ft 3 in (8 in fold), 17 m 12 ft 7 in, 15 m 10 ft 9-1/2 in, 12 m 9 ft 2-1/2 in, 10 m 8 ft 2-3/8 in. All but 20 m fold back 2-3/8 in.

### Radials

Make them in bunches of 4 on one fork terminal. Short pole: 5 or 6 bunches, 7 ft each. Tall pole: 5 or 6 bunches, about 10 ft each. Exact length doesn't matter, and more short ones beat fewer long ones. Just drop them on the ground like spokes.

## Set it up in the field

1. Lay the pole across two chairs, collapsed. Slide on, from the top: a hose clamp, the ground plate (tab pointing up the pole), the spacer, the driven plate, another hose clamp, then the spreaders, biggest hole first.
2. Tighten the bottom clamp near the base. Push the top clamp down on the driven plate as you tighten it, so the wires can't pull the plate up.
3. Pull the pole out from the top, one section at a time, with a firm tug and twist.
4. **Spreaders:** they sit on every other section, starting at the top of the second section from the bottom. Push each one down until it's snug. The lowest one is the guy plate.
5. Bolt each wire to the driven plate under a wing nut and run it straight up, pressing it into a slot on each spreader it passes. Line the spreaders up so the wires run parallel.
6. **Shock cord:** where a wire ends, tie a stopper knot in the cord, pass it through the wire's loop, stretch it to almost double, and press it into the slot of the next spreader up with another stopper knot on top.
7. **40 m wire:** tie a short shock cord from its top to the tip eye, tight enough to put a slight bow in the tip. Tape the fold-back to the pole. On the tall pole, also give it a tension loop and cord at 15 ft 9 in.
8. Stake three guys 4 ft out from the base, evenly spaced, and tie them to the guy holes. Stand it up, spread the radials, plug in the coax.

Wires popping out of the slots? Put 2 to 3 inches of heat-shrink on the wire where it passes each slot.

## Tune it (first time only)

Have **every** wire fitted while you tune. A missing wire changes the others. The guide's lengths should land close, so tune only if you need to.

- **Long means low.** If the best SWR is too low in the band, the wire is too long.
- **17 m:** 3/4 inch moves it 100 kHz. **15 m:** 1/2 inch moves it 100 kHz.
- **Long fold-backs:** change the fold, not the wire. A fold needs two to three times the change to do the same job.
- **40 m on the short pole:** one turn on the coil is about 300 kHz (more turns, lower). 12 inches of fold-back is about 50 kHz.
- **15 m on the tall pole** comes from the top fold-back of the 40 m wire.
- When it's right, swap the tape for heat-shrink and mark where each spreader sits. Next time it goes up in minutes.

## Good to know

- 100 W is fine. Keep people away from the wires and the plates when you transmit.
- The plates are plastic, so the bus wires do the connecting. Check them now and then.
- Take it down in high wind or lightning.

KPC is an independent ham radio club. This project is not affiliated with DX Commander.
