# NGC 253 · Sculptor Galaxy nucleus

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-253-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.77.0/ngc-253-webb-layers.zip) (77 MB). 6 grayscale layers, 6 masks, measured-only control, source checksums and processing notes. Includes the [3,680 × 2,560 px four-filter wider field](auxiliary/webb-4-filters-context.png) and its incomplete-coverage mask.

Webb NIRCam · 1,440 × 1,440 px · 16-bit RGB · 0.030895 arcsec per output pixel

This 44.49 arcsecond square shows the central starburst of NGC 253. Dust lanes cross the bright stellar field. North lies 154.04° clockwise from up.

## Observations

NASA/ESA/CSA James Webb Space Telescope data via MAST at STScI, programme 1701 (Alberto Bolatto). The central image uses observation 054 on 1 July 2023. Six SUB640 mosaics each contribute 401.84 seconds. This pointing keeps the nucleus away from the long-exposure detector edge. The October archive revision differs from the earlier catalogue checksums. The recovery records identify the exact files by size, archive ETag and local SHA-256. Keep those originals for reproduction.

## Processing

We reprojected each image onto the same tangent plane at the short-wave sampling. A separate similarity transformation for each of the five other bands uses 363–983 compact matches to refine alignment to F140M. The F250M, F335M and F360M images have coarser native pixels of about 0.063 arcsec.

F140M and F164N supply blue. F164N, F212N and F250M contribute to green. The three longer wavelengths supply red. We reduce the influence of the two narrow bands in faint regions to limit low-level background offsets near the edges. The stretch enhances local contrast in the brighter central field and reduces grain elsewhere. The colours represent relative infrared intensity and are unsuitable for photometry.

The white regions of each support mask have reliable input measurements. Of 2,073,600 output pixels, 63 lack one or more bands, mostly near bright sources. All have coverage in at least one band. The display estimates missing samples from neighbouring positions in the same band. The measured-only control excludes the 63 incomplete pixels. Small residual background steps, detector noise and saturated stars may remain.

## Optical comparison

The [Hubble ACS comparison heic0819b](https://esahubble.org/images/heic0819b/) is credited to NASA, ESA, J. Dalcanton and B. Williams (University of Washington), T.A. Rector/University of Alaska Anchorage, T. Abbott and NOAO/AURA/NSF. A fit to 260 compact sources places the optical image on the same field. The comparison contributes no pixels to the reconstruction.

## Reproduction

The workshop's webb/out folder includes six stretched grayscale layers, six masks, processing.json with identifiers, checksums and residual transformations, and image-dimensions.csv with dimensions and hashes. Restore the six SUB640 i2d files and inputs-sha256.json under webb/src-images/supplement. Place the 15,135 × 3,849 px optical comparison under webb/src-images as official.jpg. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_348.py 348 --export

## Wider infrared field

The supporting image webb-4-filters-context.png covers 113.69 × 79.09 arcseconds at **3680 × 2560 px**. It uses the same scale and centre as the six-filter portrait, with north 139.9° clockwise from up. This wider field shows the dust lanes and starburst within the inner disk. It covers only part of the Sculptor Galaxy.

Longer NIRCam mosaics from programme 1701, observation 053 on 3 and 13 November 2023, provide four bands at 4079.97 s each. F140M supplies most of blue, F164N adds to blue and green, F250M contributes to green and red, and F360M gives the longest-wavelength red. Registration uses the FITS WCS and residual stellar fits relative to F250M. The visual stretch uses local contrast and lower contrast at small scales in the faint stellar field.

White in context-incomplete.png marks 670 positions lacking one or more long-exposure samples. All positions have at least one valid long-exposure band. For 555 individual samples near the centre, we substituted the measured same-band values from the shorter July observation, registered using 182 compact F250M source matches. Both observations are calibrated in MJy/sr. Bright sources can vary over this interval, and some detector artefacts may remain near saturation. The remaining 270 individual samples use local same-band averages within gaps of maximum radius 3.2 pixels. context.json records the inputs, transformations, counts and output hash.

To reproduce, restore the four observation 053 i2d files and their inputs-sha256.json in webb/src-images. Run the central image command above first to create the short-exposure projections. Then run

    ..\.venv-composites\Scripts\python.exe -I tools/context_week3_348.py 348 --export
