# DS-442 · VY Mon nursery

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [vy-mon-nursery-spitzer-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.107.0/vy-mon-nursery-spitzer-layers.zip) (14 MB). 4 grayscale layers, 25 masks, measured-only control, source checksums and processing notes. Includes a [484 × 511 px native detail](auxiliary/spitzer-4-filters-detail.png).

The **1120 × 1070 px** RGB16 master `spitzer-4-filters.png` and **484 × 511 px** view `spitzer-4-filters-detail.png` share a north-up grid at 0.60 arcsec per pixel. The detail begins at (313, 216) measured from the master’s upper left.

## Data and comparison

NASA/JPL-Caltech Spitzer Enhanced Imaging Products (SEIP), IRAC, via NASA/IPAC IRSA. Processing by Mind Margins. The IRSA detector event lists link the primary mosaics to Young Cluster Survey AOR 3658496 in all four bands. Each band has the same number of matching long and short records. Counts in the table are for the archive tile and can include frames outside this crop. The SEIP mosaics may also include observations from other programs.

| Band | Survey frames per exposure type | Long SATMAX flags | Short display pixels |
|---|---:|---:|---:|
| IRAC1 | 48 | 666 | 0 |
| IRAC2 | 48 | 560 | 0 |
| IRAC3 | 48 | 206 | 0 |
| IRAC4 | 48 | 0 | 116,951 |

The registered comparison uses [AllWISE](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS%2FP%2FallWISE%2Fcolor&width=1600&height=1600&fov=0.52&projection=TAN&coordsys=icrs&ra=97.7772&dec=10.4374&format=jpg) from NASA/JPL-Caltech and WISE via CDS HiPS2FITS. Its resolution and passbands differ from IRAC. A separate panel reproduces the upper-left image of [Gutermuth et al. (2009), figure 15](https://arxiv.org/pdf/0906.0201#page=54) for the survey context. The panel retains the paper’s framing. Neither comparison supplies render pixels.

## Display method

IRAC1, IRAC2, IRAC3 and IRAC4 measure 3.6, 4.5, 5.8 and 8.0 µm respectively. Short integrations are aligned by celestial coordinates, adjusted by the median difference in lower-brightness overlap and blended into selected bright or unsupported regions. The false-colour stretch uses stronger smoothing in faint regions and keeps the native sampling around luminous stars. Longer wavelengths contribute warmer tones.

The field includes VY Mon and the curved rim to its north. The original 8 µm image has a large cross-shaped gap. Two short-exposure cutouts restore most of that signal. Short exposures at the three other wavelengths were checked but contribute no display pixels because of streaks and noise near the bright central star. The 5.8 µm horizontal detector streak is moderated with 8 µm intensity. The affected 8 µm column south of the star uses a graded blend with the 3.6 and 5.8 µm signals. The alternate masks record these display changes. The bright centre is saturated and the diffraction spikes and some detector streaks remain visible.

Every output pixel has measured support in at least one band. There are 429 positions with at least one missing band after combining the long and short coverage. At these positions an adjacent measured band supplies a display proxy. The bare IRAC masks mark measured long support. Other masks mark saturation thresholds, short coverage and use, adjacent-tile or extra-cutout contributions where applicable, and alternate-band adjustments. SATMAX is an advisory threshold. The images are for display. Saturated cores do not provide calibrated fluxes.

The independently normalized monochrome layers use the combined exposure measurements before substitute colours. The measured-only control uses the long images without short or alternate-band changes. The processing JSON and DCE ledgers preserve checksums, geometry and exposure details. The dimensions CSV records exported image sizes.

## Reproduction

Restore the native mosaics, coverage maps, additional exposure cutouts, comparison files and ledgers in `spitzer/src-images` and its subdirectories. From the project root run

    python.exe -I tools/combine_week4_429_436_442.py 442 --prepare --export
