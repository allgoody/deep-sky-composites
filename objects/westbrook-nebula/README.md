# Westbrook Nebula

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [westbrook-nebula-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.28.0/westbrook-nebula-hubble-layers.zip) (1 MB). Each grayscale layer shows one stretched filter on the master image grid.

A dark equatorial lane separates the two lobes of CRL 618. The fork at upper right, orange tips and narrow central gap fit into 454 × 454 pixels. This is a small native inset. Enlarging the frame for a comparison adds no resolution.

## Observations

Hubble WFC3/UVIS programme 11580, visit 02, PI Bruce Balick. The six combined images from 7–8 August 2009 total 42,024,960 bytes. The archive input list records their SHA-256 digests.

| MAST product | Seconds | Display contribution |
|---|---:|---|
| `hst_11580_02_wfc3_uvis_f547m_ib1m02_drz.fits` | 520 | Blue |
| `hst_11580_02_wfc3_uvis_f606w_ib1m02_drz.fits` | 500 | Green with blue |
| `hst_11580_02_wfc3_uvis_f656n_ib1m02_drz.fits` | 560 | H-alpha, orange-red |
| `hst_11580_02_wfc3_uvis_f658n_ib1m02_drz.fits` | 560 | Ionised nitrogen, red |
| `hst_11580_02_wfc3_uvis_f673n_ib1m02_drz.fits` | 600 | Ionised sulphur, red |
| `hst_11580_02_wfc3_uvis_f953n_ib1m02_drz.fits` | 540 | Doubly ionised sulphur, warm red |

## Processing

Run from the workshop root with the isolated interpreter.

    ..\.venv-composites\Scripts\python.exe -I tools\combine_westbrook_laptop.py --layers

The script projects the FITS science and weight images to a grid centred on RA 70.723080°, Dec +36.114723°. North is 136.42° clockwise from up. The pixel scale is 0.03962 arcseconds, spanning 17.99 arcseconds. The field star and lobe tips place this crop 34 pixels left and 62 pixels above the nominal reference centre on the rotated grid. The field star aligns within one pixel across the six bands. Each band covers over 99.95% of the grid. Isolated holes within two pixels of valid data receive weighted estimates from the same band.

Each band uses a median background subtraction, signal-dependent smoothing and a separate inverse hyperbolic sine stretch. Broadband F606W guides the strength of the signal in faint areas. Strong stellar peaks receive less smoothing and a tighter display profile to control coloured wings. The RGB16 image uses mild local contrast, colour enhancement and highlight compression. The six grayscale layers record individual 16-bit display stretches. Fine colour in faint gas is sensitive to background and smoothing. The image is for display and motion remains untested.

The [ESA/Hubble reference](https://esahubble.org/images/potw1110a/) uses blue for F547M, green for F606W and red for nitrogen and both sulphur filters. Here H-alpha contributes to the warmer emission. The comparison uses the published photograph only as a visual reference.

Data from the NASA/ESA Hubble Space Telescope via MAST/STScI. Processing by Mind Margins.

Reference credit — ESA/Hubble & NASA.
