# D052 · NGC 6496 (Hubble)

[Full image · 2970 × 2650](hubble-4-filters.png) · [Cluster detail · 1400 × 1220](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.126.0/ngc-6496-hubble-layers.zip)

The 2970 × 2650 master covers 1.96′ × 1.75′ at 0.03962″ per pixel. The 1400 × 1220 detail is an exact crop beginning at (760, 720), with (0, 0) at upper left. North is 4.14° right of vertical.

The displayed cluster field combines the WFC3 ultraviolet and blue filters with the supplementary ACS F606W exposure. Stellar registration refined its sampling offset by a fraction of a pixel horizontally and about 1.7 pixels vertically. The separate GO 10775 F814W candidate did not register reliably in this field and was excluded. The false colours distinguish ultraviolet from visible-light morphology. The brightest stars show diffraction and detector saturation artifacts. In the display, strong F606W charge bleed is limited using the shorter wavelengths wherever they provide a measured guide. A separate mask records affected samples. Saturated stellar cores, diffraction structure, and residual streaks remain.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://esahubble.org/images/potw1622a/) comes from ESA/Hubble & NASA. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F275W + F336W, F438W and F606W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F275W | hst_13297_0s_wfc3_uvis_f275w_icau0s_drc.fits | 10 | 5,612 | 0 |
| F336W | hst_13297_0s_wfc3_uvis_f336w_icau0s_drc.fits | 7 | 2,561 | 0 |
| F438W | hst_13297_0t_wfc3_uvis_f438w_icau0t_drc.fits | 116,897 | 11,308 | 0 |
| F606W | hst_10775_a9_acs_wfc_f606w_j9l9a9_drc.fits | 0 | 62 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
