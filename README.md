# OCR Pipeline for Document Processing

A Python OCR pipeline that extracts text from document images (ID cards, documents) using preprocessing techniques to improve accuracy.

## How It Works

The pipeline applies three preprocessing steps before OCR:

1. **Noise Removal**: Converts to grayscale and applies blur to reduce noise
2. **Binarization**: Converts to black and white using Otsu's thresholding
3. **Deskewing**: Detects and corrects document rotation using contour and line detection

Then it runs OCR on both original and processed images to compare results.

## Libraries Used

- **opencv-python (cv2)**: Image processing
- **numpy**: Array operations
- **matplotlib**: Visualization
- **pytesseract**: OCR engine wrapper
- **pathlib**: File path handling

**External**: Tesseract OCR must be installed separately

## Installation

1. Install Python packages:
   ```bash
   pip install opencv-python numpy matplotlib pytesseract
   ```

2. Install Tesseract OCR:
   - **Windows**: Download from [here](https://github.com/UB-Mannheim/tesseract/wiki)
   - **macOS**: `brew install tesseract`
   - **Linux**: `sudo apt-get install tesseract-ocr`

3. Update Tesseract path in the notebook (if needed):
   ```python
   pytesseract.pytesseract.tesseract_cmd = r"C:\Program Files\Tesseract-OCR\tesseract.exe"
   ```

## How to Run

1. Place your PNG images in the `Dataset/` folder

2. Open the notebook:
   ```bash
   jupyter notebook "Enhancement_for_OCR.ipynb"
   ```

3. Run all cells (Cell → Run All)

The code will process all PNG files in the Dataset folder and show:
- Side-by-side comparison of original vs processed images
- OCR text from both versions

## Project Structure

```
OCR/
├── Dataset/              # Put your PNG images here
├── Enhancement_for_OCR.ipynb
└── README.md
```

## Troubleshooting

- **TesseractNotFoundError**: Install Tesseract and update the path in the notebook
- **No images found**: Make sure PNG files are in the `Dataset/` folder
- **Poor results**: Try better quality images or adjust preprocessing parameters
