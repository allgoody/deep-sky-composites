# Lagoon Nebula (M8) — our Hubble colour composite

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file `lagoon-hubble-layers.zip` (125 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

One master, built from public Hubble exposures of the centre of the Lagoon Nebula, around Herschel 36 and the Hourglass. It is a mosaic of 4 pointings (a 2 × 2 pattern), joined by `../../tools/mosaic_lagoon.py` (a copy of the Bubble's `mosaic_bubble.py`) and coloured by `../../tools/combine_lagoon.py` (a copy of `combine_bubble.py`; workflow: `../../README.md`). Each filter has one display colour, in wavelength order; all colour comes from adding the exposures. Processing: Mind Margins, 2026-11-28. Built for chapter 3 of the star-forming nebulae video. Master approved by the user on 2026-11-28 (the "strong" look of three strengths shown).

## `hubble-4-filters-mosaic.png`

- **Size:** 4,820 × 6,080 px, 0.0396″/px (3.18′ × 4.02′). The frame of the published image heic1808a: north 45.1° right of vertical, centre 18 03 39.42 −24 22 49.77.
- **File:** 40.9 MB, under `publish.py`'s 95 MB line: no reduced copy needed.
- **Data:** Hubble Space Telescope, WFC3/UVIS, programme 15449 (PI Max Mutchler), target M8, observed 2018-02-12 to 2018-02-15. Four visits (11 to 14), each with 3 exposures per filter. Drizzled visit files from MAST: `hst_15449_<visit>_wfc3_uvis_<filter>_idry<visit>_drc.fits`, 16 files, 7.13 GB, fetched with `../../tools/fetch_ranged.py`. Programme, PI, target, dates and exposures were read from MAST (TAP service) and the file headers on 2026-11-28. The same programme also has WFC3/IR F125W and F160W (the infrared image heic1808b); they are not used here.
- **Filters and colours:**

| Filter | Light | Exposure per visit | Display colour |
|---|---|---|---|
| F502N | oxygen, [O III] 500.7 nm | 3 × 800 s | blue |
| F547M | starlight (medium filter, 547 nm) | 3 × 100 s | the white star layer only |
| F656N | hydrogen, H-α 656.3 nm | 3 × 700 s | yellow-green |
| F658N | nitrogen, [N II] 658.3 nm | 3 × 700 s | red |

  F547M carries almost no gas light (100 s exposures) and is used as in `../ngc-2899/MIXED-FILTERS.md` (approach c): it finds and measures the stars, which become one white layer on top of the gas, and puts no light on the gas.

- **Made with:**
  1. `python -I tools/fetch_ranged.py objects/lagoon/hubble/src-images <name>=mast:HST/product/<name> ...` for the 16 files (about 25 min at 200 to 490 MB/min). The published JPGs come from `https://cdn.esahubble.org/archives/images/large/heic1808a.jpg` (and `heic1808b.jpg`).
  2. `python -I tools/mosaic_lagoon.py objects/lagoon/hubble/src-images objects/lagoon/hubble/out`: registration on stars, zero level per exposure and detector quarter, cosmic rays between visits, feathered joins. Writes `out/mosaic-<filter>.fits`.
  3. `python -I tools/combine_lagoon.py objects/lagoon/hubble/src-images objects/lagoon/hubble/out --look strong --layers` (about 6 min; `--reuse` about 3 to 4 min; `--bin 4` previews in seconds). Peak memory was not measured; at least 20 GB was free for every full run.
- **Layers:** `hubble/out/layers/`: one 16-bit grey PNG per gas filter (F502N, F656N, F658N), the white star layer, and `layers.json` (colour and level of each, saturation; range compression, local contrast and the brightness curve are already in the layers). This is the Bubble's form, which `prep_layers.py --form bubble` reads. The JSON names the master by its build name, `lagoon-hubble-ours-strong.png`, which is byte-identical. Layer × colour × level, summed, plus the stars, then saturation and the soft shoulder, rebuild the master to within 0.085% on average. They differ only in the clipped whites (0.07% of pixels: the Hourglass's two lobes, Herschel 36 and the top star), because a layer holds nothing above 1 and the master does.
- **What this object needed beyond the Bubble's method:**
  - **No faint sky at all.** The nebula is bright from edge to edge (median about 0.6 e/s in H-α). The sky is taken from the darkest 64 px blocks, as for the Bubble. The zero-level fit between visits found almost no faint sky to work on; it does not matter here: the archive's own sky per exposure (`MDRIZSKY`) is under 0.007 e/s, and no join shows.
  - **Registration:** the visits agree to within 10 mas (a quarter pixel); residual after the fit 2.1 mas.
  - **Contrast in a frame full of gas:** each filter gets its own black point (a percentile of its stretched image), a brightness curve deepens the shadows, and H-α and [N II] (which trace the same gas) get a soft and a hard stretch, so [N II] colours only its bright filaments. With a soft [N II] the whole picture turned red-brown.
  - **Saturated stars** (Herschel 36, the bright star at the top, and one in the corner). They bleed along the rows of this grid, as on the Bubble, but are smaller, and the gas around them is far brighter. Changes in `combine_lagoon.py`, each marked "Lagoon" there:
    - every star whose saturated patch is at least 20 px wide is rebuilt from its own radial profile inside 30 px, blended over the next 30 px, core included (the Bubble: 60 px, 60 + 25 px, core kept; that left a flat disc and a lumpy core here);
    - the thresholds for the bleed bar and for saturated clumps are 15 e/s (the Bubble: 5 and 1), because the gas round the Hourglass is brighter than that; clumps only within 45 px (80 px took a real knot 72 px from Herschel 36);
    - the bar's faint tails, and columns the archive left low, are found as a long horizontal line against the median of the 15 rows around it, and filled column by column from the gas just above and below, before the rebuild;
    - points on the diffraction spikes of these stars are not seeded as stars (they were drawn as white blobs along the spikes);
    - large star discs get a soft edge (the corner star had a hard grey rim).
- **Published image of the same data, for comparison:** ESA/Hubble `heic1808a` (4,782 × 6,028 px, 3.19′ × 4.02′, north 45.1° right of vertical; credit NASA, ESA, STScI; its page lists O III 502 nm, H-α 656 nm, N II 658 nm and y 547 nm, with no colours). The infrared view `heic1808b` (same frame; WFC3/IR J and H) is in `hubble/src-images/` too. Review sheets: `hubble/out/review/` (the three strengths beside the published image, the Hourglass at full resolution, 1.5× push-ins, the joins).
- **Matches:** the Hourglass, Herschel 36, the ridge and pillars at the top, the dark streaks below the centre, the globule at the bottom, the small jet with its knot at the left edge, and the colour layout: teal lower left, warm right, red filaments at the top.
- **Known defects:**
  - **The two bright lobes of the Hourglass are clipped to white**, each about 65 × 65 px, at about (1,965, 2,730) and (1,990, 2,900). The published image keeps them yellow. Ours keeps more structure round them.
  - **The Hourglass is peach-white where the published image is yellow,** and the faint [N II] veils (red in the published image, also on the jet's knot) are weak: one colour per filter in wavelength order, with [N II] stretched hard.
  - **Grain** shows in 1.5× push-ins in the mid-tones (the reddish upper right, the streaks), not in the whole view.
  - **Saturated stars:** a faint dark tick a few pixels long about 60 px to the right of Herschel 36 and of the top star (the bleed bar's last trace), visible only zoomed in. The stars are round with their spikes; their glow inside 30 px is the measured radial profile.
  - **The corner star** at the bottom right is cut by the frame edge.
  - **No seam shows anywhere,** including where the four pointings meet (`hubble/out/review/4-joins-full-res-strong.jpg`). 73.5% of the frame is covered by one visit, 24.4% by two.
- **On screen:** whole frame at 0.36 frame px per master px (height-limited). 1.5× push-ins hold.
- **Worth a camera move** (master pixels, x right, y down):
  - the Hourglass and Herschel 36, about (2,140, 2,520) (Herschel 36 itself at (2,312, 2,697));
  - the ridge and pillars at the top, about (2,170, 1,520), with the bright star at (1,821, 862);
  - the dark streaks below the centre, about (2,800, 3,650);
  - the globule at the bottom, about (1,735, 4,805);
  - the jet and its knot near the left edge, from the star at about (370, 2,260) to the knot at (340, 2,360).

## Credit line

- **Short:** `Data: NASA/ESA Hubble Space Telescope, programme 15449 (PI M. Mutchler), from MAST/STScI. Processing: Mind Margins.`
- **Long:** "Based on observations made with the NASA/ESA Hubble Space Telescope, obtained from the Mikulski Archive for Space Telescopes at the Space Telescope Science Institute, which is operated by the Association of Universities for Research in Astronomy, Inc., under NASA contract NAS5–26555. These observations are associated with program 15449. Colour composite and processing: Mind Margins."

## Not committed

`hubble/src-images/` (7.13 GB, and the two published JPGs) and `hubble/out/`: the mosaics (`mosaic-*.fits`, 1.9 GB), the caches, the layers (120 MB), the three strengths, the review sheets and the run logs.
