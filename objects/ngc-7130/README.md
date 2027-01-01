# D030 · NGC 7130

[Full image · 1810 × 1830](hubble-7-filters.png) · [Nucleus · 810 × 810](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.122.0/ngc-7130-hubble-layers.zip)

The 1810 × 1830 master covers 1.33′ × 1.34′ at 0.044″ per pixel. The 810 × 810 close view is an exact native crop starting at (520, 490), with (0, 0) at upper left. ICRS, north 0.00 degrees left of vertical. FITS one-based origin. PNG x and y start at zero. Add matrix_offset before applying pixels_to_source.

The central region of NGC 7130 uses Hubble F475W and F625W from GO 17731, with F110W, F130N and F160W from GO 18095. A detector gap cuts through the nucleus in both main optical filters. The display uses F555W from GO 13683 on a smaller footprint and F435W from GO 17310 for alternate optical information, transferring the local brightness ratio across the gap. These guides do not modify the source layers. The bridge masks indicate where the corresponding main channels are attenuated or replaced and the 555 mask shows the alternate green footprint. The F625W-cluster mask records clustered peaks with no counterpart of similar brightness in the shorter bands. A blend of measured F475W and F110W replaces those samples for display. Two such peaks lie on the displayed right side of the galaxy. The infrared layers are coarser than the optical layers. F555W registration is refined by a subpixel offset. Warmth is driven by red and near-infrared intensity. The faint background is deliberately infrared dominated.

[Comparison](https://www.legacysurvey.org/viewer?ra=327.0813333&dec=-34.95125&layer=ls-dr10) supplied by DESI Legacy Imaging Surveys DR10. This is ground-based survey context for the Hubble field. No comparison JPEG contributes measured intensities to any PNG. Science credit NASA/ESA Hubble, STScI and MAST.

## Reading the files

The display uses an asinh intensity stretch, local contrast and a soft shoulder. The master and detail are 16-bit RGB PNGs. The measured control applies a fixed per-filter normalization and a simple asinh stretch. It leaves incomplete positions black, can clip extremes and omits the display's isolated-sample correction. The isolated and discordant flags record local median replacement of outlying pixels and inconsistent sharp single-filter peaks in the display. They can suppress genuine unresolved peaks. The masks identify the underlying finite measurements independently of display treatment.

Each signal was projected by an affine approximation to the local WCS map. Each Hubble source requires finite SCI and a finite positive WHT. Linear interpolation is normalized by surviving support at each position, requiring at least 0.02 of the footprint. A white filter mask means support, without guaranteeing unsaturated flux. The isolated-sample masks flag local median replacements in the display only. For a supported pixel with 16-bit layer code c, let u = asinh_low + (asinh_high − asinh_low) × c/65535. The projected value is approximately knee × sinh(u). Coefficients and source transformations appear in out/processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Display flags |
|---|---|---:|---:|
| F475W | hst_17731_14_wfc3_uvis_f475w_ifgl14_drc.fits | 52,949 | 1,007 |
| F625W | hst_17731_14_wfc3_uvis_f625w_ifgl14_drc.fits | 52,570 | 527 |
| F110W | hst_18095_05_wfc3_ir_f110w_ifoc05_drz.fits | 0 | 0 |
| F130N | hst_18095_05_wfc3_ir_f130n_ifoc05_drz.fits | 0 | 0 |
| F160W | hst_18095_05_wfc3_ir_f160w_ifoc05_drz.fits | 0 | 0 |
| F555W | hst_13683_02_wfc3_uvis_f555w_iciw02_drc.fits | 2,447,708 | 85 |
| F435W | hst_17310_69_acs_wfc_f435w_jf5569_drc.fits | 35,692 | 248 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
