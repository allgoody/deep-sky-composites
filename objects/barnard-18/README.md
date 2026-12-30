# DS-577 · Barnard 18

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [barnard-18-spitzer-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.111.0/barnard-18-spitzer-layers.zip) (2 MB). 4 grayscale layers, 5 masks, measured-only control, source checksums and processing notes. Includes a [450 × 300 px 8 µm view](auxiliary/spitzer-8um.png).

The **450 × 300 px** RGB16 master `spitzer-4-filters.png` and **450 × 300 px** supporting view `spitzer-8um.png` show B18-1 in Taurus. At 1.225″ per pixel, the field spans 9.19 × 6.13 arcminutes. North lies 8.5° left of vertical.

## Identity and coverage

The [c2d survey](https://irsa.ipac.caltech.edu/data/SPITZER/C2D/cores.html) lists the B18-1 pointing. The [850 µm position in Table 3](https://arxiv.org/pdf/astro-ph/0609206#page=35) at 04h 31m 55.8s, +24° 32′ 35″ projects to (232.8, 183.1) from the upper left. The published 104″ × 82″ extent is fully inside this frame. The red point near the upper end of the silhouette lies north of the submillimetre peak.

The c2d programme 139 IRAC archive products are the B18-1_A mosaics and their matching coverage maps. Each of the 3.6, 4.5, 5.8 and 8 µm bands is resampled from its own celestial grid using bilinear interpolation. White in the four masks indicates finite signal and positive coverage. Four positions in the shortest band lack measured support. The nearby 4.5 µm band supplies their display brightness.

## Colour and supporting view

The false-colour stretch emphasizes cooler stars and warm diffuse 8 µm background. A tapered blend toward 4.5 and 8 µm around the bright star moderates linear detector streaks in 3.6 and 5.8 µm respectively. Some streaks and diffraction remain. The measured-only control and single-band layers preserve uncorrected structure. The display-correction mask marks changed positions. The supporting 8 µm view compresses stars and emphasizes the low-brightness cloud by combining a median-filtered sky with the stretched single band. It is a visual aid and does not measure optical depth.

The comparison uses a matching AllWISE colour cutout from NASA/JPL-Caltech via CDS HiPS2FITS. Its passbands and angular resolution differ. The image contributes no master pixels.

## Reproduction

Restore the four [Spitzer IRAC mosaics and coverage maps](https://irsa.ipac.caltech.edu/data/SPITZER/C2D/images/CORES/MOSAICS/), checksum manifest and AllWISE comparison files under `spitzer/src-images`. From the project root run

    python.exe -I tools/combine_week4_577.py 577 --export

The processing JSON preserves the input details and crop geometry. The dimensions CSV records exported image sizes. Data from NASA/JPL-Caltech Spitzer, c2d, via IRSA. Processing by Mind Margins.