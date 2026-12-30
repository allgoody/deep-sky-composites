# DS-431 · L1251 East

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [l1251-east-spitzer-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.110.0/l1251-east-spitzer-layers.zip) (8 MB). 4 grayscale layers, 5 masks, measured-only control, source checksums and processing notes. Includes a [560 × 365 px native detail](auxiliary/spitzer-4-filters-detail.png).

The **893 × 731 px** RGB16 master `spitzer-4-filters.png` covers the L1251E pointing. The **560 × 365 px** detail `spitzer-4-filters-detail.png` is a pixel-for-pixel crop starting at (40, 83) in the upper-left coordinate system. It contains the luminous group and the spiral visible on the left. Their juxtaposition in this image does not imply a physical connection.

## Observations

NASA/JPL-Caltech Spitzer, [From Molecular Cores to Planet-Forming Disks](https://irsa.ipac.caltech.edu/data/SPITZER/C2D/), programme 139. The L1251_A field comes from NASA/IPAC IRSA. Processing by Mind Margins. The [core catalogue](https://arxiv.org/pdf/astro-ph/0609206#page=32) supplies the pointing positions. This is a selected subfield of the archive mosaics.

The IRAC 3.6, 4.5, 5.8 and 8.0 µm mosaics and their coverage maps were registered by celestial coordinates on a tangent grid at 1.225 arcsec per pixel, comparable to their native sampling. The grid rotation in the recipe is −38.5°. The shorter wavelengths supply cool stellar tones and the longer wavelengths supply warmer emission. An inverse hyperbolic sine stretch compresses the brightest measurements. Faint areas receive stronger noise reduction. These display images are unsuitable for photometry.

All four IRAC channels cover the full frame. The master and control agree exactly. Diffraction and faint detector trails from bright sources remain visible.

## Comparison and records

A [registered AllWISE colour cutout](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS/P/allWISE/color&width=1600&height=1600&fov=0.64&projection=TAN&coordsys=icrs&ra=339.586250000&dec=75.184167000&format=jpg) from NASA/JPL-Caltech and WISE via CDS HiPS2FITS covers the same sky. Its resolution and passbands differ. It supplies no image pixels. Grayscale layers are normalized individually. White in the bare band masks marks measured coverage. Processing metadata records the grid, file hashes, limits and target position.

## Reproduction

Restore the FITS inputs, coverage maps, references and source metadata under `spitzer/src-images`, retaining subdirectories. Run from the workshop root

    python.exe -I tools/combine_week4_431_449_479.py 431 --export
