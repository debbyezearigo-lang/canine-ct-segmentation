# canine-ct-segmentation
Deep learing-based multi-organ segmentation of canine CT images using nnU-Net and 3D PlainConvUNet

## Project Overview

This project explores the use of deep learning for automated multi-organ segmentation in canine computed tomography (CT) images.

An nnU-Net-based 3D PlainConvUNet architecture was used to segment multiple anatomical structures from canine CT scans. The project evaluates the model's segmentation performance by comparing its predictions against manually annotated reference masks.

The objective was to assess the model's ability to accurately identify and segment different anatomical structures in 3D medical images.

## Objectives

- Develop a deep learning workflow for automated canine CT segmentation.
- Perform multi-organ segmentation using a 3D neural network architecture.
- Evaluate model predictions against manual annotations.
- Assess segmentation performance using quantitative evaluation metrics.
- Identify anatomical structures and cases where segmentation performance was more challenging.

## Dataset

The dataset consisted of **20 canine CT scans**:

- 15 scans used for training.
- 5 scans reserved for held-out evaluation.

The segmentation task involved multiple anatomical structures and tissue types, including:

- Lungs
- Liver
- Kidneys
- Pancreas
- Subcutaneous adipose tissue (SAT)
- Visceral adipose tissue (VAT)
- Intermuscular adipose tissue (IMAT)
- Bone

The model's predictions were evaluated against manually annotated segmentation masks.

*Note: Original CT scans and annotation files are not included in this repository.*

## Methodology

The project followed a deep learning-based segmentation workflow:

1. **Data preparation:** CT images and corresponding segmentation masks were prepared for model training and evaluation.
2. **Preprocessing:** Image preprocessing included resampling, intensity normalization, and alignment of segmentation masks with their corresponding images.
3. **Model development:** An nnU-Net-based 3D PlainConvUNet architecture was used for multi-organ segmentation.
4. **Model training:** The model was trained for 1,000 epochs.
5. **Evaluation:** Predictions were compared against manual annotations using quantitative segmentation metrics.

## Evaluation Metrics

Model performance was assessed using:

- **Dice Similarity Coefficient (DSC):** Measures overlap between predicted and reference segmentations.
- **Intersection over Union (IoU):** Measures the proportion of overlap between predicted and reference regions.
- **Precision:** Measures the proportion of predicted positive voxels that were correct.
- **Recall:** Measures the proportion of reference positive voxels successfully identified.

## Results

The model achieved the following aggregate results on the held-out evaluation data:

| Metric | Mean Score |
|---|---:|
| Dice Similarity Coefficient | 0.954 |
| Intersection over Union | 0.918 |
| Precision | 0.970 |
| Recall | 0.942 |

The model demonstrated strong overall segmentation performance. However, performance varied across anatomical structures, with IMAT and the pancreas presenting greater segmentation challenges.

## Technologies Used

- Python
- nnU-Net
- PyTorch
- NumPy
- Medical image processing tools
- 3D Slicer

## Repository Contents

- `canine_ct_segmentation.py` – Python script containing the project code.
- `README.md` – Project overview, methodology, and results.
- `requirements.txt` – Project dependencies, if provided.

## Limitations

Model performance varied across anatomical structures and individual CT scans. Structures with more complex boundaries or less consistent annotations presented greater segmentation challenges.

The evaluation was conducted using a relatively small dataset, so further validation using additional canine CT scans would be beneficial.

## Acknowledgements

This project was completed as part of the Master of Science in Data Science program at Memorial University of Newfoundland.

