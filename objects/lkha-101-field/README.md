# DS-585 · LkHα 101 field

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [lkha-101-field-spitzer-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.109.0/lkha-101-field-spitzer-layers.zip) (12 MB). 4 grayscale layers, 25 masks, measured-only control, source checksums and processing notes. Includes a [685 × 627 px native detail](auxiliary/spitzer-4-filters-detail.png).

The **1180 × 974 px** RGB16 master `spitzer-4-filters.png` and **685 × 627 px** native detail `spitzer-4-filters-detail.png` share a north-up grid at 0.60 arcsec per pixel. The detail begins at (285, 86) from the master’s upper left.

## Observations

NASA/JPL-Caltech Spitzer Enhanced Imaging Products (SEIP), IRAC, via NASA/IPAC IRSA. Processing by Mind Margins. The detector exposure lists link all four long and short mosaics to Young Cluster Survey AOR 3654144. Counts refer to matching records for the primary archive tile. The tile may also include observations from other programs.

| Band | Survey frames per exposure type | Long SATMAX flags | Short contribution in pixels | Short SATMAX flags | Unavailable after combination |
|---|---:|---:|---:|---:|---:|
| IRAC1 | 30 | 4,255 | 74,803 | 323 | 0 |
| IRAC2 | 18 | 4,317 | 525,116 | 369 | 0 |
| IRAC3 | 29 | 4,217 | 631,908 | 166 | 0 |
| IRAC4 | 18 | 63,261 | 1,149,320 | 304 | 0 |

The registered [AllWISE survey image](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS%2FP%2FallWISE%2Fcolor&width=1600&height=1600&fov=0.8&projection=TAN&coordsys=icrs&ra=67.53558&dec=35.26572&format=jpg) is from NASA/JPL-Caltech and WISE via CDS HiPS2FITS. Its resolution and passbands differ from IRAC. A separate panel retains the published framing and colours of [Gutermuth et al. (2009), figure 7](https://arxiv.org/pdf/0906.0201#page=46). Neither comparison contributes pixels to the master.

## Rendering and limitations

IRAC1 through IRAC4 measure 3.6, 4.5, 5.8 and 8.0 µm. Shorter wavelengths map to blue and cyan, longer wavelengths to amber and red. An inverse hyperbolic sine stretch compresses the brightest measurements. Smoothing increases at low signal, with additional local contrast near bright features.

The short integrations share the same sky grid. The median difference in the overlap sets their relative background. They supply measurements at missing or saturated long-exposure samples where available, with additional feathering across bright or affected structures. The adjacent tile contributes long and short measurements toward the northern rim. Both sets use bilinear sky registration restricted to covered footprints and a per-band median overlap adjustment. The 8 µm layer uses the short exposures throughout to avoid the large intensity offsets around the central star. Diffraction spikes, a faint dark notch to the left of the star and several narrow radial streaks remain. Even the shortest exposures can saturate at the core.

All four bands have measurements at every position. Saturation thresholds are advisory. Stellar core colours and intensities are unsuitable for photometry.

The four individually normalized layers show measured intensity before the display corrections. Each bare IRAC mask is white where its combined long or short measurement is available. The short masks encode the short exposure weight from 0 to 255. Saturation masks flag measurements reaching SATMAX in each exposure type. The measured-only control uses the same combined measurements and blacks out positions with an incomplete four-band set. The display-correction mask records all saved RGB differences from that control. The neighbor masks record the weight of the adjacent tile within each exposure type before the short and long exposures are combined. Processing metadata includes the coordinate system, crop bounds and individual source records.

## Reproduction

Restore the native mosaics, coverage maps, short cutouts, source records and comparisons to `spitzer/src-images` and its subdirectories. Run from the project root

    python.exe -I tools/combine_week4_585_589_595.py 585 --export
