# D036 · NGC 4631

[Full image · 925 × 720](webb-5-filters.png) · [Dust contrast · 925 × 720](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.123.0/ngc-4631-webb-layers.zip)

The 925 × 720 master covers 1.71′ × 1.33′ at 0.11092″ per pixel. The alternate colour mapping covers the same full frame. ICRS, north 1.78 degrees left of vertical. FITS one-based origin. PNG x and y start at zero. Add matrix_offset before applying pixels_to_source.

Webb MIRI GO 5627 shows the dusty disk of the Whale Galaxy. The first rendering maps F560W towards blue, F770W and F1130W towards cyan and green, and the longer wavelengths towards red. The alternate view emphasizes dust structure with cyan for the aromatic-feature channels and red for F1500W and F1800W. The shorter wavelength helps distinguish the stellar component in the primary view. Both use all five channels throughout this section of the galaxy. The optical comparison uses the ESA/Hubble sky solution. At this scale small registration differences are visible, including several pixels at a bright foreground star.

[Comparison](https://esahubble.org/images/potw1146a/) supplied by ESA/Hubble & NASA. This uses optical wavelengths. No comparison JPEG contributes measured intensities to any PNG. Science credit NASA/ESA/CSA Webb, STScI and MAST.

## Reading the files

The display uses an asinh intensity stretch, local contrast and a soft shoulder. The master and detail are 16-bit RGB PNGs. The measured control applies a fixed per-filter normalization and a simple asinh stretch. It leaves incomplete positions black, can clip extremes and omits the display's isolated-sample correction. The isolated flags record local median replacement of outlying pixels in the display. They can suppress genuine unresolved peaks. The masks identify the underlying finite measurements independently of display treatment.

Each signal was projected by an affine approximation to the local WCS map. Each source requires finite SCI and a finite positive WHT. Linear interpolation is normalized by surviving support at each position, requiring at least 0.02 of the footprint. A white filter mask means support, without guaranteeing unsaturated flux. The isolated-sample masks flag local median replacements in the display only. For a supported pixel with 16-bit layer code c, let u = asinh_low + (asinh_high − asinh_low) × c/65535. The projected value is approximately knee × sinh(u). Coefficients and source transformations appear in processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Display flags |
|---|---|---:|---:|
| F560W | jw05627-o025_t028_miri_f560w_i2d.fits | 0 | 51 |
| F770W | jw05627-o025_t028_miri_f770w_i2d.fits | 0 | 0 |
| F1130W | jw05627-o025_t028_miri_f1130w_i2d.fits | 0 | 0 |
| F1500W | jw05627-o025_t028_miri_f1500w_i2d.fits | 0 | 0 |
| F1800W | jw05627-o025_t028_miri_f1800w_i2d.fits | 0 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
