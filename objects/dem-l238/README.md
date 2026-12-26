# DEM L238 · Large Magellanic Cloud

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [dem-l238-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.53.0/dem-l238-hubble-layers.zip) (55 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes.

The RGB16 master measures 3,990 × 3,980 px at the Hubble WFC3/UVIS scale of 0.03962 arcsec per pixel. The field covers about 158 × 158 arcsec centred on RA 83.57449°, Dec −70.55631°. North points 8.15° left of up. Expanding the initial 110 arcsec field and rotating the grid let the curved filaments near both edges remain visible without filling empty corners.

## Hubble observations

[NASA/ESA HST programme 13282](https://www.stsci.edu/cgi-bin/get-proposal-info?id=13282&observatory=HST), visit 08. The four calibrated mosaics from [MAST](https://mast.stsci.edu/) were obtained through the same pointing. F475W (1,070 s), F555W (1,190 s) and F814W (1,131 s) map mainly to blue, green and red. F656N (1,350 s) traces hydrogen emission in amber. The colours are interpretive. The master contains only optical Hubble data.

The pipeline reprojects co-registered count-rate images with their weight maps. All four filters cover the entire crop. Central stellar registration residuals relative to F814W are below 0.05 pixels. To reveal faint emission, it reduces broad-band continuum in the narrow band and excludes bright stellar peaks from a local weighted average. Faint line emission is smoothed more than bright edges. Stars use a separate nonlinear stretch. Speckling near faint filaments and saturation of the brightest stellar cores limit interpretation.

All four 16-bit grayscale layers and support masks measure 3,990 × 3,980 px. White marks measured coverage. The 1,995 × 1,990 px preview and 1,030 × 800 px native detail have no labels.

## Private comparison

The [Chandra release](https://chandra.harvard.edu/photo/2007/deml238/more.html) covers two remnants. DEM L238 is on the right, with DEM L249 farther left. The comparison uses the [optical MCELS image](https://chandra.harvard.edu/photo/2007/deml238/deml238_opt.tif), credited to NOAO/CTIO/MCELS. The 209 × 209 px crop matches the Hubble field by morphology, with normalized correlation 0.824 at the lower resolution of the reference. The 1,080 × 1,082 px locator marks its position in the wider field. The 648 × 648 px Chandra context image also includes X-rays, credited to NASA/CXC/NCSU/K. Borkowski. No reference pixels enter the composite.

Run with verified inputs in the lab.

```powershell
& ..\.venv-composites\Scripts\python.exe -I out/week2-batch15/render247.py --export
```
