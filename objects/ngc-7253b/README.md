# D108 · NGC 7253B (Hubble)

[Full image · 1440 × 1290](hubble-4-filters.png) · [Interaction detail · 845 × 711](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.135.0/ngc-7253b-hubble-layers.zip)

The 1440 × 1290 master covers 1.85′ × 1.66′ at 0.077″ per pixel. The 845 × 711 detail is an exact crop beginning at (396, 262), with (0, 0) at upper left. North is 12.2° right of vertical.

The NGC 7253 pair fills the frame. The right edge trims the upper disk. Three WFC3 infrared images provide the principal structure, with lower weight on the noisier F555W exposure and a gradual transition to infrared measurements at its detector gap. Star diffraction and saturated cores remain visible. Legacy Surveys DR9 is the optical comparison and shows saturation artifacts.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://www.legacysurvey.org/viewer?ra=334.8754167&dec=29.3877778&layer=ls-dr9) comes from Legacy Surveys / D. Lang (Perimeter Institute). It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F555W + F105W, F125W and F160W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F555W | hst_17410_a4_wfc3_uvis_f555w_ifa3a4_drc.fits | 21,521 | 540 | 554,595 |
| F105W | hst_17410_a4_wfc3_ir_f105w_ifa3a4_drz.fits | 0 | 0 | 0 |
| F125W | hst_17410_a4_wfc3_ir_f125w_ifa3a4_drz.fits | 0 | 0 | 0 |
| F160W | hst_17410_a4_wfc3_ir_f160w_ifa3a4_drz.fits | 0 | 0 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
