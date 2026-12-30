# DS-449 · Taurus Molecular Cloud 1

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [taurus-molecular-cloud-1-spitzer-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.110.0/taurus-molecular-cloud-1-spitzer-layers.zip) (13 MB). 7 grayscale layers, 14 masks, measured-only control, source checksums and processing notes. Herschel PACS and SPIRE components are normalized visualization maps. The control shows Spitzer alone. Each supporting field has its own layers, control, masks and processing record. Includes a [438 × 608 px second TMC1 field](auxiliary/field1-spitzer-7-filters.png).

Two independent RGB16 views preserve the separate pointings of the Taurus Molecular Cloud 1 survey. The **745 × 720 px** primary `spitzer-7-filters.png` contains TMC1-2 near (541, 647) and the bright northern reflection nebulosity. The **438 × 608 px** companion `field1-spitzer-7-filters.png` contains TMC1-1 near (213, 314). Coordinates start at the upper left. Both frames have separate support maps and controls. The colour scales are set independently for each pointing.

## Observations

NASA/JPL-Caltech Spitzer, [From Molecular Cores to Planet-Forming Disks](https://irsa.ipac.caltech.edu/data/SPITZER/C2D/), programme 139. The TMC1_A field comes from NASA/IPAC IRSA. Processing by Mind Margins. The [core catalogue](https://arxiv.org/pdf/astro-ph/0609206#page=32) supplies the pointing positions. This is a selected subfield of the archive mosaics.

The IRAC 3.6, 4.5, 5.8 and 8.0 µm mosaics and their coverage maps were registered by celestial coordinates on a tangent grid at 1.225 arcsec per pixel, comparable to their native sampling. The grid rotation in the recipe is +8°. The shorter wavelengths supply cool stellar tones and the longer wavelengths supply warmer emission. An inverse hyperbolic sine stretch compresses the brightest measurements. Faint areas receive stronger noise reduction. These display images are unsuitable for photometry.

The northern field also uses short IRAC1 and IRAC3 measurements from NASA/JPL-Caltech Spitzer Enhanced Imaging Products (SEIP), tile 40009211-232. The short data were registered by sky position, matched by median difference in the overlap and blended into high-signal or missing long exposures. The original, short-weight and short-saturation masks preserve the coverage, blending weights and threshold flags. Four samples in the short 3.6 µm frame still reach SATMAX. Bright star cores, diffraction and some vertical detector streaks limit interpretation.

In the northern field, 64 locations lack at least one IRAC measurement after blending. In the south there are 11 such locations. The display estimates only those missing channels by normalized smoothing of nearby measurements in the same band. Every position has measured IRAC support. The controls show black at incomplete locations.

## Far-infrared display layers

The blue dust structure is derived from the normalized [ESA Sky](https://sky.esa.int/) Herschel PACS 160 µm and SPIRE 250 and 350 µm HiPS mosaics, created by ESA’s ESDC and Herschel Science Centre and served as FITS cutouts by CDS HiPS2FITS. These are visualization products. They carry no common calibrated intensity scale. Field-dependent normalization and a weighted blend emphasize the extended structure. The approximate two-arcsecond sampling of the supplied cutouts is finer than the telescope’s far-infrared resolving power. Registration to the Spitzer grid adds no spatial detail. Neither colour nor brightness measures dust temperature, column density or flux.

All three display layers have complete coverage, with their own grayscale files, source records and masks. The measured-only control excludes the Herschel layers. The display-correction mask flags every RGB16 difference from that control, including the dust overlay.

## Comparison and records

A [registered AllWISE colour cutout](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS/P/allWISE/color&width=1600&height=1600&fov=0.88&projection=TAN&coordsys=icrs&ra=70.362500000&dec=25.765277500&format=jpg) from NASA/JPL-Caltech and WISE via CDS HiPS2FITS covers the same sky. Its resolution and passbands differ. It supplies no image pixels. Grayscale layers are normalized individually. White in the bare band masks marks measured coverage. Processing metadata records the grid, file hashes, limits and target position.

## Reproduction

Restore the FITS inputs, coverage maps, references and source metadata under `spitzer/src-images`, retaining subdirectories. Run from the workshop root

    python.exe -I tools/combine_week4_431_449_479.py 449 --export
