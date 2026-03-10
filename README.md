# OCR-DOCS

## What the project does
**OCR-DOCS** is a web-based Optical Character Recognition (OCR) application built with Python and Flask. It allows users to upload images containing text and extracts the text from those images. The application uniquely supports two modes of OCR processing:
- **Offline Mode**: Uses local `Tesseract-OCR` for secure, offline text extraction.
- **Online Mode**: Utilizes the `OCR.space API` for cloud-based processing.

## Why the project is useful
Extracting text from images manually is tedious and error-prone. This project is highly useful for:
- Digitizing printed documents, notes, or receipts.
- Providing a simple web interface for both online and offline text extraction without needing to write custom scripts.
- Offering a fast fallback to API-based processing if local OCR is insufficient, or vice versa.

## How users can get started with the project

### Prerequisites
- Python 3.x installed
- [Tesseract-OCR](https://github.com/UB-Mannheim/tesseract/wiki) installed on your machine (specifically at `C:\Program Files\Tesseract-OCR\tesseract.exe` for Windows users, or update the path in `app.py`).

### Installation
1. **Clone the repository:**
   ```bash
   git clone https://github.com/Har-dik25/OCR-DOCS.git
   cd OCR-DOCS
   ```
2. **Install necessary dependencies:**
   It is recommended to use a virtual environment.
   ```bash
   pip install -r requirements.txt
   ```
3. **Run the Flask application:**
   ```bash
   python app.py
   ```
4. **Access the Web App:**
   Open your browser and navigate to `http://127.0.0.1:5000/`.

## Where users can get help with your project
If you encounter any issues, bugs, or have feature requests, please feel free to:
- Open an [Issue](https://github.com/Har-dik25/OCR-DOCS/issues) in this repository.
- Review the Flask or pytesseract documentation for tool-specific questions.

## Who maintains and contributes to the project
This project is currently maintained by [Har-dik25](https://github.com/Har-dik25). 

We welcome contributions! If you'd like to contribute, please fork the repository, make your changes, and submit a pull request.
