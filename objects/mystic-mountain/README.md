# Mystic Mountain (HH 901 / HH 902, Carina Nebula) — our Hubble colour composite

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble-ir):** release file `mystic-mountain-hubble-ir-layers.zip` (141 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.
- **Filter layers (hubble):** release file `mystic-mountain-hubble-layers.zip` (201 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

Two masters, both built from public Hubble exposures: the visible view below, and an infrared view of the same frame for a dissolve (see "`hubble-ir-3-filters-mosaic.png`" further down). The visible master is a mosaic of 4 pointings (a 2 × 2 pattern), joined by `../../tools/mosaic_mystic.py` (a copy of the Bubble's `mosaic_bubble.py`; method in [../little-dumbbell/MOSAICS.md](../little-dumbbell/MOSAICS.md)), and coloured by `../../tools/combine_mystic.py` (a copy of `combine_bubble.py`; workflow: `../../README.md`). Each filter has one display colour, in wavelength order; all colour comes from adding the exposures. Processing: Mind Margins, 2026-11-28. For the star-forming nebulae video. Master approved by the user on 2026-11-28 (the "strong" contrast of three shown).

## `hubble-3-filters-mosaic.png`

- **Size:** 7,216 × 7,080 px, 0.0396″/px (4.76′ × 4.67′): the rectangle every filter covers. **Orientation:** that of the published image, north 165.5° left of vertical, so the pillar stands upright.
- **File:** 77.0 MB, under `publish.py`'s 95 MB line: no reduced copy needed.
- **Data:** Hubble Space Telescope, WFC3/UVIS, programme 12050 (PI Mario Livio), observed 2010-02-01 and 2010-02-02. Four visits (11 to 14), each with 3 exposures per filter. Drizzled visit files from MAST: `hst_12050_<visit>_wfc3_uvis_<filter>_ibdz<visit>_drc.fits`, 12 files, 4.31 GB. Programme, PI, dates and exposure times were read from MAST (TAP service) and the file headers on 2026-11-28. The headers' astrometry is fitted to Gaia (`FIT_SVM_GAIAeDR3`).
- **Filters and colours:**

| Filter | Light | Exposure per visit | Display colour |
|---|---|---|---|
| F502N | oxygen, [O III] 500.7 nm | 3,300 s | blue |
| F657N | hydrogen and nitrogen, H-α + [N II] 656 nm | 2,400 s | yellow-green |
| F673N | sulphur, [S II] 671.6 / 673.1 nm | 2,700 s | red |

  Stars are a separate white layer: no starlight filter was taken, as for the Bubble.

- **Made with** (from the `composites-lab` root):
  1. the files were fetched by the bulk download (`tools/bulk_fetch.py`, `research/download-log.md`), 2026-11-27 and 28;
  2. `python -I tools/mosaic_mystic.py objects/mystic-mountain/hubble/src-images objects/mystic-mountain/hubble/out` (about 12 min for the 3 filters, including registration): registration on stars, zero level per exposure and detector quarter, cosmic rays between visits, feathered joins. Writes `out/mosaic-<filter>.fits`;
  3. `python -I tools/combine_mystic.py objects/mystic-mountain/hubble/src-images objects/mystic-mountain/hubble/out --look strong --layers`. Peak memory was not measured; the Bubble's similar run needed 10 to 13 GB. With `--reuse` (stage-1 cache) a look takes about 4.5 min. `--bin 4` makes a quarter-size preview for tuning.
- **Layers:** `hubble/out/layers/`: one 16-bit grey PNG per filter, the white star layer, and `layers.json` (colour and level of each, saturation, local contrast). The range compression, local contrast and brightness curve are already in the layers. Layer × colour × level, summed, then saturation and the soft shoulder, rebuild the master to 0.10 % on average. The largest differences, up to 0.12 of the range, are in the brightest pixels, where the layers are capped at 1. The JSON names the master by its build name, `mystic-hubble-ours-strong.png`, which is byte-identical.

## What this object needed

- **The mosaic grid in the published orientation.** The four pointings are about 2.4′ apart, each 2.7′ wide. They overlap in a cross: 83 % of the frame is covered by one visit, 14 % by two, 0.6 % by three or four. In the published orientation the all-filter rectangle is 7,216 × 7,080 px. Aligned with the pointing pattern (3° away) it would be about 7,500 px square. The upright pillar and a pixel-for-pixel comparison were preferred.
- **Registration:** the visits agreed to within 15 mas (0.4 px) before the fit, 1.6 mas median after.
- **Zero levels:** there is little faint sky in the overlaps (one pair of regions in F657N, 7 in F502N, 23 in F673N), so the levels are pinned mostly by the weak pull to zero. No seam shows: crops along every arm of the overlap cross and where the four meet (`hubble/out/crops/joins-strong.jpg`).
- **Sky from the darkest 64-px blocks** (the pilots' rule for frames full of nebula): the dust lanes in the lower half are the black.
- **New: WFC3 filter ghosts.** Six pairs of elliptical rings, about 180 × 110 px. They are out-of-focus reflections of bright stars inside the camera, the same shape in every pair and the same place in every filter, and strongest in F673N. Each ring is also speckled: it moves slightly between the 3 dithered exposures, and the archive's rejection removed it pixel by pixel. `combine_mystic.py` (`GHOSTS`):
  - fits each ring's centre, axis ratio and angle once, in F673N;
  - models it in every filter as its median excess over the smooth nebula, by elliptical radius and 8 sectors, separately for pixels made from 1, 2 or 3 exposures;
  - subtracts that model, then fills the dark speckles left along the ring from a 7-px median.
  - Where the ring is still clearly grainier than its surroundings after that (F673N, the pairs centred at master pixels about (1,405, 2,160) and (5,045, 5,135)), the rings are treated as a gap and filled smoothly from around them, as detector gaps are.
  - The star layer comes from F502N and F657N, so stars inside a filled ring stay.
- **Contrast** (`LOOKS["strong"]`), for strong depth without a colour grade:
  - hard stretches on F657N and F673N (black points at their 35th and 30th percentiles), so warm colour shows only on the bright rims and the glow behind the pillar, and the blue cavity stays blue;
  - a soft stretch on F502N (black point at its 20th percentile);
  - a brightness curve (exponent 2.0, the same factor for every filter, so hue is kept), range compression 1.3, saturation 1.8 and local contrast 0.8.

## Comparison

- **Published image of the same data:** ESA/Hubble `heic1007a`, "Hubble captures view of 'Mystic Mountain'", released 2010-04-23. 2,104 × 1,937 px, 1.39′ × 1.28′, the same 0.0396″/px, north 165.5° left of vertical, centre 10 44 02.38 −59 30 29.55. Credit: NASA, ESA, M. Livio and the Hubble 20th Anniversary Team (STScI). Its page lists OIII 502 nm, H-alpha + NII 657 nm and SII 673 nm, coloured blue, green and red. It is a cut around the two pillars; in our master its centre is at (3,397, 2,252). Read on 2026-11-28.
- Every run writes `hubble/out/<name>-compare-ours-left-published-right.jpg`, `<name>-whole-with-published-frame.jpg`, and `crops/` (details against the published cut, crops of our own frame, 1.5× push-ins). The sheets shown to the user are in `hubble/out/show/`.
- **Matches:** both pillars, the HH 901 jet with its bow shocks at the top of the right pillar, the HH 902 jet and its knots at the left pillar's tip, the small dark globules to the right, the stars, feature for feature. Ours is slightly sharper at full size.
- **Differs:**
  - Our colours are less saturated. The glow behind the pillars is tan where the published one is orange-red, and the bright rims are not cyan.
  - The published image is smoother: ours is grainier in the blue sky.
  - The published frame is 1.39′ wide; ours is 4.8′ and also shows the cavity, the ridge to the right and the dust below.

## Known defects

- **Grain in the blue sky** (F502N): visible at full size and in a 1.5× push-in, not in the whole view.
- **Clipped whites:** 0.26 % of pixels have a channel at 255, mostly star cores. One blown patch of about 80 px sits at the bright knot by the lower pillar's tip, about (3,520, 3,480). The HH 901 jet knots are close to white.
- **Crushed blacks:** the dust lanes in the lower half are black: 32 % of pixels are at brightness 3 of 255 or less. Their faint glow is not shown. This is the chosen depth.
- **Where the ghost pair at (1,405, 2,160) was removed, it still shows at full size,** left of the pillars: a smooth, slightly bluer double ellipse, about 400 × 250 px, with faint dark edges (`hubble/out/crops/ghost-patches-strong.jpg`). F673N was filled smoothly there, so the red mottle of the sky is missing, and the modelled F502N and F657N rings leave faint outlines. At the whole-frame scale it is about 120 × 80 frame px and faint. **Keep push-ins away from it.** The second filled pair, at (5,045, 5,135), sits in dark sky and is barely visible.
- **Faint ghost residue:** at the other four pairs, where the rings were modelled, not filled, a faint mottle remains in a hard stretch of a single filter. Not seen in the colour crops.
- **Long straight pink lines** through the lower pillar's area (for example near (3,200, 3,300)): diffraction spikes of bright stars, real light, left in.
- **Small orange crescents beside some bright stars** on the dark sky: probably a small filter ghost in F673N. Not removed.
- **Saturated stars:** none bleeds widely (all saturated patches are 6 px wide or less), so no profile rebuild was needed.

## On screen

- **Whole frame:** 0.31 frame px per master px (height-limited).
- **Push-ins:** 1.5× push-ins hold (`hubble/out/crops/mystic-hubble-ours-strong-pushin-1.5x-*.jpg`, `show/4-strong-pushin-4k.jpg`).
- **Worth a camera move** (master pixels, x right, y down):
  - the two pillars, centre of the published view, about (3,400, 2,250);
  - the HH 901 jet and its bow shocks at the top of the right pillar, about (3,820, 1,480);
  - the HH 902 jet at the left pillar's tip, about (2,980, 2,000);
  - the lower pillar and its bright knot, about (3,520, 3,480);
  - the bright ridge running to the right of the pillars, about (4,600 to 5,400, 2,650 to 2,830);
  - the dust lanes of the lower half, about (3,000, 5,600).

## `hubble-ir-3-filters-mosaic.png` — the infrared view

A second master, for the dissolve from visible to near-infrared (chapter 2, script part ch02b ¶4): the pillar turns see-through and iron gas traces the jets. Approved by the user on 2026-11-28 (the "strongest" contrast of three shown).

- **Size and grid:** 7,216 × 7,080 px, **exactly the visible master's frame, centre and orientation,** so the two line up pixel for pixel.
  - The infrared was mosaicked and coloured on its own grid, 2,224 × 2,180 px at 0.1288″/px. That is close to WFC3/IR's own 0.128″, with each pixel exactly 3.25 master pixels and the top-left corner on the master's.
  - The colour image, each layer and the coverage map were then enlarged by exactly 3.25 (Lanczos, plain resampling; no AI upscaling, no re-drizzling) and cut to 7,216 × 7,080.
  - At full size it is therefore 3.25 times softer than the visible master.
- **File:** 31.4 MB.
- **Coverage: 75.1 % of the frame.** Outside it the image is black, and the coverage layer (`hubble-ir/out/layers/mystic-ir-ours-strongest-coverage.png`) is 0 there, for blending to the visible view in the dissolve.
  - The largest fully covered rectangle is x 1,144–6,782, y 706–6,292 (5,638 × 5,586 px).
  - The largest fully covered 16:9 frame is 6,151 × 3,460 px, centred about (3,620, 2,470), which includes both pillars and both jets.
  - The lower-left corner is uncovered because visit 24 failed (below).
- **Data:** Hubble Space Telescope, WFC3/IR, programme 12050 (PI Mario Livio), visits 21, 22, 23 and 25, observed 2010-02-02, 2010-02-06 and 2010-03-07. 4 exposures per visit per filter. Drizzled visit files `hst_12050_<visit>_wfc3_ir_<filter>_ibdz<visit>_drz.fits`, 12 files used (0.27 GB). Read from the file headers on 2026-11-28.
  - **Visit 24 (2010-02-07) failed and is left out.** It has no sharp stars anywhere and smeared streaks across the field, though its header says fine lock. Its astrometry was fitted to HSC, not Gaia, and it matched no stars in the other visits.
  - Visit 25, a month later under the target name `HH901-COPY` and turned 12°, is its repeat.
- **Filters and colours:**

| Filter | Light | Exposure per visit | Display colour |
|---|---|---|---|
| F126N | iron, [Fe II] 1.257 µm | 2,797 s | blue |
| F128N | hydrogen, Paschen-β 1.282 µm | 2,797 s | green |
| F164N | iron, [Fe II] 1.644 µm | 3,197 s | red |

  Stars are a separate white layer, as in the visible master. The two iron filters trace the jets' shocks; Paschen-β traces the ionised gas everywhere, so it gets a hard stretch (colour only where it is bright).

- **Made with** (from the `composites-lab` root):
  1. `python -I tools/mosaic_mystic_ir.py objects/mystic-mountain/hubble/src-images objects/mystic-mountain/hubble-ir/out objects/mystic-mountain/hubble/out/mosaic-f502n.fits` (a few minutes). It takes the visible mosaic's grid and enlarges the pixels 3.25 times. Registration on stars: 2 mas median residual. One zero level per exposure, since WFC3/IR has one detector, matched where the signal is under 15 times the noise.
  2. `python -I tools/combine_mystic_ir.py objects/mystic-mountain/hubble/src-images objects/mystic-mountain/hubble-ir/out --look strongest --layers` (a few minutes).
  3. `python -I tools/compare_mystic_ir.py objects/mystic-mountain/hubble/src-images objects/mystic-mountain/hubble-3-filters-mosaic.png objects/mystic-mountain/hubble-ir/out/mystic-ir-ours-strongest.png objects/mystic-mountain/hubble-ir/out/compare strongest`: the comparison with heic1007b and the dissolve crops.
- **Layers:** `hubble-ir/out/layers/`: one 16-bit grey PNG per filter, the white star layer and the coverage map, all 7,216 × 7,080 on the master's grid, and `layers.json`.
  - They rebuild the master to 0.13 % on average.
  - A few pixels at bright star cores differ by up to 0.57, because the master is enlarged after the saturation and soft shoulder while the layers are enlarged before.
  - The JSON names the master by its build name, `mystic-ir-ours-strongest.png`, which is byte-identical.
- **What the infrared needed beyond the visible build:**
  - **A star is sharp in all three filters** (`STAR_MIN_FILTERS = 3`): the jet knots are sharp in both iron filters and were otherwise turned into white discs.
  - **Fainter and smaller star seeds** (`STAR_MIN_PEAK`, `STAR_MIN_SIZE`): infrared stars are a few pixels wide, and missed faint stars kept the magenta of the uneven stretches.
  - **The range compression and local contrast ignore the uncovered area** (`blur`): otherwise they lift a bright fringe along every frame edge.
  - **10 IR pixels trimmed inside every frame edge.**
  - No ring ghosts were found in WFC3/IR.
- **Published image of the same data:** ESA/Hubble `heic1007b`, "Comparison views of 'Mystic Mountain'", released 2010-04-23. A 3,000 × 2,105 px collage, visible left and infrared right. Credit: NASA, ESA, M. Livio and the Hubble 20th Anniversary Team (STScI). Its page lists FeII 1.64 µm, Pa-beta 1.28 µm and FeII 1.26 µm, in "representative colours", not named. Its page gives no coordinates or field. Downloaded with the user's approval on 2026-11-28 (`hubble/src-images/heic1007b-published.jpg`, 1.8 MB).
  - Its visible panel was placed on our visible master by correlation: 0.555 panel px per master px, covering master x 2,408–4,952, y 1,176–4,699. The infrared panel has the same geometry.
- **Matches:** the pillars turning see-through, the rims, the HH 901 jet and bow shock, the HH 902 jet, the lower pillar, the dark globules and the stars, feature for feature (`hubble-ir/out/compare/`, `hubble-ir/out/show/`).
- **Differs:** the published infrared gives the stars orange colours and the nebula blue. Ours keeps one colour per filter in wavelength order, with white stars, so the nebula is grey-teal with violet in the faint parts.
- **Known defects:**
  - **Softer than the visible master** at full size: the infrared pixels are 3.25 times larger.
  - **Stars are soft white discs** and dominate the lower half.
  - **One knot of the HH 902 jet** keeps a small white disc with a ring, at about (3,020, 2,050). It is star-like in all three filters, so it may be a star on the jet.
  - **A faint lighter strip** where visit 22 extends past visit 25, near the left frame edge at about x 330–450, y 3,550–3,970. Zero-level steps between visits are about 0.01 e/s, under the noise of one pixel.
  - **A few magenta stars at the bottom frame edge.**
  - **Clipped whites:** 0.70 % of covered pixels, all star cores. 19 % of covered pixels are near black, in the dust below.
- **On screen:** the dissolve from the visible master holds at the push-ins up to 1.5× on the pillars (`hubble-ir/out/show/4-dissolve-pushin.jpg`, `5-ir-strong-pushin-4k.jpg`). It is softer there than the visible view. Keep the infrared framing inside the covered area above.
- **Credit line:** `Data: NASA/ESA Hubble Space Telescope, programme 12050 (PI M. Livio), from MAST/STScI. Processing: Mind Margins.` This is the same programme as the visible master; the long form below covers both.

## Other data of the same pillar (not built)

- **Webb NIRCam, programme 5408 (PI Megan Reiter), 2025.** Filters F162M, F164N (both behind F150W2), F444W and F470N. Two fields of this pillar:
  - observation 26, target HH-901, 2025-07-23: a 6.2′ × 5.3′ field around the pillar, 2,512 s in F164N and F470N, 773 s in F162M and F444W;
  - observation 25, target HH-902, 2025-07-21: a 14.5′ × 13.0′ mosaic, 15,074 s in F164N and F470N.
  - The infrared shows the jets in [Fe II] (F164N) and the dust's warm glow. Footprints from MAST on 2026-11-28; not downloaded.
  - Build it only if the user asks.

## Credit line

- **Short:** `Data: NASA/ESA Hubble Space Telescope, programme 12050 (PI M. Livio), from MAST/STScI. Processing: Mind Margins.`
- **Long:** "Based on observations made with the NASA/ESA Hubble Space Telescope, obtained from the Mikulski Archive for Space Telescopes at the Space Telescope Science Institute, which is operated by the Association of Universities for Research in Astronomy, Inc., under NASA contract NAS5–26555. These observations are associated with program 12050. Colour composite and processing: Mind Margins."

## Not committed

- `hubble/src-images/` (4.4 GB): the visible and infrared files and both published images.
- `hubble/out/` (3.3 GB): the mosaics (`mosaic-*.fits`, 2.3 GB), the cache, the layers (200 MB), the three looks, the comparison sheets and the run logs.
- `hubble-ir/out/` (0.6 GB): the infrared mosaics, the cache, the layers (141 MB), the three looks and the comparison sheets.
