# XZ Tauri — jets and reflected light

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [xz-tauri-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.44.0/xz-tauri-hubble-layers.zip) (47 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. The measured-only alternate marks samples without retained support in black. The ZIP includes a close-up.

The upper left shows the bubble around XZ Tauri and nearby HL Tauri. The small bright feature toward the lower right includes HH 30. The earlier Webb portrait of HH 30 covers only 11.19 arcseconds across within this wider field. Here the same position is about 2,665 pixels from the left and 2,620 pixels from the top.

Hubble ACS/WFC programme 9863, visit 01, 20–21 January 2004. F625W (2,458 s) provides the broad continuum and F658N (2,343 s) emphasizes line emission. The blue and red display colours distinguish these two red optical bands. The [comparison field](https://esahubble.org/images/heic1424a/) is credited to ESA/Hubble and NASA, with acknowledgment to Judy Schmidt. The comparison supplied no intensities.

## Coverage and limitations

Both images are projected by their WCS to a common 0.05 arcsecond grid with north 29.8° left of vertical. Trimming 125 pixels on every edge leaves 3,890 × 3,758 pixels. The two bands share a gap between detectors. White in the coverage masks denotes retained support. The excluded region includes very low weights, six pixels of margin on each side of the gap and isolated holes. The primary interpolates only the broad glow across the gap from smoothed strips on either side, with nearby same-band estimates at smaller holes. This cannot recover hidden stars, jets or knots.

The measured-only alternate blacks out exactly 251,777 positions (1.7223% of the crop) where either band lacks retained coverage. Elsewhere it uses the same processing as the primary. Each registered 16-bit display layer is zero outside its own coverage.

A separate check with Hubble WFPC2 F675W (programme 9236, visit 05, 12 February 2002) also shows diffuse light across the corridor near HL Tauri. That observation has its own detector boundaries and predates these ACS images by about 708 days. Variability and filter differences preclude a precise comparison. None of its pixels enter the render or layers.

## Saturation and noise

The original frames contain many bright outliers. The recipe uses local medians and cross-filter checks, followed by signal-dependent smoothing, nonlinear stretches and a slight lift of diffuse light. White in the outlier masks flags candidate repairs in 6.07% of F625W and 3.47% of F658N. This can suppress genuine isolated features, and some specks and faint streaks remain.

White in the charge masks flags 4,593 and 340 samples respectively where the display estimates light across detector bleed from adjacent rows. Cores are saturated and the highlights approach white. Neither the stellar profiles nor the diffraction spikes are fully recoverable. Use the original calibrated data for measurements.

Restore the two products in `hubble/src-images/` using the input and provenance ledgers. Place the comparison in that folder as `official.jpg`. Run `python -I tools/combine_week2_209_231.py 231 --stage --render --export` from the workshop root.
