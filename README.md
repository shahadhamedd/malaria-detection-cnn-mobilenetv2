# Malaria Detection Using CNN and MobileNetV2

Binary classification of blood cell images as **Parasitized** or **Uninfected**.
Coursework for COMP 20037 (Artificial Intelligence and Deep Learning).

## Dataset
NIH Malaria Cell Images: 27,558 PNG images.
Source: https://data.lhncbc.nlm.nih.gov/public/Malaria/cell_images.zip

The data was split by patient code, with no overlap:
20,510 training, 3,597 validation and 3,451 test images.
Images were resized to 128x128.

## Models
- Baseline CNN
- Improved CNN (data augmentation, dropout, early stopping)
- MobileNetV2 (frozen ImageNet weights)

## Test Results

| Model | Accuracy | Precision | Recall | F1-score |
|---|---|---|---|---|
| Baseline CNN | 95.91% | 94.56% | 95.44% | 95.00% |
| Improved CNN | 96.52% | 96.38% | 95.01% | 95.69% |
| MobileNetV2 | 92.29% | 93.70% | 86.89% | 90.16% |

The Improved CNN was selected using validation results.
The Baseline CNN had slightly higher test recall.

## How to Run
Open the notebook in Google Colab, select a GPU runtime and run all cells in order.
The dataset downloads automatically. The last cells ask for Google Drive access to back up the models.

## Note
This is an academic experiment, not a medical diagnostic tool.
