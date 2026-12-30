# DS-476 · GN-z11 field

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [gn-z11-field-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.110.0/gn-z11-field-webb-layers.zip) (159 MB). 6 grayscale layers, 6 masks, measured-only control, source checksums and processing notes. Includes a [750 × 750 px GN-z11 inset enlarged 5× from 150 × 150 px](auxiliary/webb-6-filters-detail.png).

The **4040 × 4040 px** RGB16 master is `webb-6-filters.png`. Its supporting view is `webb-6-filters-detail.png` at **750 × 750 px**.

## Framing and colour

The master covers one portion of the JADES GOODS-N field in programme 1181. The native 4040 × 4040 px processing grid follows F200W with the horizontal axis reversed and the FITS row index increasing downward. Coordinates refer to zero-based positions from the upper left. The 750 × 750 px detail enlarges a 150 × 150 px region at (1322, 374) by 5× with Lanczos interpolation. It resolves no extra physical detail. The separate 2020 × 2020 px finder marks the location on a reduced copy of the clean field.

The [JADES-GN identification](https://simbad.idia.ac.za/simbad/sim-ref?bibcode=2018MNRAS.477.5406Y) gives 189.10604°, +62.24204°. These coordinates map to (1397.36, 449.37) in the master. GN-z11 is the compact point in the centre of the detail, below the brighter red galaxy. Peaks in F150W through F444W coincide within one output pixel of one another. F115W has much weaker signal there. The adjacent galaxy and source separation also agree with the published inset. This is a visual identification, without deblending or a new redshift measurement.

The six 3 February 2023 observations are registered by their celestial WCS. Sampling follows the short-wavelength grid. The longer filters have coarser native sampling. A low-frequency median model and row and column baselines remove background offsets. The blue, green and red channels combine successive filter pairs ordered by wavelength. The display smooths faint signal more strongly, uses an inverse hyperbolic sine stretch, redistributes excess green toward red and blue and rolls off the brightest cores. Diffraction spikes and a few detector artifacts remain. The three pairs are combined directly in the measured-only control. For display, where one filter is missing its partner receives the full weight. Where both are absent the nearest colour channel supplies a proxy.

The ESA/Webb release presents a wider field with a labelled inset. The local pair compares the enlarged detail with that published inset. The full published collage is retained separately. The differing survey footprints prevent a direct pixel comparison of the two wide fields.

## Data and comparison

NASA, ESA and CSA JWST NIRCam level 3 i2d science images via MAST. Processing by Mind Margins. The display layers use the calibrated science measurements with nonfinite values, nonfinite errors and zero or negative weight excluded. The six binary masks mark measured support, with white indicating valid samples. 6,228 native positions have at least one unavailable filter. Each position has some observed support. These are display products. Neither the colour stretch nor the enlarged views are intended for photometry.

[Published comparison](https://esawebb.org/images/weic2406a/) credited to NASA, ESA, CSA, B. Robertson (UC Santa Cruz), B. Johnson (CfA), S. Tacchella (Cambridge), M. Rieke (University of Arizona), D. Eisenstein (CfA). The reference supplies no image data to the master, layers or control.

## Reproduction

Restore the six mosaics, checksum manifest, official JPEG and source ledger in `webb/src-images`. From the project root run

    python.exe -I tools/combine_week4_471_476.py 476 --prepare --export

The processing JSON preserves geometry, measured support counts and input hashes. The dimensions CSV lists each output image.
