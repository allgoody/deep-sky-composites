# NGC 1818 · DS-250

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-1818-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.56.0/ngc-1818-hubble-layers.zip) (18 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a measured-only control.

Hubble WFPC2 programme 6277 visit 01, 8 December 1995. Calibrated HAP F336W (960 s), F555W (880 s) and F814W (1290 s) provide blue, green and red respectively. These are U, V and I. The [release](https://esahubble.org/images/opo9816a/) lists U, B and I. This image uses the V data actually available in this visit. Reference credit Rebecca Elson and Richard Sword, Cambridge UK, and NASA / ESA. Original WFPC2 image courtesy J. Westphal, Caltech.

The 3309 × 3269 px RGB16 master retains the stepped footprint at 0.04554 arcsec per sample. The release guided framing only. Common WCS projection with an orientation adjustment from 1322 release star matches precedes registration of F555W and F814W against F336W. Median residuals on 2868 and 2513 inliers are 0.25 and 0.23 px. A background estimate, noise-dependent smoothing and individual asinh stretches bring up the faint stars. The display accentuates measured blue and amber differences and compresses the brightest cores. Saturation, diffraction and detector resolution differences remain visible.

The 3 grayscale layers and 3 white-valid masks share master dimensions. All bands cover 8,609,148 pixels. The display keeps partial colours at the margins (11,575 pixels with one band, 38,341 with two). Filtering can soften transitions at detector edges. The 2,158,057 positions without coverage remain black. The RGB16 measured-only control also blacks out all incomplete positions. The preview measures 1700 × 1679 px. The 800 × 800 px detail samples the cluster at native scale.

Run from repository root with the archived science inputs in hubble/src-images using the local Python environment.

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week2_cluster18.py --export
