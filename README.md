# Awesome Handwriting OCR & Note Digitization Tools

A curated list of online handwriting-to-text converters, open-source HTR (Handwritten Text Recognition) engines, document/PDF/table parsers, historical cursive archives, mobile scanners, datasets, and digitization guides.

---

## Contents

- [Online Handwriting OCR Converters](#online-handwriting-ocr-converters)
- [Open-Source OCR & HTR Engines](#open-source-ocr--htr-engines)
- [Document, PDF & Table Extraction Pipelines](#document-pdf--table-extraction-pipelines)
- [Historical Cursive & Archival Transcription](#historical-cursive--archival-transcription)
- [Mobile Scanning & Note Capture Apps](#mobile-scanning--note-capture-apps)
- [Datasets & Benchmarks](#datasets--benchmarks)
- [Guides & Workflow References](#guides--workflow-references)

---

## Online Handwriting OCR Converters

- [InkOCR](https://inkocr.com/) — Browser-based AI handwriting-to-text converter with JPG/PNG/WebP/iPhone HEIC support, Ctrl+V paste, phone QR capture, side-by-side Deep Mode proofreading, free AI Note Organizer, and dedicated exports for [Word (.docx)](https://inkocr.com/handwriting-to-word), [Excel (.xlsx)](https://inkocr.com/handwriting-to-excel), [Handwritten PDFs](https://inkocr.com/handwritten-pdf-to-text), [Cursive](https://inkocr.com/cursive-to-text), and [Doctor Handwriting](https://inkocr.com/doctor-handwriting-reader).
- [Mathpix Snip](https://mathpix.com/) — Specialized OCR for handwritten STEM equations, LaTeX formulas, and scientific diagrams across desktop and web.
- [MyScript Nebo](https://www.nebo.app/) — Interactive stylus handwriting recognition engine for digital tablets with live ink-to-text conversion.
- [Pen to Print](https://www.pentoprint.com/) — Online handwriting OCR tool focused on converting scanned handwritten sheets into plain text and Word files.
- [TextSniper](https://textsniper.app/) — Lightweight macOS menu bar utility for capturing text directly from screenshots and images.

## Open-Source OCR & HTR Engines

- [TrOCR (Microsoft)](https://huggingface.co/docs/transformers/model_doc/trocr) — Transformer-based end-to-end OCR architecture with pretrained models specifically fine-tuned on handwritten text lines (IAM).
- [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) — Multilingual open-source OCR toolkit supporting text detection, angle classification, layout parsing, and table recognition.
- [EasyOCR](https://github.com/JaidedAI/EasyOCR) — Ready-to-use Python OCR package supporting 80+ languages with PyTorch-based recognition backends.
- [Tesseract OCR](https://github.com/tesseract-ocr/tesseract) — Classic open-source LSTM-based OCR engine widely used for clean printed scans and batch CLI pipelines.
- [Surya](https://github.com/VikParuchuri/surya) — Modern multilingual document OCR, line detection, reading-order analysis, and layout recognition toolkit.
- [Kraken](https://github.com/mittagessen/kraken) — Turnkey OCR/HTR engine optimized for historical scripts, right-to-left manuscripts, and baseline segmentation.
- [Calamari OCR](https://github.com/Calamari-OCR/calamari) — Deep learning OCR engine supporting voting ensembles across multiple neural models for higher archival accuracy.
- [docTR](https://github.com/mindee/doctr) — End-to-end Document Text Recognition library built on PyTorch and TensorFlow for two-stage detection and recognition.

## Document, PDF & Table Extraction Pipelines

- [Docling](https://github.com/DS4SD/docling) — Open-source document parser from IBM Research converting PDFs, scans, and Office files into clean Markdown and JSON.
- [Marker](https://github.com/VikParuchuri/marker) — Fast PDF-to-Markdown converter with equation, table, and multi-column layout handling.
- [MinerU](https://github.com/opendatalab/MinerU) — High-accuracy open-source document extraction suite for complex academic PDFs, scans, and multi-column layouts.
- [OCRmyPDF](https://github.com/ocrmypdf/OCRmyPDF) — CLI tool that adds an invisible, searchable OCR text layer to scanned PDF archives while preserving visual fidelity.
- [Paperless-ngx](https://github.com/paperless-ngx/paperless-ngx) — Self-hosted document management system that automatically OCRs, indexes, and tags incoming paper scans.
- [Unstructured](https://github.com/Unstructured-IO/unstructured) — Open-source preprocessing library for partitioning scanned PDFs, images, and Office documents for downstream pipelines.

## Historical Cursive & Archival Transcription

- [Transkribus](https://www.transkribus.org/) — Leading academic platform for AI-assisted Handwritten Text Recognition (HTR) on historical cursive archives and parish registers.
- [eScriptorium](https://gitlab.com/scripta/escriptorium) — Open-source web interface built around Kraken for collaborative manual and automated manuscript transcription.
- [FromThePage](https://fromthepage.com/) — Crowdsourced archival transcription platform used by libraries, universities, and genealogists for handwritten diaries and letters.

## Mobile Scanning & Note Capture Apps

- [Microsoft Lens](https://www.microsoft.com/en-us/microsoft-365/mobile) — Free mobile scanner with whiteboard mode, perspective de-skewing, and direct Word/OneNote export.
- [Adobe Scan](https://www.adobe.com/acrobat/mobile/scanner-app.html) — Auto-crop mobile document scanner with clean shadow removal and PDF OCR export.
- [Apple Live Text](https://support.apple.com/en-us/120004) — Built-in on-device iOS/macOS text selection for photos, notes, and camera viewfinders.
- [Google Keep](https://keep.google.com/) — Lightweight note app featuring built-in "Grab image text" OCR for quick phone photos.

## Datasets & Benchmarks

- [IAM Handwriting Database](https://fki.tic.heia-fr.ch/databases/iam-handwriting-database) — The standard benchmark dataset for unconstrained English handwritten sentences, lines, and words.
- [READ / Bentham Dataset](https://zenodo.org/records/44519) — Large-scale historical cursive manuscript corpus commonly used to benchmark HTR models.
- [RIMES Database](https://teklia.com/research/rimes-database/) — Widely used French handwritten letters and form-recognition benchmark.
- [OmnidocBench](https://github.com/opendatalab/OmniDocBench) — Comprehensive modern benchmark for evaluating real-world document parsing across tables, formulas, and handwritten pages.

## Guides & Workflow References

- [How to Convert Handwritten Notes to Text, Word & Excel Online](https://indie-web-tools.blogspot.com/2026/12/how-to-convert-handwritten-notes-to.html) — Step-by-step workflow covering lighting tips, iPhone HEIC uploads, Deep Mode proofreading, and clean Markdown/Word/Excel export.
- [InkOCR Overview & Tool Hub](https://inkocr.github.io/) — Quick reference to all six InkOCR handwriting converters and archival privacy standards.
- [InkOCR on Google Sites](https://sites.google.com/view/inkocr/) — Summary showcase of InkOCR features and export formats.

---

## Contributing

Contributions are welcome! Feel free to open a pull request to suggest a well-maintained handwriting OCR tool, open-source HTR model, dataset, or digitization guide.
