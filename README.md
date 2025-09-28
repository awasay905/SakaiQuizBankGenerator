# Sakai Quiz Bank Generator

This project provides a Python script (`mcqItemGenerator.py`) to generate XML files in QTI 1.2 format for importing question banks (single-choice MCQs and true/false questions) into Sakai.

## Motivation

Existing tools for generating Sakai-compatible question banks were either too complex or not flexible enough for simple use cases. This script was created to fill that gap and make it easy to generate QTI 1.2 XML files for Sakai.

## Features

- Generate QTI 1.2 XML for:
  - Single-choice MCQs (supports exactly 4 options per question)
  - True/False questions
- Functions to create individual question items and assemble them into a valid XML bank
- Example usage in the `main` section (can be modified to suit your data source)

## Usage

1. **Prepare your questions**: You need to provide questions, choices, and answers. The script does not enforce a specific input format, but you can adapt the example in `main` to read from JSON, TXT, or any other source.
2. **Run the script**:
   ```powershell
   python mcqItemGenerator.py
   ```
3. **Modify as needed**: The example in `main` shows how to use the functions. You can replace this with your own logic to read questions from your preferred format.

## Notes

- MCQs must have exactly 4 options (no more, no less).
- The script does not include a full parser for input files; you are expected to adapt the example to your needs.
- The generated XML is compatible with Sakai's QTI 1.2 import for question banks.
