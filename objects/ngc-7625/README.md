# D018 · NGC 7625

[Full image · 1940 × 1850](hubble-6-filters.png) · [Detail · 786 × 736](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.120.0/ngc-7625-hubble-layers.zip)

The 1940 × 1850 master faces north up and east left at 0.03962 arcsec per pixel. The 786 × 736 supporting image is a direct native crop at (528, 563) measured from the top left.

NASA/ESA Hubble programme 17128 provides WFC3/UVIS F336W and F555W, plus WFC3/IR F105W, F125W and F160W. The ultraviolet and visible bands resolve compact knots and dust along the central lanes. The longer wavelengths add warmth at the nucleus and within the disk. They retain their coarser original resolution on the optical pixel grid. ACS/WFC F606W from Hubble programme 15445 contributes the dominant optical detail and covers the detector gap across the UVIS dust lanes. High-pass correlations in the central 1400 pixels place all bands at zero residual integer shift relative to F555W after corrections of up to five UVIS pixels. The palette interprets the six bands.

For display, isolated optical peaks with weak infrared support are attenuated. The optical-discordant mask records that test, and each near-infrared discordance mask marks peaks suppressed in favour of adjacent passbands. This can understate real colour anomalies. The bright southern point source retains a saturated core and a small halo. The F336W and F555W contributions diminish at the chip gap. The comparison and control do not restore any missing samples.

The positive-weight finite measurements cover the full display in at least one band. At 65,309 pixels at least one band lacks coverage. The display uses the remaining measurements there. The measured-only control sets incomplete pixels to black and omits the cosmetic corrections and local contrast enhancement. The individual 16-bit grayscale layers show each registered input before display corrections. White marks measured positions in the per-filter masks. Separate isolated-pixel masks mark local median substitutions. Use the original FITS for quantitative work.

## Comparison and layers

The DESI Legacy Imaging Surveys DR9 optical comparison is placed using its survey cutout geometry. Ground-based seeing softens the fine structure. No reference pixels enter any reconstruction.

[Published comparison](https://www.legacysurvey.org/viewer?ra=350.1255417&dec=17.2255556&layer=ls-dr9)

A white measurement mask means valid input. The grayscale layer code divided by 65535 is a normalized asinh value. To recover the approximate registered flux, interpolate linearly from asinh_low to asinh_high using this fraction, apply sinh and multiply by knee. Rounding is irreversible. The processing record stores the fitted sky transformations and display flags.

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
