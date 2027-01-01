# DS-524 · BoRG 1632+3736

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [borg-1632-3736-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.91.0/borg-1632-3736-hubble-layers.zip) (21 MB). 5 grayscale layers, 7 masks, measured-only control, source checksums and processing notes. Includes a [480 × 320 px native closeup](auxiliary/hubble-5-filters-detail.png).

**1,630 × 1,310 px** · 16-bit RGB PNG · WFC3 at 0.08 arcsec per pixel

The lower right contains a curved luminous structure and several neighbouring galaxies. The separate 480 × 320 px detail reproduces this region at native sampling, starting at pixel (1150, 990) in zero-based display coordinates. Apparent proximity alone does not establish a physical association.

## Measurements and colour

The [Brightest of Reionizing Galaxies survey (BoRG)](https://archive.stsci.edu/hlsp/borg) version 3 mosaics from Hubble programme 13767 cover this field. The composition uses F350LP, F105W, F125W, F140W, F160W. Its centre is ICRS 247.893158°, +37.604387°. The image follows the native drizzle grid, flipping FITS rows for display and cropping without resampling. North varies with telescope roll. The selected filters align to within 0.1 pixel by WCS at 225 test positions, with source checks recorded in processing.json.

F350LP and F105W supply blue. F105W, F125W and F140W contribute green. The three longest wavelengths supply red. The recipe subtracts a smooth local background estimated from 56 × 56 px block medians, reduces noise in faint areas and applies a colour stretch, inverse hyperbolic sine tone curve, local contrast and highlight compression. These are display colours. Use the original FITS for photometry.

## Coverage

White in each unsupported mask marks nonfinite data or missing positive weight in its matching WHT map. Of 2,135,300 pixels, 133 (0.006%) lack at least one band and 10 lack all selected bands. Only the display estimates missing samples from neighbouring measurements in the same band by a normalized Gaussian average (default sigma 2.1 px). This cannot recover saturated peaks. The grayscale layers show black for missing data. The measured-only control excludes incomplete positions and omits the display repairs and local enhancements.

The F350LP mosaic shows an elongated flare near the bottom, small rings on the left and a narrow streak above them that are absent from the infrared data. Within the optical-exclusion mask (466,618 pixels before feathering), F105W takes the place of F350LP in the display mix with a 16 px Gaussian transition. The mask describes selected regions, including margins. It does not imply every pixel inside is contaminated. Some residual light remains at the edges.

In the 70 × 70 px patch around the infrared detector defect on the curved source, the display also omits individual IR samples below 37% of that band's local median weight. The low-weight mask shows their combined footprint (203 distinct pixels). Normalized smoothing for missing IR values here uses a 3 px sigma throughout each affected filter. The individual layers and control retain the measured low-weight values.

## Provenance and comparison

Data from the NASA/ESA Hubble Space Telescope, WFC3, BoRG collaboration and the Mikulski Archive for Space Telescopes at STScI. The [eHST/ESA WFC3 all-bands survey](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=ESAVO%2FP%2FHST%2FWFC3&width=1530&height=1530&projection=TAN&coordsys=icrs&ra=247.892394346&dec=37.607146463&fov=0.06000000&format=jpg) from the European Hubble archive via CDS HiPS provides the monochrome comparison. Its negative was reversed, contrast adjusted and coordinates resampled to match the native crop. It contributes no pixels to the master.

## Reproduction

Restore the original drizzle mosaics, prefetch-provenance.json, official.jpg and upper-reference.json under hubble/src-images. Restore the weight maps and inputs-sha256.json under its supplement folder. From the workshop root with its Python environment active run

    python.exe -I tools/combine_week4_512_524_535.py 524 --render --export

## Licence of this image

This image uses [BoRG](https://archive.stsci.edu/prepds/borg/) mosaics, a community high-level science product. MAST licenses these products [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) under its [data use policy](https://archive.stsci.edu/publishing/data-use). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. Commercial use is allowed only if the credit stays with the image.

Keep this credit, the licence link and a note of what you changed:

> NASA/ESA Hubble Space Telescope; BoRG team, PI M. Trenti; MAST/STScI, CC BY 4.0. Processing: Mind Margins.
