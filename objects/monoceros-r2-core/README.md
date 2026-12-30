# DS-429 · Monoceros R2 core

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [monoceros-r2-core-spitzer-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.107.0/monoceros-r2-core-spitzer-layers.zip) (33 MB). 4 grayscale layers, 28 masks, measured-only control, source checksums and processing notes. Includes a [976 × 804 px native detail](auxiliary/spitzer-4-filters-detail.png).

The **2080 × 1510 px** RGB16 master `spitzer-4-filters.png` and **976 × 804 px** view `spitzer-4-filters-detail.png` share a north-up grid at 0.60 arcsec per pixel. The detail begins at (560, 352) measured from the master’s upper left.

## Data and comparison

NASA/JPL-Caltech Spitzer Enhanced Imaging Products (SEIP), IRAC, via NASA/IPAC IRSA. Processing by Mind Margins. The IRSA detector event lists link the primary mosaics to Young Cluster Survey AOR 3659008 in all four bands. Each band has the same number of matching long and short records. Counts in the table are for the archive tile and can include frames outside this crop. The SEIP mosaics may also include observations from other programs.

| Band | Survey frames per exposure type | Long SATMAX flags | Short display pixels |
|---|---:|---:|---:|
| IRAC1 | 35 | 391 | 297,341 |
| IRAC2 | 32 | 5,901 | 309,241 |
| IRAC3 | 34 | 5,655 | 186,205 |
| IRAC4 | 32 | 24,053 | 475,883 |

The registered comparison uses [AllWISE](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS%2FP%2FallWISE%2Fcolor&width=1600&height=1600&fov=0.57&projection=TAN&coordsys=icrs&ra=91.978&dec=-6.385&format=jpg) from NASA/JPL-Caltech and WISE via CDS HiPS2FITS. Its resolution and passbands differ from IRAC. A separate panel reproduces the upper-left image of [Gutermuth et al. (2009), figure 12](https://arxiv.org/pdf/0906.0201#page=51) for the survey context. The panel retains the paper’s framing. Neither comparison supplies render pixels.

## Display method

IRAC1, IRAC2, IRAC3 and IRAC4 measure 3.6, 4.5, 5.8 and 8.0 µm respectively. Short integrations are aligned by celestial coordinates, adjusted by the median difference in lower-brightness overlap and blended into selected bright or unsupported regions. The false-colour stretch uses stronger smoothing in faint regions and keeps the native sampling around luminous stars. Longer wavelengths contribute warmer tones.

The master combines SEIP tiles 40045501-20 and 40045501-21. The western tile is reprojected, matched to the median difference in the overlap and feathered over 48 pixels at the original coverage edge. Its detector event lists identify 32 survey frames in each band. Detector streaks affect the two longer wavelengths. The 3.6 and 4.5 µm signals anchor brightness, while 5.8 and 8 µm adjust the warm colours within a limited range. Compact sources receive extra blue and green contrast. The local low-response patch above the core uses the measured 3.6 µm signal to moderate the 4.5 µm display deficit. The brightest centre still exceeds short-exposure thresholds and may show residual streaks.

Every output pixel has measured support in at least one band. There are 92 positions with at least one missing band after combining the long and short coverage. At these positions an adjacent measured band supplies a display proxy. The bare IRAC masks mark measured long support. Other masks mark saturation thresholds, short coverage and use, adjacent-tile or extra-cutout contributions where applicable, and alternate-band adjustments. SATMAX is an advisory threshold. The images are for display. Saturated cores do not provide calibrated fluxes.

The independently normalized monochrome layers use the combined exposure measurements before substitute colours. The measured-only control uses the long images without short or alternate-band changes. The processing JSON and DCE ledgers preserve checksums, geometry and exposure details. The dimensions CSV records exported image sizes.

## Reproduction

Restore the native mosaics, coverage maps, additional exposure cutouts, comparison files and ledgers in `spitzer/src-images` and its subdirectories. From the project root run

    python.exe -I tools/combine_week4_429_436_442.py 429 --prepare --export
