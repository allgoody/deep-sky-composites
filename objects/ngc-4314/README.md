# NGC 4314 · DS-411

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-4314-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.65.0/ngc-4314-hubble-layers.zip) (6 MB). 5 grayscale layers, 10 masks, measured-only control, source checksums and processing notes.

This 678 × 669 px RGB16 view shows the circumnuclear star-forming ring at 0.04553 arcsec per pixel. North is 5.1° left of vertical. The frame excludes three columns on each side, four rows at top and eleven at bottom to limit weak detector coverage.

## Measurements and colour

NASA/ESA Hubble WFPC2 programme 6265 observed NGC 4314 on 29 December 1995. Five Hubble Advanced Products drizzled images from visit 01 are combined. F336W (3,700 s) and F439W (2,500 s) supply blue. F569W (600 s) and F814W (600 s) supply green. F814W also supplies the red continuum, enhanced with F658N (600 s). The line contribution highlights positive F658N excess above the scaled near-infrared image where the optical signal is strong. The colour reflects a display choice and is unsuitable for emission-line measurements.

F569W anchors the alignment. Matching compact features corrected residual offsets in F336W, F439W and F814W, with median residuals of 0.31, 0.24 and 0.29 pixels respectively. The narrowband knots have different shapes from the stellar continuum. The smoothed nuclear peaks in F658N and F569W coincide to the nearest pixel, so F658N retains its WCS alignment.

The image uses independent sky estimates, asinh stretches and mild local contrast enhancement. At 280 locations lacking support in one or more bands, missing samples use a normalized same-band Gaussian average. Single-filter outliers receive local median treatment, with an additional pass for spikes outside the main ring. Some isolated colour specks remain. The faint outskirts are sensitive to background and colour choices.

The [comparison image opo9821b](https://esahubble.org/images/opo9821b/) credits G. Fritz Benedict, Andrew Howell, Inger Jorgensen and David Chapell (University of Texas), Jeffery Kenney (Yale University), Beverly J. Smith (CASA, University of Colorado) and NASA/ESA.

## Files and reproduction

The measured-only control applies the display stretch without cosmetic correction. Positions missing any filter are black in this control. Each 16-bit grayscale layer shows one aligned band before outlier corrections. White marks unsupported positions in the unsupported masks and the areas considered for same-filter display corrections in the outlier masks. These images are intended for visual interpretation. The comparison JPEG contributes no pixels to the reconstruction.

The workshop's hubble/out folder includes inputs.json with source identifiers and checksums, levels.json with scaling parameters, registration.json with candidate fits and image-dimensions.csv with measured dimensions. Restore the drizzled products, prefetch-provenance.json and official.jpg under hubble/src-images. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_385_406_411.py 411 --stage --force --prepare --level --render --export
