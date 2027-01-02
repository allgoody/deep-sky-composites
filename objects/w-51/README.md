# D241 · W 51

[Full image · 1190 × 1310](spitzer-4-filters.png) · [Dust filaments · 808 × 890](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.158.0/w-51-spitzer-layers.zip)

The 1190 × 1310 master uses 0.6″ sampling around ICRS 290.76543°, 14.493504°. North is up and east is left. The 808 × 890 supporting view begins at pixel (191, 210). Spitzer GLIMPSE bands IRAC1, IRAC2, IRAC3, IRAC4 are individually projected and scaled by field percentiles. Blue and cyan trace the two shorter wavelengths, and the longer bands contribute warm dust tones. Both views use asinh curves and local contrast. The detail reduces the stellar component. The longest band is coarser. The control uses the longest band, mean of the middle two and shortest band in RGB order. The [WISE H II catalogue](https://astro.phys.wvu.edu/wise/catalog/wise_hii_V2.2.csv) supplies the target position.

Missing projected samples include 3 in IRAC2. The display guides these positions from other measured bands using local signal ratios. Pixels with no contributing data stay black. The per-filter layers and control retain the gaps. The framing offsets the catalogue coordinate toward the bright W51 ridge, keeping the catalogue position within the master. The red dust channel mixes 22% IRAC4 with 78% percentile-matched IRAC3 to attenuate a rectangular IRAC4 background artifact. Residual seams may remain.

Credit NASA/JPL-Caltech Spitzer, the GLIMPSE team and NASA/IPAC IRSA. The [matched comparison](https://aladin.cds.unistra.fr/AladinLite/?target=290.7154934%2014.5285039&fov=0.30399999999999994&survey=CDS/P/allWISE/color) uses AllWISE via CDS HiPS, NASA/JPL-Caltech, UCLA and NASA/IPAC IRSA.

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
