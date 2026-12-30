# DS-454 · MWC 297 field

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [mwc-297-field-spitzer-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.107.0/mwc-297-field-spitzer-layers.zip) (4 MB). 4 grayscale layers, 21 mask, measured-only control, source checksums and processing notes. Includes a [404 × 411 px native detail](auxiliary/spitzer-4-filters-detail.png).

The **485 × 645 px** RGB16 master `spitzer-4-filters.png` and **404 × 411 px** view `spitzer-4-filters-detail.png` share a north-up grid at 0.60 arcsec per pixel. The detail begins at (40, 140) measured from the master’s upper left.

## Observations

NASA/JPL-Caltech Spitzer Enhanced Imaging Products (SEIP), IRAC, via NASA/IPAC IRSA. Processing by Mind Margins. The detector exposure lists link all four long and short mosaics to Young Cluster Survey AOR 3657216. Counts below refer to matching records for the whole archive tile. The tile may also include observations from other programs.

| Band | Survey frames per exposure type | Long SATMAX flags | Short contribution | Unavailable after combination |
|---|---:|---:|---:|---:|
| IRAC1 | 24 | 73 | 34,076 | 0 |
| IRAC2 | 33 | 29 | 23,963 | 0 |
| IRAC3 | 24 | 0 | 70,852 | 4,690 |
| IRAC4 | 33 | 10,101 | 284,584 | 0 |

The registered [AllWISE survey image](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS%2FP%2FallWISE%2Fcolor&width=1600&height=1600&fov=0.6&projection=TAN&coordsys=icrs&ra=276.95575&dec=-3.82056&format=jpg) is from NASA/JPL-Caltech and WISE via CDS HiPS2FITS. Its resolution and passbands differ from IRAC. A separate panel shows the published field from [Gutermuth et al. (2009), figure 21](https://arxiv.org/pdf/0906.0201#page=60) in the paper’s framing. Neither comparison contributes to the master.

## Rendering and limitations

IRAC1 through IRAC4 measure 3.6, 4.5, 5.8 and 8.0 µm. The false-colour stretch assigns the shorter wavelengths cooler tones and the longer wavelengths warmer tones. An inverse hyperbolic sine stretch compresses the brightest measurements. Smoothing is strongest at low signal, with additional local contrast near bright features.

The short integrations share the same sky grid. The median difference in the overlap sets their relative background. They supply measurements at missing or saturated long-exposure samples where available, with additional feathering across bright or affected structures. The 4.5 µm channel shows a displaced green reflection on the right. The framing excludes the outer patch and limits the contribution of the short 4.5 µm exposure on that side. The two surrounding arcs remain in view. The star saturates the detector, and diffraction spikes and narrow readout stripes remain visible across it. The 5.8 µm channel has gaps even in the short exposure. The display smooths a few sharply depressed samples at the stellar core using nearby measurements. Individual drop masks identify those samples.

All positions have measured support in at least one band. At 4,690 positions, the display estimates a missing channel from nearby samples of the same band by normalized Gaussian smoothing. Saturation thresholds are advisory. Stellar core colours and intensities should not be used for photometry.

The four individually normalized layers show measured intensity before the display corrections. Each bare IRAC mask is white where its combined long or short measurement is available. The short masks encode the short exposure weight from 0 to 255. Saturation masks flag measurements reaching SATMAX in each exposure type. The measured-only control uses the same combined measurements and blacks out positions with an incomplete four-band set. The display-correction mask records all saved RGB differences from that control. Processing metadata includes the coordinate system, crop bounds and individual source records.

## Reproduction

Restore the native mosaics, coverage maps, short cutouts, source records and comparisons to `spitzer/src-images` and its subdirectories. Run from the project root

    python.exe -I tools/combine_week4_447_454_460.py 454 --export
