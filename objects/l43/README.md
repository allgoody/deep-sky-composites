# DS-578 · L43

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [l43-spitzer-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.96.0/l43-spitzer-layers.zip) (3 MB). 4 grayscale layers, 5 masks, measured-only control, source checksums and processing notes.

**680 × 380 px** in 16-bit RGB, sampled at 1.225 arcsec per pixel. The field spans 13.9 × 7.8 arcminutes. North lies 11.0° right of vertical.

## Field identification

The two catalogue peaks fall at (307.5, 193.5) for L43-IRS and (240.3, 187.1) for L43-SMM. The bright infrared source near (316, 197) sits near the first peak. The second peak lies within the area of diffuse blue light and does not correspond to the conspicuous star farther right. The long rays around both bright stars include diffraction and detector effects. Pixel positions use the upper left as (0, 0). The recipe projects the J2000 coordinates in [Table 3 of the submillimetre survey](https://arxiv.org/pdf/astro-ph/0609206#page=35) onto the Spitzer grid.

## Science data and display

The [c2d Legacy mosaics](https://irsa.ipac.caltech.edu/data/SPITZER/C2D/images/CORES/MOSAICS/) and their companion coverage maps use individual WCS solutions. The recipe checks all eight file hashes and the grid of each pair before bilinear sampling onto the common tangent plane. All four white support masks indicate finite samples with positive coverage. The grayscale layers have separate nonlinear stretches.

| Band | Wavelength | Observation date | Minimum sampled coverage |
| --- | ---: | --- | ---: |
| IRAC1 | 3.6 μm | 2004-08-16 | 1.58 |
| IRAC2 | 4.5 μm | 2004-08-16 | 1.23 |
| IRAC3 | 5.8 μm | 2004-08-16 | 2.00 |
| IRAC4 | 8.0 μm | 2004-08-16 | 1.88 |

The colour rendering assigns the two shortest wavelengths mainly to blue and green, with 5.8 and 8.0 μm supplying warmer tones. It uses fixed background levels in MJy/sr, signal-dependent smoothing, an inverse hyperbolic sine stretch, local contrast and highlight compression. Use the original mosaics for photometry.

The two bright sources coincide with abrupt column offsets in IRAC1 and IRAC2. For display, the recipe estimates three smooth additive profiles from the median difference between those channels across rows beside the sources. It excludes samples brighter than 0.385 MJy/sr in either band and measures the baseline in nearby columns. The corrections taper with distance and have maximum fitted amplitudes of 0.0643 and 0.0809 MJy/sr in IRAC2 and 0.0440 MJy/sr in IRAC1. The profiles are recorded in processing.json.

All four bands cover the entire image. White in the display-correction mask marks the 54,303 output pixels that differ from the uncorrected 16-bit control, including differences due to smoothing. The control and grayscale layers preserve the original offsets. Weak banding can remain. Treat the diffuse colour in these areas with caution.

## Comparison and credits

The comparison shows the [AllWISE colour map](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS/P/allWISE/color&width=900&height=900&fov=.34&projection=TAN&coordsys=icrs&ra=248.625416667&dec=-15.783055556&format=jpg) from CDS/P/allWISE/color through CDS HiPS2FITS. Its sky footprint matches this image, with different passbands and angular resolution. Its pixels appear only in the comparison. Comparison credit to NASA, JPL-Caltech, WISE and CDS.

Science data from the Spitzer Space Telescope, IRAC programme 139 (Neal Evans), c2d via NASA/IPAC IRSA. Spitzer was operated by JPL, California Institute of Technology under contract with NASA. Processing by Mind Margins.

## Reproduction

Restore the four mosaics, matching coverage files, inputs-sha256.json, official.jpg and official-source.json under spitzer/src-images/. Run from the workshop root

    python.exe -I tools/combine_week4_567_571_578.py 578 --export
