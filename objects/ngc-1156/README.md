# D131 · NGC 1156 (Hubble)

[Full image · 3100 × 2900](hubble-4-filters.png) · [Emission regions · 1480 × 1360](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.139.0/ngc-1156-hubble-layers.zip)

The 3100 × 2900 master covers 2.58′ × 2.42′ at 0.05″ per pixel. The 1480 × 1360 detail is an exact crop beginning at (600, 620), with (0, 0) at upper left. North is 82.1° right of vertical.

F606W and F814W guide the F625W and F658N gaps. Their coverage-dependent transitions are feathered. A faint band across the left field and residual stellar colour shifts may remain at the detector join. Bright-star diffraction, saturation and possible detector bleed are retained. The red channel emphasizes narrow emission knots, with an F814W continuum contribution. The ESA comparison shares Hubble observations.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://esahubble.org/images/potw2234a/) comes from ESA/Hubble & NASA, R. B. Tully, R. Jansen, R. Windhorst. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F606W, F625W + F814W + F814W and F814W + F658N. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F606W | hst_15922_01_acs_wfc_f606w_je0y01_drc.fits | 4 | 1,426 | 1,420 |
| F625W | hst_9892_06_acs_wfc_f625w_j8og06_drc.fits | 156,364 | 13,105 | 29,075 |
| F658N | hst_9892_06_acs_wfc_f658n_j8og06_drc.fits | 162,774 | 2,860 | 73,252 |
| F814W | hst_15922_01_acs_wfc_f814w_je0y01_drc.fits | 11 | 1,702 | 2,078 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
