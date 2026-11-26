# Employee Attrition Analysis (HCL Tech Project)

**Name:** Palak Yadav  
**Roll No:** 2500320100796  
**Section:** CSE-22, B.Tech CSE (Semester III), ABES Engineering College, Ghaziabad

## About the project
A company is losing employees and wants to know who is leaving and why. In this project I analysed the IBM HR Attrition dataset (from Kaggle) using Python to find the attrition rate overall and by department, tenure, salary band and gender, and to find the main reasons behind attrition.

## Files in this repository
| File / Folder | What it is |
|---|---|
| `Employee_Attrition_Analysis_Palak_Yadav_2500320100796.ipynb` | Python notebook with data checks, cleaning, analysis and charts |
| `WA_Fn-UseC_-HR-Employee-Attrition.csv` | Dataset (IBM HR Analytics, Kaggle) |
| `output/hr_attrition_clean.csv` | Cleaned data saved by the notebook |
| `SRS_Employee_Attrition_Palak_Yadav.docx` / `.pdf` | Software Requirements Specification |
| `Employee_Attrition_Palak_Yadav.pptx` | Project presentation |

## What the notebook does
1. Loads the dataset and checks data quality (missing values, duplicates, tenure, salary outliers, single-employee departments)
2. Cleans the data and makes AttritionFlag, TenureBand and SalaryBand columns
3. Calculates KPIs (total employees, employees left, attrition rate, average income, average tenure)
4. Finds attrition rate by department, tenure, salary band and gender, and checks it manually
5. Shows insights with charts (overtime, job role, income and tenure)
6. Finds the top 3 churn drivers
7. Saves the cleaned data

## Key results
- Overall attrition rate: 16.12% (237 of 1,470 employees)
- Highest attrition department: Sales (20.63%)
- Highest attrition job role: Sales Representative (39.76%)
- Overtime employees: 30.53% attrition, against 10.44% without overtime
- Top 3 drivers: overtime, tenure of 0-2 years, monthly income below 3,000

## How to run
1. Install the libraries: `pip install pandas numpy matplotlib seaborn jupyter`
2. Keep the CSV file in the same folder as the notebook
3. Open the notebook in VS Code or Jupyter and click Run All

## Tools
Python, pandas, numpy, matplotlib, seaborn, Jupyter Notebook, Git and GitHub

## Next parts
Oracle SQL queries and the Power BI dashboard will be added to this repository.
