# D349 · RCW 121

[Full image · 978 × 670](spitzer-4-filters.png) · [Nebular detail · 664 × 454](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.176.0/rcw-121-spitzer-layers.zip)

The 978 × 670 master uses 0.6″ sampling around ICRS 259.6028299°, -39.3054114°. North is up and east is left. The 664 × 454 supporting view begins at pixel (157, 108). Spitzer GLIMPSE bands IRAC1, IRAC2, IRAC3, IRAC4 are individually projected and scaled by field percentiles. Blue and cyan trace the two shorter wavelengths, and the longer bands contribute warm dust tones. Both views use asinh curves and local contrast. The detail reduces the stellar component. The longest band is coarser. The control uses the longest band, mean of the middle two and shortest band in RGB order. The [WISE H II catalogue](https://astro.phys.wvu.edu/wise/catalog/wise_hii_V2.2.csv) supplies the target position.

Missing projected samples include 1 in IRAC2. The display guides these positions from other measured bands using local signal ratios. Pixels with no contributing data stay black. The per-filter layers and control retain the gaps.  The display blends IRAC4 with a scaled IRAC3 map to reduce rectangular detector bias. This inner frame avoids the missing lower sections of the IRAC2 and IRAC4 mosaics. The IRAC4 display component includes a percentile-matched contribution from IRAC3 to reduce detector bias. WISE is saturated near the centre.

Credit NASA/JPL-Caltech Spitzer, the GLIMPSE team and NASA/IPAC IRSA. The [matched comparison](https://aladin.cds.unistra.fr/AladinLite/?target=259.6028299%20-39.3054114&fov=0.3050555555555556&survey=CDS/P/allWISE/color) uses AllWISE via CDS HiPS, NASA/JPL-Caltech, UCLA and NASA/IPAC IRSA.

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
