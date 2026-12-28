# NGC 5248

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-5248-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.67.0/ngc-5248-hubble-layers.zip) (238 MB). 6 grayscale layers, 13 masks, measured-only control, source checksums and processing notes.

DS-392 · Hubble WFC3/UVIS · 3773 × 4071 px · 0.03962 arcsec per pixel · 16-bit RGB PNG

The five broad bands come from PHANGS-HST GO 15654, visit 40, PI Janice Lee. GO 17457, visit 16, PI Francesco Belfiore adds a 2320 s F657N exposure from 22 May 2024. The aligned grid omits 24 pixels along the upper and lower boundaries and 4 on each side to avoid poorly sampled detector edges.

F275W, F336W and F438W supply blue. F438W and F555W supply green. F814W supplies red. Excess F657N emission relative to the local F555W and F814W continuum adds pink to the Hα and [N II] regions where the narrow band has coverage. The continuum estimate uses an empirical trend in this field. It is an approximation for display. An asinh stretch brings out the faint arms.

Local median corrections suppress single-filter cosmic rays, especially along the lower-weight chip boundary. Normalized Gaussian averaging fills small broadband holes from immediate neighbors in the same filter. F657N coverage tapers at its boundary. Some residual rays may remain.

The upper-left background contains a ring with matching geometry in F438W, F555W and F814W. The display treats it as an optical reflection. In each band a robust fit separates a smooth elliptical Gaussian ring from a quadratic sky gradient, excluding the nearby bright pair. The display subtracts 97% of the fitted ring alone and preserves the gradient and fine detail. The optical-reflection mask shows the union of affected positions. The control and single-band layers retain the original signal, since the nature of the feature cannot be proven from these data alone.

[Published comparison potw2441a](https://esahubble.org/images/potw2441a/) by ESA/Hubble & NASA, F. Belfiore, J. Lee and the PHANGS-HST Team. The reference is rotated and resized to the measurement grid for comparison only. Restore F657N and its provenance.json under hubble/src-images/supplement.

## Files and reproduction

The measured-only control applies the display stretch without cosmetic correction. Positions missing any filter are black in this control. Each 16-bit grayscale layer shows one aligned band before outlier corrections. White marks unsupported positions in the unsupported masks and the areas considered for same-filter display corrections in the outlier masks. These images are intended for visual interpretation. The comparison JPEG contributes no pixels to the reconstruction.

The workshop's hubble/out folder includes inputs.json with source identifiers and checksums, levels.json with scaling parameters, registration.json with candidate fits and image-dimensions.csv with measured dimensions. Restore the drizzled products, prefetch-provenance.json and official.jpg under hubble/src-images. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_366_392_409.py 392 --stage --force --prepare --level --render --export

