# D367 · WISE G341.090-00.017

[Full image · 1188 × 1170](spitzer-4-filters.png) · [Infrared field · 806 × 794](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.179.0/wise-g341-090-00-017-spitzer-layers.zip)

The 1188 × 1170 master uses 0.6″ sampling around ICRS 252.7501203°, -44.4222756°. North is up and east is left. The 806 × 794 supporting view begins at pixel (191, 188). Spitzer GLIMPSE bands IRAC1, IRAC2, IRAC3, IRAC4 are individually projected and scaled by field percentiles. Blue and cyan trace the two shorter wavelengths, and the longer bands contribute warm dust tones. Both views use asinh curves and local contrast. The detail reduces the stellar component. The longest band is coarser. The control uses the longest band, mean of the middle two and shortest band in RGB order. The [WISE H II catalogue](https://astro.phys.wvu.edu/wise/catalog/wise_hii_V2.2.csv) supplies the target position.

Missing projected samples include 1 in IRAC2. The display guides these positions from other measured bands using local signal ratios. Pixels with no contributing data stay black. The per-filter layers and control retain the gaps.  The display blends IRAC4 with a scaled IRAC3 map to reduce rectangular detector bias. A rectangular offset affects the IRAC4 mosaic. The display blends IRAC4 with a percentile-matched contribution from IRAC3 to reduce this seam. Minor residuals remain.

Credit NASA/JPL-Caltech Spitzer, the GLIMPSE team and NASA/IPAC IRSA. The [matched comparison](https://aladin.cds.unistra.fr/AladinLite/?target=252.7501203%20-44.4222756&fov=0.41483333333333333&survey=CDS/P/allWISE/color) uses AllWISE via CDS HiPS, NASA/JPL-Caltech, UCLA and NASA/IPAC IRSA.

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
