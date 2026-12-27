# Butterfly Star · IRAS 04302+2247 · DS-202

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** [butterfly-star-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.58.0/butterfly-star-webb-layers.zip) (25 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a measured-only control.

The 1660 × 1340 px five-band RGB16 close-up shows the edge-on disc and its surrounding scattered light. All science products are Webb programme 2562, 20 February 2023. NIRCam F200W and F444W trace the cooler display blues and warmer oranges respectively. MIRI F770W, F1280W and F2100W supply extra pink and red signal near the core. The planning telescope flag disagreed with the reference, which identifies this exact Webb field. The [published comparison](https://esawebb.org/images/potm2508a/) is credited to ESA/Webb, NASA & CSA, M. Villenave et al. It supplies framing and display guidance only.

Positions use the F200W scale of approximately 0.03074 arcsec per pixel. The field is rotated to match the reference using 100 matched peaks. WCS projection with empirical shifts for F770W and F1280W places the shorter filters within roughly one or two pixels on typical compact sources. The F2100W beam is coarser and residual offsets are less certain. Broad dispersion in the longest band is intrinsic to its resolution. The display subtracts short-scale detector row variations and applies individual asinh stretches, faint chroma attenuation and highlight compression. Some striping and diffraction remain.

The five stretched layers and masks share master dimensions. White marks measured support. Four filters fully cover the close-up. Of 2,224,400 pixels, 1194 lack F1280W. Local same-band averaging supplies that contribution to the display. The strict measured-only RGB16 alternate blacks out exactly those positions.

The separate 3455 × 2020 px context uses only NIRCam. Across a vertical gap in F200W (about 4% of the field), local colour ratios from either side are blended into measured F444W brightness. Seven isolated positions without F444W use nearby F444W. The wide mask marks the changes including the transition zones. The wide control excludes this region. A slight colour boundary remains. Neither wide image supplies pixels to the master.

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week2_but20.py --project
    ..\.venv-composites\Scripts\python.exe -I tools/combine_week2_but20.py --export --wide
