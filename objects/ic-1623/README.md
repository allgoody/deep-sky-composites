# IC 1623 (VV 114)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ic-1623-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.39.0/ic-1623-hubble-layers.zip) (96 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source URLs and SHA-256 checksums. Read the mask notes below for direct coverage and interpolated samples. The ZIP also includes one mask per filter. See the processing notes for the mask values.

An eight-band Hubble image of the merging pair, from ultraviolet to infrared. The central dust lanes separate the warm infrared-bright component from clusters of blue and pink knots. The 3076 × 3390 RGB16 master covers 123 × 136 arcseconds at 0.04 arcsecond per pixel, with north 9.4° right of vertical. The infrared measurements are sampled more coarsely than the display grid.

## Observations

[MAST Hubble archive](https://mast.stsci.edu/), public level 3 Hubble Advanced Products. The source ledger lists the file hashes. The corresponding [ESA/Hubble release potw2125a](https://esahubble.org/images/potw2125a/) is credited to ESA/Hubble & NASA, R. Chandar. Its geometry informed the framing and the release provided an independent visual comparison. All signal comes from the eight FITS products.

| Filter | Camera | Programme and visit | FITS observation date UTC | Seconds |
| --- | --- | --- | --- | ---: |
| F275W | WFC3/UVIS | 15649/05 | 23 Jul 2019 | 1920 |
| F336W | WFC3/UVIS | 15472/08 | 28 Oct 2018 | 2473 |
| F435W | ACS/WFC | 10592/04 | 12 Jul 2006 | 1260 |
| F555W | WFC3/UVIS | 15649/05 | 23 Jul 2019 | 1380 |
| F665N | WFC3/UVIS | 15649/05 | 23 Jul 2019 | 1380 |
| F814W | ACS/WFC | 10592/04 | 12 Jul 2006 | 720 |
| F130N | WFC3/IR | 15649/06 | 23 Jul 2019 | 798.46 |
| F160W | WFC3/IR | 15649/06 | 23 Jul 2019 | 1596.93 |

The two narrow filters have FITS pivot wavelengths of 665.6 and 1300.6 nm. At IC 1623’s [redshift of about 0.0202](https://simbad.u-strasbg.fr/simbad/sim-id?Ident=IC+1623&protocol=html), Hα and Paschen β fall near 669.5 and 1308 nm. Both filters include continuum and may include other emission. Their stretches cannot be interpreted as isolated line fluxes. The processing uses an approximate F665N excess over the scaled F555W continuum to bring out pink knots. F130N adds warm colour with F160W and F814W.

## Registration, masks and limits

Each band was reprojected from its astrometric solution with weight-normalised interpolation. Field sources and compact knots provided alignment checks. Phase correlation against F435W indicated subpixel offsets over much of the pair. Across the 2019 UVIS chip boundary the F555W offset changed by about 2.6 display pixels. The three filters from that visit share a correction that transitions between the two detector solutions. IR data received a common translation. Some residual colour fringes and instrument differences remain. These observations span thirteen years, so the appearance of an individual variable source may differ between bands.

Bright single-band outliers in shallow regions and small flagged defects received same-band interpolation where possible. Each white mask records direct support after rejection. Black marks samples that lacked support or needed repair. Unmeasured regions stay zero in the corresponding layers. The F336W, F130N and F160W footprints cover about 98–99% directly, with most missing samples along outer edges. The optical broad bands cover the full rendering after local repairs. Bright star cores and faint streaks near detector joins remain less reliable.

The RGB rendering uses optical-weighted lightness, a soft highlight curve and locally enhanced contrast. Ultraviolet and blue light contribute cool colour. The eight grayscale 16-bit layers have individual nonlinear stretches. Use the original exposures for quantitative work.

Reproduce with `python -I tools/combine_week2_145_155.py 145 --stage --prepare --render --export` from the workshop root.
