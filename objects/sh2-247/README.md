# D115 · Sh2-247

[Full image · 1024 × 1024](wise-4-filters.png) · [Warm dust · 686 × 686](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.137.0/sh2-247-wise-layers.zip)

The 1024 × 1024 master covers 23.47′ at 1.375″ per pixel. North is up and east is left, centred on ICRS 92.0941631°, 21.5881354°. The 686 × 686 detail starts at (68,169) and emphasizes dust by reducing the contribution of the stellar bands. The detail shifts east to keep the brighter knots in frame. If W2 is absent the display uses W1 scaled by the local W2 to W1 ratio. The W2-guide mask records those positions.

AllWISE tile 0920p212_ac51 provides the four calibrated DN images. The display uses smoothing, asinh compression and multiscale contrast. W1 and W2 give the stars blue and cyan tones. W3 and W4 reveal warmer filaments. W4 has a broader point spread function. The control assigns W4, mean W2/W3 and W1 to RGB. The coverage masks record missing samples in W2 (1), W3 (94), W4 (6). The display uses the local W4 to W2 ratio to guide missing W4 pixels, then the W3 to W4 ratio for missing W3. The guide masks mark affected pixels. No values are restored in the measured layers. Finite pixels can still include saturated stars and diffraction features.

[Matched survey context](https://aladin.cds.unistra.fr/AladinLite/?target=92.0941631%2021.5881354&fov=0.39111111111111113&survey=CDS%2FP%2FallWISE%2Fcolor) via CDS HiPS2FITS uses a separate rendering of the same survey. The [WISE H II region catalogue](https://astro.phys.wvu.edu/wise/catalog/wise_hii_V2.2.csv) supplies the identification. AllWISE uses data from WISE (UCLA and JPL/Caltech) and NEOWISE (JPL/Caltech), funded by NASA. Archive access through NASA/IPAC IRSA.

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
