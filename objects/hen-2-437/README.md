# Hen 2-437

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [hen-2-437-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.25.0/hen-2-437-hubble-layers.zip) (3 MB). Each grayscale layer shows one stretched filter on the master image grid.

Two thin blue lobes extend from a bright central star in a crowded field. The bipolar nebula spans much of the frame. The master has 1397 × 977 pixels, about 70 × 49 arcseconds. North lies 170.2° clockwise from up.

## Observations

Hubble ACS/WFC, programme 10536 led by R. Sahai, visit 90 on 21 July 2006. Both drizzled products identify the source as IRAS19309+2646. Their common scale is 0.05 arcseconds per pixel.

| MAST science product | Exposure | Display colour |
|---|---:|---|
| `hst_10536_90_acs_wfc_f606w_j9fj90_drc.fits` | 600 s | Blue-cyan |
| `hst_10536_90_acs_wfc_f814w_j9fj90_drc.fits` | 600 s | Warm amber |

The two files total 141,707,520 bytes. The workshop checked sizes, FITS structure, programme, filters, weight dimensions and available checksums. The SHA-256 inventory identifies the inputs.

## Processing

Run with the isolated interpreter from the workshop root.

    ..\.venv-composites\Scripts\python.exe -I tools\combine_hen2437_laptop.py

The frame follows [ESA/Hubble’s published view](https://esahubble.org/images/potw1606a/). A fit to 83 matching features established the rotation and frame. No reference pixels enter the rendering. Both bands share the same grid, with a measured relative translation below 0.08 pixels per axis. The script resamples the two science planes once and verifies that both have finite measurements with positive weight at every output pixel.

The two bands use independent background offsets. The script scales F814W by 1.35 for display. An inverse hyperbolic sine stretch of the mean signal controls brightness. The local ratio of the two bands determines the colour, with gentle smoothing and highlight compression. A second trial reduced colour saturation around the bright stars and improved the contrast of the outer wings. The script writes the 16-bit RGB master, two 16-bit grayscale layers and a preview to `hubble/out/`.

## Comparison and limitations

Both the star field and the bright edges of the lobes agree with the reference. The central star is nearly white and the faint tips are a little darker here. Diffraction spikes, thin charge trails near bright stars and some isolated coloured specks remain. This is a display product. For 4K work, use a centred inset. Native crops and still frames were checked. Motion remains untested.

Data from the NASA/ESA Hubble Space Telescope via MAST/STScI. Processing by Mind Margins.

Reference credit — ESA/Hubble & NASA. Acknowledgement to Judy Schmidt (Geckzilla).
