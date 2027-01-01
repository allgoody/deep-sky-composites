# D022 · NGC 4396

[Full image · 3100 × 2688](hubble-legacy-4-filters.png) · [Detail · 1020 × 1040](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.121.0/ngc-4396-hubble-layers.zip)

The 3100 × 2688 master covers 2.58′ × 2.24′ at 0.05″ per pixel. The 1020 × 1040 close view is an exact native crop starting at (414, 1252), with (0, 0) at upper left. ICRS, north 12.00 degrees left of vertical. FITS one-based origin. PNG x and y start at zero. Add matrix_offset before applying pixels_to_source.

The inclined disk is traced by the red F657N emission regions and the blue star-forming knots. Hubble WFC3/UVIS measurements from GO 18103 were combined with DESI Legacy Imaging Surveys DR10 g, r and z. Four Hubble frames from visit 23 (F275W, F438W, F555W, F814W) have pronounced streaks, stray light or poor registration and are excluded. F657N comes from a distinct visit, 60. The ground-based optical data supply broad colour and give a measured background near detector boundaries. They have coarser resolution than Hubble. The g-isolated mask marks a straight g-only streak in the lower left. Measured r values at the same positions, scaled to the local g/r ratio, replace the streak in the display only. The line-reject mask marks local median filtering of anomalous narrow-band peaks, with stricter rejection near the detector seam. Residual small bright spots may be instrumental. The F657N excess is a display estimate, not continuum-subtracted line photometry.

[Comparison](https://www.legacysurvey.org/viewer?ra=186.4950833&dec=15.6714722&layer=ls-dr10) supplied by DESI Legacy Imaging Surveys DR10. The JPEG shares optical survey measurements with this field. No comparison JPEG contributes measured intensities to any PNG. Science credit NASA/ESA Hubble, STScI and MAST, plus DESI Legacy Imaging Surveys, NOIRLab, NSF and DOE.

## Reading the files

The display uses an asinh intensity stretch, local contrast and a soft shoulder. The master and detail are 16-bit RGB PNGs. The measured control applies a fixed per-filter normalization and a simple asinh stretch. It leaves incomplete positions black, can clip extremes and omits the display's isolated-sample correction. The masks identify the underlying finite measurements independently of display treatment.

Each signal was projected by an affine approximation to the local WCS map. Each Hubble source requires finite SCI and a finite positive WHT. Survey measurements require finite nonzero data. Linear interpolation is normalized by surviving support at each position, requiring at least 0.02 of the footprint. A white filter mask means support, without guaranteeing unsaturated flux. The isolated-sample masks flag local median replacements in the display only. For a supported pixel with 16-bit layer code c, let u = asinh_low + (asinh_high − asinh_low) × c/65535. The projected value is approximately knee × sinh(u). Coefficients and source transformations appear in out/processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Display flags |
|---|---|---:|---:|
| F657N | hst_18103_60_wfc3_uvis_f657n_ifoq60_drc.fits | 68,036 | 888 |
| g | g.fits | 0 | 901 |
| r | r.fits | 0 | 0 |
| z | z.fits | 0 | 0 |


Data courtesy [DESI Legacy Imaging Surveys](https://www.legacysurvey.org/acknowledgment/), DR10, including DECaLS and the DECam teams.

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
