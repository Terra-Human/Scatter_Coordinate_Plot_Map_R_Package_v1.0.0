# User Guide

## ScatterCoordinatePlotMap 1.0.0

### Purpose
The package generates geographic maps of sample localities using latitude and longitude coordinates.

### Input CSV
Prepare a CSV file containing sample identifiers, locality information and geographic coordinates.

The demonstrated input fields are:
- sample_id
- locality
- state
- collection_date
- latitude
- longitude

Accepted column-name synonyms are described in the package function documentation.

### Basic example

```r
library(ScatterCoordinatePlotMap)

result <- scatter_coordinate_plot_map(
  input_path = "mapping-file.csv",
  output_dir = "Functional_Test_Output",
  output_base = "Sample_Locality_Map"
)
```

The output directory must already exist.

### Function arguments

| Argument | Default | Description |
|---|---|---|
| input_path | Required | Input CSV path |
| output_dir | getwd() | Existing output directory |
| output_base | Sample_Locality_Map | Output filename prefix |
| fig_width_mm | 260 | Figure width in millimetres |
| fig_height_mm | 260 | Figure height in millimetres |
| dpi_tiff | 900 | TIFF resolution |
| point_size | 3.2 | Map point size |
| label_size | 2.3 | Label size |
| buffer_deg | 1.5 | Map buffer in degrees |
| inset_buffer_deg | 8 | Locator inset buffer in degrees |

### Output formats
The function generates:
- TIFF: 900 DPI, LZW-compressed.
- PNG: 600 DPI.
- PDF: vector output.

Output filenames include a timestamp.

### Input data quality
Ensure latitude and longitude values are numeric and valid. Remove completely empty rows where possible. The tested package workflow can drop empty rows and report this through a warning.

### Functional validation example
The release was functionally tested using a cleaned dataset containing nine samples, nine localities and eight states. TIFF, PNG and PDF outputs were generated successfully.

### Further information
Consult the package help page:

```r
?scatter_coordinate_plot_map
```
