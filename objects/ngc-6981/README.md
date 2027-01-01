# D016 · NGC 6981

[Full image · 3000 × 3000](hubble-5-filters.png) · [Detail · 1160 × 900](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.120.0/ngc-6981-hubble-layers.zip)

The 3000 × 3000 master faces north up and east left at 0.03962 arcsec per pixel. The 1160 × 900 supporting image is a direct native crop at (958, 1060) measured from the top left.

NASA/ESA Hubble WFC3/UVIS programme 13297 supplies F275W, F336W and F438W. ACS/WFC programme 10775 supplies F606W and F814W. The shorter wavelengths build the blue channel, while F606W and F814W add light from cooler stars. Stellar colours are interpretive. The field covers the central cluster. Fainter stars continue beyond the frame.

The ACS observations are resampled onto the finer UVIS grid. Small offsets from stellar motion between visits, saturated cores, diffraction spikes, detector trails and isolated bright pixels can persist. At the F438W detector gap, F606W and F336W share the blue contribution. The transition follows the weight maps. The display also limits single-band spikes and adds a small diffuse component from the observed light of each star.

The positive-weight finite measurements cover the full display in at least one band. At 107,060 pixels at least one band lacks coverage. The display uses the remaining measurements there. The measured-only control sets incomplete pixels to black and omits the cosmetic corrections and local contrast enhancement. The individual 16-bit grayscale layers show each registered input before display corrections. White marks measured positions in the per-filter masks. Separate isolated-pixel masks mark local median substitutions. Use the original FITS for quantitative work.

## Comparison and layers

The comparison uses ESA/Hubble & NASA image potw1001a, rotated and cropped using the embedded sky orientation and stellar correlations. The ACS-only comparison covers a wider field than our reconstruction. No reference pixels enter any reconstruction.

[Published comparison](https://esahubble.org/images/potw1001a/)

A white measurement mask means valid input. The grayscale layer code divided by 65535 is a normalized asinh value. To recover the approximate registered flux, interpolate linearly from asinh_low to asinh_high using this fraction, apply sinh and multiply by knee. Rounding is irreversible. The processing record stores the fitted sky transformations and display flags.

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
