# Orion Nebula (M42), core — our Hubble colour composite

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file `orion-hubble-layers.zip` (431 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

One master: the **Huygens region**, the bright core of the Orion Nebula round the Trapezium, with the Orion Bar and the Dark Bay. It is not the whole nebula: the video shows the whole on the published image heic0601a and pushes in to this core (decided 2026-11-29 from the Orion pilot in `../../tests/star-forming/README.md`). The master is a mosaic of 16 pointings, joined by `../../tools/mosaic_orion_core.py` (a copy of the Lagoon's `mosaic_lagoon.py`) and coloured by `../../tools/combine_orion_core.py`: the wide-filter method of `../../tests/broadband/` with H-α as a gas layer, and the Lagoon's contrast controls (workflow: `../../README.md`). Each filter has one display colour, in wavelength order; all colour comes from adding the exposures. Processing: Mind Margins, 2026-11-29. Built for chapter 1 of the star-forming nebulae video. Master approved by the user on 2026-11-29 (the "medium" look of three strengths shown).

## `hubble-acs-5-filters-core.png`

- **Size:** 7,088 × 7,124 px, 0.05005″/px (5.91′ × 5.94′), north up.
- **Where it sits in heic0601a:** the grid is a window of heic0601a's own frame at exactly half its pixel size. Our master pixel (c, r) (x right, y down) is heic0601a's pixel (5988 + c/2, 6702 + r/2), **as heic0601a's page gives its frame** (centre 05 35 09.73 −05 24 50.32, 30.03′ × 30.03′, north up). The published picture itself sits a little off that frame. Measured by correlation in four parts of the window, our features lie +5.8 px right and +6.1 px down of the published ones (heic0601a pixels; spread about ±1 px), and the stars θ¹ Ori C, θ¹ Ori D and θ² Ori A sit 1 to 5 px up and left of where the page's frame puts them. Our grid follows the archive's Gaia-fitted astrometry (`FIT_SVM_GAIAeDR3`). **To overlay the master on heic0601a**, place master pixel (c, r) on heic0601a pixel (5982.2 + c/2, 6695.9 + r/2), i.e. at half scale with its top left corner at heic0601a (5982.2, 6695.9).
- **File:** 47.5 MB, under `publish.py`'s 95 MB line: no reduced copy needed.
- **Data:** Hubble Space Telescope, ACS/WFC, programme 10246 (PI Massimo Robberto), the HST Treasury Program on the Orion Nebula. 16 of its 104 visits per filter: 0a 0b 0c 0d 08 09 18 19 1a 1b 1c 54 55 56 57 58, the ones whose footprints touch a 6′ × 6′ box centred 0.5′ east and 0.5′ south of θ¹ Ori C. Observed 2004-10-12 to 2005-04-10 (visits 54 to 58 in October 2004, the others in April 2005). **One exposure per visit** per filter. Drizzled visit files from MAST (HAP-SVM): `hst_10246_<visit>_acs_wfc_<filter>_j93k<visit>_drc.fits`, 80 files, 23.03 GB, fetched with `../../tools/fetch_ranged.py`. Programme, PI, visits, dates, exposures and footprints were read from MAST (TAP service, `dbo.ObsPointing`) and the file headers on 2026-11-29.
- **Filters and colours:**

| Filter | Light | Exposure per visit | Display colour |
|---|---|---|---|
| F435W | B, 433 nm: starlight, and the gas's blue light | 420 s | blue |
| F555W | V, 536 nm: starlight, and the gas's [O III] 495.9/500.7 nm and H-β | 385 s | teal |
| F658N | narrow, 658.4 nm: H-α 656.3 nm **and** [N II] 654.8/658.3 nm (the filter, about 8.7 nm wide, passes both) | 340 s (one visit 270 s) | orange-red, as the gas layer |
| F775W | i, 769 nm: starlight and red gas lines | 385 s | red |
| F850LP | z, 904 nm: starlight and near-infrared gas lines | 385 s | deep red |

  What F658N passes was checked on 2026-11-29 in papers citing the ACS Instrument Handbook (§5.1), not in the handbook itself: [Hubble Deep Hydrogen Alpha project, arXiv:2312.06345](https://arxiv.org/pdf/2312.06345) and an ACS study of the Orion Nebula, [arXiv:astro-ph/0410170](https://arxiv.org/pdf/astro-ph/0410170). In the video, "H-alpha" for this layer means hydrogen with the nitrogen line beside it.

- **Made with:**
  1. `python -I tools/fetch_ranged.py objects/orion/hubble/src-images <name>=mast:HST/product/<name> ...` for the 80 files (about 75 min at 290 to 430 MB/min). The published JPG comes from `https://esahubble.org/media/archives/images/large/heic0601a.jpg` (the full 18,000 px, 44.5 MB).
  2. `python -I tools/mosaic_orion_core.py objects/orion/hubble/src-images objects/orion/hubble/out` (about 45 min with the registration; under 12 GB): registration on stars, zero level per visit and detector quarter, cosmic rays between visits, saturated pixels of one visit replaced by another visit's measurement, feathered joins. Writes `out/mosaic-<filter>.fits` (with a `SAT` extension: saturated in every visit).
  3. `python -I tools/combine_orion_core.py objects/orion/hubble/src-images objects/orion/hubble/out --layers` (about 5 min the first time; `--reuse` under 3 min, `--reclean` redoes only the saturated stars; `--bin 4` previews in seconds). The default look is "medium", the approved one. At least 20 GB of memory was free for every full run.
- **Layers:** `hubble/out/layers/`: one 16-bit grey PNG per wide filter, the F658N gas layer (`…-f658n-gas.png`), and `layers.json` in the engine's form (`prep_layers.py --form webb` reads it as it is; tested). Layer × colour × level, summed, then saturation and the soft shoulder, rebuild the master to within 0.097% on average; 0.11% of pixels differ by more than 5 of 255, nearly all of them clipped whites (a layer holds nothing above 1, the master does). There is no separate star layer: the stars' colours come from the wide filters themselves.
  - **For the H-α moment:** `…-f658n-alone.png` is F658N on its own, stars included, with its own stretch and no tone steps. It is not part of the colour image (that uses the gas layer, with the starlight taken out). Its frame, size and alignment are the master's. No join, streak or seam shows in it; the Trapezium stars appear as flat light-grey discs.
- **What this object needed beyond the Lagoon's method:**
  - **One exposure per visit** (the pilot assumed two): cosmic rays are rejected only where visits overlap (98.6% of the mosaic grid is covered by two or more), and by comparing filters elsewhere.
  - **The archive files are not sky-subtracted.** Checked on an overlap: the pipeline's sky (`MDRIZSKY`) differs by 3.64 e/s between two visits, the data by −0.15 e/s. Nothing is added back (`ORION_SKYBACK` stays off).
  - **Resampling:** `reproject_interp` put stars about 0.5 px from their mapped position on this grid; one affine map per visit (scipy `affine_transform`) puts them within 0.1 px and is 3.5 times faster.
  - **Registration:** files disagreed by up to 46 mas (0.9 px); after the fit 6.7 mas median (0.13 px). Join levels after the zero-level fit: 0.011 to 0.067 e/s rms (F658N, the brightest, the largest).
  - **Saturation:** ACS saturates at about 0.7 of the files' flat top (235 to 280 e/s); everything above 0.7 counts as saturated. Both epochs bleed along the same line on the sky (position angle ~97.5°; rolls 97.8° and −82.2°), so the streaks are saturated in every visit. In a frame sheared by 7.5° the streaks run along the rows: they are found as long thin lines against the median of the 15 rows round them and filled from the gas just above and below, smoothed along the streak (no colour stripes). Star centres come from F658N, which saturates and bleeds least.
  - **The Trapezium** (θ¹ Ori A, B, C, D) and θ² Ori A are about 10 magnitudes past saturation: cores of 30 to 67 px radius. Inside 2.2 × core radius + 20 px, each filter is replaced by the star's own measured radial profile (median at each distance, falling outward, smoothed), its core continued inward by one shape for every filter (so the core keeps its rim's colour), blended into the data over half that radius. Smaller saturated stars get their core from the filter's star image scaled to their unsaturated rim.
  - **Dark holes:** a pixel or two far below the 5 px median in several filters at once (bad detector pixels of a visit that alone covers them) are replaced by the median.
  - **Colour:** the wide-filter method's physical balance (a 5,772 K black body white) and one stretch on the brightness. F658N's gas layer has its own stretch and level (soft 0.05, level 1.0). F555W is teal rather than green: red and green made the core yellow, red and teal make it cream.
  - **Contrast:** range compression and local contrast are measured on the brightness clipped at 2.5, so a star's glow does not darken a ring round it.
- **Published image of the same data, for comparison:** ESA/Hubble `heic0601a`, "Hubble's sharpest view of the Orion Nebula" (18,000 × 18,000 px, 30.03′ × 30.03′, north up; credit NASA, ESA, M. Robberto (Space Telescope Science Institute/ESA) and the Hubble Space Telescope Orion Treasury Project Team). Its page lists B 435, V 555, H-α 658, I 775 and Z 850 nm (ACS), with no colours, and adds "additional observational data from the WFI instrument on the ESO/MPG 2.2-metre telescope". Review sheets: `hubble/out/review/` (the three strengths beside the published window, full-resolution crops beside the published image enlarged 2×), 1.5× push-ins in `hubble/out/crops/`.
- **Matches:** the Dark Bay and its dark silhouettes, the Orion Bar and the ridges below it, the dust lane at the right, the bow-shaped arcs and proplyds south-west of the Trapezium, the proplyds near θ² Ori A, the bright core and the Trapezium's four stars in place, feature for feature.
- **Known defects:**
  - **Colour differs from the published image.** Ours is peach to cream in the core and salmon in the outer gas, teal-green at the right where F555W's [O III] is strong; heic0601a is pink with a white core. Pink would need blue added to the gas, which one colour per filter in wavelength order does not give.
  - **The Trapezium and θ² Ori A** are round glows with a fairly hard white edge and no diffraction spikes inside the glow. heic0601a shows soft white-blue glows with spikes (it uses ground-based WFI data there). Ours are warmer white: the rim they take their colour from is partly gas.
  - **Filled streak bands:** soft, featureless horizontal bands up to about 100 px tall beside the Trapezium and θ² Ori A, where the bleed rows were saturated in every visit and nothing was measured. They show in a 1.5× push-in on the Trapezium, not in the whole view.
  - **Clipping (medium):** all channels white 0.08% of pixels (the glows); a channel at 255 in 2.0% (the bright core); black (every channel ≤ 8) 6.2%, mostly in the Dark Bay, where heic0601a keeps faint brown structure.
  - **Grain** shows at 1.5× in the bright mid-tones, not in the whole view.
  - The frame trims 0.4% of the box that no visit covers; no frame edge shows.
- **On screen:** whole frame at 0.30 frame px per master px (height-limited, 2,160 / 7,124). 1.5× push-ins hold on the Orion Bar, the Dark Bay and the proplyds. **A push-in into the Trapezium should hand over to heic0601a before 1.5×**: the glows' hard edge and the filled streak bands show there.
- **Worth a camera move** (master pixels, x right, y down; positions from MAST's name lookup of SIMBAD, through the mosaic's coordinates):
  - the Trapezium: θ¹ Ori C (4013, 2849), θ¹ Ori A (4204, 2677), θ¹ Ori B (4112, 2526), θ¹ Ori D (3777, 2722);
  - the Orion Bar and the ridges below it, about (4890, 5670);
  - θ² Ori A (2093, 4745), with the bright-rimmed ridge just east of it at about (2290, 4950) and a proplyd at about (1640, 4400);
  - the bow-shaped arcs and proplyds south-west of the Trapezium, about (4150, 3300);
  - the Dark Bay with its silhouettes, about (1550, 1600);
  - the dust lane at the right, about (5260, 4780).

## Credit line

- **Short:** `Data: NASA/ESA Hubble Space Telescope, programme 10246 (PI M. Robberto), from MAST/STScI. Processing: Mind Margins.`
- **Long:** "Based on observations made with the NASA/ESA Hubble Space Telescope, obtained from the Mikulski Archive for Space Telescopes at the Space Telescope Science Institute, which is operated by the Association of Universities for Research in Astronomy, Inc., under NASA contract NAS5–26555. These observations are associated with program 10246. Colour composite and processing: Mind Margins."
- The published image used for the whole nebula, heic0601a, is credited separately as its page gives it (above).

## Not committed

`hubble/src-images/` (23.03 GB, and the published JPG) and `hubble/out/`: the mosaics (`mosaic-*.fits`), the caches, the layers, the three strengths, the review sheets, the test mosaic and the run logs.
