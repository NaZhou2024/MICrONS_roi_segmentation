# Automated Neuronal ROI Segmentation in MICrONS Two-Photon Imaging

Final Project — ITAI 1378 Computer Vision and AI  
Fall 2026

## Project Overview

This project explores automated neuronal region-of-interest (ROI) segmentation in two-photon microscopy images using a lightweight U-Net implemented in PyTorch.

A small subset of the publicly available MICrONS functional imaging dataset was used to develop an end-to-end workflow for data extraction, preprocessing, model training, prediction, and quantitative evaluation.

This project is an exploratory proof of concept rather than a production-ready neuronal segmentation system.

## Quick Start — Run the Demo Without Retraining

The trained U-Net models and prepared MICrONS dataset are available in a single downloadable demo package.

**[Download the Demo Package (Google Drive)](https://drive.google.com/file/d/11ea8qZxbTOnI8DbbHClMNDz-coyhzhs3/view?usp=sharing)**

The package includes:

- `microns_field4_200frames.npz`
- `unet_bce_dice.pth`
- `unet_bce_only.pth`

### Instructions

1. Download and extract the demo package.
2. Open [03_MICrONS_UNet_Training.ipynb](notebooks/03_MICrONS_UNet_Training.ipynb) in Google Colab.
3. Navigate directly to Section 9 — Final Demo.
4. Run Section 9.1 and upload the three required files when prompted.
5. Run Sections 9.2–9.5 to generate predictions, evaluate segmentation performance, and visualize failure cases.

No model retraining or full MICrONS scan download is required.

### Demo Video

[Watch the system demonstration](https://drive.google.com/file/d/1sUsHSDYmcCJdtZgCEYbt8Hvpoy_87zqX/view?usp=drive_link)

## Tier

**Tier 1 — Single-model computer vision application**

The project focuses on binary semantic segmentation using a U-Net architecture with a clearly defined image input, mask output, and quantitative evaluation.

Two loss function configurations were investigated using the same model architecture.

## Problem Statement

Two-photon microscopy produces large numbers of imaging frames. Identifying neuronal regions manually can be repetitive and time-consuming.

Consistent neuronal ROI segmentation is important for downstream visualization and functional analysis, including calcium activity analysis.

This project investigates whether a lightweight deep-learning model can learn neuronal ROI segmentation patterns from a limited imaging dataset.

## Dataset

**Source:** MICrONS Cubic Millimeter Functional Imaging Dataset

https://www.microns-explorer.org/cortical-mm3

The project used:

- One functional imaging field
- 200 extracted imaging frames
- Image dimensions: 440 × 248 pixels
- 1,387 reference ROI labels
- A normalized mean fluorescence image
- A corresponding binary reference ROI mask

The 200 imaging frames were used to construct a representative fluorescence image rather than 200 independently labeled training examples.

The complete functional imaging scans were not downloaded because of their large file sizes.

Additional dataset information is available in [data/README.md](data/README.md).

## Technical Approach

- Computer vision task: binary semantic segmentation
- Model: lightweight U-Net (SmallUNet)
- Trainable parameters: 117,393
- Framework: PyTorch
- Optimizer: Adam
- Learning rate: 0.001
- Training duration: 10 epochs
- Prediction threshold: 0.5
- Validation: spatially separated image patches

Two training configurations were evaluated:

1. U-Net with BCE + Dice loss
2. U-Net with BCE-only loss

An all-foreground prediction was included as a trivial baseline.

## Project Workflow

1. Explore the public MICrONS imaging dataset.
2. Extract a manageable subset of imaging frames.
3. Generate a representative mean fluorescence image.
4. Prepare the corresponding binary reference ROI mask.
5. Create spatially separated training and validation patches.
6. Train a lightweight U-Net.
7. Evaluate segmentation performance.
8. Compare loss functions and investigate segmentation failures.
9. Save trained models and experimental results.

## Evaluation Metrics

- Dice coefficient
- Intersection over Union (IoU)
- Predicted foreground coverage
- Qualitative mask comparison

### Original Performance Targets

| Metric | Target |
|---|---:|
| Dice | ≥ 0.70 |
| IoU | ≥ 0.60 |

## Final Results

| Model | Validation Dice | Validation IoU | Foreground Coverage |
|---|---:|---:|---:|
| All-foreground baseline | 0.6308 | 0.4607 | 100.00% |
| U-Net (BCE + Dice) | 0.6497 | 0.4812 | 88.60% |
| U-Net (BCE only) | 0.6501 | 0.4816 | 71.79% |
| Reference mask | — | — | 46.07% |

The table reports the final-epoch results for both trained models.

![Final Model Comparison](results/final_model_comparison.png)

## Key Findings

- Both U-Net models slightly outperformed the all-foreground baseline.
- BCE-only training reduced foreground overprediction compared with BCE + Dice training.
- Both models substantially overestimated neuronal ROI coverage.
- Visual inspection revealed merged foreground regions and inaccurate segmentation boundaries.
- Neither model achieved the original Dice and IoU targets.

## Limitations

- Only one imaging field was used.
- The validation set contained three spatially separated patches.
- The extracted frames were not independently labeled training examples.
- Spatial separation did not provide independent imaging-field validation.
- Binary semantic segmentation did not explicitly distinguish individual neuronal instances.

The results should therefore be interpreted as an exploratory proof of concept.

## Repository Structure

| Directory | Description |
|---|---|
| [notebooks/](notebooks/) | Data exploration, preprocessing, training, and evaluation |
| [data/](data/) | Dataset source and preparation documentation |
| [models/](models/) | Saved U-Net model weights |
| [results/](results/) | Evaluation results and comparison figures |
| [docs/](docs/) | Project proposal, final documentation, and AI usage log |

## How to Run

1. Open the project notebooks in Google Colab.
2. Follow the numbered notebook sections in order.
3. Install the required dependencies using the setup cells.
4. Retrieve and prepare the selected MICrONS data.
5. Run the model training and evaluation sections.

The trained model weights are also available in the models directory.

## Resources

- Python
- PyTorch
- NumPy
- Matplotlib
- tifffile
- boto3
- s3fs
- Google Colab
- GitHub

## Future Work

- Include additional independently labeled imaging fields.
- Improve image preprocessing and training data diversity.
- Investigate alternative loss functions and segmentation methods.
- Explore instance segmentation for individual neuronal ROIs.
- Evaluate performance on independent imaging sessions.
- Extend the workflow to calcium activity analysis.

## Project Documentation

See the [docs/](docs/) directory for the original proposal, AI usage log, and final project documentation.

## Acknowledgments

This project uses publicly available functional imaging data and reference ROI annotations from the MICrONS project.

AI-assisted development is documented in the AI usage log.
