# M51 - the Whirlpool Galaxy and its companion NGC 5195

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- `hubble-4-filters.png` here is reduced to 7,680 × 5,280 px. The full-size image (11,264 × 7,744 px) is the release file [m51-hubble-4-filters-full.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.13.0/m51-hubble-4-filters-full.png).
- **Filter layers (hubble):** release file [m51-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.13.0/m51-hubble-layers.zip) (449 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

Follow the dark dust lanes out from the Whirlpool's nucleus. One arm crosses in front of the bright companion at upper right. Blue clusters and pink knots of glowing gas trace the arms.

## Image and credits

The full master is 11,264 × 7,744 pixels at 0.05 arcsec per pixel. North is about 92° clockwise from the top. The field spans 9.39 × 6.45 arcmin. A 7,680 × 5,280 copy is also available for smaller downloads.

**Data** from NASA/ESA Hubble, ACS/WFC, programme 10452 (PI Steven V. W. Beckwith). The [Hubble Heritage Team (STScI/AURA) M51 v1.0 science mosaics](https://archive.stsci.edu/prepds/m51/) were supplied by MAST/STScI. **Processing by Mind Margins** includes alignment, cropping, defect suppression, continuum subtraction, brightness and colour rendering.

The source mosaics are High-Level Science Products under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Keep the source credit, link and description of changes with reused material, including the individual layers. See the [MAST data-use policy](https://archive.stsci.edu/publishing/data-use). Our CC0 dedication covers our own processing.

## Four monochrome mosaics

The [archive file list](https://archive.stsci.edu/prepds/m51/datalist.html), [reduction notes](https://archive.stsci.edu/pub/hlsp/m51/h_m51_v1_rdm.txt), FITS headers and MAST observation records were checked on 18 December 2026. Hubble observed six overlapping fields from 12 to 22 January 2005. Each mosaic is 8,600 × 12,200 pixels. Total times below sum all six fields, so a single sky position received only a fraction of that time.

| Filter | Light recorded | Mosaic | Total exposure | Display colour |
| --- | --- | --- | ---: | --- |
| F435W | Blue starlight | `h_m51_b_s05_drz_sci.fits` | 16,320 s | Blue |
| F555W | Visible starlight | `h_m51_v_s05_drz_sci.fits` | 8,160 s | Green |
| F658N | Hydrogen-alpha and nearby nitrogen emission after continuum subtraction | `h_m51_h_s05_drz_sci.fits` | 15,640 s | Pink |
| F814W | Near-infrared starlight | `h_m51_i_s05_drz_sci.fits` | 8,160 s | Orange-red |

The team excluded one 680-second F658N frame with elevated background and masked a satellite trail in another. The F658N total here follows the release header and reduction notes. The monochrome images are in count-rate units according to the drizzle output keywords.

## Reproduction

Run in the private workshop repository, using the `hubble-b` subfolder for this version.

```text
python -I tools/fetch_m51_b.py --list
python -I tools/fetch_m51_b.py
python -I tools/ref_m51_b.py
python -I tools/check_m51_b.py
python -I tools/combine_m51_b.py --layers
```

The optional commands `python -I tools/fetch_m51_b.py --quick` and `python -I tools/combine_m51_b.py --quick` use the archive's block-averaged science images for test views. The final master uses the full-resolution science images. Four lower-resolution weight maps show exposure coverage and identify the shallow detector strip.

The four mosaics come from the same programme. Small registration offsets still vary across the six fields. We aligned F435W, F658N and F814W to F555W by measuring the same sky patches in each band and blending the local corrections across field overlaps. The largest initial offset was about 1.6 pixels in the blue channel. Median residuals per field measured less than 0.2 pixel. The common frame was measured against the release using 1,837 matched features. The image was reoriented and cropped in a single resampling step, with enough margin to exclude unobserved corners. All sky detail and colour come from the science mosaics. The reference sets the framing and allows direct comparison of structure and appearance.

A continuum estimate from F555W and F814W removes most starlight from F658N. The line layer favours emission that persists across neighbouring pixels. A special check in the thin, shallow strip of tile 4 rejects isolated cosmic-ray hits using local F658N values. Each broad band has an asinh stretch and an exponential shoulder to preserve detail in the bright cores. F658N contributes less where stellar continuum dominates, particularly in the nuclei. Colour noise fades in the faintest sky. The four 16-bit grey layers plus the colour coefficients and highlight curve in `layers.json` reconstruct the master exactly with the workshop script. These display layers are unsuitable for photometry.

## Comparison

The reference is [ESA/Hubble heic0506a](https://esahubble.org/images/heic0506a/), credited to NASA, ESA, S. Beckwith (STScI) and the Hubble Heritage Team (STScI/AURA). The luminance structure of both nuclei, the bridge, the arm clusters and the dust lanes matches the reference. Our sky is darker and smoother, the companion looks warmer, and the line-emitting knots are pinker. The new data resolve individual stars in the lower arm that appeared doubled in our original sky-cell test. At native size a few faint seams and small coloured specks remain. The shallow strip near y = 5900 contains some isolated residuals. The deepest shadows lose faint colour, and the brightest nuclei look softer than in the press image. The emission layer is intentionally softer than the broad bands.

## Framing

Positions in the full master are measured from the top left. The Whirlpool nucleus lies near (4258, 3675), the bright lower-arm complex near (2120, 5234), the dust bridge near (7912, 1581) and the centre of NGC 5195 near (9471, 2517). For UHD start with the whole pair fitted to the frame height. Limit sustained moves to 1.5 screen pixels per master pixel, about 5.38× from the fitted view.
