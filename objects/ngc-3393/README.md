# D034 · NGC 3393

[Full image · 2980 × 1840](hubble-5-filters.png) · [Nucleus · 1110 × 940](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.123.0/ngc-3393-hubble-layers.zip)

The 2980 × 1840 master covers 1.97′ × 1.22′ at 0.03962″ per pixel. The 1110 × 940 close view is an exact native crop starting at (935, 491), with (0, 0) at upper left. ICRS, north 36.80 degrees left of vertical. FITS one-based origin. PNG x and y start at zero. Add matrix_offset before applying pixels_to_source.

The central disk and nucleus use WFC3 imaging from Hubble GO 12185. Ultraviolet and blue light contribute cool tones. F814W traces longer wavelengths, with F110W and F160W enhancing the central infrared light. The IR contribution tapers toward the edges of its smaller detector footprint. A conspicuous linear feature crosses F336W. Over this trail, a tapered mixture of F438W and F814W replaces affected display values. Central registration uses a (+0.64, +0.10) output pixel sampling offset for F336W. A separate narrow diagonal mark in the DR10 comparison is not part of this display. The mask F336W-trail marks the entire tapered area. The control and projected layers preserve the underlying measurements. The two bright stars retain diffraction spikes. This is a central field and some of the outer disk falls outside the frame.

[Comparison](https://www.legacysurvey.org/viewer?ra=162.09775&dec=-25.1620556&layer=ls-dr10) supplied by DESI Legacy Imaging Surveys DR10. This is ground-based survey context for the Hubble field. Its bright core may saturate or show nonphysical colours. No comparison JPEG contributes measured intensities to any PNG. Science credit NASA/ESA Hubble, STScI and MAST.

## Reading the files

The display uses an asinh intensity stretch, local contrast and a soft shoulder. The master and detail are 16-bit RGB PNGs. The measured control applies a fixed per-filter normalization and a simple asinh stretch. It leaves incomplete positions black, can clip extremes and omits the display's isolated-sample correction. The isolated flags record local median replacement of outlying pixels in the display. They can suppress genuine unresolved peaks. The masks identify the underlying finite measurements independently of display treatment.

Each signal was projected by an affine approximation to the local WCS map. Each source requires finite SCI and a finite positive WHT. Linear interpolation is normalized by surviving support at each position, requiring at least 0.02 of the footprint. A white filter mask means support, without guaranteeing unsaturated flux. The isolated-sample masks flag local median replacements in the display only. For a supported pixel with 16-bit layer code c, let u = asinh_low + (asinh_high − asinh_low) × c/65535. The projected value is approximately knee × sinh(u). Coefficients and source transformations appear in processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Display flags |
|---|---|---:|---:|
| F336W | hst_12185_06_wfc3_uvis_f336w_ibig06_drc.fits | 0 | 8 |
| F438W | hst_12185_06_wfc3_uvis_f438w_ibig06_drc.fits | 0 | 12 |
| F814W | hst_12185_06_wfc3_uvis_f814w_ibig06_drc.fits | 0 | 4 |
| F110W | hst_12185_06_wfc3_ir_f110w_ibig06_drz.fits | 2,667,976 | 3 |
| F160W | hst_12185_06_wfc3_ir_f160w_ibig06_drz.fits | 2,666,622 | 3 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
