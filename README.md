# Credit Data Cleaning (Pandas + Jupyter)

Cleaned and prepared a credit customer dataset using a structured data-cleaning workflow in Python (Pandas) inside a Jupyter Notebook (VS Code).

## Project Overview
This project demonstrates a real-world data preparation pipeline:
- Inspecting the dataset structure
- Removing redundant columns
- Renaming columns for readability
- Checking duplicates + missing values
- Applying transformations to make the dataset analysis-ready
- Exporting cleaned outputs (CSV + Excel)

## Tools Used
- Python 3.11
- Pandas
- Jupyter Notebook (VS Code)
- openpyxl (Excel export)

## Dataset
- **Input file:** `credit_customers.csv`
- **Rows:** 1000
- **Original columns:** 21
- **Final columns:** 8

## Data Cleaning Steps
### 1) Load + inspect
- `data.columns`, `data.info()`, `data.head()`, `data.shape`

### 2) Remove redundant columns
Dropped multiple columns that were not needed for the simplified cleaned dataset.

### 3) Rename columns
Capitalized column names for readability (example: `existing_credits` → `Existing_credits`).

### 4) Check + drop duplicates
- Verified duplicates count using `data.duplicated().sum()`
- Removed duplicates using `data.drop_duplicates(inplace=True)`

### 5) Handle missing values (NaNs)
- Checked missing values using `data.isna().sum()`
- Removed missing rows using `data.dropna(inplace=True)`

### 6) Transformations
- Converted target column **Class** from `good/bad` → `1/0`
- Converted `Existing_credits` to integer type for consistency

## Output Files
- `cleaned_data.xlsx` (Excel)
- `cleaned_data.csv` (CSV)

## How to Run
1. Create and activate a virtual environment
2. Install dependencies:
   ```bash
   pip install pandas ipykernel openpyxl
