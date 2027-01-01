# D064 · NGC 4496A (Webb)

[Full image · 3300 × 2670](webb-3-filters.png) · [NGC 4496B · 1520 × 1350](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.128.0/ngc-4496a-webb-layers.zip)

The 3300 × 2670 master covers 1.70′ × 1.38′ at 0.031″ per pixel. The 1520 × 1350 detail is an exact crop beginning at (240, 1220), with (0, 0) at upper left. North is 24.9° right of vertical.

NIRCam samples the stellar body of NGC 4496A and the projected second spiral, NGC 4496B. F150W supplies the finest spatial detail. F335M includes emission near 3.3 microns as well as starlight. This display does not isolate a continuum-subtracted emission line. To reduce faint vertical detector structure in each display band, a bounded median profile correction removes rapid column-to-column changes in overlapping strips. Residual stripes or low-signal texture may remain. The measured layers and control retain the original signal. The published Hubble comparison samples different wavelengths.

## Sources and interpretation

The registered measurements come from NASA/ESA/CSA Webb, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://esahubble.org/images/potw2209a/) comes from ESA/Hubble & NASA, T. Boeker, B. Holwerda, Dark Energy Survey, DOE, FNAL/DECam, CTIO/NOIRLab/NSF/AURA, SDSS Acknowledgement : R. Colombari. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F150W, F300M and F335M. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F150W | jw03707-o074_t033_nircam_clear-f150w_i2d.fits | 37 | 161 | 21 |
| F300M | jw03707-o074_t033_nircam_clear-f300m_i2d.fits | 0 | 4 | 0 |
| F335M | jw03707-o074_t033_nircam_clear-f335m_i2d.fits | 0 | 2 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
