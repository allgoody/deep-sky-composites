# D166 · NGC 5897 (Hubble)

[Full image · 3010 × 3080](hubble-4-filters.png) · [Cluster detail · 1510 × 1240](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.145.0/ngc-5897-hubble-layers.zip)

The 3010 × 3080 master covers 1.99′ × 2.03′ at 0.03962″ per pixel. The 1510 × 1240 detail is an exact crop beginning at (810, 895), with (0, 0) at upper left. North is 0° left of vertical.

This field shows the central region within the available detector footprint. Stellar colours combine measurements in the listed filters. Bright stars can retain diffraction spikes and charge bleed. The display tapers incomplete bands near detector edges using the available measurements. Resolution and colour can change across these boundaries.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=229.3516667+-21.0101111&fov=0.050833333333333335&survey=CDS%2FP%2FHST%2Fcolor) comes from NASA/ESA Hubble, STScI via CDS HiPS2FITS. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F275W + F336W, F438W + F606W and F606W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Single-band Legacy cutouts use finite nonzero pixels instead. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F275W | hst_13297_57_wfc3_uvis_f275w_icau57_drc.fits | 38 | 7,162 | 0 |
| F336W | hst_13297_59_wfc3_uvis_f336w_icau59_drc.fits | 108,124 | 37,905 | 0 |
| F438W | hst_13297_56_wfc3_uvis_f438w_icau56_drc.fits | 133,184 | 12,395 | 0 |
| F606W | hst_10775_13_acs_wfc_f606w_j9l913_drc.fits | 0 | 5 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
