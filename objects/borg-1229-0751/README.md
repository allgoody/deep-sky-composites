# DS-542 · BoRG 1229+0751

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [borg-1229-0751-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.92.0/borg-1229-0751-hubble-layers.zip) (22 MB). 5 grayscale layers, 6 masks, measured-only control, source checksums and processing notes. Includes a [700 × 545 px monochrome optical context](auxiliary/hubble-1-filter-context.png).

**1,610 × 1,386 px** · 16-bit RGB PNG · WFC3 at 0.08 arcsec per pixel

The galaxy near the upper edge continues beyond the infrared footprint. A separate 700 × 545 px optical closeup captures its extended shape using only F350LP, with full weight support. Its monochrome intensity is stored in three identical 16-bit channels.

## Measurements and colour

The [Brightest of Reionizing Galaxies survey (BoRG)](https://archive.stsci.edu/hlsp/borg) version 3 mosaics from Hubble programme 13767 cover this field. The composition uses F350LP, F105W, F125W, F140W, F160W. Its centre is ICRS 187.360650°, +7.858534°. The image follows the native drizzle grid, flipping FITS rows for display and cropping without resampling. North varies with telescope roll. The selected filters align to within 0.18 pixel by WCS at 225 test positions, with source checks recorded in processing.json.

F350LP and F105W supply blue. F105W, F125W and F140W contribute green. The three longest wavelengths supply red. The recipe subtracts a smooth local background estimated from 56 × 56 px block medians, reduces noise in faint areas and applies a colour stretch, inverse hyperbolic sine tone curve, local contrast and highlight compression. These are display colours. Use the original FITS for photometry.

## Coverage

White in each unsupported mask marks nonfinite data or missing positive weight in its matching WHT map. Of 2,231,460 pixels, 31,512 (1.412%) lack at least one band and 19 lack all selected bands. Only the display estimates missing infrared samples from neighbouring measurements in the same band by a normalized Gaussian average (sigma 2.4 px). This cannot recover saturated peaks. The grayscale layers show black for missing data. The measured-only control excludes incomplete positions and omits the display repairs and local enhancements.

A detector gap affects 23,570 optical samples. The display replaces the unavailable F350LP contribution with F105W. The transition extends 14 pixels into supported areas. The F105W-guide mask records the blend, from black for no substitution to white for complete substitution. There are 67,607 pixels with a nonzero guide contribution before 8-bit mask quantization and 67,108 afterwards. The optical layer and control preserve the gap. A field gradient and faint mottling appear in multiple infrared bands. Display processing softens the colour of the weakest fluctuations. Fine speckling remains and should not be read as a catalogue of resolved sources.

## Provenance and comparison

Data from the NASA/ESA Hubble Space Telescope, WFC3, BoRG collaboration and the Mikulski Archive for Space Telescopes at STScI. The [eHST/ESA WFC3 all-bands survey](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=ESAVO%2FP%2FHST%2FWFC3&width=1530&height=1530&projection=TAN&coordsys=icrs&ra=187.360636760&dec=7.858552324&fov=0.06000000&format=jpg) from the European Hubble archive via CDS HiPS provides the monochrome comparison. Its negative was reversed, contrast adjusted and coordinates resampled to match the native crop. It contributes no pixels to the master.

## Reproduction

Restore the original drizzle mosaics, prefetch-provenance.json, official.jpg and upper-reference.json under hubble/src-images. Restore the weight maps and inputs-sha256.json under its supplement folder. From the workshop root with its Python environment active run

    python.exe -I tools/combine_week4_542_549.py 542 --render --export

## Licence of this image

This image uses [BoRG](https://archive.stsci.edu/prepds/borg/) mosaics, a community high-level science product. MAST licenses these products [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) under its [data use policy](https://archive.stsci.edu/publishing/data-use). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. Commercial use is allowed only if the credit stays with the image.

Keep this credit, the licence link and a note of what you changed:

> NASA/ESA Hubble Space Telescope; BoRG team, PI M. Trenti; MAST/STScI, CC BY 4.0. Processing: Mind Margins.
