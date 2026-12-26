# Lynds Dark Nebula 1221

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (spitzer):** [l1221-spitzer-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.53.0/l1221-spitzer-layers.zip) (1 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. IRAC3 is supplemental. The colour master uses IRAC1, IRAC2 and IRAC4.

Spitzer IRAC · 316 × 316 px RGB16 · 1.22 arcsec per pixel · 6.43 arcminutes square. North is up and east is left, centred at RA 337.02083°, Dec +69.02056°. The wider 588 × 432 px context follows the IRAC1 detector footprint, with north about 39° clockwise from up. It covers approximately 12 × 8.8 arcminutes.

The [Spitzer c2d archive at IRSA](https://irsa.ipac.caltech.edu/data/SPITZER/C2D/images/CORES/MOSAICS/) provides the four calibrated L1221_A IRAC mosaics in MJy/sr plus four coverage maps. Credit NASA/JPL-Caltech, the Spitzer c2d Legacy team and IPAC/IRSA. The pipeline uses WCS projection with coverage-weighted interpolation. All four bands have positive coverage throughout both fields. The 316 × 316 px white masks describe coverage only. They do not rule out detector saturation. The RGB display channels register within 0.1 pixel by global phase correlation.

The 3.6 µm, 4.5 µm and 8.0 µm filters supply blue, green and red respectively, following [Young et al., Figure 1](https://arxiv.org/pdf/0907.1504#page=20). The fourth 16-bit grayscale layer, IRAC3 at 5.8 µm, is supplemental. All four layers measure 316 × 316 px. An asinh stretch suppresses the bright peak and softens low-signal noise. A small contribution from bright short-wave sources neutralizes stellar colour. Bright IRS1 and IRS2 blend in the central glare. The neighbouring green source southeast of that pair is IRS3. The bright core is unreliable for photometry. Diffraction spikes and a diagonal detector streak are visible in the original mosaics.

The initial planning link identified coordinates in a table. The image used for private comparison comes from the Spitzer c2d study by C. H. Young et al., arXiv:0907.1504. No reference pixels were used in the master.

Run the two render modes from the workshop root with verified inputs.

```powershell
& ..\.venv-composites\Scripts\python.exe -I out/week2-batch15/render174.py --export
& ..\.venv-composites\Scripts\python.exe -I out/week2-batch15/render174.py --wide
```
