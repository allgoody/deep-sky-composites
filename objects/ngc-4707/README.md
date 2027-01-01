# D063 · NGC 4707

[Full image · 2850 × 2110](hubble-3-filters.png) · [Stellar detail · 1520 × 1280](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.128.0/ngc-4707-hubble-layers.zip)

The 2850 × 2110 master uses Hubble WFC3/UVIS F275W, F438W and F547M drizzled mosaics from program 17151. The output tangent plane is centred on ICRS 192.0952917°, +51.1646944°, with north 69.2° right of vertical and 0.03962″ sampling. Each filter uses its own WCS and positive WHT support. Brightness derives from F438W and F547M. Their balance distinguishes cool-blue and warm-gold stars, with F275W providing an additional blue accent. Per-band sky offsets, signal-dependent smoothing, asinh compression and local contrast separate compact sources from faint stellar light. Faint grain remains and the bright star retains its WFC3 diffraction spikes. The 1520 × 1280 central detail applies additional local contrast. The control assigns F547M, F438W and F275W to red, green and blue.

Credit NASA/ESA Hubble, STScI, MAST and the program team. The comparison is [Astro-pointillism](https://esahubble.org/images/potw1651a/) by ESA/Hubble & NASA. Its ACS F606W and F814W bands probe redder light. The fit uses 740 compact F547M source matches within a two-pixel tolerance against the ESA image. The similarity transform maps master pixel coordinates to the full 3550 × 2406 press image and is recorded as `to_reference`.

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
