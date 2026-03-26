# Landmark Navigator (Campus Localization System)

## Overview
This project is an image-based campus localization system that predicts the user's location using an uploaded image. It compares the input image with known campus landmarks and identifies the most probable location.

## Features
- Image-based location prediction within a campus
- Uses feature detection and matching techniques for landmark recognition
- Compares input image with stored landmark dataset
- Provides predicted location based on best match

## Dataset
The dataset used for this project is publicly available on Kaggle:

https://www.kaggle.com/datasets/mohdnorhishamrazali/ums-landmark-recognition

Note: The dataset (~2GB) is not included in this repository due to size limitations. Please download it manually from the link above.

## Tech Stack
- Python
- OpenCV
- NumPy

## How It Works
1. User uploads an image
2. The system extracts visual features from the input image
3. Features are compared with stored landmark images
4. The system finds the closest match
5. Outputs the predicted location

## How to Run
1. Clone the repository
2. Download the dataset from the Kaggle link above
3. Place dataset in the project directory
4. Run the main Python file:

```bash
python main.py
