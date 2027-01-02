# D426 · NGC 6266 (Hubble)

[Full image · 2158 × 3420](hubble-4-filters.png) · [Cluster core · 1035 × 1250](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.188.0/ngc-6266-hubble-layers.zip)

The 2158 × 3420 master covers 1.80′ × 2.85′ at 0.05″ per pixel. The 1035 × 1250 detail is an exact crop beginning at (561, 1085), with (0, 0) at upper left. North is 0° left of vertical.

This field shows the central region within the available detector footprint. Stellar colours combine measurements in the listed filters. Bright stars can retain diffraction spikes and charge bleed. The display tapers incomplete bands near detector edges using the available measurements. Resolution and colour can change across these boundaries.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=255.3025+-30.1123611&fov=0.06222222222222223&survey=CDS%2FP%2FHST%2Fcolor) comes from NASA/ESA Hubble, STScI via CDS HiPS2FITS. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F390W, F435W + F625W and F658N. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Single-band Legacy cutouts use finite nonzero pixels instead. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F390W | hst_11609_01_wfc3_uvis_f390w_ib4j01_drc.fits | 0 | 5,031 | 0 |
| F435W | hst_10120_03_acs_wfc_f435w_j92103_drc.fits | 231,933 | 120 | 0 |
| F625W | hst_10120_03_acs_wfc_f625w_j92103_drc.fits | 233,306 | 392 | 0 |
| F658N | hst_10120_03_acs_wfc_f658n_j92103_drc.fits | 233,858 | 143 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
