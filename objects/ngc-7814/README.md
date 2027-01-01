# D029 · NGC 7814

[Full image · 1560 × 1070](hubble-4-filters.png) · [Dust lane · 900 × 640](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.122.0/ngc-7814-hubble-layers.zip)

The 1560 × 1070 master covers 1.03′ × 0.71′ at 0.03962″ per pixel. The 900 × 640 close view is an exact native crop starting at (530, 200), with (0, 0) at upper left. ICRS, north -31.52 degrees left of vertical. FITS one-based origin. PNG x and y start at zero. Add matrix_offset before applying pixels_to_source.

This crop shows the central dust lane of the Little Sombrero Galaxy. The F438W sky solution was shifted by 5.06 and 5.81 output pixels relative to the original projection, using high-pass registration against F555W and F625W across nine patches. The comparison uses the ESA AVM plate with a separate reference-only shift derived from phase correlation. HST GO 17191 provides the 2023 B, V and r data. GO 16691 supplies F814W from December 2021. Colour goes from blue to red in wavelength order. The F814W detector gap uses the measured F625W signal multiplied by a smoothed local ratio for display only. The F814W mask marks native availability. A compact pink point near x=784 y=384 in zero-based master coordinates is much brighter in the earlier F814W data. Its position agrees with the FITS pointing labelled SN2021RHU. This is a multi-epoch colour difference. Positional agreement alone does not establish an identification or a simultaneous colour measurement. A 21-pixel radius around that location is protected from cross-filter peak rejection.

[Comparison](https://esahubble.org/images/potw1505a/) supplied by ESA/Hubble & NASA. Acknowledgement: Josh Barrington. This is separate Hubble imagery from another epoch. No comparison JPEG contributes measured intensities to any PNG. Science credit NASA/ESA Hubble, STScI and MAST.

## Reading the files

The display uses an asinh intensity stretch, local contrast and a soft shoulder. The master and detail are 16-bit RGB PNGs. The measured control applies a fixed per-filter normalization and a simple asinh stretch. It leaves incomplete positions black, can clip extremes and omits the display's isolated-sample correction. The isolated and discordant flags record local median replacement of outlying pixels and inconsistent sharp single-filter peaks in the display. They can suppress genuine unresolved peaks. The masks identify the underlying finite measurements independently of display treatment.

Each signal was projected by an affine approximation to the local WCS map. Each Hubble source requires finite SCI and a finite positive WHT. Linear interpolation is normalized by surviving support at each position, requiring at least 0.02 of the footprint. A white filter mask means support, without guaranteeing unsaturated flux. The isolated-sample masks flag local median replacements in the display only. For a supported pixel with 16-bit layer code c, let u = asinh_low + (asinh_high − asinh_low) × c/65535. The projected value is approximately knee × sinh(u). Coefficients and source transformations appear in out/processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Display flags |
|---|---|---:|---:|
| F438W | hst_17191_16_wfc3_uvis_f438w_iex616_drc.fits | 0 | 7 |
| F555W | hst_17191_18_wfc3_uvis_f555w_iex618_drc.fits | 0 | 0 |
| F625W | hst_17191_17_wfc3_uvis_f625w_iex617_drc.fits | 0 | 0 |
| F814W | hst_16691_60_wfc3_uvis_f814w_ierg60_drc.fits | 34,377 | 276 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
