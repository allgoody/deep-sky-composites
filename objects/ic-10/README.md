# D105 · IC 10

[Full image · 1850 × 3080](hubble-3-filters.png) · [Central nebulae · 1520 × 1280](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.135.0/ic-10-hubble-layers.zip)

The 1850 × 3080 master shows part of the central field of IC 10 from Hubble ACS/WFC programme 9683. The tangent point is ICRS 5.08136904071°, +59.3076385729°, 88 pixels left of centre. North lies 59.66° right of vertical. The 0.05″ grid excludes two long detector gaps. Each filter uses its own WCS and positive WHT support. Coverage masks mark the remaining gaps in F435W (14), F606W (120) and F814W (145), concentrated near the brightest stars. At four positions none of the three filters has support. Their measured layers and control remain zero. For the display only, each band uses a 0.76-pixel Gaussian average of nearby measured samples normalized by the available weight. The intersection of the three zero-coverage masks identifies those four positions. Diffraction, saturation and detector trails remain visible in places.

Blue, green and red trace F435W, F606W and F814W respectively. The display uses mild cross-channel mixing, per-filter sky offsets, local smoothing among measured values, asinh compression and local contrast. The 1520 × 1280 detail starting at (212,770) emphasizes the compact nebulae with greater local contrast. The control assigns F814W, F606W and F435W to RGB.

Credit NASA/ESA Hubble, STScI, MAST and the observing team. The [ESA/Hubble comparison](https://esahubble.org/images/potw1924a/) is credited to NASA, ESA and F. Bauer. The similarity transform in `to_reference` maps output pixels onto the 6130 × 3448 press image, based on 2,119 compact F606W matches within two pixels.

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
