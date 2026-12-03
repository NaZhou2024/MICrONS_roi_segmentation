# Dataset Documentation

## Source

MICrONS Cubic Millimeter Functional Imaging Dataset

https://www.microns-explorer.org/cortical-mm3

The public dataset contains two-photon functional imaging scans and processed functional data, including neuronal ROI segmentation masks and calcium traces.

## Data Used in This Project

| Property | Description |
|---|---|
| Imaging modality | Two-photon functional imaging |
| Imaging fields | 1 |
| Extracted frames | 200 |
| Image dimensions | 440 × 248 pixels |
| Reference ROI labels | 1,387 |
| Model input | Normalized mean fluorescence image |
| Target | Binary reference ROI mask |
| Validation | Spatially separated image patches |

## Data Access and Preparation

The original functional imaging files are too large to download in their entirety for this course project.

A limited subset was accessed from the public MICrONS data repository.

The data preparation workflow included:

1. Exploring available functional imaging files.
2. Inspecting image metadata.
3. Extracting selected imaging frames.
4. Generating a mean fluorescence image.
5. Preparing the corresponding reference ROI mask.
6. Converting ROI labels into a binary foreground-background mask.
7. Preparing spatially separated training and validation patches.

Detailed implementation steps are documented in the project notebooks.

## Important Dataset Limitation

The 200 extracted frames represent repeated observations from the same imaging field.

They do not constitute 200 independently labeled training examples.

Training and validation were performed using different spatial regions of the same imaging field.

## Data Storage

The complete MICrONS dataset is not included in this repository because of its large size.

Refer to the project notebooks for data access and preprocessing instructions.

## Data Not Used

- Complete two-photon movies
- Visual stimulus movies
- Behavioral or pupil traces
- Calcium activity traces
- Electron microscopy imagery
- EM reconstruction
- Functional-to-EM co-registration

These additional data modalities are outside the scope of the current project.
