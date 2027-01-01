# D041 · NGC 4150

[Full image · 3900 × 2470](hubble-5-filters.png) · [Nucleus · 1420 × 1140](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.124.0/ngc-4150-hubble-layers.zip)

The 3900 × 2470 master covers 2.58′ × 1.63′ at 0.03962″ per pixel. The 1420 × 1140 close view is an exact native crop starting at (1250, 660), with (0, 0) at upper left. ICRS, north -4.91 degrees left of vertical. FITS one-based origin. PNG x and y start at zero. Add matrix_offset before applying pixels_to_source.

Hubble GO 11360 spans ultraviolet, optical and line-sensitive imaging. F225W and F438W contribute the cooler colours, F555W sets the intermediate colour and F814W with F657N gives warmth. Subpixel registration adjustments use relative structure in the nucleus. Bright isolated single-filter peaks against faint backgrounds were softened in the display by comparison to other filters and a local median. The discordant masks record this treatment, particularly in the noisy ultraviolet layer. It can attenuate genuine single-band sources. A faint row pattern may remain outside the galaxy. The reference and the render use Hubble data.

[Comparison](https://esahubble.org/images/opo1038b/) supplied by NASA, ESA, R.M. Crockett (University of Oxford, U.K.), S. Kaviraj (Imperial College London and University of Oxford, U.K.), J. Silk (University of Oxford), M. Mutchler (Space Telescope Science Institute, Baltimore, USA), R. O'Connell (University of Virginia, Charlottesville, USA), and the WFC3 Scientific Oversight Committee. Sky coordinates and orientation follow the published AVM metadata. No comparison JPEG contributes measured intensities to any PNG. Science credit NASA/ESA Hubble, STScI and MAST.

## Reading the files

The display uses an asinh intensity stretch, local contrast and a soft shoulder. The master and detail are 16-bit RGB PNGs. The measured control applies a fixed per-filter normalization and a simple asinh stretch. It leaves incomplete positions black, can clip extremes and omits the display's isolated-sample correction. The isolated flags record local median replacement of outlying pixels in the display. They can suppress genuine unresolved peaks. The masks identify the underlying finite measurements independently of display treatment.

Each signal was projected by an affine approximation to the local WCS map. Each source requires finite SCI and a finite positive WHT. Linear interpolation is normalized by surviving support at each position, requiring at least 0.02 of the footprint. A white filter mask means support, without guaranteeing unsaturated flux. The isolated-sample masks flag local median replacements in the display only. For a supported pixel with 16-bit layer code c, let u = asinh_low + (asinh_high − asinh_low) × c/65535. The projected value is approximately knee × sinh(u). Coefficients and source transformations appear in processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Display flags |
|---|---|---:|---:|
| F225W | hst_11360_22_wfc3_uvis_f225w_ib6w22_drc.fits | 0 | 104 |
| F438W | hst_11360_21_wfc3_uvis_f438w_ib6w21_drc.fits | 0 | 15 |
| F555W | hst_11360_21_wfc3_uvis_f555w_ib6w21_drc.fits | 0 | 26 |
| F657N | hst_11360_22_wfc3_uvis_f657n_ib6w22_drc.fits | 0 | 68 |
| F814W | hst_11360_22_wfc3_uvis_f814w_ib6w22_drc.fits | 0 | 9 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
