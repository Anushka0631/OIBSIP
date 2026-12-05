# Data Cleaning and Preprocessing – Titanic Dataset

## Project Overview
This project focuses on cleaning and preprocessing the Titanic dataset to improve data quality and prepare it for further analysis.

## Dataset
- Dataset: Titanic Training Dataset
- Original records: 891
- Original columns: 12

## Cleaning Steps Performed
1. Loaded the Titanic dataset using Pandas.
2. Identified missing values and duplicate records.
3. Filled missing Age values using the median.
4. Filled missing Embarked values using the mode.
5. Replaced missing Cabin values with "Unknown".
6. Removed duplicate records.
7. Standardised text formatting in categorical columns.
8. Corrected the PassengerId data type.
9. Detected outliers using the IQR method.
10. Retained detected outliers because they may represent valid passenger information.

## Results
- Original rows: 891
- Final rows: 891
- Missing values after cleaning: 0
- Duplicate rows after cleaning: 0
- Data type accuracy: True

## Files Included
- `Data_Cleaning_Analysis.ipynb` – Jupyter Notebook containing the cleaning process.
- `Titanic_Cleaned.csv` – Final cleaned dataset.
- `README.md` – Project documentation.

## Tools and Libraries
- Python
- Pandas
- NumPy
- Google Colab

## Conclusion
The Titanic dataset was successfully cleaned by handling missing values, checking duplicates, standardising text formatting, correcting data types, and detecting outliers. The cleaned dataset is ready for further analysis.
