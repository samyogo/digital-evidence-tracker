# Digital Evidence Tracker

A Python-based digital evidence analysis and community case tracing system designed to support investigations through cryptographic hashing, evidence traceability, and structured case management.

---

## 📌 Project Overview

The Digital Evidence Tracker is a command-line application that enables users to:

- Analyze digital files and generate cryptographic hashes (SHA-256)
- Register investigation cases
- Link digital evidence to one or multiple cases
- Search and trace evidence across cases using hash values
- Track case status throughout its lifecycle (Open, Investigating, Closed)

This project demonstrates core principles of digital forensics, data integrity, and investigative traceability.

---

## 🛠 Features

### 🔹 Digital Evidence Analyzer
- File metadata extraction
- SHA-256 hashing for integrity verification
- CSV-based evidence logging

### 🔹 Community Trace System
- Case registration and storage
- Evidence-to-case linking
- Cross-case evidence detection
- Hash-based evidence search
- Case status updates

---

## 🧰 Technologies Used

- Python 3
- CSV file storage
- Cryptographic hashing (SHA-256)
- Command-line interface (CLI)

---

## 📁 Project Structure
```
digital-evidence-tracker/
│
├── digital-evidence-analyzer/
│   ├── analyzer.py
│   ├── data/
│   └── output/
│
├── community-trace/
│   ├── intake.py
│   └── records/
│
└── README.md
```
