# DS-432 · W49B

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [w49b-chandra-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.101.0/w49b-chandra-layers.zip) (22 MB). 8 grayscale layers, 6 masks, measured-only control, source checksums and processing notes. Includes the original narrow-band archive and the revised two-observation Chandra views. Includes a [736 × 736 px Chandra v2](auxiliary/v2-chandra-3-bands.png). Includes a [736 × 736 px two-observation narrow-band view](auxiliary/v2-chandra-narrow.png). Includes a [824 × 758 px original narrow-band view](auxiliary/v1-chandra-narrow.png).

The **840 × 840 px RGB16** master spans 6.89 arcminutes, north up and east left, sampled every 0.492 arcsec. The cyan bar traces Chandra counts. Spitzer supplies the amber stars and fine infrared shell. The broader violet and magenta emission comes from two VLA radio continuum maps. Colours encode a display interpretation.

## Sources

- NASA/CXC Chandra ACIS-S3 event lists 13440 and 13441 via NASA HEASARC. Their shared projection uses chip good-time intervals and the estimated geometric livetime per sky position.
- NASA/JPL-Caltech Spitzer GLIMPSE, E. Churchwell and team, via NASA/IPAC IRSA. The 3.6, 4.5 and 8 μm images are native 1,280 × 1,280 pixel subframes of GLM_04350+0000 in IRAC channels 1, 2 and 4. Source URLs, row ranges, hashes and cutout offsets are in irac-provenance.json. No separate exposure weights were available.
- THOR survey team, NSF/NRAO Karl G. Jansky Very Large Array, via CDS HiPS and hips2fits. The two 90 × 90 FITS cutouts sample 1,440 and 1,950 MHz continuum. Their beam and sampling are much coarser than the master grid. The source JSONs give exact queries and hashes.
- [Comparison only](https://chandra.harvard.edu/photo/2013/w49b/) from NASA/CXC/MIT/L. Lopez et al. with Palomar infrared and NSF/NRAO/VLA radio. The comparison uses the JPEG’s embedded AVM astrometry after saving the master. No published image pixels enter any science layer. Differences in the infrared passbands, crowding and radio resolution change the visible star field and shell.

## Recipe and checks

The shared north-up Chandra projection contains 349,993 events in 1.2–2.3 keV, 447,957 in 2.3–3.7 keV and 247,637 in 3.7–7.3 keV. The display smooths counts and exposure with matching adaptive Gaussian kernels, enhances local brightness contrast and maps energy fractions into blue and cyan. Exposure estimates omit vignetting and calibrated effective area.

The recipe transforms each ancillary grid through its celestial WCS. An independent check against 2MASS point sources confirmed the IRAC registration. The short infrared bands supply the stars. A scaled 3.6 μm subtraction from 4.5 μm and local 8 μm contrast emphasize filaments, with reduced diffuse weights at bright stars. The residual is sensitive to continuum colour and saturation. The radio display combines equal contributions from normalized positive continuum and reduces their weight where the X-ray bar is strongest. Nonlinear highlights retain colour in bright knots. Counting noise, broad instrumental halos, saturated star cores and local contrast residuals remain. Use the original observations for scientific measurements.

The eight grayscale layers retain separately stretched inputs. Black in the IRAC1 layer marks missing samples as well as the bottom of its intensity range. White in the six masks indicates low X-ray exposure or unavailable infrared or radio data. The X-ray display tapers near poorly exposed edges, dropping out at or below 12.5% of the 217,317 s peak. This affects 30,512 pixels, including 27,805 with zero exposure. A further 12 positions lack finite IRAC1 support. IRAC2, IRAC4 and both radio bands cover the entire grid. All positions therefore have measured data. Signed samples near the background may be nonpositive. There is no attempt to reconstruct saturated flux.

The control directly combines unfiltered X-ray counts, registered infrared signals and the two normalized radio layers without local contrast enhancement. It is black at all 30,524 incomplete positions. The exposure image scales linearly to the peak. Processing metadata includes per-file hashes, counts, WCS, masks and the master digest. RGB16 readback was exact, with no channels at the upper limit.

## Reproduction

Restore the two event lists and their ledgers under chandra/src-images and supplement-v2. Restore the radio FITS and JSON files in src-images/v3 and IRAC subframes and ledger in src-images/v3/irac. Keep official.jpg available for the comparison. From the workshop root run

    python.exe -I tools/combine_week4_432_v2.py --prepare --force
    python.exe -I tools/combine_week4_432_v3.py --export

The projection also uses tools/week4_acis_geometry.py. The independent v3 outputs are in chandra/out/v3.

## Supporting X-ray views

Version 2 combines both Chandra observations on a north-up grid. The original narrow-band view retains the single pointing at its native roll. Both reductions include their own masks, controls, band layers and instructions in the archive.

## Licence of this image

**The terms of one source are not stated.** `w49b-multiwavelength.png` and the radio layers in the ZIP contain VLA data from the THOR survey through CDS HiPS copies. The copies' records and the [THOR site](https://www2.mpia-hd.mpg.de/thor/Project_status.html) state no licence. The Chandra-only views in `auxiliary/` are not affected. Our [CC0 dedication](../../LICENSE.md) covers only our own processing. It does not settle the terms of that source, so check with the provider before commercial use.

Keep this credit:

> NASA/CXC; NASA/JPL-Caltech/Spitzer/GLIMPSE; THOR survey team, NSF/NRAO VLA, via CDS. Processing: Mind Margins.
