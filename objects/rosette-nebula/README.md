# Rosette Nebula — a four-band WISE mosaic

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- The repository image measures 3,397 × 3,840 pixels. Download the 4,600 × 5,200 master from [rosette-nebula-wise-4-filters-full.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.25.0/rosette-nebula-wise-4-filters-full.png).
- **Filter layers (wise):** [rosette-nebula-wise-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.25.0/rosette-nebula-wise-layers.zip) (134 MB). Each grayscale layer shows one stretched filter on the master image grid. The layers match the full 4,600 × 5,200 image. The ZIP lists the 16 tiles and 34 supplementary frames.

The young cluster NGC 2244 occupies a central cavity surrounded by clouds of dust. The shorter infrared bands show a field crowded with stars. The longer bands reveal green filaments and red emission around the inner rim.

## Archive inputs

The [AllWISE Atlas](https://irsa.ipac.caltech.edu/ibe/docs/wise/allwise/p3am_cdd/) provided 16 intensity images, totalling 1,073,341,440 bytes. Tile identifiers are 0972p045_ac51, 0972p060_ac51, 0987p045_ac51 and 0987p060_ac51. Each tile contributes four 4095 × 4095 coadds named by tile identifier and the suffix -w1-int-3.fits through -w4-int-3.fits. The W1 and W2 headers span 20 March to 5 October 2010. The W3 and W4 headers span 20–27 March 2010.

| Filter | Wavelength | Display colour |
|---|---:|---|
| W1 | 3.4 µm | blue |
| W2 | 4.6 µm | cyan |
| W3 | 12 µm | green |
| W4 | 22 µm | red |

## Processing and coverage

From the private workshop, run the following command.

    ..\.venv-composites\Scripts\python.exe -I tools\combine_rosette_laptop.py --layers

The wise/out directory contains wise-4-filters.png in 16-bit RGB, a 3397 × 3840 reduction in wise-4-filters-3840.png, preview.jpg and four stretched 16-bit grayscale layers in layers/. The reference JPEG and primary SHA-256 ledger are in wise/src-images/. Supplementary WISE data and a separate URL, byte count and hash record are in wise/src-images/coverage/.

The 4600 × 5200 image samples 1.76 × 1.99 degrees at 1.375 arcseconds per pixel. The gallery description puts north on the left. Matching 74 stars in the distributed JPEG to W2 instead places north 93.02° to the right of vertical. The frame is centred at RA 97.85650°, Dec +4.97436°. The official JPEG was used to check geometry and colour. All sky pixels come from WISE FITS files.

The script reprojects each tile using its sky coordinates. Small isolated holes use neighbouring values in their own band. A robust fit to the overlaps adjusts the tile background levels before a weighted blend. Two long-wavelength bands still had missing samples in the upper right, 50,650 in W3 and 43,885 in W4. A bright linear artifact and an abrupt detector boundary also crossed the right side of the nebula. Test cutouts from the earlier All-Sky Atlas showed similar blank coverage, so both files beginning with strip- are excluded.

The [NASA/IPAC Infrared Science Archive](https://irsa.ipac.caltech.edu/Missions/wise.html) supplied 18 additional pairs of individual W3 and W4 Level 1b exposures, totalling 94,400,640 bytes. The script aligns them by their distortion-corrected sky coordinates. It fits an intensity scale and a background plane for each frame using the clean portion of the corresponding Atlas band. The response fit for frame 03077a101 was outside the accepted range in both bands, so 17 pairs contribute. It takes a median of the aligned exposures to suppress transient features. The two affected areas use that same-band median with a smooth transition at the perimeter. Each previously missing W3 sample had 5–13 measurements in the added frames. The W4 range was 4–12. No other filter supplies missing pixels.

An inverse hyperbolic sine stretch gives the four channels separate black points and strengths. The script then combines them in wavelength order, increases local contrast and compresses the brightest stars.

## Comparison

The [WISE team’s Rosette image](https://wise.ssl.berkeley.edu/gallery_Rosette.html) uses the same four infrared bands. The workshop rendering shows a brighter central ridge and more small blue stars. Native crops retain diffraction spikes and faint streaks, and the sky background can change slightly where tiles meet. The brightest stars have saturated cores. For motion, favour the central rim and avoid extreme magnification of isolated stars. Motion remains untested.

Data from NASA/JPL-Caltech/UCLA, WISE and NEOWISE. Processing by Mind Margins. NASA funded WISE, a joint project of UCLA and the Jet Propulsion Laboratory at Caltech, and NEOWISE, a JPL/Caltech project. Data accessed through the NASA-funded Infrared Science Archive operated by Caltech. See [Wright et al. 2010, AJ 140, 1868](https://doi.org/10.1088/0004-6256/140/6/1868) and the [mission acknowledgments](https://irsa.ipac.caltech.edu/data/WISE/docs/release/All-Sky/expsup/sec1_6b.html).

Reference credit — NASA/JPL-Caltech/WISE Team.
