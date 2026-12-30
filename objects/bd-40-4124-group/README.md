# DS-460 · BD +40 4124 group

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [bd-40-4124-group-spitzer-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.107.0/bd-40-4124-group-spitzer-layers.zip) (22 MB). 4 grayscale layers, 17 masks, measured-only control, source checksums and processing notes. Includes a [684 × 580 px native detail](auxiliary/spitzer-4-filters-detail.png).

The **1400 × 1400 px** RGB16 master `spitzer-4-filters.png` and **684 × 580 px** view `spitzer-4-filters-detail.png` share a north-up grid at 0.60 arcsec per pixel. The detail begins at (320, 335) measured from the master’s upper left.

## Observations

NASA/JPL-Caltech Spitzer Enhanced Imaging Products (SEIP), IRAC, via NASA/IPAC IRSA. Processing by Mind Margins. The detector exposure lists link all four long and short mosaics to Young Cluster Survey AOR 3654912. Counts below refer to matching records for the whole archive tile. The tile may also include observations from other programs.

| Band | Survey frames per exposure type | Long SATMAX flags | Short contribution | Unavailable after combination |
|---|---:|---:|---:|---:|
| IRAC1 | 48 | 76 | 76 | 4 |
| IRAC2 | 44 | 58 | 58 | 0 |
| IRAC3 | 48 | 17 | 17 | 0 |
| IRAC4 | 44 | 0 | 35,435 | 32 |

The registered [AllWISE survey image](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS%2FP%2FallWISE%2Fcolor&width=1600&height=1600&fov=0.6&projection=TAN&coordsys=icrs&ra=305.12537&dec=41.35571&format=jpg) is from NASA/JPL-Caltech and WISE via CDS HiPS2FITS. Its resolution and passbands differ from IRAC. A separate panel shows the published field from [Gutermuth et al. (2009), figure 25](https://arxiv.org/pdf/0906.0201#page=64) in the paper’s framing. Neither comparison contributes to the master.

## Rendering and limitations

IRAC1 through IRAC4 measure 3.6, 4.5, 5.8 and 8.0 µm. The false-colour stretch assigns the shorter wavelengths cooler tones and the longer wavelengths warmer tones. An inverse hyperbolic sine stretch compresses the brightest measurements. Smoothing is strongest at low signal, with additional local contrast near bright features.

The short integrations share the same sky grid. The median difference in the overlap sets their relative background. They supply measurements at missing or saturated long-exposure samples where available. Short 8 µm exposures cover a large gap across the central stars. The brightest sources retain diffraction spikes and the colour near the brightest diffraction patterns is uncertain.

All positions have measured support in at least one band. At 36 positions, the display estimates a missing channel from nearby samples of the same band by normalized Gaussian smoothing. Saturation thresholds are advisory. Stellar core colours and intensities should not be used for photometry.

The four individually normalized layers show measured intensity before the display corrections. Each bare IRAC mask is white where its combined long or short measurement is available. The short masks encode the short exposure weight from 0 to 255. Saturation masks flag measurements reaching SATMAX in each exposure type. The measured-only control uses the same combined measurements and blacks out positions with an incomplete four-band set. The display-correction mask records all saved RGB differences from that control. Processing metadata includes the coordinate system, crop bounds and individual source records.

## Reproduction

Restore the native mosaics, coverage maps, short cutouts, source records and comparisons to `spitzer/src-images` and its subdirectories. Run from the project root

    python.exe -I tools/combine_week4_447_454_460.py 460 --export
