# Image-to-Text: OCR Web Service

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![Tesseract](https://img.shields.io/badge/Tesseract_OCR-3D6FA5)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

A containerized OCR service that extracts text from images and multi-page PDFs. It applies an image-preprocessing step (grayscale, sharpening, contrast boost) before running Tesseract, which noticeably improves recognition on low-contrast scans.

## Features

- **Images and PDFs.** Upload PNG/JPG images or PDFs. Each PDF page is rasterized with `pdf2image` and recognized separately, and the results are concatenated.
- **Preprocessing pipeline.** Grayscale conversion, sharpen filter and 2x contrast enhancement via Pillow.
- **Safe uploads.** 5 MB request limit and graceful error messages for empty or unreadable files.
- **Deployable.** Dockerfile with Tesseract and Poppler installed, a `Procfile`, and a `gunicorn` production server.

## How it works

```
Upload ─► image or PDF?
            │
            ├─ PDF ──► pdf2image (Poppler) ──► pages[]
            └─ Image ─► Pillow
                         │
                 preprocess: grayscale → sharpen → contrast ×2
                         │
                  pytesseract (eng) ──► extracted text ──► rendered in the page
```

## Run with Docker

```bash
git clone https://github.com/NISHITSOMANI/Image-to-text.git
cd Image-to-text
docker build -t image-to-text .
docker run -p 5000:5000 image-to-text
```

Open `http://localhost:5000`.

## Run locally

Requires [Tesseract OCR](https://github.com/tesseract-ocr/tesseract) and [Poppler](https://poppler.freedesktop.org/) on your PATH.

```bash
pip install -r requirements.txt
python index.py
```

## Project structure

```
Image-to-text/
├── index.py             # Flask app and OCR pipeline
├── templates/index.html # Upload UI
├── requirements.txt
├── Dockerfile
└── Procfile
```

## Possible extensions

- Multi-language OCR (`lang` selector)
- Layout-aware extraction (tables, key-value fields) and a JSON API endpoint
- Deskew / adaptive thresholding with OpenCV
- Vision-LLM fallback for handwriting and low-quality scans

## Author

**Nishit Somani**, AI Engineer · [LinkedIn](https://www.linkedin.com/in/nishit-somani-626a362a2/) · [GitHub](https://github.com/NISHITSOMANI)
