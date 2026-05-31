# 🏥 Healthcare Data Integration and Analysis

> A complete end-to-end healthcare data analytics project — importing, cleaning, analyzing, and querying multi-source patient data using **Python**, **Excel**, and **SQL**.

---

## 📌 Project Overview

This project simulates the role of a **Healthcare Data Analyst** at a multi-clinic system running a **Population Health Improvement Initiative** targeting chronic conditions such as:

- 🩸 Type 2 Diabetes
- ❤️ Hypertension
- 🦴 Osteoarthritis
- 📈 High LDL Cholesterol (Hyperlipidemia)

The goal is to **integrate**, **clean**, and **analyze** data from three separate healthcare source systems into a unified, trustworthy dataset.

---

## 🗂️ Repository Structure

```
healthcare-data-project/
│
├── data/
│   ├── raw/                        # Original source files (unmodified)
│   │   ├── Patients_EHR_raw_data.csv
│   │   ├── Pharmacy_Claims.txt
│   │   └── Lab_Results.txt
│   └── processed/                  # Cleaned/exported output files
│       ├── Pharmacy_Claims.xlsx
│       ├── Lab_Results.xlsx
│       └── Patients_EHR_cleaned.csv
│
├── notebooks/
│   └── Healthcare_Data_Integration_and_Analysis.ipynb   # Main Jupyter notebook
│
├── scripts/
│   ├── task1_import.py             # Task 1: Import text files to Excel
│   ├── task2_excel_analysis.py     # Task 2: Excel-style analysis in Python
│   ├── task3_data_cleaning.py      # Task 3: EHR data cleaning pipeline
│   └── task4_sql_queries.py        # Task 4: SQL queries on medical database
│
├── outputs/
│   └── analysis_summary.txt        # Printed results from all tasks
│
├── docs/
│   └── project_overview.md         # Detailed task documentation
│
├── requirements.txt
└── README.md
```

---

## 📦 Datasets

| Dataset | Source System | Format | Records |
|---|---|---|---|
| `Patients_EHR_raw_data.csv` | Electronic Health Record (EHR) | CSV | 74 patients |
| `Pharmacy_Claims.txt` | Pharmacy System | CSV/TXT | 100 claims |
| `Lab_Results.txt` | Lab Test System | CSV/TXT | 201 results |

### Dataset Fields

**Patients EHR**
- `PatientID`, `DateOfBirth`, `Gender`, `ZipCode`, `PrimaryCondition`, `AdmissionDate`

**Pharmacy Claims**
- `ClaimID`, `PatientID`, `Medication`, `Dosage`, `FillDate`, `Payer`, `ClinicID`, `ChargeAmount`, `PaidAmount`

**Lab Results**
- `PatientID`, `LabTestID`, `CollectionDate`, `TestName`, `TestResultValue`, `Units`, `ReferenceRangeLow`, `ReferenceRangeHigh`, `AbnormalFlag`

---

## 🔧 Tasks & Methods

### ✅ Task 1 — Import Data (Excel)
Convert raw `.txt` files into structured `.xlsx` spreadsheet format for downstream analysis.

### ✅ Task 2 — Excel Analysis
Answer key business questions using filtering, sorting, and aggregation:
- How many paid amounts exceed $250?
- Which payer paid the highest total amount?
- What is the maximum and average LDL Cholesterol?
- How many patients have dangerously high LDL (> 160 mg/dL)?

### ✅ Task 3 — Python Data Cleaning
Identify and fix data quality issues in the EHR dataset:
- Missing values in `DateOfBirth` and `ZipCode`
- Duplicate patient records
- Inconsistent `Gender` entries (`M`, `male`, `F` → standardized)
- Mixed date formats in `AdmissionDate` (including Excel serial numbers)

### ✅ Task 4 — SQL Queries
Analyze the integrated medical database using SQL JOINs and filters:
- Patients born before 1980
- Female patients with Type 2 Diabetes
- All lab tests with patient demographics
- Distinct patients with their insurance payer(s)

---

## 📊 Key Findings

| Question | Answer |
|---|---|
| Pharmacy claims with PaidAmount > $250 | **21** |
| Payer with highest total paid | **Private** |
| Total paid by Private payer | **$7,313.09** |
| Maximum LDL Cholesterol result | **187.1 mg/dL** |
| Average LDL Cholesterol | **134.64 mg/dL** |
| Patients with LDL > 160 mg/dL | **12 patients** |
| Missing values in EHR (before cleaning) | **7** (3 DOB + 4 ZipCode) |
| Duplicate rows removed | **2** |
| Gender entries standardized | **6** (M/male/F → Male/Female) |
| Date format issues fixed | **2** (Excel serial numbers) |

---

## 🚀 Getting Started

### Prerequisites
```bash
pip install -r requirements.txt
```

### Run the full pipeline
```bash
# Task 1: Import text files
python scripts/task1_import.py

# Task 2: Excel analysis
python scripts/task2_excel_analysis.py

# Task 3: Data cleaning
python scripts/task3_data_cleaning.py

# Task 4: SQL queries
python scripts/task4_sql_queries.py
```

### Or run everything in one notebook
```bash
jupyter notebook notebooks/Healthcare_Data_Integration_and_Analysis.ipynb
```

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| **Python 3.x** | Data cleaning, analysis, automation |
| **pandas** | Data manipulation and transformation |
| **openpyxl** | Excel file creation |
| **SQLite** | Relational database queries |
| **Jupyter Notebook** | Interactive analysis environment |
| **Microsoft Excel** | Spreadsheet analysis (Task 1 & 2) |

---

## 📁 How to Navigate This Repo

1. **New to the project?** Start with [`docs/project_overview.md`](docs/project_overview.md)
2. **Want to see the full analysis?** Open [`notebooks/Healthcare_Data_Integration_and_Analysis.ipynb`](notebooks/Healthcare_Data_Integration_and_Analysis.ipynb)
3. **Want standalone scripts?** Browse the [`scripts/`](scripts/) folder
4. **Raw data files** are in [`data/raw/`](data/raw/)
5. **Cleaned outputs** are in [`data/processed/`](data/processed/)

---

## 📝 License

This project was completed as part of the **Google/Coursera Foundations of Healthcare Data Analytics** certificate program. Data is AI-generated and intended for educational purposes only.

---

## 👤 Author

Healthcare Data Analyst Trainee  
Coursera — Foundations of Healthcare Data Analytics
