# NGC 1333 — dust and young stars in Perseus

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** [ngc-1333-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.40.0/ngc-1333-webb-layers.zip) (98 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes MAST product identifiers, SHA-256 checksums and processing notes. The ZIP includes measured-only.png with unsupported samples black and white-limit.png marking clipped cores. Separate masks mark interpolated detector holes and mosaic seams. The ZIP also includes one mask per filter. See the processing notes for the mask values.

JWST NIRISS direct imaging on 25 August 2023, programme 1202, observation 001. The image combines the F150W and F200W Level 3 mosaics. Both bands contribute to green, with shorter wavelengths represented in blue and longer wavelengths in red. The [ESA/Webb comparison](https://esawebb.org/images/potm2408a/) credits ESA/Webb, NASA & CSA, A. Scholz, K. Muzic, A. Langeveld and R. Jayawardhana. Underlying observations by the JWST programme 1202 team. Colour and processing by Mind Margins.

## Reconstruction

The private recipe `tools/combine_week2_141_151.py 141 --export` uses files identified by `provenance.json` and `inputs-sha256.json`. Calibrated SCI arrays were sampled with their WHT support at approximately 0.065575 arcseconds per pixel on a 4080 × 3340 grid centred at 52.249°, +31.3264°. North lies 18.8° left of vertical.

Amplifier offsets were estimated across detector boundaries. The reduction corrects row noise with clipped median residuals, levels low-frequency differences at tile edges and suppresses isolated noise and low-signal grain. Each filter uses an asinh stretch. The display smooths colour differences and softens diffuse emission near tile boundaries. Some striping, colour speckles and a faint vertical transition in the central pillar remain. Use the original FITS data for photometry.

## Coverage

The layers have black gaps wherever their own filter lacks support. The filter masks are white on supported samples. The display differs from `measured-only.png` on 66,073 pixels (0.485% of the field). The alternate leaves these black. Three separate masks mark changes in white.

- `seams.png` covers 59,430 pixels in narrow mosaic joins. Their diffuse colour is interpolated from nearby valid samples.
- `detector-holes.png` covers 3,958 pixels in isolated gaps. A smoothed estimate of adjacent emission fills each hole without supplying fine structure.
- `white-limit.png` covers 2,685 pixels near saturated stars. Pure white marks the clipping limit. No stellar cores have been reconstructed.
