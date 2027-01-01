# D042 · NGC 4388

[Full image · 995 × 610](webb-5-filters.png) · [Dust contrast · 995 × 610](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.124.0/ngc-4388-webb-layers.zip)

The 995 × 610 master covers 1.84′ × 1.13′ at 0.11092″ per pixel. The alternate colour mapping covers the same full frame. ICRS, north -153.82 degrees left of vertical. FITS one-based origin. PNG x and y start at zero. Add matrix_offset before applying pixels_to_source.

The inner disk combines five mid-infrared MIRI filters from Webb proposal 5627. The rendering places shorter wavelengths in cool colours and longer ones in warm colours. The alternate view emphasizes the shorter aromatic bands in cyan and the longer continuum in red. The bright active nucleus saturates parts of the long exposures. The original measurements remain in their layers. Three additional calibrated subarray exposures from proposal 2064 supply F560W, F1500W and F1800W through a tapered central blend, marked by the short masks. F770W and F1130W receive a weighted contribution from the measured shorter exposures only in the central-guide display mask. The control uses only the five primary filters. The subarray layers preserve separate footprints. Central colours are approximate, and diffraction spikes and faint background structures may be instrumental. The comparison shows the same area in Hubble optical light.

[Comparison](https://esahubble.org/images/potw2550a/) supplied by ESA/Hubble & NASA, S. Veilleux, J. Wang, J. Greene. Sky coordinates and orientation follow the published AVM metadata. No comparison JPEG contributes measured intensities to any PNG. Science credit NASA/ESA/CSA Webb, STScI and MAST.

## Reading the files

The display uses an asinh intensity stretch, local contrast and a soft shoulder. The master and detail are 16-bit RGB PNGs. The measured control applies a fixed per-filter normalization and a simple asinh stretch. It leaves incomplete positions black, can clip extremes and omits the display's isolated-sample correction. The isolated flags record local median replacement of outlying pixels in the display. They can suppress genuine unresolved peaks. The masks identify the underlying finite measurements independently of display treatment.

Each signal was projected by an affine approximation to the local WCS map. Each source requires finite SCI and a finite positive WHT. Linear interpolation is normalized by surviving support at each position, requiring at least 0.02 of the footprint. A white filter mask means support, without guaranteeing unsaturated flux. The isolated-sample masks flag local median replacements in the display only. For a supported pixel with 16-bit layer code c, let u = asinh_low + (asinh_high − asinh_low) × c/65535. The projected value is approximately knee × sinh(u). Coefficients and source transformations appear in processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Display flags |
|---|---|---:|---:|
| F560W | jw05627-o021_t027_miri_f560w_i2d.fits | 9 | 5 |
| F770W | jw05627-o021_t027_miri_f770w_i2d.fits | 22 | 1 |
| F1130W | jw05627-o021_t027_miri_f1130w_i2d.fits | 6 | 0 |
| F1500W | jw05627-o021_t027_miri_f1500w_i2d.fits | 64 | 0 |
| F1800W | jw05627-o021_t027_miri_f1800w_i2d.fits | 68 | 0 |
| subF560W | jw02064-o009_t005_miri_f560w-sub256_i2d.fits | 521,842 | 0 |
| subF1500W | jw02064-o009_t005_miri_f1500w-sub256_i2d.fits | 497,569 | 0 |
| subF1800W | jw02064-o009_t005_miri_f1800w-sub256_i2d.fits | 498,316 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
