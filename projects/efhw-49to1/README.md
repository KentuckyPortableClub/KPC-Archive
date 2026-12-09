# KPC EFHW 49:1 Box (FT240-43)

![parts](parts.png)

A box for an end-fed half-wave transformer. One long wire, no tuner, works 40, 20, 15 and 10 m.

**Power:** about 100 W on SSB, 50 W on FT8 and other digital modes.

## What to print

| File | How many | Walls | Infill |
|---|---|---|---|
| efhw_box.stl | 1 | 4 | 25% |
| efhw_lid.stl | 1 | 4 | 30% |

PETG, 0.2 mm layers, 240 °C, bed 80 °C. Print flat, no supports.

## What to buy

- 1 FT240-43 toroid
- About 4 ft of 18 or 20 AWG enameled or Teflon wire
- 1 capacitor, 100 pF, 3 kV or higher
- 1 BNC bulkhead jack (3/8" hole)
- 2 binding posts, 4 mm (ANT and GND)
- 4 small screws, M3 x 8 (self-tapping) for the lid
- 2 zip ties to hold the toroid
- The box is 46 mm tall so the BNC and posts clear the toroid
- About 65 ft of antenna wire for 40 m

## Build it

1. **Wind the toroid:** 14 turns total. Make a tap at turn 2. The first 2 turns are the radio side, all 14 are the antenna side.
2. **Wire it:** the start of the winding goes to the BNC shell and the GND post. The tap at turn 2 goes to the BNC center pin. The end of turn 14 goes to the ANT post.
3. **Capacitor:** solder the 100 pF across the BNC (center pin to shell).
4. Zip-tie the toroid to the floor of the box: each tie goes down one slot inside the ring, under the floor, and back up the slot outside the ring. Screw the lid on.
5. Tie the antenna wire through the three small holes on the box tab, then to the ANT post. Use the big hole on the other tab for a rope.

## Tune it

Cut the wire long (about 66 ft). Check SWR on 40 m and trim to get it low. Then check 20, 15 and 10 m. Trim a few inches at a time.

The coax shield usually works as the counterpoise. If SWR is touchy, add a 5 to 10 ft wire on the GND post.

## Add 80 m (optional)

Add a coil of about 110 µH at the far end of the 40 m wire, then a short tail wire. On 40 m and up the coil blocks the tail, so those bands work like before. On 80 m it loads the wire.

**Print:** coil80_form.stl (1, stand it up, 4 walls, 20%) and coil80_cap_print2.stl (2, flat, 4 walls, 40%).

**Buy:** about 30 ft of 0.5 mm (24 AWG) magnet wire, and 8 ft of the same wire as your antenna for the tail.

1. Wind about 60 turns of magnet wire, close together, between the two little ridges. Check it with an LCR meter or nano-VNA if you have one: aim for 110 µH.
2. Push a cap into each end of the tube (a dab of glue). Pass each magnet wire end through the small hole in its cap.
3. Weave the end of the 40 m wire through the three holes of one cap. Weave the tail wire through the other cap. Scrape the enamel and solder each magnet wire end to its antenna wire.
4. Put an end insulator on the tail. Tune 40 m first (trim the main wire), then trim the tail for 80 m. The tail ends up about 6 to 7 ft.

80 m will be narrow, so trim the tail for the part of the band you use most.
