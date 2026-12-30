# DS-492 · N49B

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [n49b-chandra-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.102.0/n49b-chandra-layers.zip) (1 MB). 3 grayscale layers, 1 masks, measured-only control, source checksums and processing notes.

This view uses the three energy intervals of the published Chandra colour image. Warm filaments delineate the shell. The hard band contains fewer photons and requires stronger contrast to show the interior. This rendering does not isolate individual elements.

## Images

### Main field

The 16-bit RGB image measures **466 × 466 px** at 0.492 arcsec per pixel, covering 3.82 × 3.82 arcmin. North is up. 

ObsIDs and dates are 1041 (2001-09-15). Geometric livetime ranges from 21,654 to 33,863 seconds. Counts in the three bands are 75,322, 82,544, 11,049.

## Sources and comparison

NASA/CXC Chandra ACIS level 2 event lists via NASA HEASARC. Processing by Mind Margins. Reference for private comparison only — [2004 release](https://chandra.harvard.edu/photo/2004/n49b/) from NASA/CXC/Penn State/S. Park et al.. No comparison pixels enter the render.

## Display method

The recipe verifies event file hashes, celestial coordinates, chip good-time intervals and the energy unit. It bins photons once on the native tangent grid in the intervals 300–800, 800–1500, 1500–3000 eV, lower endpoint included. Soft, medium and hard events contribute predominantly red, green and blue.

The geometric live map uses per-chip exposure seconds, active rows and columns, and observed frame displacements. The recipe smooths counts and exposure with matched adaptive Gaussian kernels before division. Finer-scale luminance, nonlinear colour stretches, local contrast and a soft shoulder shape the display. This is an approximate count-rate view without calibrated effective area, PSF correction or vignetting correction. Use the original event lists for quantitative work.

The three grayscale layers contain the stretched band signals. The control displays unsmoothed counts with independent logarithmic stretches. The exposure image scales to peak livetime. All final pixels have positive geometric exposure, so the white-for-unsupported mask is black throughout. The processing JSON includes counts, crop, WCS, input hashes, detector geometry and display parameters.

## Reproduction

Restore event files and hash ledgers in chandra/src-images and its supplement folder where applicable. Keep the cxc-*.jpg comparison images with their source JSONs. From the workshop root run

    python.exe -I tools/combine_week4_480_486_492.py 492 --prepare --force --export

The recipe also uses tools/week4_acis_geometry.py.
