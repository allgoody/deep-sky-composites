# D153 · NGC 5986

[Full image · 2360 × 2360](hubble-5-filters.png) · [Central stars · 1520 × 1280](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.143.0/ngc-5986-hubble-layers.zip)

This 2360 × 2360 field shows the dense stellar population at 0.03962″ per pixel, north up. The 1520 × 1280 detail reduces the overall stretch and increases local contrast to separate neighbouring stars. Hubble WFC3/UVIS GO 13297 supplies F275W, F336W and F438W. ACS/WFC GO 10775 supplies F606W and F814W resampled from 0.05″ pixels. The ACS exposures date to 16 April 2006 and the WFC3 exposures to 27 January 2014. Small translations from stellar phase correlation on a central 900-pixel field accompany the ACS sky projection. See acs_offsets_north_up in processing.json. Individual stars can vary or move between visits.

The display uses separate sky estimates and asinh curves per band. F814W and F606W provide the warm tones. F438W, F336W and F275W add cool highlights. A guide mask records use of nearby passbands scaled by a local intensity ratio where a sample is absent, including an eight-pixel margin at F336W and F438W coverage edges. The three outlier masks record short-wave peaks attenuated against optical measurements. The acs-bright mask records the feathered region around strong optical peaks where shorter-wave measurements constrain the brightness of charge bleed. Diffraction spikes, saturation and residual detector streaks may remain. The measured layers and control retain the registered measurements. The control assigns F814W, the mean of F606W/F438W/F336W and F275W to RGB.

Credit NASA/ESA Hubble, GO 13297, GO 10775 and STScI/MAST. The [HST colour survey via CDS HiPS](https://aladin.cds.unistra.fr/AladinLite/?target=236.5143333%20-37.7861389&fov=0.06&survey=CDS/P/HST/color) provides an independently processed comparison. Bright diagonal streaks in that rendition are detector charge bleed around bright stars.

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
