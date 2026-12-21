# Cat's Eye Nebula (NGC 6543)

The bright inner eye sits inside a succession of faint, nearly circular shells. Two orange knots extend along the diagonal from lower left to upper right.

## Filter layers

[Download both grayscale filter layers (5.8 MB ZIP)](https://github.com/allgoody/deep-sky-composites/releases/download/v1.19.0/cats-eye-hubble-layers.zip)

## Image and observations

1417 x 1417 pixels, 16-bit RGB PNG. The ACS/WFC grid is 0.05 arcsec per pixel, spanning 70.85 arcsec. North lies 144.6 degrees left of vertical. The frame covers the inner nebula and rings. The more distant halo extends beyond the field.

Hubble ACS, programme 9026 (PI Zlatan Tsvetanov), 4 May 2002. Each archive product reports 700 seconds. MAST products and headers checked 21 December 2026.

| Filter | Principal emission | Display colour |
| --- | --- | --- |
| F502N | Doubly ionised oxygen [O III] | Blue |
| F658N | H-alpha and singly ionised nitrogen [N II] | Orange |

- hst_9026_01_acs_wfc_f502n_j8ck01_drc.fits
- hst_9026_01_acs_wfc_f658n_j8ck01_drc.fits
- hst_9026_a1_acs_hrc_f502n_j8cka1_drz.fits
- hst_9026_a1_acs_hrc_f658n_j8cka1_drz.fits

## Processing

Script paths refer to the private workshop. Run `python -I tools/combine_cats_eye.py` from the workshop with all four products in `objects/cats-eye/hubble/src-images/`. This exports the master, preview and both stretched 16-bit grayscale layers.

The wide-field exposures cover the full frame. Isolated low-weight samples use neighbouring values in the same filter. To avoid a saturation streak, each high-resolution image was downsampled from 0.025 arcsec per pixel, registered on the inner shell and intensity matched to its wide-field counterpart. It supplies the central 36-pixel radius with a smooth transition to WFC by radius 56. The HRC obstruction falls outside this area.

The display uses a nonlinear brightness stretch, local contrast and a blue-to-orange balance based on relative filter signal. Smoothing is strongest in faint gas. Isolated single-filter spikes in dark sky have reduced colour. No AI or upscaling. The stellar core is saturated and the faintest rings show residual detector noise. This display image is unsuitable for photometry.

Compared with [ESA/Hubble heic0414a](https://esahubble.org/images/heic0414a/) for framing, ring visibility and knots. The release has softer colour and lists an additional oxygen wavelength. Its pixels appear only in the comparison. Reference credit goes to ESA, NASA, HEIC and The Hubble Heritage Team (STScI/AURA).

## Camera notes

From the upper left, the central star is near (715, 727). The tips are near (970, 345) and (465, 1070). At 1080 pixels square, limit the push-in to 1.31x. Use the full frame to show the rings.

Data: Hubble, programme 9026 (PI Zlatan Tsvetanov), from MAST/STScI. Processing: Mind Margins.
