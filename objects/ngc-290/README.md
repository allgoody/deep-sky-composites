# D002 · NGC 290

[Full image · 1701 × 1701](hubble-3-filters.png) · [Detail · 802 × 830](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.118.0/ngc-290-hubble-layers.zip)

Small Magellanic Cloud open cluster. **1701 × 1701 px** at 0.05 arcsec per pixel, north about 21.8° clockwise from up. The full frame covers approximately 85 arcsec. The **802 × 830 px** companion starts at (462, 360) and uses a separate, fainter stretch to distinguish bright cluster members and reduce overlapping glare.

HST ACS/WFC, GO 10126 visit 04. F435W, F555W and F814W total exposures are 440, 560 and 560 seconds respectively. NASA/ESA Hubble Space Telescope, STScI/MAST. [ESA/Hubble heic0603c](https://esahubble.org/images/heic0603c/) courtesy ESA and NASA, with acknowledgements to Davide De Martin and Edward W. Olszewski.

The three drizzled frames share a sky grid. Rotate once using bilinear interpolation normalized to finite SCI samples with positive WHT. F435W has complete coverage. F555W and F814W have 8 and 5 missing output samples respectively. The three filters span the full field together.

The control orders F814W, F555W and F435W as red, green and blue. The display uses the three-band mean after local smoothing and sky offsets for brightness. The balance of the longest and shortest wavelengths sets warm and cool star colours. A soft shoulder and a broader contribution to the master preserve faint star wings. Very bright stellar cores can still compress, and detector bleed and diffraction remain visible. A blue single-band streak in the control is greatly suppressed by limiting each smoothed peak to three times the second strongest band plus a noise floor. The master's separate binary `isolated-peak-limit.png` records this operation in white. The detail has a smaller smoothing radius and re-applies the limit on its own grid. The operation may mute some intrinsically extreme colours.

The soft shoulder compresses the brightest individual channels. In the master 2,340 individual channel values round to the 16-bit ceiling. No pixel reaches the ceiling in all three channels together. The supporting detail has no channel at the ceiling.

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
