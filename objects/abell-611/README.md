# Abell 611

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [abell-611-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.73.0/abell-611-hubble-layers.zip) (87 MB). 9 grayscale layers, 18 masks, measured-only control, source checksums and processing notes.

Hubble ACS/WFC and WFC3/IR · 2,430 × 2,250 px · 16-bit RGB · 0.05 arcsec per output pixel

A long, thin gravitational arc curves around the bright central galaxy. The display is cropped to the main lens and its neighbouring galaxies. The arc follows the measured optical and infrared data.

## Data and processing

NASA/ESA Hubble CLASH programme 12460, PI Marc Postman, retrieved from MAST at STScI. Five visits are represented by nine drizzled products in seven bands from January to April 2012. [Comparison image heic2213a](https://esahubble.org/images/heic2213a/) by ESA/Hubble, NASA, P. Kelly, M. Postman, J. Richard and S. Allen.

Stellar matches checked the FITS registration on the ACS F814W visit A5 grid after reprojection. In the display, F435W and F814W each combine visits A5 and B5. The second pointing crosses the detector gap at a different angle. The blend excludes contaminated gap edges and tapers the relative weights over 18 pixels. The two B5 layers and their used masks record the additional coverage. The control retains A5 alone in these filters. Restore both B5 files and provenance.json to hubble/src-images/supplement for reproduction.

F435W, F475W and F814W supply most of the blue and green channels. The four WFC3/IR bands F105W, F125W, F140W and F160W combine with F814W for red. Local optical contrast from F814W and F475W sharpens features also visible in the infrared. The infrared measurements help trace diffuse light and support the optical crossing where both chip gaps coincide. At field edges lacking infrared coverage, the display relies on F814W. The display suppresses isolated optical excursions, reduces background grain and uses an inverse hyperbolic sine stretch. Some detector noise and variation in depth remain. The infrared observations have lower spatial resolution than the output grid.


## Files and reproduction

The measured-only control applies the display stretch without cosmetic correction. Positions missing any filter are black in this control. Each 16-bit grayscale layer shows one aligned band before outlier corrections. White marks unsupported positions in the unsupported masks and the areas considered for display corrections in the outlier masks. These images are intended for visual interpretation. The comparison JPEG contributes no pixels to the reconstruction.

The workshop's hubble/out folder includes inputs.json with source identifiers and checksums, levels.json with scaling parameters, registration.json with candidate fits and image-dimensions.csv with measured dimensions. Restore the drizzled products, prefetch-provenance.json and official.jpg under hubble/src-images. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_379_396_419.py 396 --stage --force --prepare --level --render --export
