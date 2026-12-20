# NGC 1316 (Fornax A)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-1316-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.18.0/ngc-1316-hubble-layers.zip) (33 MB). Each grayscale layer shows one stretched filter on the master image grid.

Dust loops cross the broad glow of the galaxy around its luminous centre. The 3228 x 3280 frame spans 2.69 x 2.73 arcminutes at 0.05 arcsec per pixel. North is 98.6 degrees clockwise from up. For a 4K push, keep at least 2560 x 1440 source pixels in view to stay within a 1.5x display scale.

## Science data

NASA/ESA Hubble Space Telescope, ACS/WFC programme 9409 (PI Paul Goudfrooij), from MAST/STScI. Programme, dates and integrations checked in the MAST catalogue and FITS headers on 20 December 2026.

| Archive mosaic | Date (UTC) | Integration | Display |
| --- | --- | ---: | --- |
| hst_9409_02_acs_wfc_f555w_j6n202_drc.fits | 2003-03-04 | 6980 s | F555W, visible light in blue and green |
| hst_9409_01_acs_wfc_f814w_j6n201_drc.fits | 2003-03-07 | 4860 s | F814W, near infrared in red |

The [Hubble Heritage reference opo0511a](https://esahubble.org/images/opo0511a/) also uses F435W. Our archived F435W product has an unexposed detector gap near the nucleus, so this full-field rendering uses the two continuous bands. The colours indicate relative signal. Faint stars and the outer glow are smoother than in the comparison.

## Revision 2

The revised stretch separates dust absorption from the broad galaxy glow at several scales. The central lanes use local variations of the logarithmic visible flux. This increases the visibility of real structure and may also emphasise grain in faint areas.

## Processing

Place the two mosaics in `objects/ngc-1316/hubble/src-images/` and run `python -I tools/combine_ngc_1316_v2.py` from the workshop root with Astropy, NumPy and OpenCV installed.

The script registers the two images by their celestial coordinates, rotates at the archive scale and interpolates isolated invalid samples only from nearby measurements of the same filter. It limits excess charge along detector columns near the bright star above the core using neighbouring samples. A trace of that streak can remain. A compressive stretch preserves the luminous centre. The local contrast in the infrared-to-visible ratio makes differential dust absorption more apparent. This ratio enhancement is suppressed at stars and diffraction spikes. The two 16-bit greyscale display layers precede the ratio adjustment. Use the FITS products for quantitative science.

All colour comes from the two exposures. No AI or reference pixels were used. Processing by Mind Margins.
