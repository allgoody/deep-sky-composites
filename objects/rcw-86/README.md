# DS-456 · RCW 86 · southwestern rim

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [rcw-86-chandra-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.101.0/rcw-86-chandra-layers.zip) (14 MB). 3 grayscale layers, 1 masks, measured-only control, source checksums and processing notes. Includes a [960 × 960 px native detail](auxiliary/chandra-3-bands-detail.png).

The 16-bit RGB master measures **982 × 2,030 px** at 0.492 arcsec per pixel. The field spans 8.05 × 16.65 arcmin. North points 9.84° to the right of the top of the frame. The **960 × 960 px** native detail starts at (11, 1040) counted from the upper left with zero as the origin.

The chip-aligned portrait follows the bright southwestern rim of RCW 86 across ACIS-S2 and S3. The lower square isolates the curved shock front. The field covers only one part of the remnant. The two detectors have different spectral responses, which can introduce colour changes across the join.

## Data and comparison

NASA/CXC Chandra ACIS level 2 event list, ObsID 1993 on 2001-02-01, from NASA HEASARC. Processing by Mind Margins. The [CXC Chandra colour survey](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=cxc.harvard.edu/P/cda/hips/allsky/rgb&width=1850&height=1850&fov=0.44&projection=TAN&coordsys=icrs&ra=220.196487633&dec=-62.664015722&format=jpg) and [ESA XMM-Newton EPIC RGB survey](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=ESDC/P/XMM/EPIC-RGB&width=1850&height=1850&fov=0.44&projection=TAN&coordsys=icrs&ra=220.196487633&dec=-62.664015722&format=jpg) are shown through CDS HiPS2FITS at the same orientation and scale. The survey images are comparisons only. They can differ in observation dates, exposures, instrument response and colour assignment.

## Display method

The recipe verifies the source digest, energy unit, detector good-time intervals and celestial grid. Photon counts are binned at the native ACIS pixel scale. The three energy intervals are 500–750, 750–1200, 1200–6500 eV, lower endpoint included. Counts in the final field are 759,343, 1,243,562, 447,159, respectively. Soft energies contribute mainly red, medium energies green and hard energies blue.

The approximate geometric live map uses CCDs 6, 7, per-chip seconds, detector occupancy and the offsets of observed frames. The largest chip fit residual is 0.247 pixel RMS. The map ranges from 34,293.9 to 91,956.6 seconds. All output positions have support. White would indicate missing coverage in the unsupported mask.

A display-only adjustment estimates residual sensitivity at the chip interfaces from the summed counts across each row or column relative to adjacent strips. The profile tapers to zero adjustment at 39 pixels from the interface. The geometric exposure image remains unchanged and is scaled to its peak. Full adjustment profiles are stored in processing.json.

Gaussian smoothing of counts and exposure uses a shared adaptive scale of 1.35 to 15.0 pixels. The three monochrome layers retain separately stretched band signals. A finer broad-band intensity channel, local contrast and a soft shoulder shape the final display. The measured-only control uses unsmoothed counts with independent logarithmic stretches. No comparison pixels or simulated events enter the master.

The result lacks calibrated effective-area, background, vignetting and point-spread corrections. Faint features, edge brightness and colour near chip boundaries remain uncertain. Use the original event lists for quantitative work.

## Reproduction

Restore the event list and SHA-256 ledger in chandra/src-images/ alongside official.jpg, xmm.jpg and their source JSON records. Keep tools/week4_acis_geometry.py alongside the recipe. From the workshop root run

    python.exe -I tools/combine_week4_450_456.py 456 --prepare --export
