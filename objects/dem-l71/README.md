# DEM L71

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file `dem-l71-hubble-layers.zip` (37 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

This 2,880 × 2,880 view of the supernova remnant in the Large Magellanic Cloud spans 114 arcseconds at about 0.03962 arcseconds per pixel. North points 41.6 degrees right of vertical. The red shell extends about 1,900 pixels horizontally and 1,950 pixels vertically.

## Hubble observations

The cached MAST WFC3/UVIS visit 04 products for programme 13282 (PI You-Hua Chu) total 2,036,712,960 bytes. FITS headers checked 18 December 2026 give observation dates, integration times, PHOTPLAM pivot wavelengths and calibrated units of electrons per second. The existing archive survey and local products supplied the data. The reference JPEG metadata identifies the bands.

| Filter | Date, March 2014 | Seconds | Pivot, nm | Signal | RGB and level |
| --- | ---: | ---: | ---: | --- | --- |
| F475W | 4 | 1070 | 477.26 | blue starlight | (0.075, 0.28, 1) × 1.07 |
| F555W | 5 | 1137 | 530.82 | visible starlight | (0.18, 1, 0.28) × 0.91 |
| F656N | 5 | 1350 | 656.14 | hydrogen H-alpha emission | (1, 0.26, 0.165) × 1.04 |
| F814W | 5 | 1070 | 803.42 | near-infrared starlight | (1, 0.075, 0.05) × 1.02 |

- `hst_13282_04_wfc3_uvis_f475w_icco04_drc.fits`
- `hst_13282_04_wfc3_uvis_f555w_icco04_drc.fits`
- `hst_13282_04_wfc3_uvis_f656n_icco04_drc.fits`
- `hst_13282_04_wfc3_uvis_f814w_icco04_drc.fits`

## Rebuild

With the four products and `potw1633a-published.jpg` under `objects/dem-l71/hubble/src-images/`, run from the private workshop root.

```
python -I tools/combine_dem_l71.py --layers
```

Add `--reuse` to reuse the registered planes. All four science grids coincide. The press framing and 2,244 matched stars set the common orientation and crop. The published image contributes no colour. The crop starts at (1020, 108) on the reference grid and excludes the bright star to the left of the shell, leaving just its diffraction spikes and part of its detector streak.

We repair low-weight outliers and the saturation streak with adjacent samples from the same band. A weighted continuum estimate from the wide bands suppresses stellar signal in H-alpha. A blend of Gaussian scales keeps sharp hydrogen ridges and smooths faint emission. The local contrast and highlight settings are in `hubble/out/layers/hubble-4-filters-layers.json`. The four 16-bit display layers and their blur maps reproduce the master within one 8-bit step. Use the FITS files for photometry.

## Review and limitations

[ESA/Hubble potw1633a](https://esahubble.org/images/potw1633a/) by ESA/Hubble & NASA, Y. Chu uses blue, green, red and red in wavelength order. The paired upper filaments, lower arc, bright right-hand knots and stars align in the matched comparison. Our stronger hydrogen stretch reveals the faint lower shell at the cost of more visible mottling. The weakest interior patches may be noise. The broad bands produce whiter star cores. A few residual coloured specks and dark points remain in the gas. Two left-side stars near y = 786 show faint horizontal distortion from the readout streak. The narrow detector crossing has reduced depth near x = 1,000. No continuous gap is visible.

Four trials separated diffuse hydrogen from pixel noise, reduced stellar halos, corrected the bright streak and removed large detector hits. The full-field 4K still fits the square at 2,160 pixels high with side margins. Follow the fork near (820, 1070) to the top rim near (1580, 690), or feature the bend near (2170, 1770). Use native scale for holds. The tested 1.5× crop from (160, 230) to (2720, 1670) fills 3840 × 2160 but shows softer gas and should be brief. These checks cover stills only.

## Credit

Data: Hubble, programme 13282 (PI You-Hua Chu), from MAST/STScI. Processing: Mind Margins.
