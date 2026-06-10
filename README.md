# Tool
# Dual Utility Security Tool

Project topic: Development of a Dual Utility Security Tool: Implementation of Image-in-Image Steganography with Authenticity Verification.

This project implements image-in-image steganography using Least Significant Bit embedding and SHA-256 authenticity verification. The sender hides a secret image inside a cover image, while the receiver extracts the hidden image and checks whether it has been tampered with.

## Folder Structure

```text
STEGO TOOL/
  assets/
    cover.png
    secret.png
  core/
    __init__.py
    embedder.py
    extractor.py
    gui.py
    hasher.py
    metrics.py
    output_naming.py
  Outputs/
    stego_image1.png
    stego_image2.png
    extracted_secret1.png
    extracted_secret2.png
  tests/
    test_basic.py
  .gitignore
  main.py
  README.md
  requirements.txt
```

## Core Modules

- `core/embedder.py`: handles cover image validation, capacity checking, payload preparation, SHA-256 attachment, and LSB embedding.
- `core/extractor.py`: extracts the hidden payload, rebuilds the secret image, and performs hash verification.
- `core/hasher.py`: generates SHA-256 digests.
- `core/metrics.py`: calculates MSE and PSNR for image quality evaluation.
- `core/output_naming.py`: creates numbered output names so previous results are not overwritten.
- `core/gui.py`: contains the standalone Sender and Receiver GUI apps.
- `main.py`: provides the GUI and CLI entry point.

## Setup

Install Python 3.10 or later, then run:

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

## Manual Image Placement

Place your PNG images in the `assets` folder:

```text
assets/cover.png
assets/secret.png
```

The cover image must be large enough to contain the secret image. If embedding fails because of capacity, use a larger cover image or resize the secret image smaller.

## Run the Standalone GUI Apps

Sender app:

```powershell
python main.py sender
```

Receiver app:

```powershell
python main.py receiver
```

## Run from CLI

Embed using the default image paths:

```powershell
python main.py embed
```

Extract and verify:

```powershell
python main.py extract
```

The tool automatically numbers generated outputs. For example, the first embedding creates:

```text
Outputs/stego_image1.png
```

The next embedding creates:

```text
Outputs/stego_image2.png
```

Extraction outputs follow the same pattern:

```text
Outputs/extracted_secret1.png
Outputs/extracted_secret2.png
```

Custom paths can also be supplied:

```powershell
python main.py embed --cover assets/cover.png --secret assets/secret.png --output Outputs/stego_image.png
python main.py extract --stego Outputs/stego_image.png --output Outputs/extracted_secret.png
```

## Chapter 4 Result Values

The sender reports cover size, secret size, cover capacity, required bits, payload size, SHA-256 hash, MSE, PSNR, and embedding time.

The receiver reports extracted image size, embedded hash, recomputed hash, verification status, and extraction time.
