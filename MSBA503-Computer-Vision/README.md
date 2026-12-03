# MSBA 503 - Computer Vision Analysis

## Project Overview

This project compares two pretrained deep learning object
detection algorithms across 10 images collected online.

## Models

- YOLOv8n
- Faster R-CNN with ResNet-50 FPN

Both models use pretrained COCO weights, CPU processing,
and a confidence threshold of 0.50.

## Performance Results

| Metric | YOLOv8n | Faster R-CNN |
|---|---:|---:|
| Images processed | 10 | 10 |
| Total objects detected | 13 | 22 |
| Average processing time (ms) | 41.63 | 1523.41 |
| Average confidence | 86.86% | 91.65% |

YOLOv8n processed images approximately 36.59 times faster,
while Faster R-CNN produced 69.23% more detections and
higher average confidence scores.

## Additional Feature Extraction

OpenCV was used to extract four image characteristics:

- Brightness
- Contrast
- Sharpness (Laplacian variance)
- Edge density (Canny edge detection)

These features support automated image quality assessment
and visual complexity analysis.

## Installation

Install the required dependencies using:

    pip install -r requirements.txt

## Instructions

1. Download or clone this repository.
2. Create a folder named images in the working directory.
3. Collect 10 JPG, JPEG, or PNG images from online sources.
4. Select diverse subjects including animals, vehicles,
   landscapes, sports, and urban environments.
5. Save the images inside the images folder.
6. Open MSBA_503_TH.ipynb using Jupyter Notebook.
7. Execute the analytical cells sequentially.

Pretrained model weights are downloaded automatically.

## Repository Contents

- MSBA_503_TH.ipynb: Analysis code and printed outputs
- requirements.txt: Python dependencies
- outputs/: Exported analytical results

## Methodological Limitations

- Analysis is limited to 10 images.
- Processing times depend on hardware.
- Confidence scores do not establish detection accuracy.
- Average confidence excludes images with no detections.
- Model loading and warm-up are excluded from timing.
- Ground-truth annotations were not used.

## Course

MSBA 503 Advanced AI Analytics
University of San Diego
Knauss School of Business

## AI Usage

- AI was used as a coding assistant
