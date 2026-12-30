# DS-520 · G327.1−1.1

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [g327-1-1-1-chandra-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.103.0/g327-1-1-1-chandra-layers.zip) (13 MB). 3 grayscale layers, 1 mask, measured-only control, source checksums and processing notes. Includes a [740 × 870 px native detail](auxiliary/chandra-3-bands-detail.png).

The RGB16 master measures **1,800 × 1,800 px** at native 0.492 arcsec ACIS sampling. North is up and east is left. The field spans 14.76 × 14.76 arcminutes. The **740 × 870 px** detail starts at column 565, row 135 counting from zero. It reproduces a fully covered portion of the master pixel for pixel.

The blue-green prongs extend from the bright central source. The large-scale diffuse component is faint. Tighter smoothing at statistically strong compact peaks preserves the fine structure of the field. The low surface brightness background can include instrumental signal, and smoothing leaves some diffuse halos near bright sources.

## Observations

Mind Margins processed NASA/CXC Chandra ACIS level 2 event lists from NASA HEASARC. ObsIDs 13767, 13768, 14430 cover the period from 2012-05-22 to 2012-05-27. The earlier observation 1955 was excluded to avoid mixing epochs.

Red, green and blue start with 450–1450 eV (109,010 events), 1450–2750 eV (149,195 events), 2750–8000 eV (235,275 events), respectively. Each lower boundary is inclusive and each upper boundary exclusive. The recipe selects good-time intervals per chip, projects sky coordinates through the FITS WCS and bins at the ACIS pixel scale. Registered soft, medium and hard display layers use individual asinh stretches. Adaptive Gaussian smoothing follows the local event density, with a narrower total-count component for detail. Local contrast and colour mixing are for display. Diffuse mottling and stellar halos may include statistical noise and detector response.

All output pixels have positive estimated ACIS exposure. The exposure control estimates relative support from detector occupancy, frame displacements and chip live time. It omits effective-area, PSF and vignetting calibration. The measured-only control uses unsmoothed X-ray counts with independent logarithmic stretches. No comparison pixels enter the master.

## Comparison and reproduction

[Published Chandra comparison](https://chandra.harvard.edu/photo/2014/msh11g327/) credit NASA/CXC/GSFC/T. Temim et al. The comparison panel uses the published image’s AVM projection and a matched crop.

Restore the archived inputs with checksum ledgers in `objects/g327-1-1-1/chandra/src-images`, including `supplement`. Keep `tools/week4_acis_geometry.py` alongside the recipe. Run from the workshop root.

    python.exe -I tools/combine_week4_515_516_520.py 520 --prepare --force --export

The dimensions manifest records all 13 images. Checks cover SHA-256, native size, mask counts, RGB16 readback and zero fully clipped samples.
