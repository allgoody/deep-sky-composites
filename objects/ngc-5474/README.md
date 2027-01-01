# D090 · NGC 5474 (Hubble)

[Full image · 2560 × 2570](hubble-5-filters.png) · [Stellar detail · 1300 × 1230](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.132.0/ngc-5474-hubble-layers.zip)

The 2560 × 2570 master covers 2.13′ × 2.14′ at 0.05″ per pixel. The 1300 × 1230 detail is an exact crop beginning at (231, 690), with (0, 0) at upper left. North is 106° left of vertical.

The field contains the displaced compact bulge of NGC 5474 and portions of its spiral arms. Registered ACS F606W and F814W give fine optical structure. WFC3 infrared colours contribute within their smaller footprint, feathered to optical light at the margins. Infrared offsets of approximately one pixel reduce colour fringing between epochs. The published comparison may use the same ACS observations. Bright points, including diffraction spikes, can have unreliable colour.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://esahubble.org/images/potw1424a/) comes from ESA/Hubble & NASA. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F606W, F814W + F110W and F814W + F128N + F160W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F606W | hst_12546_69_acs_wfc_f606w_jbt169_drc.fits | 6 | 490 | 4,370 |
| F814W | hst_12546_69_acs_wfc_f814w_jbt169_drc.fits | 1 | 475 | 4,447 |
| F110W | hst_17225_08_wfc3_ir_f110w_iezo08_drz.fits | 1,043,757 | 41 | 0 |
| F128N | hst_17225_08_wfc3_ir_f128n_iezo08_drz.fits | 1,044,962 | 29 | 142 |
| F160W | hst_17225_08_wfc3_ir_f160w_iezo08_drz.fits | 1,042,979 | 29 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
