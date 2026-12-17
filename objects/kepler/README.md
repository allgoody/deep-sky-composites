# Kepler's supernova remnant (SN 1604)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file `kepler-hubble-layers.zip` (62 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

The optical filaments occupy the upper arc and several isolated groups of knots. The 2.54 arcminute square shows part of the remnant. The image does not trace a complete shell.

## Hubble WFC3/UVIS

Programme 12885, PI Ravi Sankrit. Checked the public MAST survey record and cached drizzled product headers on 2026-12-17. Dates and integrations come from DATE-OBS and EXPTIME. Wavelengths are pivot wavelengths in nm from PHOTPLAM.

| MAST product | Date (2013) | Seconds | nm | Principal signal | Display RGB and level |
|---|---|---:|---:|---|---|
| hst_12885_03_wfc3_uvis_f336w_ibzs03_drc.fits | July 2 | 3088 | 335.46 | near ultraviolet | (0.29, 0.12, 1) x 0.13 |
| hst_12885_02_wfc3_uvis_f438w_ibzs02_drc.fits | July 1 | 1094 | 432.57 | blue starlight | (0.09, 0.32, 1) x 1.29 |
| hst_12885_03_wfc3_uvis_f547m_ibzs03_drc.fits | July 2 | 1888 | 544.74 | visible starlight | (0.18, 1, 0.48) x 1.03 |
| hst_12885_01_wfc3_uvis_f656n_ibzs01_drc.fits | July 3 | 9870 | 656.14 | hydrogen H-alpha | (1, 0.161, 0.094) x 1.33 |
| hst_12885_02_wfc3_uvis_f658n_ibzs02_drc.fits | July 1 | 3894 | 658.40 | singly ionised nitrogen [N II] | (1, 0.58, 0.571) x 0.815 |
| hst_12885_01_wfc3_uvis_f814w_ibzs01_drc.fits | July 3 | 935 | 803.42 | red and near-infrared starlight | (1, 0.21, 0.205) x 0.87 |

## Full field

`kepler-A-2013.png` is the 3840 × 3840 field at 0.03962 arcseconds per pixel. North points 38 degrees left of vertical. The [arc](../kepler-arc/README.md) combines older gas observations with the 2013 star field.

## Processing

Run these commands in the workshop after placing the six products and the reference JPEG in `objects/kepler/hubble/src-images/`.

```
python -I tools/combine_kepler.py --layers
python -I tools/experiment_kepler.py --layers
```

The approved output is in `hubble/out/experiment-2013/`. Stars register the images to F547M. We estimate the stellar continuum in both emission bands from F547M and F814W, then smooth the faintest signal more than the bright knots. Scarlet hydrogen and pale pink nitrogen overlap in the white cores. The six display layers include a separate blur map per filter for local contrast.

## Reference and limits

[ESA/Hubble opo0429l](https://esahubble.org/images/opo0429l/) by NASA, ESA and the Hubble Heritage Team (STScI/AURA) covers a smaller area and includes oxygen emission missing from this filter set. Some filament positions differ between epochs. A saturated star near (1626, 955) shows diffraction spikes. Faint grain, coloured specks near the detector crossing around y = 1900 and some residual stars remain. Bright white knots lose some colour detail.

## Credit

NASA/ESA Hubble Space Telescope, programme 12885 (PI Ravi Sankrit), via MAST/STScI. Processing by Mind Margins.
