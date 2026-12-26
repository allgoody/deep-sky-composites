# MCG-03-34-064

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [mcg-03-34-064-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.33.0/mcg-03-34-064-hubble-layers.zip) (3 MB). Each grayscale layer shows one stretched filter on the master image grid. The ZIP includes the small oxygen.jpg detail and a mask identifying 95 interpolated FR505N pixels.

[ESA/Hubble opo2422a](https://esahubble.org/images/opo2422a/) was released on 9 September 2024. Credit NASA, ESA, Anna T. Falcão (CfA), J. DePasquale (STScI). The [NASA compass](https://science.nasa.gov/asset/hubble/mcg-03-34-064-compass-image/) identifies the two filters. The comparison JPEG, inset and annotations are independent of this reconstruction.

## Observations

- Hubble ACS/WFC F814W, programme 15444 visit 9z, 18 January 2019, 674 s. The drizzled archive image of SWIFTJ1322.2-1641 supplies the stellar continuum and dust lanes.
- ACS/WFC FR505N, programme 16847 visit 01, 30 June 2022. Two 750 s charge-transfer corrected exposures, jequ01qn and jequ01qp. Both have MCG-03-34-064 as target and LRFWAVE 5089.6 Å, corresponding to redshifted [O III] at the [reported redshift](https://assets.science.nasa.gov/content/dam/science/missions/hubble/releases/2024/09/STScI-01J7BERVA314W79JXGSYFE83EP.pdf) of 0.01654. The ramp filter varies across the detector. Its central wavelength applies at the target, with no assertion of uniform line response across the full field.
- The initial 24 July 1994 WFPC2 F606W visit from programme 5479 clips the galaxy and was excluded. The full local SHA-256 ledger preserves this unused product. Only F814W and FR505N contribute to the artwork.

## Method and limitations

North up, east left, 1059 × 848 at 0.05 arcsec per pixel. The crop follows the published main field without the inset. The WFC1 exposures were projected using the header distortion solutions and compared with F814W using the broad nuclear peak. Individual unsmoothed peaks can differ by several pixels. The observations span three years.

F814W has weight throughout the crop. After quality masking, 99.989% of pixels have FR505N weight above 0.1 in the combined pair. High outliers in discordant samples were rejected, with local median caps to reduce isolated hits. Small unsupported areas including 16 pixels at the bright nucleus are interpolated from surrounding FR505N samples only. The saturated centre cannot establish the number or separation of compact sources. Small residual detector artifacts can remain.

F814W gives the warm luminance. Blue is a smoothed FR505N excess over an approximate continuum scaled from F814W. The emission colour is gated on local narrowband support to reduce noise. The standalone stretched layers retain each band's independent signal. This two-band, nonlinear display is unsuitable for flux measurements.

Run the workshop Python with `-I tools/combine_mcg0334064_v2_laptop.py --layers` from composites-lab to generate the 16-bit master, two 16-bit layers and preview.

## Revision 2

Stronger local contrast at intermediate brightness separates the outer dust lanes and spiral features. A gentler highlight curve retains more nuclear colour. The accompanying oxygen.jpg shows the central 7 arcseconds at native 140 × 140 sampling. It uses FR505N alone with a separate blue display stretch and includes continuum. The same 16 interpolated pixels at the bright centre are present in this view.

FR505N-interpolated.png is a binary mask on the master grid. White marks all 95 pixels below the combined weight threshold that required local interpolation, including the 16 in the centre. Black indicates remaining narrowband support.
