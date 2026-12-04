# Open-DentalDoc (Core Framework)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)

Open-DentalDoc is an open-source clinical documentation framework designed to automate, standardize, and streamline digital workflow pipelines for dental clinics and radiology centers. 

The system processes intraoral clinical photography, panoramic X-rays, cephalometric data, DICOM files from Cone Beam CT (CBCT) scanners, and 3D intraoral scans (STL/OBJ) into standardized clinical reports.

## Key Features
- **Vendor-Agnostic Interoperability:** Decouples proprietary dental management software from hardware acquisition devices.
- **REST API Architecture:** Lightweight integration layer for custom clinical report generation.
- **Automated Metadata Parsing:** Extracts DICOM tags and 3D mesh properties for seamless archiving.

## Architecture & Roadmap
- [x] Initial Repository & Architecture Spec
- [ ] DICOM Metadata Extractor Module
- [ ] 3D Scan Mesh Processor (STL/OBJ)
- [ ] Automated PDF/Report Generator CLI

## License
Distributed under the MIT License. See `LICENSE` for more information.
