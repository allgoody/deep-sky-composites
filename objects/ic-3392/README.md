# D130 · IC 3392 (Hubble)

[Full image · 2600 × 2670](hubble-5-filters.png) · [Inner disk · 1420 × 1430](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.139.0/ic-3392-hubble-layers.zip)

The 2600 × 2670 master covers 1.72′ × 1.76′ at 0.03962″ per pixel. The 1420 × 1430 detail is an exact crop beginning at (543, 581), with (0, 0) at upper left. North is 0° left of vertical.

The ultraviolet layer is noisy and receives a stronger faint-signal smoothing. Red tones combine the F657N emission band with the broad F814W stellar light. Faint residual streaks remain possible. The colour comparison shows a bright saturated core and a conspicuous detector artifact near its left edge.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://www.legacysurvey.org/viewer?ra=187.18025&dec=14.9995&layer=ls-dr9) comes from Legacy Surveys / D. Lang (Perimeter Institute). It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F275W + F438W + F438W, F555W and F657N + F814W + F814W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F275W | hst_18103_01_wfc3_uvis_f275w_ifoq01_drc.fits | 0 | 686 | 0 |
| F438W | hst_18103_01_wfc3_uvis_f438w_ifoq01_drc.fits | 0 | 209 | 68,481 |
| F555W | hst_18103_01_wfc3_uvis_f555w_ifoq01_drc.fits | 0 | 126 | 0 |
| F657N | hst_18103_38_wfc3_uvis_f657n_ifoq38_drc.fits | 0 | 372 | 12 |
| F814W | hst_18103_01_wfc3_uvis_f814w_ifoq01_drc.fits | 0 | 99 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
