# DS-596 · L1152

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [l1152-spitzer-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.97.0/l1152-spitzer-layers.zip) (1 MB). 4 grayscale layers, 4 masks, measured-only control, source checksums and processing notes.

**352 × 316 px** in 16-bit RGB, sampled at 1.225 arcsec per pixel. The field spans 7.2 × 6.5 arcminutes. North lies 28.0° right of vertical.

## Field identification

The submillimetre peak falls at (159.5, 164.5). The bright infrared point near (155, 153) lies within the same central region. A faint fan of emission extends down from this source. The frame excludes two bright stars to the north. Diffraction remains visible beside the brighter stars, and weak instrumental bands survive in the long-wavelength channels. Pixel positions use the upper left as (0, 0). The recipe projects the J2000 coordinates in [Table 3 of the submillimetre survey](https://arxiv.org/pdf/astro-ph/0609206#page=35) onto the Spitzer grid.

## Science data and display

The [c2d Legacy mosaics](https://irsa.ipac.caltech.edu/data/SPITZER/C2D/images/CORES/MOSAICS/) and their companion coverage maps use individual WCS solutions. The recipe checks all eight file hashes and the grid of each pair before bilinear sampling onto the common tangent plane. All four white support masks indicate finite samples with positive coverage. The grayscale layers have separate nonlinear stretches.

| Band | Wavelength | Observation date | Minimum sampled coverage |
| --- | ---: | --- | ---: |
| IRAC1 | 3.6 μm | 2004-07-03 | 4.02 |
| IRAC2 | 4.5 μm | 2004-07-03 | 4.03 |
| IRAC3 | 5.8 μm | 2004-07-03 | 5.01 |
| IRAC4 | 8.0 μm | 2004-07-03 | 5.05 |

The colour rendering assigns the two shortest wavelengths mainly to blue and green, with 5.8 and 8.0 μm supplying warmer tones. It uses fixed background levels in MJy/sr, signal-dependent smoothing, an inverse hyperbolic sine stretch, local contrast and highlight compression. Use the original mosaics for photometry.

All four bands contribute measured data throughout. The measured-only control matches the display pixel for pixel.

## Comparison and credits

The comparison shows the [AllWISE colour map](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS/P/allWISE/color&width=900&height=900&fov=0.34&projection=TAN&coordsys=icrs&ra=308.934583333&dec=67.881111111&format=jpg) from CDS/P/allWISE/color through CDS HiPS2FITS. Its sky footprint matches this image, with different passbands and angular resolution. Its pixels appear only in the comparison. Comparison credit to NASA, JPL-Caltech, WISE and CDS.

Science data from the Spitzer Space Telescope, IRAC programme 139 (Neal Evans), c2d via NASA/IPAC IRSA. Spitzer was operated by JPL, California Institute of Technology under contract with NASA. Processing by Mind Margins.

## Reproduction

Restore the four mosaics, matching coverage files, inputs-sha256.json, official.jpg and official-source.json under spitzer/src-images/. Run from the workshop root

    python.exe -I tools/combine_week4_596.py --export
