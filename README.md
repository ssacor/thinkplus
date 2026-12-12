# CCS3309 BigData Project

Big-data analysis of Ookla Speedtest open data for Sri Lanka (2026 Q3).

## Team
| Name | Student ID | Role |
|------|-----------|------|
| TODO | TODO | TODO |
| TODO | TODO | TODO |

## Repository structure
```
CCS3309_BigData_Project/
├── proposal/                  # Project proposal (PDF)
├── presentation/              # Progress & final presentations (PPTX)
├── report/                    # Final report (PDF)
├── dataset/                   # Raw data + dataset_information.txt (data not committed)
├── notebooks/                 # data_analysis.ipynb - experimentation
├── source_code/               # load_data, eda, features, models, implementation
├── results/visualizations/    # Exported plots and figures
└── README.md
```

## Dataset
Raw files are **not committed** to this repository because of size limits.
See [`dataset/dataset_information.txt`](dataset/dataset_information.txt) for
the source, license, and how to obtain them. After downloading, place:

- `dataset/sri_lanka_ookla_mobile_2026Q3.csv`
- `dataset/ookla_mobile_tiles_2026Q3.zip`

## Setup
```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install pandas numpy matplotlib scikit-learn jupyter
```

## Usage
```bash
python source_code/implementation.py
jupyter notebook notebooks/data_analysis.ipynb
```

## Status
Work in progress - TODO: update this section as milestones are completed.
