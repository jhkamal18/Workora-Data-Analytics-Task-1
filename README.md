# Workora Data Analytics – Task 1
## Data Cleaning & Structural Validation

### Project Overview
This project focuses on cleaning and validating the Zephyrlink Fibre customer dataset using Python and Pandas.

The objective was to identify data-quality issues, handle missing values, standardise inconsistent formats, remove duplicate records, validate data ranges, and prepare a clean dataset for further analysis.

### Tools & Technologies
- Python
- Pandas
- NumPy
- Google Colab
- Jupyter Notebook
- GitHub

### Dataset Summary

| Description | Result |
|---|---:|
| Original Rows | 4,038 |
| Cleaned Rows | 4,000 |
| Columns | 21 |
| Exact Duplicates Removed | 30 |
| Extra Duplicate Customer IDs Removed | 8 |
| Unique Customer IDs | 4,000 |

### Data Cleaning Performed
- Standardised column names.
- Corrected city and state naming variations.
- Standardised gender, payment methods and Yes/No values.
- Parsed mixed date formats.
- Corrected invalid tenure values.
- Fixed monthly charge values that were incorrectly multiplied by 100.
- Handled missing monthly and total charges.
- Identified and flagged impossible data usage values.
- Reviewed duplicate customer records.
- Validated churn status and churn dates.

### Final Validation
- 4,000 records successfully exported.
- 4,000 unique Customer IDs.
- 0 duplicate Customer IDs.
- MonthlyChargeFilled: 23 Yes and 3,977 No.
- Numeric ranges validated according to the supplied data dictionary.
- Remaining unresolved values and exceptions documented in the cleaning log.

### Project Files
1. `zephyrlink_customers_clean.csv` – Final cleaned dataset.
2. `4_cleaning_starter_final_validation(1).ipynb` – Jupyter Notebook containing the cleaning workflow.
3. `Workora_Task_1_Cleaning_Log_Junaid_Hasan_Kamal(1).pdf` – Documentation of cleaning decisions and validation results.

### Key Learnings
- Data cleaning using Pandas.
- Missing-value handling.
- Duplicate detection and removal.
- Data standardisation.
- Date and numeric validation.
- Data-quality checks.
- Exporting and verifying cleaned datasets.

### Author
**Junaid Hasan Kamal**  
BCA – Data Analytics  
Galgotias University

---

*This project was completed as part of the Workora Data Analytics Task 1.*
