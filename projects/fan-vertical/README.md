# KPC Fan Vertical (DX Commander style), field version

![how it goes together](diagram.png)

One pole, several wires, no tuner. Each band gets its own quarter-wave wire running up a fiberglass pole. All the wires share one feed point, and the radio picks the right one by itself. Change bands by turning the dial.

The idea comes from Callum McCormick, M0MCX, and his DX Commander antennas. This is our home-made take on it, not his product. If you want one ready to go, buy his.

## What to print

![parts](parts.png)

| File | What it does | How many | Walls | Infill |
|---|---|---|---|---|
| feed_plate.stl | Straps to the bottom of the pole. Wires go on the top row of posts, radials on the bottom row, coax in the middle. | 1 | 4 | 40% |
| spreader_14mm, 20, 26, 32, 40 | Slide down the pole and hold the wires apart | 3 or 4, sizes to fit your pole | 3 | 30% |
| guy ring, tip eye, wire clips from the [mast kit](../mast-kit/) | Guys, and the 40 m wire at the top | 1 ring, 1 tip eye, 2 clips | | |
| A winder for each wire from [wire winders](../wire-winders/) | Packing up | | | |

PETG, 0.2 mm layers, 240 °C, bed 80 °C. Everything prints flat with no supports and fits a 180 mm bed.

## What to buy

- A telescoping fiberglass pole: 33 ft (10 m) for 40 m and up, or 23 ft (7 m) for 30 m and up. No carbon fiber.
- About 250 ft of thin insulated wire, 18 to 22 AWG (wires plus radials)
- 12 binding posts, 4 mm banana type (or M4 screws and wing nuts)
- 1 BNC bulkhead jack
- About 2 ft of bare copper wire for the two bus wires
- Ring terminals or banana plugs for the wire ends
- 2 velcro straps, hose clamps or big zip ties
- Thin cord or shock cord, 3 guy lines, 3 stakes

## Wire lengths

Cut each wire **6 inches long** and fold the extra back on itself. You tune by changing the fold, not by cutting.

| Band | Length | 33 ft pole | 23 ft pole |
|---|---|---|---|
| 40 m | 36 ft | yes (also gives 15 m) | no |
| 30 m | 23 ft 1 in | yes | yes, folds over the tip |
| 20 m | 16 ft 6 in | yes | yes |
| 17 m | 12 ft 11 in | yes | yes |
| 15 m | 11 ft | free with 40 m | yes |
| 12 m | 9 ft 5 in | yes | yes |
| 10 m | 8 ft 3 in | yes | yes |

The plate holds 6 wires. Fewer wires go up faster: 40, 20 and 10 gets you four bands with three wires.

**Radials:** 8 to 12 wires, 11 ft 6 in each, laid on the ground like spokes. Two per post.

## Build the feed plate (once, at home)

1. Put 6 posts in the top row and 6 in the bottom row. Mount the BNC jack in the middle.
2. On the back, run a bare wire along the top row, one loop under each nut. Solder its end to the BNC **center pin**.
3. Run a second bare wire along the bottom row. Join it to the BNC **shell** (the solder lug under its nut).
4. Make sure the two bus wires don't touch. Check with a meter: top posts to center pin, bottom posts to shell, and no connection between the rows.

## Set it up in the field

1. Lay the pole down, collapsed. Slide the spreaders and the guy ring on from the top, biggest first.
2. Strap the feed plate to the bottom section, about a foot off the ground.
3. Pull the pole out one section at a time from the top. As each spreader's place comes up, run the wires through its edge slots.
4. **40 m wire:** it goes all the way up, through the tip eye, and the extra folds back down the pole. Hold the fold with a wire clip.
5. **Every other wire:** it stops below a spreader. Tie its end to the small hole in that spreader with a few inches of cord so it hangs straight with a little tension.
6. Stand the pole up and stake the three guys. Plug in the wires, the radials and the coax.

Put a spreader just above the end of each wire. Each one stops where the pole is as thick as its hole, so pick sizes that stop where you need them. A wrap of tape on the pole moves one higher.

## Tune it (first time only)

Use an analyzer or the radio's SWR meter. Start with the longest wire and work to the shortest.

1. **40 m:** lengthen or shorten the wire at the bottom fold until SWR is lowest where you operate.
2. **15 m:** now change only the fold at the top of the 40 m wire. A longer fold-back moves 15 m lower. It barely changes 40 m.
3. **30, 20, 17, 12, 10 m:** adjust each wire's fold in turn.
4. Go back and check 40 m once more. Mark each fold with tape so next time is quick.

Low SWR without radials means something is wrong. More radials make it work better, not just match better.

## Good to know

- Keep the wires from touching each other on the way up. The spreaders do this.
- 100 W is fine. Keep people away from the wires when you transmit.
- Take it down in high wind or lightning.

KPC is an independent ham radio club. This project is not affiliated with DX Commander.
