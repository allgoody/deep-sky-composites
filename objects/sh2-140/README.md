# DS-478 · Sh2-140

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [sh2-140-spitzer-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.108.0/sh2-140-spitzer-layers.zip) (18 MB). 4 grayscale layers, 28 masks, measured-only control, source checksums and processing notes. Includes a [662 × 532 px native detail](auxiliary/spitzer-4-filters-detail.png).

The **1350 × 1160 px** RGB16 master `spitzer-4-filters.png` and **662 × 532 px** view `spitzer-4-filters-detail.png` share a north-up grid at 0.60 arcsec per pixel. The detail begins at (410, 308) measured from the master’s upper left.

## Data and comparison

NASA/JPL-Caltech Spitzer Enhanced Imaging Products (SEIP), IRAC, via NASA/IPAC IRSA. Processing by Mind Margins. The IRSA detector event lists link the primary mosaics to Young Cluster Survey AOR 3657984 in all four bands. Counts in the table are for the archive tile and can include frames outside this crop. The SEIP mosaics may also include observations from other programs.

| Band | Survey frames long / short | Long SATMAX flags | Short display pixels |
|---|---:|---:|---:|
| IRAC1 | 20 / 20 | 2 | 16,113 |
| IRAC2 | 31 / 31 | 0 | 5,019 |
| IRAC3 | 20 / 20 | 0 | 4,194 |
| IRAC4 | 30 / 30 | 0 | 19,782 |

The registered comparison uses [AllWISE](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS%2FP%2FallWISE%2Fcolor&width=1600&height=1600&fov=0.8&projection=TAN&coordsys=icrs&ra=334.87544&dec=63.3136&format=jpg) from NASA/JPL-Caltech and WISE via CDS HiPS2FITS. Its resolution and passbands differ from IRAC. A separate panel reproduces the upper-left image of [Gutermuth et al. (2009), figure 32](https://arxiv.org/pdf/0906.0201#page=71) for the survey context. The panel retains the paper’s framing. Neither comparison supplies render pixels.

## Display method

IRAC1, IRAC2, IRAC3 and IRAC4 measure 3.6, 4.5, 5.8 and 8.0 µm respectively. Short integrations are aligned by celestial coordinates, adjusted by the median difference in lower-brightness overlap and blended into selected bright or unsupported regions. The false-colour stretch uses stronger smoothing in faint regions and keeps the native sampling around luminous stars. Longer wavelengths contribute warmer tones.

The master combines SEIP tiles 40044851-6 and 40044851-5. The eastern tile is registered, median matched and feathered over 48 pixels at the original coverage edge. Its detector lists identify 44, 28, 44 and 28 matching survey records. The bright centre exceeds even the short-integration limits. Affected 3.6 µm and 4.5 µm display pixels near the central source can use the stronger 5.8 µm signal, and 4.5 µm supplies the remaining central 3.6 µm gaps or severe deficits. The 3.6 and 4.5 µm bands anchor brightness. A limited warm-colour contribution from the 5.8 and 8 µm bands reduces the impact of detector streaks. Some streaks and diffraction spikes remain.

Every output pixel has measured support in at least one band. There are 876 positions with at least one missing band after combining the long and short coverage. At these positions an adjacent measured band supplies a display proxy. The bare IRAC masks mark measured long support. Other masks mark saturation thresholds, short coverage and use, adjacent-tile or extra-cutout contributions where applicable, and alternate-band adjustments. SATMAX is an advisory threshold. The images are for display. Saturated cores do not provide calibrated fluxes.

The independently normalized monochrome layers use the combined exposure measurements before substitute colours. The measured-only control uses the long images without short or alternate-band changes. The processing JSON and DCE ledgers preserve checksums, geometry and exposure details. The dimensions CSV records exported image sizes.

## Reproduction

Restore the native mosaics, coverage maps, additional exposure cutouts, comparison files and ledgers in `spitzer/src-images` and its subdirectories. From the project root run

    python.exe -I tools/combine_week4_465_472_478.py 478 --prepare --export
