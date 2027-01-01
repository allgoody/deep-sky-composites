# D127 · Sh2-39

[Full image · 704 × 704](wise-4-filters.png) · [Warm dust · 472 × 472](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.139.0/sh2-39-wise-layers.zip)

The 704 × 704 master covers 16.13′ at 1.375″ per pixel. North is up and east is left, centred on ICRS 274.2614033°, -18.6676763°. The 472 × 472 detail starts at (116,116) and emphasizes dust by reducing the contribution of the stellar bands. The W3-guide mask includes an anomalously low patch next to the three uncovered samples. For display this small ellipse uses a local W3 to W4 ratio estimated from the surrounding measurements.

AllWISE tile 2743m182_ac51 provides the four calibrated DN images. The display uses smoothing, asinh compression and multiscale contrast. W1 and W2 give the stars blue and cyan tones. W3 and W4 reveal warmer filaments. W4 has a broader point spread function. The control assigns W4, mean W2/W3 and W1 to RGB. The coverage masks record missing samples in W3 (3). The display uses the local W4 to W2 ratio to guide missing W4 pixels, then the W3 to W4 ratio for missing W3. The guide masks mark affected pixels. No values are restored in the measured layers. Finite pixels can still include saturated stars and diffraction features.

[Matched survey context](https://aladin.cds.unistra.fr/AladinLite/?target=274.2614033%20-18.6676763&fov=0.2688888888888889&survey=CDS%2FP%2FallWISE%2Fcolor) via CDS HiPS2FITS uses a separate rendering of the same survey. The [WISE H II region catalogue](https://astro.phys.wvu.edu/wise/catalog/wise_hii_V2.2.csv) supplies the identification. AllWISE uses data from WISE (UCLA and JPL/Caltech) and NEOWISE (JPL/Caltech), funded by NASA. Archive access through NASA/IPAC IRSA.

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
