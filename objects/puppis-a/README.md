# DS-486 · Puppis A · northeast rim

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [puppis-a-chandra-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.102.0/puppis-a-chandra-layers.zip) (73 MB). 3 grayscale layers, 1 masks, measured-only control, source checksums and processing notes. Includes a [1,240 × 970 px native detail](auxiliary/chandra-3-bands-detail.png). Includes a [980 × 990 px eastern knot](auxiliary/east-chandra-3-bands.png). Includes a [2,020 × 1,970 px southern rim](auxiliary/south-chandra-3-bands.png).

The principal view combines the 2005 and 2006 northeast pointings. The compact source on the rim peaks at the same native pixel in both. The 2010 continuation and 2001 eastern knot are independent views. Dates, rolls and spectral responses differ. Keeping the fields separate avoids merging evolving structures across years. ObsID 1950 was checked for overlap only and excluded because its spectral response differs substantially. None of these fields covers the entire remnant.

## Images

### Main field

The 16-bit RGB image measures **2,020 × 1,830 px** at 0.492 arcsec per pixel, covering 16.56 × 15.01 arcmin. North points 44.00° clockwise from the top of the frame. The **1,240 × 970 px** detail starts at (720, 250) counted from the upper left with zero as the origin. 

ObsIDs and dates are 5564 (2005-09-04), 6371 (2006-02-11). Geometric livetime ranges from 10,068 to 62,869 seconds. Counts in the three bands are 1,053,440, 4,786,633, 2,368,770.

### Southern continuation

The 16-bit RGB image measures **2,020 × 1,970 px** at 0.492 arcsec per pixel, covering 16.56 × 16.15 arcmin. North points 17.81° clockwise from the top of the frame. 

ObsIDs and dates are 12548 (2010-11-10), 13183 (2010-11-13). Geometric livetime ranges from 1,551 to 29,704 seconds. Counts in the three bands are 616,202, 3,324,952, 1,918,016.

### Eastern knot

The 16-bit RGB image measures **980 × 990 px** at 0.492 arcsec per pixel, covering 8.04 × 8.12 arcmin. North points 13.70° clockwise from the top of the frame. 

ObsIDs and dates are 1951 (2001-11-04). Geometric livetime ranges from 6,938 to 10,628 seconds. Counts in the three bands are 899,575, 1,238,835, 271,614.

## Sources and comparison

NASA/CXC Chandra ACIS level 2 event lists via NASA HEASARC. Processing by Mind Margins. Reference for private comparison only — [2014 Chandra and XMM-Newton mosaic](https://chandra.harvard.edu/photo/2014/puppisa/) from NASA/CXC/IAFE/G. Dubner et al. and ESA/XMM-Newton. The eastern knot uses the [2006 Chandra release](https://chandra.harvard.edu/photo/2006/puppisa/) from NASA/CXC/GSFC/U. Hwang et al.. No comparison pixels enter the render.

The 2014 comparison uses its AVM sky projection with a display translation fitted to corresponding structures. The 2006 comparison is approximately matched by rotating and cropping its detector footprint. The FITS-based science grid is unchanged.

## Display method

The recipe verifies event file hashes, celestial coordinates, chip good-time intervals and the energy unit. It bins photons once on the native tangent grid in the intervals 400–750, 750–1160, 1160–4500 eV, lower endpoint included. Soft, medium and hard events contribute predominantly red, green and blue.

The geometric live map uses per-chip exposure seconds, active rows and columns, and observed frame displacements. For the southern and eastern views, the recipe rejects weak detector columns from both photon counts and geometric support when their in-band totals fall below 65% of a well-populated local median. These include columns 495–499 on the 2001 detector. The masks measure coverage after dither. Small response differences can remain at chip boundaries. The recipe smooths counts and exposure with matched adaptive Gaussian kernels before division. Finer-scale luminance, nonlinear colour stretches, local contrast and a soft shoulder shape the display. This is an approximate count-rate view without calibrated effective area, PSF correction or vignetting correction. Use the original event lists for quantitative work.

The three grayscale layers contain the stretched band signals. The control displays unsmoothed counts with independent logarithmic stretches. The exposure image scales to peak livetime. All final pixels have positive geometric exposure, so the white-for-unsupported mask is black throughout. The processing JSON includes counts, crop, WCS, input hashes, detector geometry and display parameters.

## Reproduction

Restore event files and hash ledgers in chandra/src-images and its supplement folder where applicable. Keep the cxc-*.jpg comparison images with their source JSONs. From the workshop root run

    python.exe -I tools/combine_week4_480_486_492.py 486 --prepare --force --export
    python.exe -I tools/combine_week4_480_486_492.py 486 --prepare --force --export --south
    python.exe -I tools/combine_week4_480_486_492.py 486 --prepare --force --export --east

The recipe also uses tools/week4_acis_geometry.py.
