# DS-516 · G299.2−2.9

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [g299-2-2-9-chandra-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.103.0/g299-2-2-9-chandra-layers.zip) (45 MB). 6 grayscale layers, 1 mask, measured-only control, source checksums and processing notes. Includes a [1,480 × 1,320 px native detail](auxiliary/chandra-3-bands-detail.png).

The RGB16 master measures **2,880 × 2,880 px** at native 0.492 arcsec ACIS sampling. North is up and east is left. The field spans 23.62 × 23.62 arcminutes. The **1,480 × 1,320 px** detail starts at column 725, row 690 counting from zero. It reproduces a fully covered portion of the master pixel for pixel.

The warmer outer arcs and cooler interior reflect different X-ray energy distributions. Relative soft and hard intensity influences the display colour. Foreground stars come from 2MASS J, H and Ks FITS cutouts via CDS HiPS, each 1560 × 1560 at about one arcsecond per pixel. The recipe uses the centred series in 2mass-center and omits the preliminary offset 1440 × 1440 set. All three infrared bands have valid data over the registered field.

## Observations

Mind Margins processed NASA/CXC Chandra ACIS level 2 event lists from NASA HEASARC. ObsIDs 11098, 11099, 11100, 11101, 13158 cover the period from 2010-10-26 to 2010-11-05. The earlier observation 5517 was excluded to avoid mixing epochs.

Red, green and blue start with 300–820 eV (523,065 events), 820–1280 eV (1,241,136 events), 1280–3000 eV (573,264 events), respectively. Each lower boundary is inclusive and each upper boundary exclusive. The recipe selects good-time intervals per chip, projects sky coordinates through the FITS WCS and bins at the ACIS pixel scale. Registered soft, medium and hard display layers use individual asinh stretches. Adaptive Gaussian smoothing follows the local event density, with a narrower total-count component for detail. Local contrast and colour mixing are for display. Diffuse mottling and stellar halos may include statistical noise and detector response.

ACIS coverage is positive at 4,484,490 of 8,294,400 positions (54.07%). The remaining 3,809,910 outer positions use infrared only. White in the unsupported mask means no ACIS support. The rendering gradually fades the X-ray contribution below 86 ks of geometric exposure. The corrected J, H and Ks cutouts cover the entire image. These three channels enter as blue, green and red respectively, with partial mixing toward neutral. The exposure control estimates relative support from detector occupancy, frame displacements and chip live time. It omits effective-area, PSF and vignetting calibration. The measured-only control uses unsmoothed X-ray counts with independent logarithmic stretches. No comparison pixels enter the master.

## Comparison and reproduction

[Published Chandra comparison](https://chandra.harvard.edu/photo/2015/g299/) credit NASA/CXC/U. Texas/S. Post et al. and 2MASS/UMass/IPAC-Caltech/NASA/NSF. The comparison panel uses the published image’s AVM projection and a matched crop.

Restore the archived inputs with checksum ledgers in `objects/g299-2-2-9/chandra/src-images`, including `supplement`, plus `2mass-center`. Keep `tools/week4_acis_geometry.py` alongside the recipe. Run from the workshop root.

    python.exe -I tools/combine_week4_515_516_520.py 516 --prepare --force --export

The dimensions manifest records all 16 images. Checks cover SHA-256, native size, mask counts, RGB16 readback and zero fully clipped samples.

## Licence of this image

The 2MASS data in this image came through CDS HiPS copies marked [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/), which asks for a notice naming the source and licence. Our [CC0 dedication](../../LICENSE.md) covers only our own processing. Commercial use is allowed if the notice stays with the image.

Keep this credit:

> NASA/CXC; 2MASS/UMass/IPAC-Caltech/NASA/NSF, HiPS by CDS, ODbL 1.0. Processing: Mind Margins.
