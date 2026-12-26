# IC 335

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ic-335-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.32.0/ic-335-hubble-layers.zip) (11 MB). Each grayscale layer shows one stretched filter on the master image grid.

## Field

This 3,820 × 966 RGB16 detail follows the bright edge-on disc. The two Hubble ACS/WFC images share an unobserved inter-chip strip approximately 50 pixels wide below the galaxy. A 3.09° roll and a narrow crop keep that gap outside the image. All output pixels have positive weight in both filters. The field includes less of the faint outer halo and background than the observatory release.

## Inputs and display

Hubble programme 10217, visit 13, target FCC153. The two public MAST drizzled products are F475W (760 s) and F850LP (1,220 s). See `inputs-sha256.json` for their filenames and checksums. The native scale is 0.05 arcsec per pixel.

F475W supplies the cool cyan end of the palette and F850LP the warm orange end. The display uses amplifier sky offsets, smoothing strongest in faint areas, asinh stretching and reduced colour saturation in the smooth disc. Narrow outliers lacking a counterpart were replaced from their own band’s neighbours. In the bright nucleus F850LP loses detail, so intensity there favours the measured F475W and colour fades to neutral. Residual specks and faint gradients can remain. The grayscale layers have their own asinh stretch. Use the FITS files for photometry.

Private workflow: `tools/combine_110111_laptop.py 111 --project --export`.

## Reference

[The beautiful side of IC 335, ESA/Hubble potw1451a](https://esahubble.org/images/potw1451a/) by ESA/Hubble & NASA. Stellar positions provide a matching reference crop for comparison only.
