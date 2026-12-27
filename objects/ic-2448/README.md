# IC 2448 · DS-198

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ic-2448-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.57.0/ic-2448-hubble-layers.zip) (4 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a measured-only control.

Hubble WFPC2 programme 11122 visit 03, 5 January 2008. The 556 × 556 px RGB16 image uses 320 s [O III] F502N, 200 s Hα F656N and 1200 s [N II] F658N archive drizzle products. North up, east left, 0.04554 arcsec per pixel. The three science layers, four masks, preview and both controls have the same dimensions.

The independent [MAST Hubble archive preview](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_8390_14_wfpc2_pc_f502n_u5hc14_drz.jpg) shows only [O III] from programme 8390 visit 14. Credit NASA/ESA Hubble, STScI/MAST. Its central crop is a morphology comparison. The archive display saturates the inner shell. No archive JPEG pixel enters the composite.

Each exposure was registered to the central star by a local centroid on the north-up grid. The three measured centres span 2.31 px horizontally and 0.87 px vertically. The display uses coverage-weighted interpolation, median rejection of isolated outliers and stronger smoothing for faint [N II] than for [O III]. Per-band percentile normalization and asinh stretches map [O III] to cyan, Hα to red and green and [N II] to red and bright highlights. The faint sky is attenuated according to [O III] support above the noise. Local contrast emphasizes the inner shell. Colours are illustrative and cannot be used to measure abundance or line ratios.

Two compact positive excursions in the outer shell were isolated to individual filters. The display limits these 52 samples to the local mean of surrounding measurements within the same filter. single-band-spikes.png marks those samples before smoothing. The unrepaired control omits this specific correction. Each white-valid filter mask identifies actual coverage. A single position lacks [N II], where filtering uses neighbouring signal. The measured-only control excludes that position. Low-level colour noise remains around the outer rim.

Run from repository root with the archived science inputs and the comparison JPEG in hubble/src-images.

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week2_pair19.py 198 --raw
    ..\.venv-composites\Scripts\python.exe -I tools/combine_week2_pair19.py 198 --export
