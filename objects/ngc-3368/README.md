# NGC 3368 (Messier 96)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-3368-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.49.0/ngc-3368-hubble-layers.zip) (187 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a three-band control and the F657N coverage mask.

A dark lane curves toward the bright nucleus. Pink knots trace narrowband emission along the arms. The 4,030 × 3,932 px master and three-band alternate cover the same field. The central detail measures 1,110 × 1,060 px. The [ESA/Hubble comparison](https://esahubble.org/images/potw1535a/) is credited to ESA/Hubble & NASA and the LEGUS Team, with acknowledgement to R. Gendler. It served for visual comparison only.

## Hubble observations

The three WFC3/UVIS bands in the published filter table were observed on 5 April 2014, programme 13364 visit 07. F438W integrates 956 s, F555W 1,134 s and F814W 980 s. These three MAST products supply the blue, green and red base in both versions.

The primary adds an independent WFC3/UVIS F657N exposure from 31 March 2024, programme 17457 visit 17, 2,324 s. Its separate source ledger is in `narrow/`. This filter includes hydrogen alpha, neighbouring nitrogen lines and continuum. Variable or moving sources can differ over the decade between visits. An earlier F657N candidate from programme 17502 visit 86 showed streaks and failed the galaxy and stellar alignment checks. It is excluded from all outputs.

## Registration and coverage

North is up. The scale is 0.03961 arcsecond per pixel. The crop removes outer detector edges, keeping positive exposure weight in all three broadband filters. The median matched residuals for F438W and F555W against F814W are 0.16 and 0.15 pixel. A fitted translation, rotation and scale refine F657N registration with 321 matches and a 0.285 pixel median residual.

The separate F657N coverage mask shows positive weight in white across 95.01% of the field. Narrowband contribution tapers within 45 pixels of the boundary. The outermost field uses broadband measurements only. The F657N layer is black where coverage is absent.

## Display

The renderer estimates a continuum from F555W and F814W and adds only positive narrowband excess above a noise floor. The alternate `three-band.png` omits this step. Both versions use an inverse hyperbolic sine stretch, selective smoothing, local contrast at several scales and highlight compression. The four grayscale layers show registered signals with a display stretch. White in the four per-band correction masks records same-filter median replacements for isolated outliers and low-weight defects. Faint specks and variations in texture remain, especially at detector boundaries. Use the science arrays for measurements.

Restore the primary FITS inputs under `objects/ngc-3368/hubble/src-images/`, the accepted F657N product under its `narrow/` subdirectory and the corresponding ledgers. Run `python -I tools/combine_week2_263_267.py 267 --stage --force --render --export` from the workshop root.
