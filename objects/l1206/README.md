# DS-483 · L1206

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [l1206-spitzer-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.108.0/l1206-spitzer-layers.zip) (7 MB). 4 grayscale layers, 17 masks, measured-only control, source checksums and processing notes. Includes a [475 × 407 px native detail](auxiliary/spitzer-4-filters-detail.png).

The **886 × 588 px** RGB16 master `spitzer-4-filters.png` and **475 × 407 px** native detail `spitzer-4-filters-detail.png` share a north-up grid at 0.60 arcsec per pixel. The detail begins at (187, 154) from the master’s upper left.

## Observations

NASA/JPL-Caltech Spitzer Enhanced Imaging Products (SEIP), IRAC, via NASA/IPAC IRSA. Processing by Mind Margins. The detector exposure lists link all four long and short mosaics to Young Cluster Survey AOR 3656704. Counts refer to matching records for the whole archive tile. The tile may also include observations from other programs.

| Band | Survey frames per exposure type | Long SATMAX flags | Short contribution in pixels | Short SATMAX flags | Unavailable after combination |
|---|---:|---:|---:|---:|---:|
| IRAC1 | 48 | 199 | 1,173 | 7 | 0 |
| IRAC2 | 48 | 181 | 1,471 | 7 | 0 |
| IRAC3 | 48 | 113 | 1,792 | 0 | 0 |
| IRAC4 | 48 | 0 | 15,042 | 2 | 0 |

The registered [AllWISE survey image](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS%2FP%2FallWISE%2Fcolor&width=1600&height=1600&fov=0.8&projection=TAN&coordsys=icrs&ra=337.19254&dec=64.22531&format=jpg) is from NASA/JPL-Caltech and WISE via CDS HiPS2FITS. Its resolution and passbands differ from IRAC. A separate panel retains the published framing and colours of [Gutermuth et al. (2009), figure 33](https://arxiv.org/pdf/0906.0201#page=72). Neither comparison contributes pixels to the master.

## Rendering and limitations

IRAC1 through IRAC4 measure 3.6, 4.5, 5.8 and 8.0 µm. Shorter wavelengths map to blue and cyan, longer wavelengths to amber and red. An inverse hyperbolic sine stretch compresses the brightest measurements. Smoothing increases at low signal, with additional local contrast near bright features.

The short integrations share the same sky grid. The median difference in the overlap sets their relative background. They supply measurements at missing or saturated long-exposure samples where available, with additional feathering across bright or affected structures. The southern edge stops before a small gap in the 8 µm mosaic. The short exposure covers the diagonal gaps in longer exposures. Its noisier 8 µm samples are smoothed in the display. Stellar diffraction spikes, a faint diagonal residual in the southwest and some detector reflections remain.

All four bands have measurements at every position. Saturation thresholds are advisory. Stellar core colours and intensities are unsuitable for photometry.

The four individually normalized layers show measured intensity before the display corrections. Each bare IRAC mask is white where its combined long or short measurement is available. The short masks encode the short exposure weight from 0 to 255. Saturation masks flag measurements reaching SATMAX in each exposure type. The measured-only control uses the same combined measurements and blacks out positions with an incomplete four-band set. The display-correction mask records all saved RGB differences from that control. Processing metadata includes the coordinate system, crop bounds and individual source records.

## Reproduction

Restore the native mosaics, coverage maps, short cutouts, source records and comparisons to `spitzer/src-images` and its subdirectories. Run from the project root

    python.exe -I tools/combine_week4_483_490_496.py 483 --export
