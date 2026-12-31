# D012 · NGC 6387

[Full image · 886 × 612](hubble-5-filters.png) · [Detail · 442 × 338](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.119.0/ngc-6387-hubble-layers.zip)

The 886 × 612 master faces north up and east left at 0.03962 arcsec per pixel. The 442 × 338 supporting detail is an exact crop beginning at (289, 122), with (0, 0) in the upper left.

NASA/ESA Hubble WFC3 programme 13483 provides ultraviolet F336W, blue F438W, near-red F775W and narrow F502N and F673N. The small companion appears toward the lower left. F775W, F438W and F336W supply luminance. Narrowband light contributes to green and red. Continuum and line contributions are mixed and this is not a map of individual emission lines. Faint residual bright points may reflect detector artifacts.

The comparison uses the lower-resolution DESI Legacy Imaging Surveys DR9 optical viewer at the same sky position. Its published colour stretch brightens the galaxy core. No comparison pixels enter the display.

The sky projection uses the red channel as anchor. A weighted affine resampling on the Hubble WCS accounts for residual translations inferred from common peaks and local correlation, at most three optical pixels. The recipe and channel metadata contain the actual sample positions. All bands have positive coverage throughout the chosen frame.

The display uses noise-dependent smoothing, asinh compression, local contrast and a soft highlight shoulder. Isolated peaks and extreme single-channel outliers are limited in the display only. White in the isolated masks indicates selected peaks. The cross-band masks show a conservative nine-pixel-wide neighbourhood of candidate peaks in which the channel limit is tested, including pixels left unchanged. This may suppress some genuine colour extremes. The control bypasses peak rejection, denoising and local enhancement. It retains the common display mapping. The unaltered registered layers are available separately.

[Published comparison](https://www.legacysurvey.org/viewer?ra=262.0992917&dec=57.5453889&layer=ls-dr9&zoom=15)

A white measurement mask means valid input. The grayscale layer code divided by 65535 is a normalized asinh value. To recover the approximate registered flux, interpolate linearly from asinh_low to asinh_high using this fraction, apply sinh and multiply by knee. Rounding is irreversible. Use the original FITS for quantitative work. The separate comparison JPEG is aligned from its survey centre, north-up scale and field geometry.

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
