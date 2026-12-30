# DS-480 · G21.5−0.9

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [g21-5-0-9-chandra-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.102.0/g21-5-0-9-chandra-layers.zip) (2 MB). 3 grayscale layers, 1 masks, measured-only control, source checksums and processing notes. Includes a [228 × 228 px native detail](auxiliary/chandra-3-bands-detail.png).

Four observations from 1999 contribute to the halo and bright central nebula. Their central six-pixel-radius count centroids agree to within 0.6 px. ObsID 1267 was inspected and excluded because its off-axis view broadens the core. The published stack goes deeper. The faint shell here is close to the counting background, and its small colour variations are uncertain.

## Images

### Main field

The 16-bit RGB image measures **720 × 720 px** at 0.492 arcsec per pixel, covering 5.90 × 5.90 arcmin. North is up. The **228 × 228 px** detail starts at (244, 248) counted from the upper left with zero as the origin. 

ObsIDs and dates are 158 (1999-08-25), 159 (1999-08-23), 1233 (1999-11-05), 1433 (1999-11-15). Geometric livetime ranges from 32,916 to 53,455 seconds. Counts in the three bands are 23,617, 80,955, 89,133.

## Sources and comparison

NASA/CXC Chandra ACIS level 2 event lists via NASA HEASARC. Processing by Mind Margins. Reference for private comparison only — [2005 release](https://chandra.harvard.edu/photo/2005/g21/) from NASA/CXC/U. Manitoba/H. Matheson and S. Safi-Harb. No comparison pixels enter the render.

## Display method

The recipe verifies event file hashes, celestial coordinates, chip good-time intervals and the energy unit. It bins photons once on the native tangent grid in the intervals 200–1500, 1500–3000, 3000–10000 eV, lower endpoint included. Soft, medium and hard events contribute predominantly red, green and blue.

The geometric live map uses per-chip exposure seconds, active rows and columns, and observed frame displacements. The recipe smooths counts and exposure with matched adaptive Gaussian kernels before division. Finer-scale luminance, nonlinear colour stretches, local contrast and a soft shoulder shape the display. This is an approximate count-rate view without calibrated effective area, PSF correction or vignetting correction. Use the original event lists for quantitative work.

The three grayscale layers contain the stretched band signals. The control displays unsmoothed counts with independent logarithmic stretches. The exposure image scales to peak livetime. All final pixels have positive geometric exposure, so the white-for-unsupported mask is black throughout. The processing JSON includes counts, crop, WCS, input hashes, detector geometry and display parameters.

## Reproduction

Restore event files and hash ledgers in chandra/src-images and its supplement folder where applicable. Keep the cxc-*.jpg comparison images with their source JSONs. From the workshop root run

    python.exe -I tools/combine_week4_480_486_492.py 480 --prepare --force --export

The recipe also uses tools/week4_acis_geometry.py.
