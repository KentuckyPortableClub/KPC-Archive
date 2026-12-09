# KPC 6 m Moxon

![parts](parts.png)

A 2-element wire beam for 6 m. Good gain and a strong front-to-back, and it's light enough for a painter's pole or a tripod.

Sizes are from W4RNL's Moxon tables for 14 AWG wire, scaled to 50.3 MHz (the busy part of the band).

## What to print

| File | How many | Walls | Infill |
|---|---|---|---|
| x_hub.stl | 1 | 5 | 40% |
| corner_cap_print4.stl | 4 | 3 | 40% |
| gap_spacer_print2.stl | 2 | 4 | 60% |
| center_insulator.stl from the [linked dipole](../linked-dipole/) | 1 | 4 | 40% |

PETG, 0.2 mm layers, 240 °C, bed 80 °C. Print flat, no supports.

## What to buy

- About 20 ft of 14 AWG copper wire. Bare is best. Insulated wire tunes 2 to 3% low, so expect to trim more.
- 4 pieces of 1/2" PVC pipe, 43-5/8" each (the spreaders)
- 12 zip ties
- 1 bolt, 3/8-24, to fasten the hub to your mast top or tripod adapter
- 1 BNC bulkhead jack and 2 binding posts (for the center insulator)
- Coax with a choke near the feedpoint

## Sizes (inches)

| | What it is | Length |
|---|---|---|
| A | Width (front and back wires) | 85-1/4 |
| B | Driven element tails | 12-5/8 |
| C | Gap between the tails | 2-5/8 |
| D | Reflector tails | 16 |
| E | Depth, front to back | 31-1/4 |

Driven element wire: A + 2B = 110-1/2". Reflector wire: A + 2D = 117-1/4". Cut each 2" long for tying off.

## Build it

1. Lay the 4 PVC spreaders in the hub channels to make an X, each one pushed in against the step. Put 3 zip ties on each through the slots.
2. Push a corner cap on the end of each spreader.
3. **Driven element:** cut it in the middle and put the center insulator there. Run each half to a front corner, through the two holes in the cap, and bend it back as a tail.
4. **Reflector:** one wire across the back. Through the back corner caps and bend back as tails.
5. Tie the tail ends to the gap spacers: driven tail on the inner hole of one end, reflector tail on the inner hole of the other end. One spacer on each side. That sets the gap C.
6. Bolt the hub to your mast through the center hole. Zip-tie the coax to the two slots beside it. The driven side points where you want to talk.

## Tune it

Check SWR at 50.3 MHz. Trim the driven tails (B) a little at a time, both sides the same. Leave the reflector alone. The gap C matters most, so keep the spacers tight.
