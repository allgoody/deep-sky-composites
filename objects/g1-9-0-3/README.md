# DS-515 · G1.9+0.3

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [g1-9-0-3-chandra-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.103.0/g1-9-0-3-chandra-layers.zip) (1 MB). 3 grayscale layers, 1 mask, measured-only control, source checksums and processing notes.

The RGB16 master measures **490 × 490 px** at native 0.492 arcsec ACIS sampling. North is up and east is left. The field spans 4.02 × 4.02 arcminutes. 

The two bright arcs trace a rapidly expanding shell. The 2011 series keeps the observing interval short. After WCS projection, cross-correlation with the May stack at Gaussian widths of 1, 2, 4 and 8 pixels showed the same one-row offset for July ObsID 12689. Its count and geometric exposure maps are shifted one pixel north to match. The mix favours blue in the harder emission, with a tighter luminance stretch for the compact sources. Expansion and spectral response changes preclude a direct pixel comparison across years.

## Observations

Mind Margins processed NASA/CXC Chandra ACIS level 2 event lists from NASA HEASARC. ObsIDs 12689, 12691, 12692, 12693, 12694 cover the period from 2011-05-09 to 2011-07-14. The earlier observation 6708 was excluded to avoid mixing epochs.

Red, green and blue start with 800–2400 eV (58,189 events), 2400–3950 eV (88,517 events), 3950–7500 eV (94,977 events), respectively. Each lower boundary is inclusive and each upper boundary exclusive. The recipe selects good-time intervals per chip, projects sky coordinates through the FITS WCS and bins at the ACIS pixel scale. Registered soft, medium and hard display layers use individual asinh stretches. Adaptive Gaussian smoothing follows the local event density, with a narrower total-count component for detail. Local contrast and colour mixing are for display. Diffuse mottling and stellar halos may include statistical noise and detector response.

All output pixels have positive estimated ACIS exposure. The exposure control estimates relative support from detector occupancy, frame displacements and chip live time. It omits effective-area, PSF and vignetting calibration. The measured-only control uses unsmoothed X-ray counts with independent logarithmic stretches. No comparison pixels enter the master.

## Comparison and reproduction

[Published Chandra comparison](https://chandra.harvard.edu/photo/2016/g19/) credit NASA/CXC/CfA/S. Chakraborti et al. The comparison panel uses the published image’s AVM projection and a matched crop.

Restore the archived inputs with checksum ledgers in `objects/g1-9-0-3/chandra/src-images`, including `supplement`. Keep `tools/week4_acis_geometry.py` alongside the recipe. Run from the workshop root.

    python.exe -I tools/combine_week4_515_516_520.py 515 --prepare --force --export

The dimensions manifest records all 11 images. Checks cover SHA-256, native size, mask counts, RGB16 readback and zero fully clipped samples.
