# AG Carinae

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file `ag-carinae-hubble-layers.zip` (15 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

Review master `hubble/out/hubble-4-filters.png` is 1856 × 1952 pixels at about 0.0397 arcseconds per pixel. The field spans 73.6 × 77.4 arcseconds, with north about 50 degrees left of vertical and east towards the lower left. We used the central region of the Hubble anniversary picture to stay inside the February coverage of all four filters.

## Observations

Hubble WFC3/UVIS programme 16434, PI Christopher Britt. Programme, PI, dates, pivot wavelengths and exposure times checked on 18 December 2026 against the cached MAST drizzled visit headers. Filter descriptions and reference framing come from the observatory image metadata.

| Filter | Pivot nm | Visit | Date in 2021 | Seconds | Signal | Display RGB and level |
| --- | ---: | --- | --- | ---: | --- | --- |
| F275W | 270.65 | 03 | 25 February | 3000 | Near ultraviolet | (0.052, 0.45, 1) × 0.78 |
| F547M | 544.74 | 04 | 24 February | 2100 | Visible continuum | (0.08, 0.90, 1) × 0.58 |
| F657N | 656.66 | 04 | 24 February | 3600 | Hydrogen alpha and ionised nitrogen | (1, 0.26, 0.055) × 0.945 |
| F845M | 843.82 | 04 | 24 February | 2100 | Far red and near infrared | (1, 0.14, 0.12) × 0.19 |

The same three optical filters in visit 02 on 3 January contribute to repairs at detector trails and diffraction spikes. Their exposures were 2100, 3600 and 2100 seconds respectively. All nine cached products were examined. The visit 01 ultraviolet frame has unusual dark patches and streaks. That frame and the additional visit 03 F657N image are excluded from the final sum.

```
hst_16434_01_wfc3_uvis_f275w_iehh01_drc.fits
hst_16434_02_wfc3_uvis_f547m_iehh02_drc.fits
hst_16434_02_wfc3_uvis_f657n_iehh02_drc.fits
hst_16434_02_wfc3_uvis_f845m_iehh02_drc.fits
hst_16434_03_wfc3_uvis_f275w_iehh03_drc.fits
hst_16434_03_wfc3_uvis_f657n_iehh03_drc.fits
hst_16434_04_wfc3_uvis_f547m_iehh04_drc.fits
hst_16434_04_wfc3_uvis_f657n_iehh04_drc.fits
hst_16434_04_wfc3_uvis_f845m_iehh04_drc.fits
```

## Processing

Run `python -I tools/combine_ag_carinae.py --layers` from the workshop root with those products and `heic2105a-published.jpg` under `objects/ag-carinae/hubble/src-images/`. Add `--reuse` to skip registration only. The script aligns stars to the public reference frame and resamples the science planes with weight maps. Every output pixel has coverage in all four primary images. The registration residuals for those images are about 0.37 to 0.66 pixel.

The saturated central star produces a long detector bleed and four strong diffraction spikes. The January telescope orientation places its artifacts at different angles. In damaged areas we combine alternate same-filter observations with interpolation across the trail and radial estimates in the saturated core. Shorter trails on nearby bright stars use profiles of the same stars measured across the bleed. We reject isolated single-filter hits, smooth faint gas according to signal strength and apply a separate asinh stretch per band. Local contrast and saturation are followed by a soft highlight compression. The four 16-bit display layers, blur maps and JSON settings are in `hubble/out/layers/`. Recombining these reproduces the master within one 8-bit step. Use the original FITS data for measurements.

## Comparison and use

The [Hubble anniversary image heic2105a](https://esahubble.org/images/heic2105a/) by NASA, ESA and STScI provides framing and a visual comparison only. The curved bright knots above the star and the blue filaments on the right align with the published image. Our sky is darker and the blue rim is brighter. The star is saturated. The horizontal strip around y = 977 cannot be recovered exactly. Its repaired halo and charge trail have softer detail and some uneven brightness, with faint residual spikes. A few faint stars may be suppressed at the repair and coloured specks remain near bright stars. Avoid a tight hold on the centre or a horizontal pan along y = 977.

The upper loops near (1000, 715) and the edge at (1390, 940) are useful for a slow move. The whole image fits 4K height at 1.11× with side margins. Limit a short push to 1.5×. At 2×, noise and the repairs are conspicuous. These checks cover still frames only.

## Credit

Data: Hubble, programme 16434 (PI Christopher Britt), from MAST/STScI. Processing: Mind Margins.
