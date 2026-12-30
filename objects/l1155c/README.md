# DS-479 · L1155C

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [l1155c-spitzer-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.110.0/l1155c-spitzer-layers.zip) (4 MB). 7 grayscale layers, 8 masks, measured-only control, source checksums and processing notes. Herschel PACS and SPIRE components are normalized visualization maps. The control shows Spitzer alone.

The **590 × 463 px** RGB16 master `spitzer-7-filters.png` is centred on the L1155C pointing. The IRAC-only control retains the much fainter mid-infrared view of the same field.

## Observations

NASA/JPL-Caltech Spitzer, [From Molecular Cores to Planet-Forming Disks](https://irsa.ipac.caltech.edu/data/SPITZER/C2D/), programme 139. The L1155C-2_A field comes from NASA/IPAC IRSA. Processing by Mind Margins. The [core catalogue](https://arxiv.org/pdf/astro-ph/0609206#page=32) supplies the pointing positions. This is a selected subfield of the archive mosaics.

The IRAC 3.6, 4.5, 5.8 and 8.0 µm mosaics and their coverage maps were registered by celestial coordinates on a tangent grid at 1.225 arcsec per pixel, comparable to their native sampling. The grid rotation in the recipe is −29.7°. The shorter wavelengths supply cool stellar tones and the longer wavelengths supply warmer emission. An inverse hyperbolic sine stretch compresses the brightest measurements. Faint areas receive stronger noise reduction. These display images are unsuitable for photometry.

All four IRAC channels cover the full frame. Some point sources retain diffraction spikes and small colour fringes.

## Far-infrared display layers

The amber dust structure is derived from the normalized [ESA Sky](https://sky.esa.int/) Herschel PACS 160 µm and SPIRE 250 and 350 µm HiPS mosaics, created by ESA’s ESDC and Herschel Science Centre and served as FITS cutouts by CDS HiPS2FITS. These are visualization products. They carry no common calibrated intensity scale. Field-dependent normalization and a weighted blend emphasize the extended structure. The approximate two-arcsecond sampling of the supplied cutouts is finer than the telescope’s far-infrared resolving power. Registration to the Spitzer grid adds no spatial detail. Neither colour nor brightness measures dust temperature, column density or flux.

All three display layers have complete coverage, with their own grayscale files, source records and masks. The measured-only control excludes the Herschel layers. The display-correction mask flags every RGB16 difference from that control, including the dust overlay.

## Comparison and records

A [registered AllWISE colour cutout](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS/P/allWISE/color&width=1600&height=1600&fov=0.4&projection=TAN&coordsys=icrs&ra=310.775000000&dec=67.832222000&format=jpg) from NASA/JPL-Caltech and WISE via CDS HiPS2FITS covers the same sky. Its resolution and passbands differ. It supplies no image pixels. Grayscale layers are normalized individually. White in the bare band masks marks measured coverage. Processing metadata records the grid, file hashes, limits and target position.

## Reproduction

Restore the FITS inputs, coverage maps, references and source metadata under `spitzer/src-images`, retaining subdirectories. Run from the workshop root

    python.exe -I tools/combine_week4_431_449_479.py 479 --export
