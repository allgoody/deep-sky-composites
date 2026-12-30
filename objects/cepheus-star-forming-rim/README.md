# DS-572 · Cepheus star-forming rim

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [cepheus-star-forming-rim-spitzer-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.109.0/cepheus-star-forming-rim-spitzer-layers.zip) (17 MB). 4 grayscale layers, 24 masks, measured-only control, source checksums and processing notes. Includes a [656 × 524 px native detail](auxiliary/spitzer-4-filters-detail.png).

The **1300 × 1080 px** RGB16 master `spitzer-4-filters.png` and **656 × 524 px** view `spitzer-4-filters-detail.png` share a north-up grid at 0.60 arcsec per pixel. The detail begins at (295, 270) measured from the master’s upper left.

## Data and comparison

NASA/JPL-Caltech Spitzer Enhanced Imaging Products (SEIP), IRAC, via NASA/IPAC IRSA. Processing by Mind Margins. The IRSA detector event lists link the primary mosaics to Young Cluster Survey AOR 3658240 in all four bands. Counts in the table are for the archive tile and can include frames outside this crop. The SEIP mosaics may also include observations from other programs.

| Band | Survey frames long / short | Long SATMAX flags | Short display pixels |
|---|---:|---:|---:|
| IRAC1 | 48 / 48 | 343 | 8,064 |
| IRAC2 | 48 / 48 | 41 | 54,989 |
| IRAC3 | 48 / 48 | 87 | 1,592 |
| IRAC4 | 48 / 48 | 258 | 135,758 |

The registered comparison uses [AllWISE](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS%2FP%2FallWISE%2Fcolor&width=1600&height=1600&fov=0.8&projection=TAN&coordsys=icrs&ra=1.01679&dec=68.56617&format=jpg) from NASA/JPL-Caltech and WISE via CDS HiPS2FITS. Its resolution and passbands differ from IRAC. A separate panel reproduces the upper-left image of [Gutermuth et al. (2009), figure 1](https://arxiv.org/pdf/0906.0201#page=40) for the survey context. The panel retains the paper’s framing. Neither comparison supplies render pixels.

## Display method

IRAC1, IRAC2, IRAC3 and IRAC4 measure 3.6, 4.5, 5.8 and 8.0 µm respectively. Short integrations are aligned by celestial coordinates, adjusted by the median difference in lower-brightness overlap and blended into selected bright or unsupported regions. The false-colour stretch uses stronger smoothing in faint regions and keeps the native sampling around luminous stars. Longer wavelengths contribute warmer tones.

The framing follows the edge of the S171 globule. The 4.5 µm long image has several detector streaks near the embedded stars. The display blends toward the 3.6 µm measurements in faint areas around these gaps to reduce noise from short integrations. In the 3.6 and 4.5 µm bands, a few gaps remain in the measured layers near the outer stars. Their display colours use the paired signal. The luminous cluster includes saturated stars.

Every output pixel has measured support in at least one band. There are 1,491 positions with at least one missing band after combining the long and short coverage. Where data are missing, an adjacent measured band supplies a display proxy. The bare IRAC masks mark measured long support. Other masks mark saturation thresholds, short coverage and use, and alternate-band adjustments. SATMAX is an advisory threshold. The images are for display. Saturated cores do not provide calibrated fluxes.

The independently normalized monochrome layers use the combined exposure measurements before substitute colours. The measured-only control uses the long images without short or alternate-band changes. The processing JSON and DCE ledgers preserve checksums, geometry and exposure details. The dimensions CSV records exported image sizes.

## Reproduction

Restore the native mosaics, coverage maps, additional exposure cutouts, comparison files and ledgers in `spitzer/src-images` and its subdirectories. From the project root run

    python.exe -I tools/combine_week4_511_572_579.py 572 --prepare --export
