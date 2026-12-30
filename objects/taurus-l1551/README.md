# DS-595 · Taurus L1551

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [taurus-l1551-spitzer-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.109.0/taurus-l1551-spitzer-layers.zip) (18 MB). 4 grayscale layers, 21 mask, measured-only control, source checksums and processing notes. Includes a [681 × 422 px native detail](auxiliary/spitzer-4-filters-detail.png).

The **1460 × 950 px** RGB16 master `spitzer-4-filters.png` and **681 × 422 px** native detail `spitzer-4-filters-detail.png` share a north-up grid at 0.60 arcsec per pixel. The detail begins at (170, 279) from the master’s upper left.

## Observations

NASA/JPL-Caltech Spitzer Enhanced Imaging Products (SEIP), IRAC, via NASA/IPAC IRSA. Processing by Mind Margins. The detector exposure lists link all four long and short mosaics to Young Cluster Survey AOR 3653120. Counts refer to matching records for the primary archive tile. The tile may also include observations from other programs.

| Band | Survey frames per exposure type | Long SATMAX flags | Short contribution in pixels | Short SATMAX flags | Unavailable after combination |
|---|---:|---:|---:|---:|---:|
| IRAC1 | 47 | 413 | 4,701 | 5 | 0 |
| IRAC2 | 32 | 394 | 6,163 | 39 | 0 |
| IRAC3 | 46 | 279 | 27,542 | 0 | 47 |
| IRAC4 | 32 | 909 | 18,120 | 44 | 0 |

The registered [AllWISE survey image](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS%2FP%2FallWISE%2Fcolor&width=1600&height=1600&fov=0.8&projection=TAN&coordsys=icrs&ra=67.93529&dec=18.23256&format=jpg) is from NASA/JPL-Caltech and WISE via CDS HiPS2FITS. Its resolution and passbands differ from IRAC. A separate panel retains the published framing and colours of [Gutermuth et al. (2009), figure 8](https://arxiv.org/pdf/0906.0201#page=47). Neither comparison contributes pixels to the master.

## Rendering and limitations

IRAC1 through IRAC4 measure 3.6, 4.5, 5.8 and 8.0 µm. Shorter wavelengths map to blue and cyan, longer wavelengths to amber and red. An inverse hyperbolic sine stretch compresses the brightest measurements. Smoothing increases at low signal, with additional local contrast near bright features.

The short integrations share the same sky grid. The median difference in the overlap sets their relative background. They supply measurements at missing or saturated long-exposure samples where available, with additional feathering across bright or affected structures. The adjacent long-exposure tile contributes near coverage gaps, using bilinear sky registration restricted to covered footprints and a per-band median overlap adjustment. The detail focuses on the filamentary structure west of the bright stars. The display subtracts a locally estimated sky after limiting bright sources and applies an additive adjustment to a 4.5 µm background step. This adjustment is the measured difference between medians in strips 4–18 pixels outside and inside the discontinuity, feathered over nine pixels. The steps, stellar diffraction and grain in the bright halos are reduced but still present. Diffuse intensities and the nature of individual features cannot be inferred from these colours.

Every position has a measurement in at least one band. At 47 positions the display estimates a missing channel from nearby measurements of the same band by normalized Gaussian smoothing. Saturation thresholds are advisory. Stellar core colours and intensities are unsuitable for photometry.

The four individually normalized layers show measured intensity before the display corrections. Each bare IRAC mask is white where its combined long or short measurement is available. The short masks encode the short exposure weight from 0 to 255. Saturation masks flag measurements reaching SATMAX in each exposure type. The measured-only control uses the same combined measurements and blacks out positions with an incomplete four-band set. The display-correction mask records all saved RGB differences from that control. The neighbor masks record the weight of the adjacent tile within each exposure type before the short and long exposures are combined. The 4.5 µm display adjustment was 0.04645 MJy/sr. Processing metadata includes the coordinate system, crop bounds and individual source records.

## Reproduction

Restore the native mosaics, coverage maps, short cutouts, source records and comparisons to `spitzer/src-images` and its subdirectories. Run from the project root

    python.exe -I tools/combine_week4_585_589_595.py 595 --export
