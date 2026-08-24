[![DOI](https://zenodo.org/badge/1344948332.svg)](https://doi.org/10.5281/zenodo.22083384) 

# Counting Intracellular Bacteria in Macrophages (Fiji Macro)

A Fiji (ImageJ) macro that counts the number of segmented bacteria located within each segmented host cell across a batch of multi-channel microscopy images. Cell boundaries are taken from pre-computed Cellpose instance masks; bacteria are detected directly in the macro using the StarDist plugin.

This repository is archived to accompany a publication and to provide a permanent, citable record (via DOI) of the exact analysis code used.

## What the macro does

For every image in the input folder (and its subfolders) matching the specified file suffix, the macro:

1. Loads the corresponding Cellpose cell-instance mask and converts it into a set of cell ROIs (`*_cells.zip`).
2. Duplicates channel 3 of the image (assumed to be the bacteria channel) and segments individual bacteria using **StarDist 2D** (`Versatile (fluorescent nuclei)` model), saving the resulting label image (`*_bact_labelmask.tif`).
3. For each cell ROI, counts the number of distinct bacteria label IDs falling within that ROI.
4. Writes a per-cell results table (`*_bacteria_count_results.csv`) with columns `Cell ID` and `Bacteria Count`.

Processing runs recursively through the chosen input directory, resetting Fiji ("Fresh Start") before each file to avoid carrying data over between images.

## Requirements

- [Fiji](https://fiji.sc/) (ImageJ distribution)
- **StarDist** plugin (and its CSBDeep dependency), installed via the Fiji updater
- A command named **"LabelMap to ROI Manager (2D)"**, provided by the **SCF MPI CBG** update site (enable this update site via `Help > Update... > Manage update sites` in Fiji if the command is not already available in your installation)

## Input data

For each image to be processed (e.g. `sample1.tif`), the input directory must also contain the matching Cellpose instance mask, following Cellpose's default output naming convention:

```
sample1.tif                  # multi-channel image; channel 3 = bacteria signal
sample1_cp_masks.png         # Cellpose cell-instance label mask
```

Only files ending in the user-specified suffix (e.g. `.tif`) are treated as images to process; matching `_cp_masks.png` files are loaded automatically for each one.

## Parameters

| Parameter | Description | Default |
|---|---|---|
| StarDist probability/score threshold | Detection confidence threshold passed to StarDist | 0.35 |
| StarDist overlap threshold | Non-maximum suppression (NMS) threshold passed to StarDist | 0.6 |
| Input directory | Folder containing images and matching Cellpose masks (searched recursively) | — |
| Output directory | Folder where all results are written | — |
| File suffix | Suffix identifying which files in the input directory are images to process | `.tif` |

## Usage

1. Open the macro in Fiji (`Plugins > Macros > Edit...`, then `Run`), or drag and drop the `.ijm` file onto the Fiji toolbar and click Run.
2. In the dialog, set the StarDist thresholds, select the input and output directories, and confirm the file suffix.
3. The macro processes all matching files and shows a "Done!" prompt on completion.

## Output

For each processed image, three files are written to the output directory:

| File | Content |
|---|---|
| `<basename>_cells.zip` | ROI set of segmented cells (from the Cellpose mask) |
| `<basename>_bact_labelmask.tif` | StarDist label image of segmented bacteria |
| `<basename>_bacteria_count_results.csv` | Per-cell bacteria counts |

## License

BSD 2-Clause License. See the license header within the macro file for full terms or the link in the "About" section on the repository on the top right.

## Author

Marie Held, Liverpool Centre for Cell Imaging (CCI), University of Liverpool
[mheldb@liverpool.ac.uk](mailto:mheldb@liverpool.ac.uk) · [cci.liverpool.ac.uk](https://cci.liverpool.ac.uk/)

## Citation

If you use this macro, please cite the associated publication and/or this repository's archived DOI (to be added upon publication).

The preprint can be found [here](https://www.biorxiv.org/content/10.64898/2026.01.28.702237v1). 