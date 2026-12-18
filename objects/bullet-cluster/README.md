# Bullet Cluster (1E 0657-56)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** release file [bullet-cluster-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.13.0/bullet-cluster-webb-layers.zip) (216 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

Long amber arcs curl around the two concentrations of galaxies. Foreground stars have prominent diffraction spikes. This is a near-infrared view of starlight from the galaxies and lensed background sources. There are no X-ray or inferred mass overlays.

## Field

`webb-8-filters.png` covers the central 5.76 by 2.40 arcminutes at 0.03123 arcsec per pixel. The 11072 × 4608 field is centred near RA 104.61451°, Dec −55.94819° (ICRS). North is about 16° clockwise from the top. East is to the left and slightly up.

## Observations

JWST NIRCam [programme 4598](https://www.stsci.edu/jwst/science-execution/program-information?id=4598), PI Marusa Bradac. MAST and the public level-3 archive headers were checked on 18 December 2026. All eight filters are from observation 001, target 001, BulletCluster, on 20 January 2025. The mosaic surface brightness is in MJy/sr. Each header reports an effective exposure of 6,399.116 seconds. Depth varies across the field.

| Filter | Observed signal | Display colour | MAST product |
| --- | --- | --- | --- |
| F090W | Shortest-wavelength light from stars and galaxies | Deep blue | `jw04598-o001_t001_nircam_clear-f090w_i2d.fits` |
| F115W | Short-wave galaxy continuum | Blue | `jw04598-o001_t001_nircam_clear-f115w_i2d.fits` |
| F150W | Stellar continuum and compact sources | Cyan | `jw04598-o001_t001_nircam_clear-f150w_i2d.fits` |
| F200W | Starlight and structure in lensed sources | Green | `jw04598-o001_t001_nircam_clear-f200w_i2d.fits` |
| F277W | Galaxy light at longer wavelengths | Yellow | `jw04598-o001_t001_nircam_clear-f277w_i2d.fits` |
| F356W | Redshifted light from stars in galaxies | Amber | `jw04598-o001_t001_nircam_clear-f356w_i2d.fits` |
| F410M | Medium-band sampling of red sources | Orange-red | `jw04598-o001_t001_nircam_clear-f410m_i2d.fits` |
| F444W | Longest wavelengths of the near-infrared arcs | Red | `jw04598-o001_t001_nircam_clear-f444w_i2d.fits` |

Objects at different redshifts contribute to each layer. The table describes observed near-infrared wavelengths. Colours follow wavelength order and are for display.

## Reproduction

Run in the workshop root with Python, Requests, Astropy, OpenCV, NumPy and Pillow installed.

```sh
python -I tools/fetch_bullet.py
python -I tools/combine_bullet.py --register --prepare --clean --layers
```

The download script checks byte ranges against archive file sizes and saves the primary headers and complete SCI and WHT planes with new FITS checksums. The cache uses about 2.36 GB of the 9.21 GB archive. No individual exposures are re-drizzled.

For each filter the script matches compact-source positions to the published field and measures a single scale, shift and rotation. A second registration pass aligns common compact sources to F200W before final resampling. Median residuals across the compact sources range from 0.21 to 0.35 pixels. The published image supplies framing and registration only. The output intensities all come from the MAST products. The final crop omits narrow outer margins to keep all filters on observed sky.

A local sky estimate from faint pixels corrects detector offsets on the two-module mosaics. The short-wave layers receive a further correction measured over 32-pixel blocks where F277W shows little signal. Rows are corrected against source-masked sky. Isolated holes are filled from their own filter. The brightest value on the rim of a saturated core replaces its missing centre. After registration, very sharp isolated pixels without support in another band are suppressed. Noise smoothing varies with the weight maps. The 16-bit filter layers, RGB levels and finishing formula in the JSON file reconstruct the master exactly.

## Reference and limitations

The comparison uses NASA’s [Bullet Cluster (NIRCam Image)](https://science.nasa.gov/asset/webb/bullet-cluster-nircam-image/) by NASA, ESA, CSA and STScI. Science by James Jee, Sangjun Cha and Kyle Finner. Image processing by Joseph DePasquale (STScI). See `webb/out/comparison.jpg` for the overall field and `webb/out/crops.jpg` for matched native crops.

The arcs, two galaxy concentrations and face-on spiral line up with the NASA release. Our sky is darker, the spiral looks bluer and the prominent arc is a deeper orange. Faint sources and fine knots along the arc are softer than in the release. Some sky mottling and coloured diffraction spikes remain, and the brightest foreground star cores are saturated. The sky correction can suppress diffuse intracluster light. Use the archive products for photometry.

## Framing

Pixel coordinates start at the upper left. The orange arc extends from (2680, 1722) to (2990, 2070). A thinner arc lies near (4660, 1440). The face-on spiral between the two cluster concentrations is centred on (5715, 2374). The large spiked star at (7192, 469) is saturated. The second concentration of cluster galaxies occupies the region around (8660, 2460).

For a UHD still, fit the full width and allow space above and below, or show a 3840 × 2160 section of the master at native resolution. The 2560 × 1440 section starting at (1500, 1050) frames the orange arc. Limit a sustained close-up to 1.5 screen pixels per source pixel. The checks used stills.

## Credit

Data: JWST, programme 4598 (PI Marusa Bradac), from MAST/STScI. Processing: Mind Margins.
