# D129 · NGC 4486A

[Full image · 1840 × 1620](webb-3-filters.png) · [Central disk · 590 × 410](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.139.0/ngc-4486a-webb-layers.zip)

The 1840 × 1620 master uses Webb NIRCam imagery from programme 7763 (2026-06-17). The 590 × 410 view starting at (690,634) uses a stronger local stretch on the central stellar population. The foreground star beside the thin central structure shows bright diffraction spikes in Webb and severe saturation in the comparison. The display smooths each band independently with a 1.52-pixel Gaussian normalized by available weight, widening to 3.8 pixels where the remaining weight falls below 2.5 percent. The filter-specific smooth masks mark uncovered samples. Twenty common gaps at the foreground star have no coverage in any of the three filters, identifiable as the intersection of the three smooth masks. Brightness and colour within the saturated stellar core are not recovered measurements. The control and layers keep missing values at zero.

The display uses one detector at about 0.031225″ per pixel, rotated 180° from the vertically reversed F115W crop starting at (188,557) in the 9891 × 4390 mosaic. Asinh brightness and logarithmic short-to-long wavelength colour contrast reveal the diffuse light and compact sources. The control assigns F277W, F150W and F115W to RGB. The long wavelength channel has lower resolution. The coverage masks record missing samples in F115W (26), F150W (22), F277W (58).

The registration check used the [Pan-STARRS1 DR1 g and z colour composite via CDS HiPS2FITS](https://aladin.cds.unistra.fr/AladinLite/?target=187.7404583%2012.2703611&fov=0.032&survey=CDS/P/PanSTARRS/DR1/color-z-zg-g) rotated and sampled to approximate the footprint defined by the F115W sky coordinates. Seeing and passbands differ. Credit NASA/ESA/CSA Webb, MAST, the Pan-STARRS1 surveys, PS1 Science Consortium, STScI and CDS.

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
