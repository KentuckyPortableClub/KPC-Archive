# KPC Linked Dipole: 15 / 20 / 30 / 40 m

![parts](parts.png)

One wire antenna for four bands. Close the links to go lower in frequency, open them to go higher. No tuner needed.

## What to print

| File | How many | Walls | Infill |
|---|---|---|---|
| center_insulator.stl | 1 | 4 | 40% |
| link_15m.stl | 2 | 4 | 60% |
| link_20m.stl | 2 | 4 | 60% |
| link_30m.stl | 2 | 4 | 60% |
| end_insulator.stl | 2 | 4 | 60% |
| coax_choke_card.stl | 1 | 3 | 20% |
| A winder from [wire winders](../wire-winders/) (medium or large) | 1 | 4 | 20% |

**Print settings (any slicer):** PETG, 0.2 mm layers, nozzle 240 °C (245 first layer), bed 80 °C. Print flat as they load. No supports, no brim. Fan 30 to 50%, off for the first 3 layers.

## What to buy

- About 70 ft of wire, 18 to 22 AWG (stranded copper or copper-clad steel)
- 1 BNC bulkhead jack (3/8" panel hole, the solder-cup kind)
- 14 binding posts, 4 mm banana type (2 for the center, 2 on each of the 6 links)
- 6 dual banana plugs (3/4" spacing), one for each link, used as shorting plugs. A short wire with two banana plugs works too.
- 25 ft of RG-316 coax with BNC ends
- Rope for the ends and the center

## Wire lengths (each side, cut both sides the same)

Cut each piece **6 inches long**. The extra goes through the strain-relief holes and onto the posts.

| Piece | Goes from | Length | Band when the links before it are closed |
|---|---|---|---|
| 1 | Center to 15m link | 11 ft 1 in | 15 m |
| 2 | 15m link to 20m link | 5 ft 5 in | 20 m |
| 3 | 20m link to 30m link | 6 ft 7 in | 30 m |
| 4 | 30m link to end insulator | 9 ft 8 in | 40 m |

Total is about 66 ft end to end on 40 m.

## Build it

1. **Center:** mount the BNC jack in the big hole and the two binding posts beside it. Solder a short wire from the BNC center pin to one post, and from the BNC shell (solder lug) to the other.
2. **Wires on:** weave each wire up and down through the three small holes, then wrap it around its binding post and tighten. The holes take the pull so the posts don't.
3. **Links:** do the same on each link. Wire from the center side goes on one post, the next piece on the other post.
4. **Ends:** tie piece 4 through the small holes of each end insulator. Tie your rope through the big hole.
5. **Choke:** wind about 12 turns of the RG-316 around the choke card through the notches, near the center. Zip-tie it through the slots. A clip-on ferrite (mix 31) on the coax at the center works even better.

## Change bands

- **15 m:** all links open (plugs out)
- **20 m:** close the 15m links (plug in, both sides)
- **30 m:** close the 15m and 20m links
- **40 m:** close all links

Always set both sides the same.

## Tune it

Tune in order: 15, then 20, then 30, then 40. Each band only trims its own piece.

1. Links open. Check SWR on 15 m. Low point below the band? Shorten piece 1 a little on both sides.
2. Close the 15m links. Tune 20 m by trimming piece 2.
3. Close the 20m links. Tune 30 m with piece 3.
4. Close the 30m links. Tune 40 m with piece 4.

Trim an inch at a time on the long pieces, half an inch on the short ones. Fold the wire back instead of cutting while you test.

KPC is an independent ham radio club, not part of Parks on the Air®, SOTA or WWFF.
