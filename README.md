# PDFRedactor

A local-first PDF redaction application built with Python, Streamlit, PyMuPDF and Tesseract OCR. Detect and remove sensitive keywords from text-based and scanned PDF documents without relying on external document processing APIs.

## Overview

PDFRedactor combines native PDF text extraction with optical character recognition (OCR) to locate sensitive information in both searchable text and rendered page images. It provides a browser-based interface for configuring keywords, processing documents and downloading redacted copies.

The project demonstrates PDF manipulation, image processing, OCR coordinate mapping, session state management and self-hosted application deployment.

## Features

- **Keyword-based redaction:** Search for user-defined keywords using case-insensitive matching.
- **Dual detection pipeline:** Combine native PDF text search with OCR on every page.
- **Content removal:** Apply PyMuPDF redaction annotations to remove matched content and render black redaction regions.
- **300 DPI OCR:** Render pages at high resolution before text recognition.
- **Keyword management:** Add and remove keywords dynamically, with case-insensitive duplicate prevention.
- **Progress tracking:** Display processing progress for multi-page documents.
- **PDF export:** Download a compressed redacted PDF directly from the browser.
- **Local and LAN deployment:** Run on your own computer or make the application available on a trusted local network.

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Python | Application logic and document processing |
| Streamlit | Browser-based interface and session state |
| PyMuPDF | PDF rendering, text extraction, redaction and export |
| Tesseract OCR | Text recognition and bounding box detection |
| pytesseract | Python interface to Tesseract |
| Pillow | Image handling for OCR |

## How It Works

```mermaid
flowchart TD
    A[Upload PDF and enter keywords] --> B[Process each page]
    B --> C[Native PDF text search]
    B --> D[Render page at 300 DPI]
    D --> E[Tesseract OCR]
    E --> F[Map OCR boxes to PDF coordinates]
    C --> G[Create redaction annotations]
    F --> G
    G --> H[Apply redactions]
    H --> I[Save and download redacted PDF]
```

1. Extract native text and locate case-insensitive keyword matches.
2. Render each page at 300 DPI and run Tesseract OCR to obtain detected words and their bounding boxes.
3. Scale OCR bounding boxes from image pixels to PDF page coordinates.
4. Add black redaction annotations for matches from both detection methods.
5. Apply redactions using PyMuPDF, including removal of images intersecting redaction regions.
6. Save the resulting document to an in-memory buffer with compression and garbage collection enabled.

## Installation

### Prerequisites

- Python 3.10 or 3.11 recommended for the pinned dependencies
- Git
- Tesseract OCR installed separately and available on your system PATH

### 1. Clone the repository

```bash
git clone https://github.com/whybhav360/PDFRedactor.git
cd PDFRedactor
```

### 2. Create and activate a virtual environment

Windows (Command Prompt):

```bat
python -m venv venv
venv\Scripts\activate
```

Linux and macOS:

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Python dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Install Tesseract OCR

**Windows:** Follow the [Tesseract installation documentation](https://tesseract-ocr.github.io/tessdoc/Installation.html). Add the installation directory to your system PATH. A common installation directory is `C:\Program Files\Tesseract-OCR`.

**Ubuntu / Debian:**

```bash
sudo apt update
sudo apt install tesseract-ocr
```

**macOS (Homebrew):**

```bash
brew install tesseract
```

Verify the installation:

```bash
tesseract --version
```

If Tesseract is not on PATH, configure `pytesseract.pytesseract.tesseract_cmd` in `app.py` with the correct executable path.

## Running the Application

### Local deployment

```bash
python -m streamlit run app.py --server.address 127.0.0.1 --server.port 8501
```

Open [http://localhost:8501](http://localhost:8501) in your browser.

### Local network deployment

To allow other devices on a trusted LAN to access the application:

```bash
python -m streamlit run app.py --server.address 0.0.0.0 --server.port 8501
```

Find the host computer's local IP address using `ipconfig` on Windows or `ip addr` on Linux. On macOS, check Network settings.

Open `http://<host-ip>:8501` from another device on the same network. Allow inbound TCP port 8501 through the host firewall only for the intended network, if required.

The current application does not implement authentication or HTTPS. Use LAN mode only in a trusted environment and avoid exposing it directly to the public internet.

## Usage

1. Upload a PDF document.
2. Enter a keyword and press Enter. Repeat for additional keywords.
3. Remove unwanted keywords using their corresponding buttons.
4. Select **Start Redaction** and wait for processing to finish.
5. Select **Download Redacted PDF** to save `redacted_output.pdf`.
6. Review the output before sharing it.

## Privacy and Limitations

- PDF processing and OCR run on the machine hosting the application. No external document processing API is used by the application code.
- In LAN mode, uploaded files travel from the client browser to the host over the network.
- OCR accuracy depends on scan quality, typography, orientation and recognition accuracy.
- OCR matching uses case-insensitive substrings within individual recognized words. Multi-word phrases spanning OCR tokens are not reliably supported.
- Substring matching can redact unintended text. Images intersecting a redaction region may be removed in their entirety.
- The application does not provide comprehensive metadata, attachment or hidden-content sanitization.
- Keep an original copy and verify the exported document visually and through text search or extraction. The application is not a guarantee that every instance of sensitive information has been removed.

## Roadmap

- Fuzzy keyword matching for OCR errors and spelling variations
- Multi-language OCR configuration
- Batch PDF processing
- Redaction preview and manual review
- Improved image-region redaction and validation
- Optional authenticated deployment

## Contributing

Issues and pull requests are welcome. When reporting OCR or redaction problems, use synthetic or non-sensitive sample documents.

## Author

Developed by [Vaibhav Madaan](https://github.com/whybhav360).
