

<!-- README.md is generated from README.qmd. Please edit that file -->

# rtists <a href="https://tractoverse.github.io/rtists/"><img src="man/figures/logo.png" align="right" height="138" alt="rtists website" /></a>

<!-- badges: start -->

[![CRAN
status](https://www.r-pkg.org/badges/version/rtists)](https://cran.r-project.org/package=rtists)
[![R-CMD-check](https://github.com/tractoverse/rtists/actions/workflows/R-CMD-check.yaml/badge.svg)](https://github.com/tractoverse/rtists/actions/workflows/R-CMD-check.yaml)
[![Codecov test
coverage](https://codecov.io/gh/tractoverse/rtists/branch/main/graph/badge.svg)](https://app.codecov.io/gh/tractoverse/rtists)
[![pkgdown](https://github.com/tractoverse/rtists/actions/workflows/pkgdown.yaml/badge.svg)](https://github.com/tractoverse/rtists/actions/workflows/pkgdown.yaml)
<!-- badges: end -->

**rtists** (*R for Tissue Integrity Superimposed on Tractography
Streamlines*) provides interactive 3-D visualisation of tractography
streamlines and bundles defined in the
[fiber](https://github.com/tractoverse/fiber) package.

The main function is `plot3d()`, an
[S7](https://rconsortium.github.io/S7/) generic with methods for
`fiber::streamline`, `fiber::bundle`, and `fiber::bundle_set` objects.
The default `backend = "threejs"` uses a self-contained three.js widget
with real world-space line thickness and depth-sorted transparency;
`backend = "plotly"` is retained as an interim fallback. Both are fully
interactive (pan, rotate, zoom). For a static publication figure,
`plot2d()` re-parametrizes each fibre by arclength and draws the X/Y/Z
coordinates against it in three stacked ggplot2 facets. The static
figures below are captured from the three.js backend (regenerate them
with `tools/capture-figures.R`).

## Installation

Install the latest CRAN release:

``` r
install.packages("rtists")
```

Or the current development version from
[GitHub](https://github.com/tractoverse/rtists):

``` r
# install.packages("pak")
pak::pak("tractoverse/rtists")
```

## Usage

### Build some fiber objects

``` r
library(rtists)
library(fiber)

pts <- matrix(
  c(
    0, 0, 0,
    1, 2, 1,
    2, 3, 3,
    3, 3, 5,
    4, 2, 6,
    5, 1, 7
  ),
  ncol = 3, byrow = TRUE,
  dimnames = list(NULL, c("X", "Y", "Z"))
)

sl <- streamline(
  points          = pts,
  point_data      = list(FA = c(0.25, 0.40, 0.65, 0.70, 0.55, 0.30)),
  streamline_data = list(mean_FA = 0.475)
)

set.seed(42)
bun <- bundle(lapply(seq_len(6), function(i) {
  noise <- matrix(rnorm(nrow(pts) * 3, sd = 0.2), ncol = 3)
  colnames(noise) <- c("X", "Y", "Z")
  streamline(
    points          = pts + noise,
    point_data      = list(FA = pmin(pmax(sl@point_data$FA + rnorm(6, sd = 0.05), 0), 1)),
    streamline_data = list(mean_FA = mean(sl@point_data$FA))
  )
}))
```

### `plot3d()` — colour modes

All the following examples only display a static figure, but the actual
output of `plot3d()` is an interactive widget. You might want to run the
code yourself to see the full effect or take a look at the vignette for
interactive 3D examples.

#### Default: orientation colours

Each point is coloured by the direction of the local tangent vector
using the standard DTI convention (left–right = red, anterior–posterior
= green, superior–inferior = blue):

``` r
plot3d(bun)
```

![](man/figures/README-orientation-1.png)

#### Colour by per-point metadata

Pass any key from `@point_data` to map a continuous scalar to a colour
scale:

``` r
plot3d(bun, color = "FA", palette = "Viridis")
```

![](man/figures/README-point-fa-1.png)

#### Colour by per-streamline metadata

Keys from `@streamline_data` are broadcast to all points of each
streamline, giving every tract a single uniform colour:

``` r
plot3d(bun, color = "mean_FA", palette = "RdYlBu")
```

![](man/figures/README-streamline-fa-1.png)

#### Fixed colour

Any CSS colour name or hex code colours all lines identically:

``` r
plot3d(bun, color = "steelblue", opacity = 0.7, linewidth = 3)
```

![](man/figures/README-fixed-1.png)

## Colour modes at a glance

| `color` value | Behaviour |
|----|----|
| `"orientation"` (default) | Per-point RGB from local fibre direction |
| Name of a `@point_data` key | Continuous or categorical scale per point |
| Name of a `@streamline_data` key | Uniform colour per streamline |
| CSS / hex string (e.g. `"steelblue"`) | Fixed colour for all lines |

Additional arguments (`palette`, `linewidth`, `opacity`, `...`) are
documented in `?plot3d`.

### `plot2d()` — static arclength projections

For a static publication figure, `plot2d()` re-parametrizes each fibre
by arclength and draws the X/Y/Z coordinates against it in three
vertically stacked ggplot2 facets. Geometries are downsampled into
equal-arclength chunks so long tracts stay light, and the `color`
vocabulary matches `plot3d()` (orientation, metadata key, or fixed
colour):

``` r
plot2d(sl, color = "FA")
```

<img src="man/figures/README-plot2d-1.png" width="672"
alt="Single streamline as an arclength projection coloured by FA." />

## Licensing

rtists is released under the [MIT
license](https://github.com/tractoverse/rtists/blob/main/LICENSE.md) and
bundles a vendored copy of the [three.js](https://threejs.org/) library
and its `examples/jsm` addons. Those files are distributed under the MIT
license (“Copyright 2010-2026 Three.js Authors”; full SPDX header
preserved) and are byte-identical copies of the upstream r186 release,
unmodified. Vendored files:

- `three.module.js` and `three.core.js`
- `jsm/lines/`: Line2, LineGeometry, LineMaterial, LineSegments2,
  LineSegmentsGeometry
- `jsm/controls/`: OrbitControls.js

The upstream MIT license text is also mirrored in `inst/NOTICE`, which
ships with the installed package.
