# DS-497 · Perseus 5

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [perseus-5-spitzer-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.116.0/perseus-5-spitzer-layers.zip) (3 MB). 7 grayscale layers, 7 masks, measured-only control, source checksums and processing notes. Includes a [370 × 344 px Herschel view](auxiliary/herschel-3-filters.png).

The **370 × 344 px** image `spitzer-7-filters.png` combines four Spitzer IRAC channels with three far-infrared Herschel surveys. The companion `herschel-3-filters.png` shows Herschel alone. Both use the same north-up tangent grid with east on the left. The core is at column 192.5, row 167.5 in zero-based image coordinates.

## Observations

The position comes from [Table 3 of the core catalogue](https://arxiv.org/pdf/astro-ph/0609206#page=32) at J2000 RA 52.4658333°, Dec 31.6530556°. The location is in the PER_W_COMB mosaics of [Spitzer c2d](https://irsa.ipac.caltech.edu/data/SPITZER/C2D/), programme 178. The measurements and coverage planes at 3.6, 4.5, 5.8 and 8.0 µm come from NASA/JPL-Caltech via NASA/IPAC IRSA. The saved cutouts retain the local WCS. The source ledger records the byte ranges, archive headers and hashes.

The PACS 160 µm and SPIRE 250 and 350 µm layers are normalized [ESA Sky](https://sky.esa.int/) Herschel HiPS products from ESA’s ESDC and Herschel Science Centre, served as floating-point FITS through CDS HiPS2FITS. These visualization products have no common physical flux scale. Their two-arcsecond sampling is finer than the telescope’s resolving power. Registration to the 1.225 arcsecond IRAC grid adds no far-infrared resolution.

## Image construction

All seven layers provide measurements across the full output. The recipe uses bilinear reprojection with finite samples and positive coverage for IRAC. White masks identify supported pixels. Each 16-bit layer has its own inverse hyperbolic sine stretch, with ranges recorded in `processing.json`. The control `measured-only.png` uses Spitzer alone. The comparison shows NASA/JPL-Caltech AllWISE colour via CDS on the same sky grid. The comparison uses a display exponent of 0.62 to make its faint field visible.

Blue diffuse emission emphasizes SPIRE, warmer cloud structure emphasizes PACS, and small bright features come primarily from IRAC. The colour and contrast are for visual interpretation. This image cannot be used for photometry. The 8 µm mosaic has broad background steps. Only a small fraction of its local contrast enters the master. The IRAC-only control retains the strong background structure. Several green knots have independent detections in IRAC at 3.6 and 4.5 µm. Their colours do not identify their physical origin. Bright stars may show diffraction spikes and small colour fringes.

## Reproduction

Restore the files at the relative paths recorded in the recovery ledgers, then run `python.exe -I tools/combine_week4_491_497.py 497 --export`. The script checks input hashes and image readback. Processing by Mind Margins.
