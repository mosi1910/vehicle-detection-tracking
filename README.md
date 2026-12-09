# Vehicle detection and counting with YOLO and ByteTrack

A computer vision study comparing YOLO detectors and ByteTrack on traffic video. It evaluated two counting methods: counting unique track IDs and counting tracks that crossed a virtual line.

[Read the project report](report.pdf). The original Google Colab notebooks are unavailable. This repository contains the report and recorded results.

## Method

The experiments compared YOLOv8 through YOLOv11 across model sizes and tested contrast enhancement, shadow reduction, gamma correction, and noise filtering on difficult footage. For custom training, frames were sampled at one per second, annotated in Roboflow, and split 80% for training, 10% for validation, and 10% for testing. The training runs used YOLOv8n for 100 epochs.

## Reported detection metrics

| Training data | Precision | Recall | F1 | mAP50 |
| --- | ---: | ---: | ---: | ---: |
| Video 1 | 0.87 | 0.62 | 0.72 | 0.66 |
| Video 2 | 0.88 | 0.50 | 0.64 | 0.57 |
| Video 3 | 1.00 | 0.97 | 0.99 | 0.99 |
| Video 4 | 0.93 | 0.61 | 0.74 | 0.96 |
| Video 5 | 0.95 | 0.64 | 0.77 | 0.97 |
| Merged dataset | 0.96 | 0.64 | 0.77 | 0.75 |

These are detector metrics from the reported experiments. The report discusses tracking and counting separately. The final pipeline applied grayscale conversion, CLAHE, sharpening, and Gaussian blur before detection with the merged-dataset model.
