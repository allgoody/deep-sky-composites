# DS-425 · IRAS 06046−0603 field

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [iras-06046-0603-field-spitzer-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.106.0/iras-06046-0603-field-spitzer-layers.zip) (20 MB). 4 grayscale layers, 6 masks, measured-only control, source checksums and processing notes. Includes a [490 × 390 px native detail](auxiliary/spitzer-4-filters-detail.png).

`spitzer-4-filters.png` • 1,490 × 1,130 px • RGB16. The 490 × 390 px native detail isolates the compact stellar group. Both images are north up at the SEIP mosaic sampling of 0.6″ per pixel. The field surrounds the satellite group in the Mon R2 region. It is separate from the main cluster field.

## Measurements

NASA/JPL-Caltech, Spitzer Science Center and NASA/IPAC IRSA. The Spitzer Enhanced Imaging Products supermosaic 40045501-29 combines observations. The headers do not establish which individual AOR supplied each pixel. This view uses a fixed native crop without interpolation. The group centre at 91.78442°, −6.06014° projects to x=894.8, y=566.1 in top-left display coordinates.

IRAC channels 1 through 4 at 3.6, 4.5, 5.8 and 8 µm map from blue through cyan to red. Independent stretches preserve the stars and the diffuse emission. Smoothing varies with brightness and the upper range rolls off gently. These are display colors. The end-to-end measured-only control matches the master because the image needs no substitutions. All four coverage maps are positive across the entire field. White in the four channel masks indicates measured samples. Separate white saturation flags mark 14 IRAC1 and 4 IRAC2 pixels meeting the FITS SATMAX soft thresholds. These stellar peaks are retained as delivered and their true amplitudes may be underestimated.

## Comparison and reproduction

[AllWISE colour survey](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS%2FP%2FallWISE%2Fcolor&width=1600&height=1600&fov=0.42&projection=TAN&coordsys=icrs&ra=91.78442&dec=-6.06014&format=jpg) via CDS HiPS2FITS, NASA/JPL-Caltech and WISE. The comparison follows the FITS sky coordinates. Its longer wavelengths and coarser resolution give the central source a different appearance. No survey preview contributes to the science image.

Restore the originals from the source ledgers in `spitzer/src-images`, including `supplement`, the official survey JPEG and its source JSON. Run from the workshop root.

    python.exe -I tools/combine_week4_425.py 425 --export

See `processing.json` for hashes and WCS information and `image-dimensions.csv` for image sizes.
