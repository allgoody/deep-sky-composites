# NGC 6503 · DS-416

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-6503-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.66.0/ngc-6503-hubble-layers.zip) (186 MB). 6 grayscale layers, 12 masks, measured-only control, source checksums and processing notes.

The 3,840 × 3,383 px RGB16 image shows the inclined galaxy in a field sampled at 0.03962 arcsec per pixel, north 11.8° left of vertical. The crop excludes 20 columns at left, 190 at right and four rows on each horizontal edge to remove the uncovered detector boundary. The frame is slightly tighter on the right than the published NASA/ESA Hubble [heic1513a image](https://esahubble.org/images/heic1513a/).

## Measurements and colour

NASA/ESA Hubble WFC3/UVIS programme 13364, PI Daniela Calzetti, observed NGC 6503 in visit 32 on 21 August 2013. Its calibrated drizzled mosaics supply F275W (2,424 s), F336W (1,146 s), F438W (992 s), F555W (1,170 s) and F814W (1,016 s). ACS/WFC programme 9293, PI Holland Ford, adds F658N (1,700 s) from visit 11 on 21 April 2003. The displayed field uses F555W as the alignment reference. The other four WFC3 filters retain their header-based registration. A similarity fit to 751 ACS and WFC3 features gives a median F658N registration residual of 0.21 WFC3 pixels. The ACS layer retains its coarser original resolution.

F275W and F336W contribute ultraviolet signal to the blue F438W channel. Green blends F438W with F555W. Red comes from F814W. Positive F658N excess over a local continuum estimate from F555W and F814W adds red and a little blue to highlight emission regions. This display enhancement does not measure H-alpha flux. The display also uses asinh curves, mild smoothing and local brightness enhancement. Some diffraction patterns and isolated colour specks remain.

The three visible and near-infrared WFC3 bands cover the entire crop. Two F275W dropouts use a normalized average in the same ultraviolet filter. ACS lacks support at 1,740,388 positions along an edge and the detector gap. Those positions use only WFC3. The F658N contribution fades over 14 pixels inside the ACS footprint. Compact single-filter outliers receive local median treatment. The measured-only control excludes positions missing any of the six filters.

Restore the additional F658N mosaic and its provenance.json under hubble/src-images/supplement.

## Files and reproduction

The measured-only control applies the display stretch without cosmetic correction. Positions missing any filter are black in this control. Each 16-bit grayscale layer shows one aligned band before outlier corrections. White marks unsupported positions in the unsupported masks and the areas considered for same-filter display corrections in the outlier masks. These images are intended for visual interpretation. The comparison JPEG contributes no pixels to the reconstruction.

The workshop's hubble/out folder includes inputs.json with source identifiers and checksums, levels.json with scaling parameters, registration.json with candidate fits and image-dimensions.csv with measured dimensions. Restore the drizzled products, prefetch-provenance.json and official.jpg under hubble/src-images. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_374_397_416.py 416 --stage --force --prepare --level --render --export
