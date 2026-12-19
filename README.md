# AI Certifications & Credentials – Data Analysis Project

Exploratory Data Analysis (EDA), Business Intelligence and Dashboarding project, organised according to the
Software Requirements Specification (SRS v1.0, 10 December 2026) by Qubinaire Services Private Limited.

- **Dataset:** AI Certifications Dataset – 77 records, 31 fields (AI Course Check, generated 2026-11-01)
- **Licence / attribution:** CC BY 4.0 – source: AI Course Check. Attribution must be kept when redistributing adapted data (NFR-08).

## Folder structure

```
ai-certifications-analysis/
├── data/
│   ├── raw/credentials.json              <- source file (never edited)
│   ├── processed/credentials_cleaned.csv <- created by notebook 02 / src/clean_data.py
│   └── reference/
├── notebooks/
│   ├── 01_data_profiling.ipynb           <- your original profiling notebook (field-by-field checks)
│   ├── 02_data_cleaning.ipynb            <- cleaning cells from the original, saves the cleaned CSV
│   └── 03_exploratory_analysis.ipynb     <- advanced analysis (SRS 9.1) + the 24 analytical questions
├── src/
│   ├── load_data.py                      <- FR-01 ingestion
│   ├── clean_data.py                     <- FR-05 / FR-07 cleaning
│   └── validate_data.py                  <- FR-02 / FR-04 schema, duplicate and lifecycle checks
├── outputs/
│   ├── charts/                           <- PNG charts taken from notebook 03
│   └── reports/
├── dashboard/                            <- ai_credentials_dashboard.pbix goes here (Power BI)
├── documentation/
│   ├── data_dictionary.md
│   ├── client_requirements.md
│   └── AI_Certifications_Data_Analysis_SRS.pdf
├── requirements.txt
└── README.md
```

## How to run

1. `pip install -r requirements.txt`
2. Copy `credentials.json` into `data/raw/`.
3. Open the notebooks from the `notebooks/` folder (paths are relative to it) and run in order 01 -> 02 -> 03.
4. Or from the terminal: `cd src && python clean_data.py` to write `data/processed/credentials_cleaned.csv`.

## Notes

- The notebook code is unchanged from the original; the only edit is the file path
  (`credentials.json` -> `../data/raw/credentials.json`).
- Notebook 03 starts with one setup cell that rebuilds `df`, `prices` and `question_data` using `src/`.
- `src/load_data.py` reads the file as UTF-8. The original notebook used the system default encoding, which is why it
  contained the `â€™` repair steps; those steps are kept and are harmless.
- Null means "not stated in the source". It is never treated as zero, free or no expiry.
- Still to do from the SRS: Power BI dashboard (`dashboard/`), insights report (`outputs/reports/`), presentation.
