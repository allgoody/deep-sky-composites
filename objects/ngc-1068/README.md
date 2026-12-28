# NGC 1068 · Messier 77

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-1068-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.69.0/ngc-1068-hubble-layers.zip) (156 MB). 6 grayscale layers, 12 masks, measured-only control, source checksums and processing notes.

DS-418 · Hubble WFC3/UVIS · 3634 × 2924 px · 0.03962 arcsec per pixel · 16-bit RGB PNG

GO 17502, PI David Thilker. Visit 01 supplied F275W, F336W, F438W, F555W and F814W on 16 September 2024. Visit 38 supplied 2020 s of F657N on 11 September 2024. The tangent grid uses native UVIS sampling. The crop removes an uncovered wedge at the left edge and six rows at the bottom.

Blue combines the ultraviolet measurements with F438W. F438W and F555W contribute to green. F814W supplies red. F657N excess above the estimated continuum adds pink to Hα and [N II] regions. The continuum estimate uses an empirical relationship to F555W and F814W brightness within this field. A soft rolloff preserves detail in the bright nucleus. The processing applies no deconvolution.

Flagged positive outliers receive local median corrections. The F555W outlier mask also includes extreme single-band streaks corrected by normalized averaging of nearby measurements. One missing F336W pixel uses same-filter Gaussian interpolation. Some residual artifacts and saturation may remain around the brightest sources.

[Published comparison heic1305a](https://esahubble.org/images/heic1305a/) by NASA, ESA & A. van der Hoeven. That 2013 comparison uses earlier WFPC2 and ACS data and a different filter set. It is scaled and cropped to the reconstructed field.

## Files and reproduction

The measured-only control applies the display stretch without cosmetic correction. Positions missing any filter are black in this control. Each 16-bit grayscale layer shows one aligned band before outlier corrections. White marks unsupported positions in the unsupported masks and the areas considered for same-filter display corrections in the outlier masks. These images are intended for visual interpretation. The comparison JPEG contributes no pixels to the reconstruction.

The workshop's hubble/out folder includes inputs.json with source identifiers and checksums, levels.json with scaling parameters, registration.json with candidate fits and image-dimensions.csv with measured dimensions. Restore the drizzled products, prefetch-provenance.json and official.jpg under hubble/src-images. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_394_399_418.py 418 --stage --force --prepare --level --render --export
