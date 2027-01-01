# D011 · NGC 4222

[Full image · 820 × 642](legacy-3-filters.png) · [Detail · 468 × 357](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.119.0/ngc-4222-legacy-layers.zip)

The 820 × 642 master faces north up and east left at 0.262 arcsec per pixel. The 468 × 357 supporting detail is an exact crop beginning at (172, 90), with (0, 0) in the upper left.

The master and native detail use the calibrated g, r and z images in the DESI Legacy Imaging Surveys DR10 viewer cutout at 0.262 arcsec per pixel. The field is centred at 184.0938333°, +13.3070556°. The independent SDSS DR17 comparison confirms the position of the edge-on disk, its central lane, the bright foreground objects near its ends and two smaller objects south of the galaxy.

The Hubble programme 18103 mosaics were evaluated separately. Reflections, a prominent change across the detector seam and poor registration of compact sources made them unsuitable. All five Hubble observations are recorded as diagnostics only. None contributes to the final display, layers, masks or control. The three stored channels in grz.fits are used in g, r, z order. The display maps them to blue, green and red respectively, with adaptive smoothing of the faint background, asinh compression and local contrast. The colour of the brightest stellar cores moves toward neutral where the z measurement is unreliable. The core-rolloff mask identifies this adjustment. These stars may be saturated. The measured-only control excludes smoothing, core neutralization and local contrast.

[Published comparison](https://skyserver.sdss.org/dr17/VisualTools/navi?ra=184.0938333&dec=13.3070556)

A white measurement mask means valid input. The grayscale layer code divided by 65535 is a normalized asinh value. To recover the approximate registered flux, interpolate linearly from asinh_low to asinh_high using this fraction, apply sinh and multiply by knee. Rounding is irreversible. Use the original FITS for quantitative work. The separate comparison JPEG is aligned from its survey centre, north-up scale and field geometry.

Data courtesy [DESI Legacy Imaging Surveys](https://www.legacysurvey.org/acknowledgment/), DR10, including DECaLS and the DECam teams.

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.

## Licence of this image

This image contains data from the Legacy Surveys viewer, licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) under the [Legacy Surveys terms](https://www.legacysurvey.org/acknowledgment/). The viewer credit must stay visible and unaltered. Our [CC0 dedication](../../LICENSE.md) covers only our own processing. Commercial use is allowed only if the credit stays with the image.

Keep this credit, the licence link and a note of what you changed:

> Legacy Surveys / D. Lang (Perimeter Institute) (CC BY 4.0). Processing: Mind Margins.
