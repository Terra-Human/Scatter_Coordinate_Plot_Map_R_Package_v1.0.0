# Installation Guide

## ScatterCoordinatePlotMap 1.0.0

### Requirements
- R version 4.1.0 or later.
- Required R package dependencies.
- A working directory containing the input CSV and an existing output directory.

### Install dependencies
Run in R:

```r
install.packages(c(
  "ggplot2", "dplyr", "readr", "ggrepel",
  "rnaturalearth", "ggspatial", "patchwork",
  "cowplot", "rnaturalearthdata", "sf"
))
```

### Install from the source archive
Set the working directory to the location of the downloaded source archive, then run:

```r
install.packages(
  "ScatterCoordinatePlotMap_1.0.0.tar.gz",
  repos = NULL,
  type = "source"
)
```

On Windows, source installation may display an Rtools advisory. This package itself contains no compiled native code; dependency installation requirements may differ.

### Load the package

```r
library(ScatterCoordinatePlotMap)
```

### Verify installation

```r
packageVersion("ScatterCoordinatePlotMap")
```

Expected version: 1.0.0.

### Important
The supplied release is a source distribution. No validated Windows binary is included.

For permission and licensing conditions, consult the proprietary license supplied with the package.
