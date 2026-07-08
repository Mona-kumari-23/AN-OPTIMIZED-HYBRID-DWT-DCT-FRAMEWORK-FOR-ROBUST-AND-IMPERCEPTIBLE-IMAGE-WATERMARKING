# Hybrid DWT-DCT Image Watermarking

A robust digital image watermarking framework that combines the Discrete Wavelet Transform (DWT) and Discrete Cosine Transform (DCT) to embed and extract watermarks while preserving image quality and improving robustness against common image processing attacks.

## Project Overview

This project implements a hybrid watermarking algorithm designed for secure image authentication. The framework embeds a watermark into a host image using transform-domain techniques and evaluates the quality of the watermarked image using standard image quality metrics.

## Features

- Hybrid DWT-DCT watermark embedding
- Watermark extraction
- Image quality evaluation
- Robustness against common image attacks
- Performance analysis using multiple evaluation metrics
- Visualization of embedding and extraction results

## Technologies Used

- Python
- Google Colab
- NumPy
- OpenCV
- Matplotlib
- PyWavelets
- SciPy
- scikit-image

## Project Structure

```
├── modifications_watermark.ipynb
├── images/
│   ├── host_image.png
│   ├── watermark.png
│   └── attacked_images/
├── outputs/
│   ├── watermarked_image.png
│   ├── extracted_watermark.png
│   └── comparison_results/
├── requirements.txt
└── README.md
```

## Evaluation Metrics

The performance of the watermarking algorithm is evaluated using:

- PSNR (Peak Signal-to-Noise Ratio)
- SSIM (Structural Similarity Index)
- NCC (Normalized Cross-Correlation)
- BER (Bit Error Rate) *(if implemented)*

## Workflow

1. Load the host image.
2. Load the watermark image.
3. Apply DWT to the host image.
4. Apply DCT to selected coefficients.
5. Embed the watermark.
6. Reconstruct the watermarked image.
7. Apply different image attacks (optional).
8. Extract the watermark.
9. Compute PSNR, SSIM, and NCC.
10. Display the results.

## Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/hybrid-dwt-dct-watermarking.git
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

## Results

The proposed framework achieves:

- High image imperceptibility
- Robust watermark extraction
- Good resistance to common image processing attacks
- Reliable performance based on PSNR, SSIM, and NCC metrics

## Future Improvements

- Integration of Genetic Algorithm optimization
- NSGA-II based adaptive embedding
- Arnold Transform for enhanced security
- AI-generated content authentication
- Deep learning-based watermark detection

## Author

**Mona Kumari**

Department of Artificial Intelligence and Machine Learning

## License

This project is intended for educational and research purposes.
