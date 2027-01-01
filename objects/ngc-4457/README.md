# D035 · NGC 4457

[Full image · 2170 × 1770](hubble-4-filters.png) · [Nuclear dust · 800 × 715](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.123.0/ngc-4457-hubble-layers.zip)

The 2170 × 1770 master covers 1.43′ × 1.17′ at 0.03962″ per pixel. The 800 × 715 close view is an exact native crop starting at (655, 525), with (0, 0) at upper left. ICRS, north 0.00 degrees left of vertical. FITS one-based origin. PNG x and y start at zero. Add matrix_offset before applying pixels_to_source.

GO 17502 visit 59 F657N supplies the warm line-sensitive channel, including continuum, and GO 15133 F160W supplies cooler near-infrared structure. All pixels have both. Four visit 22 images of GO 17502 show central artifacts or compromised overlap and are excluded from all outputs. Their recovery records are retained. The smaller GO 15133 F475W and F814W subarrays add local high-frequency contrast and colour where both are available, tapering at their boundaries. F814Wb labels the replacement file. Registration against F657N uses approximate source offsets (+0, +5), (+0.35, +4.8) and (+5.5, -2.5) on the output grid for F475W, F814Wb and F160W respectively. These derive from the nucleus and nearby structure. Residual shifts and resolution differences can affect colour at compact sources. Small aligned blue flecks in the close view may be detector marks. One position in the detail lacks F475W support, retaining the line-sensitive and infrared information. The measured control is limited to the four-channel intersection. The large black margins of that control reflect the optical subarray boundary.

[Comparison](https://www.legacysurvey.org/viewer?ra=187.245875&dec=3.5705833&layer=ls-dr10) supplied by DESI Legacy Imaging Surveys DR10. This is ground-based survey context for the Hubble field. Its bright core may saturate or show nonphysical colours. No comparison JPEG contributes measured intensities to any PNG. Science credit NASA/ESA Hubble, STScI and MAST.

## Reading the files

The display uses an asinh intensity stretch, local contrast and a soft shoulder. The master and detail are 16-bit RGB PNGs. The measured control applies a fixed per-filter normalization and a simple asinh stretch. It leaves incomplete positions black, can clip extremes and omits the display's isolated-sample correction. The isolated flags record local median replacement of outlying pixels in the display. They can suppress genuine unresolved peaks. The masks identify the underlying finite measurements independently of display treatment.

Each signal was projected by an affine approximation to the local WCS map. Each source requires finite SCI and a finite positive WHT. Linear interpolation is normalized by surviving support at each position, requiring at least 0.02 of the footprint. A white filter mask means support, without guaranteeing unsaturated flux. The isolated-sample masks flag local median replacements in the display only. For a supported pixel with 16-bit layer code c, let u = asinh_low + (asinh_high − asinh_low) × c/65535. The projected value is approximately knee × sinh(u). Coefficients and source transformations appear in processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Display flags |
|---|---|---:|---:|
| F657N | hst_17502_59_wfc3_uvis_f657n_ifab59_drc.fits | 0 | 103 |
| F160W | hst_15133_40_wfc3_ir_f160w_idkv40_drz.fits | 0 | 0 |
| F475W | hst_15133_40_wfc3_uvis_f475w_idkv40_drc.fits | 2,775,865 | 4 |
| F814Wb | hst_15133_40_wfc3_uvis_f814w_idkv40_drc.fits | 2,775,473 | 11 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
