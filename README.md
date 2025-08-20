# SVD Image Compression

## Project Overview

This project implements the **Singular Value Decomposition (SVD)** algorithm from scratch and applies it to **grayscale image compression**. The implementation includes:

- A custom SVD computation function.
- An image compression pipeline using SVD.
- Quality evaluation using PSNR and SSIM metrics.
- Interactive tools for exploring compression results.
- Detailed visualization of compression effects and singular value properties.

## Table of Contents

- [Mathematical Background](#mathematical-background)
- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
  - [Compute SVD](#1-compute-svd)
  - [Compress an Image](#2-compress-an-image)
  - [Interactive Tool](#3-interactive-compression-tool)
- [Results](#results)
- [Dependencies](#dependencies)
- [Project Structure](#project-structure)
- [License](#license)

## Mathematical Background

Singular Value Decomposition (SVD) factorizes a matrix \( A \) (of size \( m \times n \)) into three matrices:

\[
A = U \Sigma V^T
\]

Where:
- \( U \) is an \( m \times m \) orthogonal matrix (left singular vectors).
- \( \Sigma \) is an \( m \times n \) diagonal matrix with non-negative entries (singular values).
- \( V^T \) is an \( n \times n \) orthogonal matrix (right singular vectors, transposed).

Image compression is achieved by reconstructing the image using only the top \( k \) singular values, significantly reducing storage requirements while preserving visual quality.

## Features

- **Custom SVD Implementation**: Computes SVD using eigenvalue decomposition of \( A^TA \) and completes the basis via Gram-Schmidt.
- **Image Compression**: Compresses grayscale images by retaining only the most significant singular values.
- **Quality Metrics**: Evaluates compressed images using:
  - **Peak Signal-to-Noise Ratio (PSNR)**
  - **Structural Similarity Index (SSIM)**
  - **Mean Squared Error (MSE)**
  - **Compression Ratio**
- **Visualization**: Plts original and compressed images, singular value distributions, energy retention, and quality metrics.
- **Interactive Widgets**: Allows interactive exploration of compression for different \( k \) values.

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/svd-image-compression.git
   cd svd-image-compression
   ```

2. Install the required dependencies:
   ```bash
   pip install numpy matplotlib pillow scikit-image ipywidgets
   ```

## Usage

The project is implemented in a Jupyter notebook (`Final_SVD.ipynb`). Key functions include:

### 1. Compute SVD
```python
U, s, Vt = compute_svd(A, tol=1e-10)
```
Computes the SVD of matrix `A` and returns matrices `U`, `s` (singular values), and `Vt`.

### 2. Compress an Image
```python
results, s = compress_image(image_array, k_values)
```
Compresses the image for each value of `k` in `k_values` and returns a dictionary of results (compressed image and metrics) and the singular values.

### 3. Interactive Tool
```python
interactive_compression(image_path, max_size=256)
```
Launches an interactive widget to explore image compression for different numbers of singular values.

### Example Execution
The notebook includes a full workflow:
- Load and preprocess an image.
- Compute SVD.
- Compress for various \( k \) values.
- Plot results and metrics.

## Results

The notebook generates:
- Visual comparisons of original and compressed images.
- Graphs of PSNR, SSIM, and compression ratio vs. \( k \).
- Singular value distribution and cumulative energy plots.
- Metrics saved in a `results/` directory.

## Dependencies

- Python 3.x
- NumPy
- Matplotlib
- Pillow (PIL)
- scikit-image
- ipywidgets

## Project Structure

```
svd-image-compression/
│
├── Final_SVD.ipynb          # Main Jupyter notebook
├── README.md                # Project description
├── results/                 # Directory for output plots and images
├── NLA_project_40113023.pdf/                 # Project description pdf file
```
