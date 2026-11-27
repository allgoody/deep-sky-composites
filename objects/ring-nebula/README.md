# Ring Nebula (M57) — our colour composites

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file `ring-nebula-hubble-layers.zip` (31 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.
- **Filter layers (webb):** release file `ring-nebula-webb-layers.zip` (87 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

Two approved masters, built from public archive exposures with the scripts in `../../tools/` (workflow: `../../README.md`). Each filter has one display colour, in wavelength order; all colour comes from adding the exposures. Processing: ours, 2026-11-26.

To use one in an episode, copy the PNG into the episode's `src-images/` and put the details below into the research sheet and `description.md`.

## `hubble-5-filters.png`

- **Size:** 3400×3400 px, 0.04"/px (136" across), north up.
- **Data:** Hubble Space Telescope, WFC3/UVIS, programme 12309 (PI C. R. O'Dell), observed September 2011. Drizzled visit files from MAST, `hst_12309_01_wfc3_uvis_<filter>_ibh601_drc.fits`.
- **Filters and colours:**

| Filter | Light | Display colour |
|---|---|---|
| F469N | helium, He II 468.6 nm | blue |
| F502N | oxygen, [O III] 500.7 nm | teal |
| F547M | starlight, continuum near 545 nm | yellow-green |
| F658N | nitrogen, [N II] 658.3 nm | orange-red |
| F673N | sulphur, [S II] near 672 nm | deep red |

- **Made with:** `python -I tools/combine.py objects/ring-nebula/hubble/src-images objects/ring-nebula/hubble/out --filters 5`
- **Published image of the same data, for comparison:** ESA/Hubble `heic1310a`.
- **Known defects:** the faintest outer halo is missing; a saturation streak runs through the bright star at the left; field stars are slightly orange; a faint blue patch from F469N sits to the right of the nebula.

## `webb-nircam.png`

- **Size:** 4097×4156 px, 0.0313"/px, on the frame of the published image (north 140.2° clockwise from up).
- **Data:** James Webb Space Telescope, NIRCam, programme 1558 (PI M. J. Barlow), observed in 2022. Level-3 mosaics (`i2d`) from MAST. For F162M and F212N, the 36 level-2.5 exposures (`crf`) behind each mosaic were used as well, to match the detectors' sky levels (below).
- **Filters and colours** (the same assignment as the published image):

| Filter | Light | Display colour |
|---|---|---|
| F162M | 1.62 µm, continuum and hydrogen lines | blue |
| F212N | 2.12 µm, molecular hydrogen | cyan |
| F300M | 3.00 µm, continuum | green |
| F335M | 3.35 µm, PAH (carbon molecules) | red |

- **Made with** (master replaced 2026-11-27; the earlier version is kept in `tests/webb-steps/out/old-master/`, not committed):
  1. `python -I tests/webb-steps/tools/fetch_crf.py objects/ring-nebula/webb/src-images/nircam_<filter>_i2d.fits tests/webb-steps/src-images/<filter>` for F162M and F212N (4.2 GB each).
  2. `python -I tools/match_webb_bg.py objects/ring-nebula/webb/src-images/nircam_<filter>_i2d.fits tests/webb-steps/src-images/<filter> objects/ring-nebula/webb/out/src-matched/nircam_<filter>_i2d.fits` for the same two filters. This takes out each detector exposure's sky level and read-noise bands; see `tests/webb-steps/README.md`.
  3. Copy F300M, F335M and the published JPG into `objects/ring-nebula/webb/out/src-matched/` unchanged, then run `python -I tools/combine_webb.py objects/ring-nebula/webb/out/src-matched objects/ring-nebula/webb/out --layers`.
  The settings in `combine_webb.py` are unchanged. `objects/ring-nebula/webb/out/cache-nircam.npz` now holds the matched data, so `--reuse` rebuilds this master.
- **Published image of the same data, for comparison:** ESA/Webb `weic2320b`.
- **Known defects:** a faint cyan square round the bright star at the bottom edge (about x 2230–2380, y 3940–4150), where only half the dithers overlap. It may be scattered light in F212N and is fainter than before the sky matching. Faint steps remain where few dithers overlap, near the frame edges. Faint blue discs surround the brightest stars. The detector steps in the blue cavity are gone at full size and in a 1.5× push-in (`tests/webb-steps/README.md`). Keep slow push-ins away from the bottom edge.

## Credit line

- **Hubble image, short:** `Data: NASA/ESA Hubble Space Telescope, programme 12309 (PI C. R. O’Dell), from MAST/STScI. Processing: Mind Margins.`
- **Webb image, short:** `Data: NASA/ESA/CSA James Webb Space Telescope, programme 1558 (PI M. J. Barlow), from MAST/STScI. Processing: Mind Margins.`
- **Long forms:** as in `CREDITS.md` of the public repository (`../deep-sky-composites/CREDITS.md` from the workshop), with these programme numbers.

Programme numbers and PIs were read from MAST on 2026-11-26. The wording follows `research/data-terms.md` in the workshop.

## Other versions, not committed

In `hubble/out/` and `webb/out/` (ignored by git): Hubble with 3 and 8 filters, Webb MIRI with 9 filters, and the comparison strips and detail crops. `hubble/src-images/` and `webb/src-images/` hold the downloaded exposures (3.2 GB and 2.2 GB); the fetch scripts download them again if they are missing.
