# Image Preprocessing Notebook

This repository contains a Jupyter Notebook (`CV.ipynb`) that demonstrates fundamental image preprocessing techniques using OpenCV and Matplotlib in Python. The notebook is designed for educational purposes and is suitable for beginners looking to learn about basic computer vision operations.

## Features

- **Image Upload**: Easily upload your own images for processing using Google Colab's file upload widget.
- **Visualization**: See step-by-step visualizations of each image processing operation.
- **Image Processing Steps Covered**:
    - Reading and displaying images
    - RGB conversion
    - Grayscale conversion
    - Gaussian Blur
    - Edge Detection (Canny)
    - Thresholding (Binary)
    - Morphological Operations (Closing)
    - Histogram Equalization
    - Full preprocessing pipeline function

## Usage

1. **Clone this repository** and open `CV.ipynb` in [Google Colab](https://colab.research.google.com/) or your local Jupyter environment.
2. **Install dependencies** (automatically handled in Colab):
    ```python
    !pip install opencv-python-headless matplotlib numpy
    ```
3. **Upload an image** using the provided cell (`files.upload()`).
4. **Run each cell sequentially** to process and visualize the image through all steps.

## Example

After running the notebook and uploading an image, you will see:
- The original image
- Grayscale version
- Blurred image
- Edges detected
- Binary thresholded image
- Morphologically closed image
- Histogram equalized image
- Final processed output from the full pipeline

All results are displayed using Matplotlib for easy comparison.

## Requirements

- Python 3.x
- OpenCV (`opencv-python-headless`)
- Matplotlib
- NumPy
- (Optional) Google Colab for quick run without local setup

## File Structure

- `CV.ipynb`: Main Jupyter Notebook with all code and explanations.
- `README.md`: This file.

## Acknowledgements

- Uses [OpenCV](https://opencv.org/) for image processing.
- Visualization with [Matplotlib](https://matplotlib.org/).


---

Feel free to contribute or raise issues for improvements!
