# D257 · NGC 2981 (Hubble + Legacy)

[Full image · 2184 × 2080](hubble-legacy-5-filters.png) · [Spiral arms · 1250 × 938](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.160.0/ngc-2981-hubble-layers.zip)

The 2184 × 2080 master covers 1.44′ × 1.37′ at 0.03962″ per pixel. The 1250 × 938 detail is an exact crop beginning at (543, 566), with (0, 0) at upper left. North is 0° left of vertical.

Hubble optical frames show fine structures in the arms of NGC 2981. Legacy Surveys g and z optical measurements guide Hubble detector gaps. Local colour and a small display pedestal match the clipped background at optical chip edges. Resolution changes remain possible. The display scales this contribution down in the UV. Correlations register the Hubble visits. Median filtering and a local clipped background for extreme UV outliers suppress possible particle hits. Some genuine points may be softened.

## Sources and interpretation

The registered measurements come from Legacy Surveys DR10 / D. Lang (Perimeter Institute), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), and NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=146.2357083+31.0978333&fov=0.050833333333333335&survey=CDS%2FP%2FPanSTARRS%2FDR1%2Fcolor-z-zg-g) comes from Pan-STARRS1 DR1, STScI and PS1 Consortium via CDS HiPS2FITS. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F275W + g, F555W + g and F814W + z. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Single-band Legacy cutouts use finite nonzero pixels instead. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F275W | hst_16657_1m_wfc3_uvis_f275w_iep31m_drc.fits | 1,604,924 | 1,490 | 155,200 |
| F555W | hst_16691_10_wfc3_uvis_f555w_ierg10_drc.fits | 70,149 | 1,668 | 537,647 |
| F814W | hst_16691_10_wfc3_uvis_f814w_ierg10_drc.fits | 67,678 | 2,296 | 284,893 |
| g | g.fits | 0 | 0 | 0 |
| z | z.fits | 0 | 0 | 0 |



## Licence and credit for viewer data

Keep the following credit visible and unaltered under the [Legacy Surveys terms](https://www.legacysurvey.org/acknowledgment/). The [CC BY 4.0 licence](https://creativecommons.org/licenses/by/4.0/) applies to the viewer data. Our CC0 dedication covers only our own processing.

> Legacy Surveys / D. Lang (Perimeter Institute)

Mind Margins registered and stretched the viewer data for a composite. See the field notes for the bands used.

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
