# DS-597 · CB 34

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [cb-34-spitzer-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.110.0/cb-34-spitzer-layers.zip) (13 MB). 4 grayscale layers, 24 masks, measured-only control, source checksums and processing notes. Includes a [544 × 479 px native detail](auxiliary/spitzer-4-filters-detail.png).

The **1080 × 964 px** RGB16 master `spitzer-4-filters.png` and **544 × 479 px** view `spitzer-4-filters-detail.png` share a north-up grid at 0.60 arcsec per pixel. The detail begins at (260, 225) measured from the master’s upper left.

## Data and comparison

NASA/JPL-Caltech Spitzer Enhanced Imaging Products (SEIP), IRAC, via NASA/IPAC IRSA. Processing by Mind Margins. The IRSA detector event lists link the primary mosaics to Young Cluster Survey AOR 3655424 in all four bands. Counts in the table are for the archive tile and can include frames outside this crop. The SEIP mosaics may also include observations from other programs.

| Band | Survey frames long / short | Long SATMAX flags | Short display pixels |
|---|---:|---:|---:|
| IRAC1 | 36 / 36 | 48 | 61,697 |
| IRAC2 | 36 / 36 | 151 | 3,749 |
| IRAC3 | 36 / 36 | 0 | 20,003 |
| IRAC4 | 36 / 36 | 98 | 2,316 |

The registered comparison uses [AllWISE](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS%2FP%2FallWISE%2Fcolor&width=1600&height=1600&fov=0.8&projection=TAN&coordsys=icrs&ra=86.76571&dec=21.00967&format=jpg) from NASA/JPL-Caltech and WISE via CDS HiPS2FITS. Its resolution and passbands differ from IRAC. A separate panel reproduces the upper-left image of [Gutermuth et al. (2009), figure 10](https://arxiv.org/pdf/0906.0201#page=49) for the survey context. The panel retains the paper’s framing. Neither comparison supplies render pixels.

## Display method

IRAC1, IRAC2, IRAC3 and IRAC4 measure 3.6, 4.5, 5.8 and 8.0 µm respectively. Short integrations are aligned by celestial coordinates, adjusted by the median difference in lower-brightness overlap and blended into selected bright or unsupported regions. The false-colour stretch uses stronger smoothing in faint regions and keeps the native sampling around luminous stars. Longer wavelengths contribute warmer tones.

The field includes the compact group and faint sources on the globule edge. Before colour mixing, the 5.8 µm display subtracts a smoothed row median to moderate the sky slope. A narrow component of the column median is suppressed at 8 µm to reduce vertical detector streaks. These steps can reduce diffuse emission aligned with the detector. In faint regions where the long 3.6 and 5.8 µm integrations have gaps, a feathered blend toward the 4.5 and 8 µm display signals respectively limits noise in the shorter integrations. Bright stars retain visible diffraction spikes and some detector banding. A central source exceeds the short 3.6 µm saturation threshold.

Every output pixel has measured support in at least one band. There are 1,255 positions with at least one missing band after combining the long and short coverage. Where data are missing, an adjacent measured band supplies a display proxy. The bare IRAC masks mark measured long support. Other masks mark saturation thresholds, short coverage and use, and alternate-band adjustments. SATMAX is an advisory threshold. The images are for display. Saturated cores do not provide calibrated fluxes.

The independently normalized monochrome layers use the combined exposure measurements before substitute colours. The measured-only control uses the long images without short or alternate-band changes. The processing JSON and DCE ledgers preserve checksums, geometry and exposure details. The dimensions CSV records exported image sizes.

## Reproduction

Restore the native mosaics, coverage maps, additional exposure cutouts, comparison files and ledgers in `spitzer/src-images` and its subdirectories. From the project root run

    python.exe -I tools/combine_week4_597.py 597 --prepare --export
