# Missing Data Analysis & Imputation with Python - Missing Data Detection

Detect, visualize, and handle missing values in an Excel dataset using pandas and seaborn. This project walks through profiling missingness, generating a missing/zero-value report, visualizing a heatmap, and applying common imputation strategies.

## Dataset
- `C Example 2 - Missing Data.xlsx` (included in the repo)

## What the notebook does
- Loads the Excel dataset
- Inspects data types and shape
- Profiles missing values and percentages
- Builds a missing/zero-value summary table
- Visualizes missingness with a heatmap
- Applies missing-data strategies:
  - Drop fully empty rows
  - Drop rows with any missing value
  - Mean imputation for numeric columns
  - Group-wise mean imputation by category
- Encodes a categorical column into dummy variables

## Requirements
- Python 3.x
- pandas
- seaborn
- openpyxl (for reading `.xlsx`)
- Jupyter Notebook (or Google Colab)

Install locally:
```bash
python3 -m pip install pandas seaborn openpyxl jupyter
```

## How to run
### Option 1: Google Colab
1. Open `Missing_data_detection.ipynb` in Colab.
2. Upload the dataset when prompted.

### Option 2: Local Jupyter
1. Start Jupyter:
   ```bash
   jupyter notebook
   ```
2. Open `Missing_data_detection.ipynb`.
3. If needed, replace the Colab upload cell with a local path:
   ```python
   import pandas as pd
   df = pd.read_excel("C Example 2 - Missing Data.xlsx")
   ```

## Outputs
- Missing/zero-value summary table
- Missingness heatmap
- Cleaned/imputed dataframes ready for analysis

## Project structure
- `Missing_data_detection.ipynb` — main notebook
- `C Example 2 - Missing Data.xlsx` — dataset

