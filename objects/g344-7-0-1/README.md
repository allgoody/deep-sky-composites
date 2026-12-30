# DS-498 · G344.7−0.1 · Version 3

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [g344-7-0-1-chandra-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.103.0/g344-7-0-1-chandra-layers.zip) (18 MB). 10 grayscale layers, 5 masks, measured-only control, source checksums and processing notes. Includes a [1,548 × 1,548 px ACIS only](auxiliary/chandra-only.png).

The **1548 × 1548 px** RGB16 master `chandra-multi.png` shows a bright radio ridge against diffuse blue X-rays. The lower-right limb has a thin infrared edge. North is up and east is left. The field spans 12.69 arcminutes at 0.492 arcsec per pixel. The radio and infrared measurements have different angular resolutions. This is a qualitative colour rendering.

## Observations

- NASA/CXC Chandra ACIS-I level 2 event lists from NASA HEASARC. ObsIDs 20308, 20309, 21093, 21094, 21095, 21096 and 21117 were acquired in May and July 2018. After per-chip good-time filtering and projection, the crop contains 34,339, 53,667, 66,113, 17,985, 86,352, 5,221, 7,876 and 8,967 events in successive bands with boundaries 1150, 1720, 2110, 2700, 3000, 6000, 6300, 6690 and 7200 eV. Lower bounds are inclusive.
- [SARAO MeerKAT Galactic Plane Survey](https://doi.org/10.48479/3wfd-e270), S. Goedhart et al. (2024). The red signal uses the 1359.65 MHz multi-frequency synthesis intensity plane of G345.5+000, sampled at 1.5 arcsec per pixel with an 8 arcsec restoring beam. The 1080 × 1080 FITS extraction begins at zero-based (5185, 2778). The native image unit is Jy per beam. The [survey paper](https://doi.org/10.1093/mnras/stae1166) discusses the remnant and the radio shell. The earlier SUMSS layer is checked by the shared data loader and contributes no pixels.
- NASA/JPL-Caltech Spitzer GLIMPSE I and MIPSGAL via IPAC IRSA. The 3.6 and 8 µm IRAC samples come from 1960 × 1960 native 0.6 arcsec cutouts of GLM_34450+0000. MIPS 24 µm uses MG3450n005 with its coverage map. Lang unWISE W4 supplies registered 22 µm context where that map lacks coverage. The 2MASS J survey via CDS HiPS also supports the stars.

## Rendering and coverage

Mind Margins processed the measurements on the 1840 × 1840 tangent plane centred at 255.9840°, −41.7181°, with crop origin (146, 110). The recipe projects Galactic-coordinate radio and GLIMPSE grids via their FITS WCS and bilinear sampling. The radio and 2MASS fields cover all 2,396,304 output positions. A check against J brightness peaks found zero median pixel shift on both axes for both IRAC bands.

Exposure-normalized X-ray brightness uses broad-band structure at multiple Gaussian scales. Three groups, 1.15–2.11, 2.11–3.00 and 3.00–7.20 keV, modulate the cyan and violet tones. White in the ACIS mask marks 39,544 pixels outside estimated support where X-rays contribute nothing. The geometric exposure image uses chip occupancy, frame displacements and live time. It omits calibrated effective area, vignetting and PSF correction. `measured-only.png` is the same unsmoothed X-ray control as version 1, with logarithmic channel stretches at 1.15–1.72, 1.72–2.70 and 2.70–7.20 keV.

A contrast stretch of the MeerKAT plane brings out the extended outer shell and narrow radio ridges. MIPS contributes green and yellow. Its 30,093 limited samples and a 14-pixel transition give 40,535 positions with some unWISE contribution, all with positive inverse variance. The approximate W4 mapping uses a scale of 1/17,100 and offset of 33.5. Bright stars combine IRAC and J measurements. The IRAC masks mark 153 and 53 positions with inadequate valid interpolation weight where those bands are suppressed. These public mosaics lack pixel-level exposure maps. Saturated stars, diffraction rings, count noise and residual survey background can remain visible. The display colours cannot establish abundances.

## Comparison

The [2021 Chandra reference](https://chandra.harvard.edu/photo/2021/g344/) combines different radio observations from the VLA and ATCA with Spitzer and Chandra. Credit NASA/CXC/Tokyo Univ. of Science/K. Fukushima et al., NASA/JPL/Spitzer and CSIRO/ATNF/ATCA. The right comparison panel uses a 684 × 684 crop starting at (52, 103), registered by comparing infrared structure. No reference pixels enter any science layer or the master.

## Reproduction

Restore the original checksum-ledger inputs under `objects/g344-7-0-1/chandra/src-images`, including `supplement`, `2mass`, `radio`, `mips`, `unwise`, `meerkat` and `v3/irac`. Keep the shared `tools/week4_acis_geometry.py`. From the workshop root run

    python.exe -I tools/combine_week4_498_503_509.py 498 --prepare --force
    python.exe -I tools/combine_week4_498_v3.py --prepare --radio --irac --export

The ten positive display layers are independently scaled to RGB-channel precision. Their peak scales, source hashes and five mask counts are in `processing.json`. All 21 image dimensions are in `image-dimensions.csv`. The final readback has no fully clipped RGB samples.

## Supporting X-ray view

The approved 1548 × 1548 px `chandra-only.png` is the original ACIS-only interpretation. Red, green and blue draw on 1.72–2.11, 3–6 and 6.30–6.69 keV. These channels include continuum. To reproduce it run the first command above with `--export` added. It uses the same unsmoothed control and exposure map as the multiwavelength image.
