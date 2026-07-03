# Sigma Detection Library

## Problem
Analysts need a curated, tested library of rules they can re-use and tune for false positives.

## Approach
The repository packages reusable detection keywords, rule notes, and demo validation data that shows how each rule behaves.

## Architecture
```mermaid
flowchart LR
    A[Demo data] --> B[Parser]
    B --> C[Heuristics and scoring]
    C --> D[HTML and JSON report]
    D --> E[Audit artifacts]
```

## How to Run
1. Create a virtual environment if desired.
2. Install dependencies with `pip install -r requirements.txt`.
3. Run `python app.py --html`.
4. Open the generated `output/sigma-detection-library-report.html` file.

## MITRE ATT&CK Mapping
T1059 (Command and Scripting Interpreter), T1110 (Brute Force), T1566 (Phishing)

## Results
The offline demo prints rule hit counts and false-positive tuning notes in a reproducible report.

## Next Steps
Extend the catalog with real Sigma YAML and YARA rules, then add automated regression tests around a golden log corpus.
