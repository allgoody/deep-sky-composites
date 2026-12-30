# DS-496 · Cepheus C

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [cepheus-c-spitzer-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.108.0/cepheus-c-spitzer-layers.zip) (17 MB). 4 grayscale layers, 17 masks, measured-only control, source checksums and processing notes. Includes a [623 × 592 px native detail](auxiliary/spitzer-4-filters-detail.png).

The **1230 × 1150 px** RGB16 master `spitzer-4-filters.png` and **623 × 592 px** native detail `spitzer-4-filters-detail.png` share a north-up grid at 0.60 arcsec per pixel. The detail begins at (384, 274) from the master’s upper left.

## Observations

NASA/JPL-Caltech Spitzer Enhanced Imaging Products (SEIP), IRAC, via NASA/IPAC IRSA. Processing by Mind Margins. The detector exposure lists link all four long and short mosaics to Young Cluster Survey AOR 3655936. Counts refer to matching records for the whole archive tile. The tile may also include observations from other programs.

| Band | Survey frames per exposure type | Long SATMAX flags | Short contribution in pixels | Short SATMAX flags | Unavailable after combination |
|---|---:|---:|---:|---:|---:|
| IRAC1 | 36 | 388 | 2,786 | 0 | 0 |
| IRAC2 | 48 | 270 | 2,878 | 0 | 0 |
| IRAC3 | 36 | 89 | 3,739 | 0 | 0 |
| IRAC4 | 48 | 0 | 3,364 | 9 | 130 |

The registered [AllWISE survey image](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS%2FP%2FallWISE%2Fcolor&width=1600&height=1600&fov=0.8&projection=TAN&coordsys=icrs&ra=346.44283&dec=62.50538&format=jpg) is from NASA/JPL-Caltech and WISE via CDS HiPS2FITS. Its resolution and passbands differ from IRAC. A separate panel retains the published framing and colours of [Gutermuth et al. (2009), figure 36](https://arxiv.org/pdf/0906.0201#page=75). Neither comparison contributes pixels to the master.

## Rendering and limitations

IRAC1 through IRAC4 measure 3.6, 4.5, 5.8 and 8.0 µm. Shorter wavelengths map to blue and cyan, longer wavelengths to amber and red. An inverse hyperbolic sine stretch compresses the brightest measurements. Smoothing increases at low signal, with additional local contrast near bright features.

The short integrations share the same sky grid. The median difference in the overlap sets their relative background. They supply measurements at missing or saturated long-exposure samples where available, with additional feathering across bright or affected structures. Short exposures supply 8 µm measurements where the long exposure loses the centre of the group. The narrow yellow feature below the central group corresponds to brighter samples in the long and short 4.5 µm data. This rendering cannot establish its origin. Diffraction and detector streaks around bright stars may affect the colours.

Every position has a measurement in at least one band. At 130 positions the display estimates a missing channel from nearby measurements of the same band by normalized Gaussian smoothing. Saturation thresholds are advisory. Stellar core colours and intensities are unsuitable for photometry.

The four individually normalized layers show measured intensity before the display corrections. Each bare IRAC mask is white where its combined long or short measurement is available. The short masks encode the short exposure weight from 0 to 255. Saturation masks flag measurements reaching SATMAX in each exposure type. The measured-only control uses the same combined measurements and blacks out positions with an incomplete four-band set. The display-correction mask records all saved RGB differences from that control. Processing metadata includes the coordinate system, crop bounds and individual source records.

## Reproduction

Restore the native mosaics, coverage maps, short cutouts, source records and comparisons to `spitzer/src-images` and its subdirectories. Run from the project root

    python.exe -I tools/combine_week4_483_490_496.py 496 --export
