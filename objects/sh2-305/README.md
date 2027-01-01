# D031 · Sh2-305

[Full image · 976 × 826](wise-4-filters.png) · [Warm dust · 638 × 496](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.123.0/sh2-305-wise-layers.zip)

The 976 × 826 master is centred on ICRS 112.5193946°, −18.5343536°, north up at 1.375″ per pixel. The [WISE H II region catalogue](https://astro.phys.wvu.edu/wise/catalog/wise_hii_V2.2.csv) identifies the region as G233.753−00.193. The 638 × 496 supporting view starts at (185,168) and emphasizes the warm filaments through a separate stretch and local contrast. The control assigns W4, mean W2/W3 and W1 to RGB.

AllWISE tile 1125m182_ac51 provides four calibrated DN images. The display uses smoothing, asinh compression and multiscale contrast. W1 and W2 give the stars blue and cyan tones. W3 and W4 reveal warmer filaments. W4 has a broader point spread function. The [matched survey context](https://aladin.cds.unistra.fr/AladinLite/?target=112.519395%20-18.534354&fov=0.4125&survey=CDS%2FP%2FallWISE%2Fcolor) via CDS HiPS2FITS uses a separate rendering of the same survey.

One bright source at about 112.56974°, −18.59709° has 35 unsupported W3 positions and one unsupported W4 position within that area. The two display renders use W2 with a locally measured W4/W2 ratio at the missing W4 position and then W4 with a local W3/W4 ratio at the missing W3 positions. Bright stars can saturate even when values are finite, so this retains a visual impression only. The W4-guide and W3-guide masks flag these pixels in white. The corresponding measured layers and control retain the gaps.

AllWISE uses data from WISE (UCLA and JPL/Caltech) and NEOWISE (JPL/Caltech), funded by NASA. Archive access through NASA/IPAC IRSA.

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
