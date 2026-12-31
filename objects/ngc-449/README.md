# D010 · NGC 449

[Full image · 1180 × 968](hubble-5-filters.png) · [Detail · 690 × 440](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.119.0/ngc-449-hubble-layers.zip)

The 1180 × 968 master faces north up and east left at 0.03962 arcsec per pixel. The 690 × 440 supporting detail is an exact crop beginning at (268, 271), with (0, 0) in the upper left.

NASA/ESA Hubble WFC3 programme 13755 provides the ultraviolet F336W, blue F438W, near-red F814W and infrared F110W and F160W images. F814W carries most of the fine structure. Blue and ultraviolet measurements trace the knots, while the two infrared exposures add light from the inner disk and nucleus. The warm and blue balance is an interpretation of five bands. The infrared measurements are sampled onto the finer optical grid and retain their original resolution.

The reference is the independent SDSS DR17 optical image. Ground-based seeing softens the central source. The large bright track in the alternate Legacy Survey comparison made that comparison less useful. No survey pixels enter the display.

The sky projection uses the red channel as anchor. A weighted affine resampling on the Hubble WCS accounts for residual translations inferred from common peaks and local correlation, at most three optical pixels. The recipe and channel metadata contain the actual sample positions. All bands have positive coverage throughout the chosen frame.

The display uses noise-dependent smoothing, asinh compression, local contrast and a soft highlight shoulder. Isolated peaks and extreme single-channel outliers are limited in the display only. White in the isolated masks indicates selected peaks. The cross-band masks show a conservative nine-pixel-wide neighbourhood of candidate peaks in which the channel limit is tested, including pixels left unchanged. This may suppress some genuine colour extremes. The control bypasses peak rejection, denoising and local enhancement. It retains the common display mapping. The unaltered registered layers are available separately.

[Published comparison](https://skyserver.sdss.org/dr17/VisualTools/navi?ra=19.0302083&dec=33.0895556)

A white measurement mask means valid input. The grayscale layer code divided by 65535 is a normalized asinh value. To recover the approximate registered flux, interpolate linearly from asinh_low to asinh_high using this fraction, apply sinh and multiply by knee. Rounding is irreversible. Use the original FITS for quantitative work. The separate comparison JPEG is aligned from its survey centre, north-up scale and field geometry.

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
