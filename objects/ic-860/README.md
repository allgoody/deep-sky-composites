# D028 · IC 860

[Full image · 1680 × 1600](hubble-5-filters.png) · [Detail · 910 × 940](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.122.0/ic-860-hubble-layers.zip)

The 1680 × 1600 master covers 1.11′ × 1.06′ at 0.03962″ per pixel. The 910 × 940 close view is an exact native crop starting at (380, 305), with (0, 0) at upper left. ICRS, north 0.00 degrees left of vertical. FITS one-based origin. PNG x and y start at zero. Add matrix_offset before applying pixels_to_source.

Hubble GO 14715 measurements show the compact dusty centre of IC 860. F275W contributes a low-resolution ultraviolet tint, F438W and F606W trace the optical light, F814W and F160W warm the red channel. Infrared gets extra weight in the low-signal background. Colour is interpretive. The outer envelope remains slightly grainy and very faint blue spots can be detector noise. This field is cropped inside the WFC3 edge and chip gaps.

[Comparison](https://aladin.cds.unistra.fr/AladinLite/?target=198.7647083%2024.6188611&fov=0.04&survey=P/SDSS9/color) supplied by P/SDSS9/color via CDS HiPS2FITS. This is ground-based survey context for the Hubble field. No comparison JPEG contributes measured intensities to any PNG. Science credit NASA/ESA Hubble, STScI and MAST.

## Reading the files

The display uses an asinh intensity stretch, local contrast and a soft shoulder. The master and detail are 16-bit RGB PNGs. The measured control applies a fixed per-filter normalization and a simple asinh stretch. It leaves incomplete positions black, can clip extremes and omits the display's isolated-sample correction. The isolated and discordant flags record local median replacement of outlying pixels and inconsistent sharp single-filter peaks in the display. They can suppress genuine unresolved peaks. The masks identify the underlying finite measurements independently of display treatment.

Each signal was projected by an affine approximation to the local WCS map. Each Hubble source requires finite SCI and a finite positive WHT. Linear interpolation is normalized by surviving support at each position, requiring at least 0.02 of the footprint. A white filter mask means support, without guaranteeing unsaturated flux. The isolated-sample masks flag local median replacements in the display only. For a supported pixel with 16-bit layer code c, let u = asinh_low + (asinh_high − asinh_low) × c/65535. The projected value is approximately knee × sinh(u). Coefficients and source transformations appear in out/processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Display flags |
|---|---|---:|---:|
| F275W | hst_14715_01_wfc3_uvis_f275w_id8n01_drc.fits | 0 | 27 |
| F438W | hst_14715_01_wfc3_uvis_f438w_id8n01_drc.fits | 0 | 635 |
| F606W | hst_14715_02_wfc3_uvis_f606w_id8n02_drc.fits | 0 | 258 |
| F814W | hst_14715_02_wfc3_uvis_f814w_id8n02_drc.fits | 0 | 296 |
| F160W | hst_14715_02_wfc3_ir_f160w_id8n02_drz.fits | 0 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
