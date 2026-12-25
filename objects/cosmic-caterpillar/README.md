# Cosmic Caterpillar

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [cosmic-caterpillar-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.27.0/cosmic-caterpillar-hubble-layers.zip) (8 MB). Each grayscale layer shows one stretched filter on the master image grid.

IRAS 20324+4057 sits in the bright head to the right of a long blue rim. The fainter patch near the lower left and the main knot both appear in the two Hubble filters.

## Observations

Hubble ACS/WFC, programme 10536, PI Raghvendra Sahai, visit 49 on 22 July 2006. Both combined products have the archive target IRAS20324+4057 and a sampling of 0.05 arcseconds per pixel.

| MAST science product | Exposure | Display colour |
|---|---:|---|
| `hst_10536_49_acs_wfc_f606w_j9fj49_drc.fits` | 694 s | Blue-cyan |
| `hst_10536_49_acs_wfc_f814w_j9fj49_drc.fits` | 694 s | Warm amber |

The 2916 × 1868 master spans 145.8 × 93.4 arcseconds, centred at RA 308.564399°, Dec +41.136221°. North lies 7.49° clockwise from up. The archive images total 539,303,040 bytes. The SHA-256 inventory identifies the inputs.

## Processing

Run from the workshop root with the isolated interpreter.

    ..\.venv-composites\Scripts\python.exe -I tools\combine_caterpillar_v2_laptop.py --layers

The published centre misses part of the knot on the FITS projection. A fit to nine stars identified the matching frame. The script reprojects both measurements and positive-weight masks using their world coordinates. Trimming twelve pixels on each side avoids unsupported corners. Both filters have coverage across the final frame. The relative translation measured from the registered fields was under 0.10 pixel per axis.

A smoothed median of the outer rows estimates the background across the detector. The code checks isolated spikes against their neighbours and the second filter. Suspect samples receive estimates from the same band. A stronger smoothing pass applies to diffuse low-signal areas and a finer one to compact sources. For display, the code scales F606W by 2.15 relative to F814W. It uses their mean to set brightness and their local ratio to set colour. An inverse hyperbolic sine stretch, gentle local contrast and highlight compression bring out the rim and stars. This revision increases midtone brightness and shifts the blue ridge towards cyan. The two grayscale layers retain independent 16-bit display stretches.

## Comparison

The [Hubble Heritage view](https://esahubble.org/images/opo1335a/) also uses 2003 IPHAS hydrogen-alpha observations from the Isaac Newton Telescope. Our two-band rendering has a fuller blue interior and different colours around the brightest stars. The rim combines broadband signal and line emission. It cannot provide an isolated hydrogen map. Residual specks and diffraction light remain near bright stars. Faint structure is softened by smoothing. Use an inset in 4K. Motion remains untested.

Data from the NASA/ESA Hubble Space Telescope via MAST/STScI. Processing by Mind Margins.

Reference credit — NASA, ESA, the Hubble Heritage Team (STScI/AURA), and IPHAS.
