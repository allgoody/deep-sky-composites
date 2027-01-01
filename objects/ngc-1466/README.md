# D040 · NGC 1466

[Full image · 3150 × 3120](hubble-3-filters.png) · [Cluster detail · 1270 × 1240](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.124.0/ngc-1466-hubble-layers.zip)

The 3150 × 3120 master covers 2.62′ × 2.60′ at 0.05″ per pixel. The 1270 × 1240 close view is an exact native crop starting at (900, 960), with (0, 0) at upper left. ICRS, north 104.94 degrees left of vertical. FITS one-based origin. PNG x and y start at zero. Add matrix_offset before applying pixels_to_source.

The star cluster combines Hubble ACS F606W and F814W with WFC3 F336W from proposal 14164. The optical bands cover the entire image. The blue channel includes ultraviolet information where measured and tapers toward an optical colour estimate near the edge of the smaller ultraviolet footprint. The two optical bands also carry the main brightness estimate. Long diffraction spikes and crowded unresolved stars remain. Both the reference and the render use Hubble data.

[Comparison](https://esahubble.org/images/potw1852a/) supplied by ESA/Hubble & NASA. Sky coordinates and orientation follow the published AVM metadata. No comparison JPEG contributes measured intensities to any PNG. Science credit NASA/ESA Hubble, STScI and MAST.

## Reading the files

The display uses an asinh intensity stretch, local contrast and a soft shoulder. The master and detail are 16-bit RGB PNGs. The measured control applies a fixed per-filter normalization and a simple asinh stretch. It leaves incomplete positions black, can clip extremes and omits the display's isolated-sample correction. The isolated flags record local median replacement of outlying pixels in the display. They can suppress genuine unresolved peaks. The masks identify the underlying finite measurements independently of display treatment.

Each signal was projected by an affine approximation to the local WCS map. Each source requires finite SCI and a finite positive WHT. Linear interpolation is normalized by surviving support at each position, requiring at least 0.02 of the footprint. A white filter mask means support, without guaranteeing unsaturated flux. The isolated-sample masks flag local median replacements in the display only. For a supported pixel with 16-bit layer code c, let u = asinh_low + (asinh_high − asinh_low) × c/65535. The projected value is approximately knee × sinh(u). Coefficients and source transformations appear in processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Display flags |
|---|---|---:|---:|
| F336W | hst_14164_03_wfc3_uvis_f336w_icw803_drc.fits | 863,128 | 1,047 |
| F606W | hst_14164_01_acs_wfc_f606w_jcw801_drc.fits | 0 | 122 |
| F814W | hst_14164_02_acs_wfc_f814w_jcw802_drc.fits | 0 | 147 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
