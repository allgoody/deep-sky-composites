# NGC 6946 · Northeastern spiral arm

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-6946-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.24.0/ngc-6946-hubble-layers.zip) (10 MB). Each grayscale layer shows one stretched filter on the master image grid.

The dust lane near the upper left divides two groups of blue stars. Patches of ionised gas shine red along the arm. The galaxy nucleus falls outside this Hubble pointing. The 1100 × 1740 pixel frame covers 55 × 87 arcseconds near RA 308.75856°, Dec +60.18015° with north up and east left.

## Observations

Three public Hubble ACS/WFC drizzled science products from MAST/STScI cover this field. The archive files were checked for size, FITS structure, programme, filter, weight maps and available checksums. The input inventory records SHA-256 values.

| Programme and principal investigator | Date (UTC) | Band | Exposure | File |
|---|---|---|---:|---|
| 14786, B. Williams | 28 Oct 2016 | F435W | 5610 s | `hst_14786_01_acs_wfc_f435w_jd9g01_drc.fits` |
| 14786, B. Williams | 28 Oct 2016 | F606W | 4478 s | `hst_14786_01_acs_wfc_f606w_jd9g01_drc.fits` |
| 9788, L. Ho | 29 Jul 2004 | F658N | 700 s | `hst_9788_d8_acs_wfc_f658n_j8mxd8_drc.fits` |

## Processing

Run from the workshop root with its isolated Python interpreter.

    ..\.venv-composites\Scripts\python.exe -I tools\combine_ngc6946_laptop.py

The initial two-band trial showed the star clusters but missed the distinctive emission knots. An overlapping F658N observation provides the red detail. The crop avoids chip gaps in all three images. Every output pixel has finite measurements with positive weight in all three bands. The broad bands share a 0.05 arcsecond grid. World coordinates register the narrow band to that grid with a residual sampling correction of +0.53 and −0.115 source pixels in x and y. A check at 597 stellar peaks gave median offsets below 0.08 pixels per axis in both comparisons with F606W.

Independent inverse hyperbolic sine stretches balance F435W in blue and F606W in warm amber. Light smoothing of the colour difference and local luminance contrast bring out the dust filaments. F658N is the longest wavelength. Its red contribution comes from the smoothed narrowband excess after subtracting a scaled F606W continuum estimate and a small noise floor. The F658N grayscale layer shows the stretched measurement before subtraction. This band includes H-alpha and neighbouring [N II] emission. The red overlay is approximate and unsuitable for measuring line fluxes. The colour composite and three grayscale layers use 16-bit samples.

## Comparison

The [NASA Caldwell 12 mosaic](https://science.nasa.gov/mission/hubble/science/explore-the-night-sky/hubble-caldwell-catalog/caldwell-12/) covers a wider part of the galaxy. A similarity fit with 95 matched features locates this cutout near the left edge of that mosaic. The private review includes a locator and a matching excerpt. The mosaic serves only as a comparison. The workshop view resolves more individual stars than the small reference crop. Its red emission remains stronger in some knots. The observations span twelve years and the brightest stars have visible diffraction spikes. Use a portrait inset in a 4K frame. Native stills were inspected. Motion remains untested.

Data from the NASA/ESA Hubble Space Telescope, programmes 14786 and 9788, via MAST/STScI. Processing by Mind Margins.

Reference and locator credit — NASA, ESA and L. Ho (Peking University). Image processing by Gladys Kober (NASA/Catholic University of America). The workshop cropped the comparison and marked the field on the locator.
