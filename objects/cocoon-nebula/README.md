# DS-472 · Cocoon Nebula

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [cocoon-nebula-spitzer-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.108.0/cocoon-nebula-spitzer-layers.zip) (40 MB). 4 grayscale layers, 27 masks, measured-only control, source checksums and processing notes. Includes a [1,052 × 925 px native detail](auxiliary/spitzer-4-filters-detail.png).

The **1860 × 1750 px** RGB16 master `spitzer-4-filters.png` and **1052 × 925 px** view `spitzer-4-filters-detail.png` share a north-up grid at 0.60 arcsec per pixel. The detail begins at (457, 395) measured from the master’s upper left.

## Data and comparison

NASA/JPL-Caltech Spitzer Enhanced Imaging Products (SEIP), IRAC, via NASA/IPAC IRSA. Processing by Mind Margins. The IRSA detector event lists link the primary mosaics to Young Cluster Survey AOR 3651072 in all four bands. Counts in the table are for the archive tile and can include frames outside this crop. The SEIP mosaics may also include observations from other programs.

| Band | Survey frames long / short | Long SATMAX flags | Short display pixels |
|---|---:|---:|---:|
| IRAC1 | 54 / 54 | 355 | 79,806 |
| IRAC2 | 67 / 67 | 291 | 10,521 |
| IRAC3 | 54 / 54 | 2 | 17,180 |
| IRAC4 | 67 / 67 | 97 | 865,602 |

The registered comparison uses [AllWISE](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS%2FP%2FallWISE%2Fcolor&width=1600&height=1600&fov=0.8&projection=TAN&coordsys=icrs&ra=328.38079&dec=47.25414&format=jpg) from NASA/JPL-Caltech and WISE via CDS HiPS2FITS. Its resolution and passbands differ from IRAC. A separate panel reproduces the upper-left image of [Gutermuth et al. (2009), figure 30](https://arxiv.org/pdf/0906.0201#page=69) for the survey context. The panel retains the paper’s framing. Neither comparison supplies render pixels.

## Display method

IRAC1, IRAC2, IRAC3 and IRAC4 measure 3.6, 4.5, 5.8 and 8.0 µm respectively. Short integrations are aligned by celestial coordinates, adjusted by the median difference in lower-brightness overlap and blended into selected bright or unsupported regions. The false-colour stretch uses stronger smoothing in faint regions and keeps the native sampling around luminous stars. Longer wavelengths contribute warmer tones.

Three extra short-integration cutouts test coverage at the northern and southern edges. The 8 µm cutout restores a thin diagonal gap in the south. The 3.6 and 5.8 µm mosaic footprints stop within the northern margin. Across that boundary, 4.5 and 8 µm respectively provide the display colour, feathered with the primary bands and matched by the median difference in the adjacent overlap. The mask for each alternate includes the transition zone. Compare the long-only control to see the irregular original limits.

Every output pixel has measured support in at least one band. There are 103,229 positions with at least one missing band after combining the long and short coverage. At these positions an adjacent measured band supplies a display proxy. The bare IRAC masks mark measured long support. Other masks mark saturation thresholds, short coverage and use, adjacent-tile or extra-cutout contributions where applicable, and alternate-band adjustments. SATMAX is an advisory threshold. The images are for display. Saturated cores do not provide calibrated fluxes.

The independently normalized monochrome layers use the combined exposure measurements before substitute colours. The measured-only control uses the long images without short or alternate-band changes. The processing JSON and DCE ledgers preserve checksums, geometry and exposure details. The dimensions CSV records exported image sizes.

## Reproduction

Restore the native mosaics, coverage maps, additional exposure cutouts, comparison files and ledgers in `spitzer/src-images` and its subdirectories. From the project root run

    python.exe -I tools/combine_week4_465_472_478.py 472 --prepare --export
