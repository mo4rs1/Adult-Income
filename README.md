# Adult Income Classification

**Course:** ISE 291 - Introduction to Data Science  
**Semester:** Term 261  
**Team:** 15

## Project Overview
This project analyzes the Adult Income dataset to understand the factors associated with annual income and predict whether a person's income is:

- $50,000 or less
- More than $50,000

## Dataset
The dataset is from the UCI Machine Learning Repository and contains 48,842 records and 15 columns, including the income target.

Dataset source:
https://archive.ics.uci.edu/dataset/2/adult

## Project Steps
- Data Discovery
- Data Quality Assessment
- Data Preparation and Cleaning
- Exploratory Data Analysis (EDA)
- Model Planning and Building
- Model Evaluation
- Conclusions and Recommendations

## Machine Learning Models
- Decision Tree
- Random Forest
- AdaBoost

## Results
Random Forest was selected as the best model based on validation balanced accuracy.

Final test results:

| Metric | Result |
|---|---:|
| Accuracy | 85.8% |
| Balanced Accuracy | 77.9% |
| Sensitivity | 63.0% |
| Specificity | 92.8% |
| Precision | 72.6% |

## Tools and Libraries
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## How to Run
1. Download the notebook and CSV file.
2. Keep both files in the same folder.
3. Open the notebook using Jupyter Notebook or Google Colab.
4. Run all cells in order.

## Team Members
- Mohammed Alrashidi
- Bader Alshehri
- Abdulrahman Aldawood

## Conclusion
The project shows that education and work-related factors are associated with income. Random Forest provides useful classification results. However, the dataset is historical, and these relationships do not prove causation.
