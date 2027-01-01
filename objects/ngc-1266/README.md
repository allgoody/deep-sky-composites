# D024 · NGC 1266

[Full image · 1740 × 1630](hubble-6-filters.png) · [Nucleus · 850 × 740](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.121.0/ngc-1266-hubble-layers.zip)

The 1740 × 1630 master covers 1.45′ × 1.36′ at 0.05″ per pixel. The 850 × 740 close view is an exact native crop starting at (450, 418), with (0, 0) at upper left. ICRS, north 0.00 degrees left of vertical. FITS one-based origin. PNG x and y start at zero. Add matrix_offset before applying pixels_to_source.

The central dust structure is resolved by combining ACS/WFC visible filters with WFC3 infrared images from GO 12526. The infrared measurements are sampled more coarsely. Display colour follows the relative visible and infrared intensities with local contrast in brightness. The streak masks flag local median suppression of sharp positive events in the optical frames. The faint envelope is predominantly infrared. Near the detector seam, a smoothed F814W support mask reduces optical contributions, without removing sky positions from the output. Compact single-band sources may be attenuated. The horizontal blue line on the right of the comparison is visible in the Legacy JPEG. Three separately tested MIRI subarrays fall outside the galaxy centre on their actual sky grids and contribute no pixels.

[Comparison](https://www.legacysurvey.org/viewer?ra=49.003125&dec=-2.4273611&layer=ls-dr10) supplied by DESI Legacy Imaging Surveys DR10. This is ground-based survey context for the Hubble field. No comparison JPEG contributes measured intensities to any PNG. Science credit NASA/ESA Hubble, STScI and MAST.

## Reading the files

The display uses an asinh intensity stretch, local contrast and a soft shoulder. The master and detail are 16-bit RGB PNGs. The measured control applies a fixed per-filter normalization and a simple asinh stretch. It leaves incomplete positions black, can clip extremes and omits the display's isolated-sample correction. The masks identify the underlying finite measurements independently of display treatment.

Each signal was projected by an affine approximation to the local WCS map. Each Hubble source requires finite SCI and a finite positive WHT. Survey measurements require finite nonzero data. Linear interpolation is normalized by surviving support at each position, requiring at least 0.02 of the footprint. A white filter mask means support, without guaranteeing unsaturated flux. The isolated-sample masks flag local median replacements in the display only. For a supported pixel with 16-bit layer code c, let u = asinh_low + (asinh_high − asinh_low) × c/65535. The projected value is approximately knee × sinh(u). Coefficients and source transformations appear in out/processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Display flags |
|---|---|---:|---:|
| F435W | hst_12526_04_acs_wfc_f435w_jbr704_drc.fits | 0 | 1,012 |
| F555W | hst_12526_04_acs_wfc_f555w_jbr704_drc.fits | 0 | 529 |
| F814W | hst_12526_04_acs_wfc_f814w_jbr704_drc.fits | 80,996 | 3,724 |
| F110W | hst_12526_02_wfc3_ir_f110w_ibr702_drz.fits | 0 | 0 |
| F140W | hst_12526_02_wfc3_ir_f140w_ibr702_drz.fits | 0 | 0 |
| F160W | hst_12526_02_wfc3_ir_f160w_ibr702_drz.fits | 0 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
