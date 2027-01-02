# D171 · IC 3381

[Full image · 1820 × 1600](webb-3-filters.png) · [Stellar detail · 1236 × 1088](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.146.0/ic-3381-webb-layers.zip)

The 1820 × 1600 master uses 0.031224″ sampling around ICRS 187.062°, 11.7898333°. The tangent plane has a -60.5557° WCS rotation. The 1236 × 1088 supporting view begins at pixel (292, 256). JWST NIRCAM/IMAGE programme 7763 supplied F115W, F150W, F277W. The control uses the third, second and first filters in RGB order. The display combines asinh brightness with logarithmic colour contrast between the shortest and longest bands. The alternate view emphasizes stellar texture with warmer highlights and local contrast.

Missing projected samples include 4 in F277W. The display guides these positions from other measured bands using local signal ratios. Pixels with no contributing data stay black. The per-filter layers and control retain the gaps. A foreground diffraction spike crossed the entire galaxy in all three channels. For display only, the recipe subtracts a smoothed transverse light profile measured away from the core and interpolated across it. Each spike mask records the affected area. Low-level residuals and colour changes may remain. The measured layers and control retain the spike. The comparison is saturated near the centre. Reproduction requires SciPy.

Credit NASA/ESA/CSA Webb and STScI/MAST. The [matched comparison](https://www.legacysurvey.org/viewer?ra=187.062&dec=11.7898333&layer=ls-dr10) uses Legacy Surveys / D. Lang (Perimeter Institute), CC BY 4.0. [Source terms](https://www.legacysurvey.org/acknowledgment/).

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
