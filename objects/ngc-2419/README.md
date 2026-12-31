# D005 · NGC 2419

[Full image · 3150 × 3150](hubble-6-filters.png) · [Detail · 1520 × 1480](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.118.0/ngc-2419-hubble-layers.zip)

The 3150 × 3150 frame and 1520 × 1480 native detail use Hubble WFC3/UVIS GO 11903 F225W, F390W, F606W and F775W. The optical pair supplies luminance and F390W and ultraviolet light help distinguish stellar colours. Blue-channel isolated outliers have limited influence. The central crop avoids a peripheral optical reflection and the brightest edge stars. Individual stellar cores can be saturated.

All four filters share a detector gap across the crowded centre. The display uses alternate WFC3 F336W (GO 15078) and WFPC2 F814W (GO 9591) there with a narrow taper on the margins. The latter is a 2880 × 2700 SCI and WHT subframe of hst_9591_03_wfpc2_pc_f814w_u8gv03_drz.fits with adjusted CRPIX. Local brightness distributions in measured overlap above and below the gap determine display transfer curves. Where both guides are valid their relative brightness also informs colour. White guide-336 and guide-814 flags mark contributions, including feathering. Their counts overlap. Two pixels with no usable optical or guide coverage remain black and flagged by no-measurement.png. The WFPC2-only crossing is softer with small residual changes in contrast and colour. Different epochs, passbands and sampling limit any interpretation of that strip. The strict control requires all six bands, so it also masks regions outside WFPC2 coverage.

Science credit NASA/ESA Hubble, GO 11903, 15078 and 9591 teams via MAST. Comparison [ESA/Hubble potw1908a](https://esahubble.org/images/potw1908a/) by ESA/Hubble & NASA, S. Larsen et al. The comparison uses the published image metadata at 0.03962 arcsec per pixel and the same centre crop.

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
