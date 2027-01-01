# D023 · NGC 4656

[Full image · 3420 × 3250](hubble-7-filters.png) · [Emission region · 1310 × 1190](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.121.0/ngc-4656-hubble-layers.zip)

The 3420 × 3250 master covers 2.26′ × 2.15′ at 0.03962″ per pixel. The 1310 × 1190 close view is an exact native crop starting at (1570, 390), with (0, 0) at upper left. ICRS, north 82.20 degrees left of vertical. FITS one-based origin. PNG x and y start at zero. Add matrix_offset before applying pixels_to_source.

This is the central field of the Hockey Stick Galaxy. The extended warped disk runs beyond the frame. The seven Hubble WFC3/UVIS bands from programmes 13364 and 13773 are also represented in the ESA release. The UV and blue channels trace young stars, the two V filters supply green and F814W contributes red. Positive F657N excess over the optical continuum emphasizes the warm emission knots. This is a colour interpretation and cannot be used as a line-flux map. The comparison uses the release's field orientation and a small affine refinement from common star positions. The discordant masks mark bright narrow peaks inconsistent with other channels. For display these are replaced with a smoothed maximum from the other normalized bands. This can attenuate genuine single-band peaks. The science layers retain their own WCS.

[Comparison](https://esahubble.org/images/potw1731a/) supplied by ESA/Hubble & NASA. It is a separate rendering from overlapping observations. No comparison JPEG contributes measured intensities to any PNG. Science credit NASA/ESA Hubble, STScI and MAST.

## Reading the files

The display uses an asinh intensity stretch, local contrast and a soft shoulder. The master and detail are 16-bit RGB PNGs. The measured control applies a fixed per-filter normalization and a simple asinh stretch. It leaves incomplete positions black, can clip extremes and omits the display's isolated-sample correction. The masks identify the underlying finite measurements independently of display treatment.

Each signal was projected by an affine approximation to the local WCS map. Each Hubble source requires finite SCI and a finite positive WHT. Survey measurements require finite nonzero data. Linear interpolation is normalized by surviving support at each position, requiring at least 0.02 of the footprint. A white filter mask means support, without guaranteeing unsaturated flux. The isolated-sample masks flag local median replacements in the display only. For a supported pixel with 16-bit layer code c, let u = asinh_low + (asinh_high − asinh_low) × c/65535. The projected value is approximately knee × sinh(u). Coefficients and source transformations appear in out/processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Display flags |
|---|---|---:|---:|
| F275W | hst_13364_52_wfc3_uvis_f275w_icdm52_drc.fits | 0 | 586 |
| F336W | hst_13364_52_wfc3_uvis_f336w_icdm52_drc.fits | 0 | 313 |
| F438W | hst_13364_52_wfc3_uvis_f438w_icdm52_drc.fits | 0 | 139 |
| F547M | hst_13773_28_wfc3_uvis_f547m_icnk28_drc.fits | 14 | 2,307 |
| F555W | hst_13364_52_wfc3_uvis_f555w_icdm52_drc.fits | 0 | 107 |
| F657N | hst_13773_28_wfc3_uvis_f657n_icnk28_drc.fits | 0 | 283 |
| F814W | hst_13364_52_wfc3_uvis_f814w_icdm52_drc.fits | 0 | 154 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
