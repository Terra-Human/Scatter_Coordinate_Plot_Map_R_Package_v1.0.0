# Release Notes

## ScatterCoordinatePlotMap 1.0.0

Release date: 22 December 2026

### Initial release
- Consolidation of the Windows and macOS mapping workflows into an R package.
- Geographic sample-locality mapping from CSV input.
- Locality grouping and sample identification labels.
- Locator inset support.
- TIFF, PNG and PDF export.
- Configurable figure dimensions, resolution, point size and label size.
- Original Windows and macOS scripts retained for provenance.

### Validation performed
- R package build completed.
- R CMD check completed with Status: OK.
- Package installation and loading tested.
- Functional map generation tested.
- TIFF dimensions and 900 DPI resolution verified.
- PNG dimensions and approximately 600 DPI resolution verified.
- PDF file information inspected.

### Known release limitations
- This is a proprietary source release, not a CRAN release.
- No validated Windows binary package is included.
- Users must install the required R dependencies.
- The output directory must exist before running the mapping function.

### Copyright
Copyright (c) 2026 Bhagwan Rekadwad. All rights reserved.

Refer to the accompanying proprietary license for applicable conditions.
